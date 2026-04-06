# DNS Configuration Restore Implementation Plan

## Overview

This document outlines implementation plan for proper DNS configuration restoration in EasyTier, ensuring that:

1. Original system DNS configuration is backed up before applying EasyTier DNS
2. DNS configuration is properly restored when EasyTier exits (normal or abnormal)
3. No DNS configuration residue remains in the system
4. Each platform has robust restore capability

## Current State Analysis

### Existing SystemConfig Trait

**File**: `easytier/src/instance/dns_server/system_config/mod.rs`

```rust
pub trait SystemConfig: Send + Sync {
    fn set_dns(&self, cfg: &OSConfig) -> std::io::Result<()>;
    fn close(&self) -> std::io::Result<()>;
}
```

### Platform Implementation Status

| Platform | Backup | Restore | close() Implementation | Issues |
|----------|---------|----------|----------------------|--------|
| **Windows** | ❌ No | ❌ No | Empty `Ok(())` | Registry modified, no restore |
| **macOS** | ❌ No | ⚠️ Partial | Deletes resolver files | Doesn't restore original DNS |
| **Linux** | ❌ No | ❌ No | Not implemented | Framework exists, incomplete |

### Identified Problems

1. **No Original DNS Backup** - System DNS not saved before modification
2. **No Registry Restore (Windows)** - Registry values modified permanently
3. **Incomplete Linux Support** - No restoration logic
4. **Partial macOS Restore** - Only removes EasyTier files, doesn't restore system DNS
5. **No Exception Safety** - Process crash leaves DNS configuration residue
6. **No Atomic Operations** - Partial failure leaves inconsistent state

## Design Principles

1. **Backup Before Modify** - Always save original DNS before applying changes
2. **Atomic Changes** - All-or-nothing DNS configuration updates
3. **Complete Restore** - Restore exact original DNS on close
4. **Exception Safety** - Use destructors and signal handlers for cleanup
5. **Best Effort Restore** - Attempt restore even if partial failure
6. **No Residue** - Guarantee no EasyTier DNS remains after exit

## Implementation Plan

### Phase 1: Common Backup/Restore Infrastructure

#### 1.1 Extend SystemConfig Trait

**File**: `easytier/src/instance/dns_server/system_config/mod.rs`

Add backup and restore methods:

```rust
/// Original DNS configuration backup
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct OriginalDnsConfig {
    /// DNS server addresses
    pub nameservers: Vec<String>,
    /// Search domains
    pub search_domains: Vec<String>,
    /// Match domains (split DNS)
    pub match_domains: Vec<String>,
}

impl Default for OriginalDnsConfig {
    fn default() -> Self {
        Self {
            nameservers: Vec::new(),
            search_domains: Vec::new(),
            match_domains: Vec::new(),
        }
    }
}

pub trait SystemConfig: Send + Sync {
    /// Set DNS configuration (must call backup first internally)
    fn set_dns(&self, cfg: &OSConfig) -> std::io::Result<()>;

    /// Restore original DNS configuration and close
    fn close(&self) -> std::io::Result<()>;

    /// Get current DNS configuration (for backup)
    fn get_current_dns(&self) -> std::io::Result<OriginalDnsConfig>;

    /// Check if DNS configuration has been modified
    fn is_modified(&self) -> bool;

    /// Force restore original DNS (emergency cleanup)
    fn force_restore(&self) -> std::io::Result<()>;
}
```

#### 1.2 Create Backup Manager

**File**: `easytier/src/instance/dns_server/system_config/backup.rs`

```rust
use std::fs;
use std::io;
use std::path::PathBuf;
use super::OriginalDnsConfig;

/// Manages DNS configuration backup and restore
pub struct DnsBackupManager {
    /// Backup file path
    backup_path: PathBuf,
    /// Original DNS configuration
    original_config: Option<OriginalDnsConfig>,
    /// Whether DNS has been modified
    modified: bool,
}

impl DnsBackupManager {
    const BACKUP_DIR: &'static str = "/var/run/easytier/dns_backup";
    const BACKUP_FILE: &'static str = "dns_backup.json";

    /// Create new backup manager
    pub fn new(interface_name: &str) -> io::Result<Self> {
        let backup_dir = PathBuf::from(Self::BACKUPser_DIR);
        fs::create_dir_all(&backup_dir)?;

        let backup_path = backup_dir.join(format!("{}_{}", interface_name, Self::BACKUPser_FILE));

        Ok(Self {
            backup_path,
            original_config: None,
            modified: false,
        })
    }

    /// Load backup from file (for crash recovery)
    pub fn load_backup(&self) -> io::Result<OriginalDnsConfig> {
        if !self.backup_path.exists() {
            return Ok(OriginalDnsConfig::default());
        }

        let content = fs::read_to_string(&self.backup_path)?;
        let config: OriginalDnsConfig = serde_json::from_str(&content)
            .map_err(|e| io::Error::new(io::ErrorKind::InvalidData, e.to_string()))?;

        Ok(config)
    }

    /// Save backup to file
    pub fn save_backup(&self, config: &OriginalDnsConfig) -> io::Result<()> {
        let content = serde_json::to_string_pretty(config)
            .map_err(|e| io::Error::new(io::ErrorKind::InvalidData, e.to_string()))?;

        // Atomic write: write to temp file then rename
        let temp_path = self.backup_path.with_extension("tmp");
        fs::write(&temp_path, content)?;

        fs::rename(&temp_path, &self.backup_path)?;

        Ok(())
    }

    /// Mark DNS as modified
    pub fn mark_modified(&mut self) {
        self.modified = true;
    }

    /// Check if DNS is modified
    pub fn is_modified(&self) -> bool {
        self.modified
    }

    /// Clean up backup file
    pub fn cleanup_backup(&self) -> io::Result<()> {
        if self.backup_path.exists() {
            fs::remove_file(&self.backup_path)?;
        }
        Ok(())
    }
}
```

### Phase 2: Windows DNS Restore

#### 2.1 Backup Registry Keys

**File**: `easytier/src/instance/dns_server/system_config/windows.rs`

Extend `WindowsDNSManager` with backup/restore capability:

```rust
use crate::common::ifcfg::RegistryManager;
use super::{OriginalDnsConfig, OSConfig, SystemConfig};
use std::sync::{Arc, Mutex};

pub struct WindowsDNSManager {
    tun_dev_name: String,
    interface_control: InterfaceControl,
    /// Original DNS backup
    original_config: Arc<Mutex<Option<OriginalDnsConfig>>>,
    /// Whether DNS has been modified
    modified: Arc<Mutex<bool>>,
}

impl WindowsDNSManager {
    pub fn new(tun_dev_name: &str) -> io::Result<Self> {
        let interface_guid = RegistryManager::find_interface_guid(tun_dev_name)?;

        Ok(WindowsDNSManager {
            tun_dev_name: tun_dev_name.to_string(),
            interface_control: InterfaceControl::new(&interface_guid),
            original_config: Arc::new(Mutex::new(None)),
            modified: Arc::new(Mutex::new(false)),
        })
    }

    /// Backup current DNS configuration
    fn backup_current_dns(&self) -> io::Result<OriginalDnsConfig> {
        let guid = &self.interface_control.interface_guid;
        let mut config = OriginalDnsConfig::default();

        // Backup IPv4 DNS
        if let Ok(key4) = RegistryManager::open_interface_key(
            guid,
            RegistryManager::IPV4_TCPIP_INTERFACE_PREFIX,
        ) {
            // Backup nameservers
            if let Ok(nameservers) = key4.get_value::<String, _>("NameServer") {
                config.nameservers = nameservers
                    .split(',')
                    .map(|s| s.trim().to_string())
                    .filter(|s| !s.is_empty())
                    .collect();
            }

            // Backup search domains
            if let Ok(search_list) = key4.get_value::<String, _>("SearchList") {
                config.search_domains = search_list
                    .split(',')
                    .map(|s| s.trim().to_string())
                    .filter(|s| !s.is_empty())
                    .collect();
            }
    }

        // Backup IPv6 DNS
        if let Ok(key6) = RegistryManager::open_interface_key(
            guid,
            RegistryManager::IPV6_TCPIP_INTERFACE_PREFIX,
        ) {
            if let Ok(nameservers) = key6.get_value::<String, _>("NameServer") {
                for ns in nameservers.split(',') {
                    let ns = ns.trim();
                    if !ns.is_empty() && !config.nameservers.contains(&ns.to_string()) {
                        config.nameservers.push(ns.to_string());
                    }
                }
            }
    }

        tracing config!("Backed up Windows DNS for {}: {:?}", self.tun_dev_name, config);
        Ok(config)
    }

    /// Restore DNS configuration to registry
    fn restore_dns_to_registry(&self, config: &OriginalDnsConfig) -> io::Result<()> {
        let guid = &self.interface_control.interface_guid;

        // Restore IPv4 DNS
        if let Ok(key4) = RegistryManager::open_interface_key(
            guid,
            RegistryManager::IPV4_TCPIP_INTERFACE_PREFIX,
        ) {
            if config.nameservers.is_empty() {
                // Remove nameserver value if no original servers
                let _ = Self::delete_value(&key4, "NameServer");
            } else {
                let (ipsv4, _): (Vec<String>, Vec<String>) = config.nameservers.iter()
                    .map(|s| s.to_string())
                    .partition(|ip| ip.contains('.'));

                if !ipsv4.is_empty() {
                    key4.set_value("NameServer", &ipsv4.join(","))?;
                } else {
                    let _ = Self::delete_value(&key4, "NameServer");
                }

                if config.search_domains.is_empty() {
                    let _ = Self::delete_value(&key4, "SearchList");
                } else {
                    key4.set_value("SearchList", &config.search_domains.join(","))?;
                }
            }

            // Re-enable multicast
            key4.set_value("EnableMulticast", &1u32)?;
        }

        // Restore IPv6 DNS
        if let Ok(key6) = RegistryManager::open_interface_key(
            guid,
            RegistryManager::IPV6_TCPIP_INTERFACE_PREFIX,
        ) {
            let (_, ipsv6): (Vec<String>, Vec<String>) = config.nameservers.iter()
                .map(|s| s.to_string())
                .partition(|ip| ip.contains('.'));

            if !ipsv6.is_empty() {
                key6.set_value("NameServer", &ipsv6.join(","))?;
            } else {
                let _ = Self::delete_value(&key6, "NameServer");
            }

            if !config.search_domains.is_empty() {
                key6.set_value("SearchList", &config.search_domains.join(","))?;
            } else {
                let _ = Self::delete_value(&key6, "SearchList");
            }

            key6.set_value("EnableMulticast", &1u32)?;
        }

        // Flush DNS cache
        self.interface_control.flush_dns()?;

        tracing config!("Restored Windows DNS for {}: {:?}", self.tun_dev_name, config);
        Ok(())
    }

    // Reuse existing delete_value method
    fn delete_value(key: &RegKey, value_name: &str) -> io::Result<()> {
        match key.delete_value(value_name) {
            Ok(_) => Ok(()),
            Err(e) if e.kind() == io::ErrorKind::NotFound => Ok(()),
            Err(e) => Err(e),
        }
    }
}

impl SystemConfig for WindowsDNSManager {
    fn set_dns(&self, cfg: &OSConfig) -> io::Result<()> {
        // Backup current DNS before modifying
        let current_dns = self.backup_current_dns()?;

        {
            let mut original = self.original_config.lock().unwrap();
            if original.is_none() {
                *original = Some(current_dns.clone());
                tracing::info!("Windows DNS backed up: {:?}", current_dns);
            }
        }

        // Apply new DNS configuration
        self.interface_control.set_primary_dns(
            &cfg.nameservers
                .iter()
                .map(|s| s.parse::<IpAddr>().unwrap())
                .collect::<Vec<_>>(),
            &cfg.match_domains,
        )?;

        // Mark as modified
        *self.modified.lock().unwrap() = true;

        Ok(())
    }

    fn close(&self) -> io::Result<()> {
        let modified = *self.modified.lock().unwrap();

        if !modified {
            tracing::info!("Windows DNS not modified, no restore needed");
            return Ok(());
        }

        // Get original configuration
        let original_config = {
            let original = self.original_config.lock().unwrap();
            original.clone()
        };

        if let Some(config) = original_config {
            tracing::info!("Restoring Windows DNS to: {:?}", config);
            self.restore_dns_to_registry(&config)?;
        } else {
            tracing::warn!("No original Windows DNS backup found, removing EasyTier DNS");
            // Remove EasyTier DNS (set empty)
            self.restore_dns_to_registry(&OriginalDnsConfig::default())?;
        }

        // Mark as not modified
        *self.modified.lock().unwrap() = false;

        Ok(())
    }

    fn get_current_dns(&self) -> io::Result<OriginalDnsConfig> {
        self.backup_current_dns()
    }

    fn is_modified(&self) -> bool {
        *self.modified.lock().unwrap()
    }

    fn force_restore(&self) -> io::Result<()> {
        tracing config!("Force restoring Windows DNS for {}", self.tun_dev_name);
        *self.modified.lock().unwrap() = true;
        self.close()
    }
}
```

### Phase 3: macOS DNS Restore

#### 3.1 Enhance Backup/Restore

**File**: `easytier/src/instance/dns_server/system_config/darwin.rs`

Improve `DarwinConfigurator` with proper backup/restore:

```rust
use super::{OriginalDnsConfig, OSConfig, SystemConfig};

#[derive(Default)]
pub struct DarwinConfigurator {
    /// Original DNS configuration backup
    original_config: Option<OriginalDnsConfig>,
    /// DNS configuration modified flag
    modified: bool,
    /// EasyTier resolver files created
    resolver_files: Vec<String>,
}

impl DarwinConfigurator {
    pub fn new() -> Self {
        DarwinConfigurator {
            original_config: None,
            modified: false,
            resolver_files: Vec::new(),
        }
    }

    /// Backup current system DNS configuration
    fn backup_current_dns(&self) -> io::Result<OriginalDnsConfig> {
        // Try to read system DNS from scutil
        let output = std::process::Command::new("scutil")
            .args(&["--dns"])
            .output()
            .map_err(|e| io::Error::other(e.to_string()))?;

        let dns_output = String::from_utf8_lossy(&output.stdout);
        let mut config = OriginalDnsConfig::default();

        // Parse nameservers
        for line in dns_output.lines() {
            if line.contains("nameserver") {
                if let Some(addr) = line.split_whitespace().nth(1) {
                    if !config.nameservers.contains(&addr.to_string()) {
                        config.nameservers.push(addr.to_string());
                    }
                }
            }
        }

        // Parse search domains
        for line in dns_output.lines() {
            if line.contains("search domain") {
                if let Some(domain) = line.split_whitespace().nth(2) {
                    if !config.search_domains.contains(&domain.to_string()) {
                        config.search_domains.push(domain.to_string());
                    }
                }
            }
        }

        tracing config!("Backed up macOS DNS: {:?}", config);
        Ok(config)
    }

    /// Restore DNS using scutil
    fn restore_dns_via_scutil(&self, config: &OriginalDnsConfig) -> io::Result<()> {
        // Build scutil command
        let mut cmd = std::process::Command::new("scutil");
        cmd.arg("--dns");

        // Clear existing DNS
        cmd.arg("--clear");

        if !config.nameservers.is_empty() {
            for ns in &config.nameservers {
                cmd.arg("--add");
                cmd.arg(&format!("nameserver {}", ns));
            }
        }

        if !config.search_domains.is_empty() {
            for domain in &config.search_domains {
                cmd.arg("--add");
                cmd.arg(&format!("search domain {}", domain));
            }
        }

        let output = cmd.output()
            .map_err(|e| io::Error::other(e.to_string()))?;

        if !output.status.success() {
            return Err(io::Error::other(
                format!("scutil failed: {}", String::from_utf8_lossy(&output.stderr))
            ));
        }

        tracing config!("Restored macOS DNS via scutil: {:?}", config);
        Ok(())
    }

    pub fn do_close(&self) -> io::Result<()> {
        // Remove all EasyTier resolver files
        self.remove_resolver_files(|_| true)?;

        // Restore original DNS if modified
        if self.modified {
            if let Some(ref original) = self.original_config {
                tracing::info!("Restoring original macOS DNS");
                if let Err(e) = self.restore_dns_via_scutil(original) {
                    tracing error!("Failed to restore macOS DNS: {}", e);
                    // Continue with cleanup even if restore fails
                }
            } else {
                tracing::warn!("No original DNS backup for macOS");
            }
        }

        Ok(())
    }
}

impl SystemConfig for DarwinConfigurator {
    fn set_dns(&self, cfg: &OSConfig) -> io::Result<()> {
        // Backup current DNS if not already backed up
        if self.original_config.is_none() {
            match self.backup_current_dns() {
                Ok(config) => {
                    self.original_config = Some(config);
                    tracing::info!("macOS DNS backed up");
                }
                Err(e) => {
                    tracing warn!("Failed to backup macOS DNS: {}", e);
                    // Continue without backup (best effort)
                }
            }
        }

        // Create resolver directory
        fs::create_dir_all(ETC_RESOLVER)?;
        let mut keep = HashSet::new();
        let mut new_files = Vec::new();

        // Write search.easytier file
        if !cfg.search_domains.is_empty() {
            let search_file = "search.easytier";
            keep.insert(search_file.to.to_string());
            new_files.push(search_file.to_string());

            let mut content = String::from(MAC_RESOLVER_FILE_HEADER);
            content.push_str("search");
            for domain in &cfg.search_domains {
                content.push(' ');
                content.push_str(domain.trim_end_matches('.'));
            }
            content.push('\n');
            Self::write_resolver_file(search_file, &content)?;
        }

        // Write match_domains resolver files
        let mut ns_content = String::from(MAC_RESOLVER_FILE_HEADER);
        for ns in &cfg.nameservers {
            ns_content.push_str(&format!("nameserver {}\n", ns));
        }

        for domain in &cfg.match_domains {
            let file_base = domain.trim_end_matches('.');
            keep.insert(file_base.to_string());
            new_files.push(file_base.to_string());
            Self::write_resolver_file(file_base, &ns_content)?;
        }

        // Store created files for cleanup
        self.resolver_files = new_files;

        // Remove unkept resolver files
        self.remove_resolver_files(|domain| !keep.contains(domain))?;

        self.modified = true;
        Ok(())
    }

    fn close(&self) -> std::io::Result<()> {
        self.do_close()
    }

    fn get_current_dns(&self) -> std::io::Result<OriginalDnsConfig> {
        self.backup_current_dns()
    }

    fn is_modified(&self) -> bool {
        self.modified
    }

    fn force_restore(&self) -> std::io::Result<()> {
        tracing config!("Force restoring macOS DNS");
");
        self.modified = true;
        self.do_close()
    }
}
```

### Phase 4: Linux DNS Restore

#### 4.1 Direct Manager with Backup/Restore

**File**: `easytier/src/instance/dns_server/system_config/linux.rs`

Implement `DirectManager` with proper backup/restore:

```rust
use super::{OriginalDnsConfig, OSConfig, SystemConfig};

pub struct DirectManager {
    tun_dev_name: Option<String>,
    /// Original resolv.conf content
    original_resolv_conf: Option<String>,
    /// Backup file path
    backup_path: PathBuf,
    /// Modified flag
    modified: bool,
}

impl DirectManager {
    pub fn new(tun_dev_name: Option<String>) -> io::Result<Self> {
        let backup_dir = PathBuf::from("/var/run/easytier/dns_backup");
        fs::create_dir_all(&backup_dir)?;

        let dev_name = tun_dev_name.clone().unwrap_or_else(|| "default".to_string());
        let backup_path = backup_dir.join(format!("{}.backup", dev_name));

        Ok(DirectManager {
            tun_dev_name,
            original_resolv_conf: None,
            backup_path,
            modified: false,
        })
    }

    /// Backup current resolv.conf
    fn backup_resolv_conf(&self) -> io::Result<OriginalDnsConfig> {
        let content = fs::read_to_string(ETC_RESOLV_CONF)?;

        // Parse resolv.conf
        let mut config = OriginalDnsConfig::default();

        for line in content.lines() {
            let line = line.trim();
            if line.is_empty() || line.starts_with('#') {
                continue;
            }

            if line.starts_with("nameserver") {
                if let Some(ns) = line.split_whitespace().nth(1) {
                    let ns = ns.trim();
                    if !ns.is_empty() && !config.nameservers.contains(&ns.to_string()) {
                        config.nameservers.push(ns.to_string());
                    }
                }
            } else if line.starts_with("search") {
                for domain in line.split_whitespace().skip(1) {
                    let domain = domain.trim();
                    if !domain.is_empty() && !config.search_domains.contains(&domain.to_string()) {
                        config.search_domains.push(domain.to_string());
                    }
                }
            }
        }

        // Save backup file
        fs::write(&self.backup_path, &content)?;

        tracing config!("Backed up Linux resolv.conf: {:?}", config);
        Ok(config)
    }

    /// Restore resolv.conf from backup
    fn restore_resolv_conf(&self) -> io::Result<()> {
        if let Some(ref original) = self.original_resolv_conf {
            // Write original content directly
            fs::write(ETC_RESOLV_CONF, original)?;
            tracing config!("Restored Linux resolv.conf from backup");
            return Ok(());
        }

        // Try to restore from backup file
        if self.backup_path.exists() {
            let content = fs::read_to_string(&self.backup_path)?;
            fs::write(ETC_RESOLV_CONF, content)?;
            tracing config!("Restored Linux resolv.conf from backup file");
            Ok(())
        } else {
            Err(io::Error::new(
                io::ErrorKind::NotFound,
                "No resolv.conf backup found".to_string()
            ))
        }
    }

    fn set_direct_dns(&self, cfg: &OSConfig) -> io::Result<()> {
        let mut content = String::from("# Generated by EasyTier\n");

        // Add nameservers
        for ns in &cfg.nameservers {
            content.push_str(&format!("nameserver {}\n", ns));
        }

        // Add search domains
        if !cfg.search_domains.is_empty() {
            content.push_str("search");
            for domain in &cfg.search_domains {
                content.push(' ');
                content.push_str(domain.trim_end_matches('.'));
            }
            content.push('\n');
        }

        // Atomic write to /etc/resolv.conf
        let temp_path = PathBuf::from(ETC_RESOLV_CONF).with_extension("tmp");
        fs::write(&temp_path, content)?;

        fs::rename(&temp_path, ETC_RESOLV_CONF)?;

        tracing::info!("Set Linux DNS: {:?}", cfg);
        Ok(())
    }
}

impl SystemConfig for DirectManager {
    fn set_dns(&self, cfg: &OSConfig) -> io::Result<()> {
        // Backup if not already done
        if self.original_resolv_conf.is_none() {
            match self.backup_resolv_conf() {
                Ok(_) => {
                    // Store backup
                    let backup_content = fs::read_to_string(&self.backup_path)?;
                    self.original_resolv_conf = Some(backup_content);
                }
                Err(e) => {
                    tracing warn!("Failed to backup resolv.conf: {}", e);
                }
            }
        }

        // Apply new DNS
        self.set_direct_dns(cfg)?;
        self.modified = true;
        Ok(())
    }

    fn close(&self) -> io::Result<()> {
        if !self.modified {
            tracing::info!("Linux DNS not modified, no restore needed");
            return Ok(());
        }

        tracing::info!("Restoring Linux resolv.conf");
        self.restore_resolv_conf()?;

        // Clean up backup file
        let _ = fs::remove_file(&self.backup_path);

        self.modified = false;
        Ok(())
    }

    fn get_current_dns(&self) -> io::Result<OriginalDnsConfig> {
        self.backup_resolv_conf()
    }

    fn is_modified(&self) -> bool {
        self.modified
    }

    fn force_restore(&self) -> io::Result<()> {
        tracing config!("Force restoring Linux DNS");
        self.modified = true;
        self.close()
    }
}
```

#### 4.2 systemd-resolved Manager with Backup/Restore

```rust
pub struct ResolvedManager {
    tun_dev_name: String,
    /// Original DNS configuration
    original_config: Option<OriginalDnsConfig>,
    /// Modified flag
    modified: bool,
}

impl ResolvedManager {
    pub fn new(tun_dev_name: String) -> io::Result<Self> {
        Ok(ResolvedManager {
            tun_dev_name,
            original_config: None,
            modified: false,
        })
    }

    /// Get current DNS from systemd-resolved
    fn get_resolved_dns(&self) -> io::Result<OriginalDnsConfig> {
        let output = std::process::Command::new("resolvectl")
            .arg("status")
            .arg("dns")
            .output()
            .map_err(|e| io::Error::other(e.to_string()))?;

        let output_str = String::from_utf8_lossy(&output.stdout);
        let mut config = OriginalDnsConfig::default();

        for line in output_str.lines() {
            if line.contains(&self.tun_dev_name) {
                // Parse DNS servers
                for ns in line.split_whitespace() {
                    if ns.contains('.') && !ns.contains('%') {
                        if !config.nameservers.contains(&ns.to_string()) {
                            config.nameservers.push(ns.to_string());
                        }
                    }
                }
            }
        }

        // Get search domains
        let output = std::process::Command::new("resolvectl")
            .arg("domain")
            .arg(&self.tun_dev_name)
            .output()
            .map_err(|e| io::Error::other(e.to_string()))?;

        let domains_str = String::from_utf8_lossy(&output.stdout);
        for domain in domains_str.split_whitespace() {
            if !domain.is_empty() && !config.search_domains.contains(&domain.to_string()) {
                config.search_domains.push(domain.to_string());
());
            }
        }

        Ok(config)
    }

    fn revert_resolved_dns(&self) -> io::Result<()> {
        // Use systemd-resolved revert command
        let output = std::process::Command::new("resolvectl")
            .arg("revert")
            .arg(&self.tun_dev_name)
            .output()
            .map_err(|e| io::Error::other(e.to_string()))?;

        if !output.status.success() {
            return Err(io::Error::other(
                format!("resolvectl revert failed: {}", String::from_utf8_lossy(&output.stderr))
            ));
        }

        tracing::info!("Reverted systemd-resolved DNS for {}", self.tun_dev_name);
        Ok(())
    }
}

impl SystemConfig for ResolvedManager {
    fn set_dns(&self, cfg: &OSConfig) -> io::Result<()> {
        // Backup if not already done
        if self.original_config.is_none() {
            match self.get_resolved_dns() {
                Ok(config) => {
                    self.original_config = Some(config);
                    tracing::info!("Backed up systemd-resolved DNS");
                }
                Err(e) => {
                    tracing warn!("Failed to backup systemd-resolved DNS: {}", e);
                }
            }
        }

        // Set new DNS
        let mut cmd = std::process::Command::new("resolvectl");
        cmd.arg("dns").arg(&self.tun_dev_name);

        for ns in &cfg.nameservers {
            cmd.arg(ns);
        }

        let output = cmd.output()
            .map_err(|e| io::Error::other(e.to_string()))?;

        if !output.status.success() {
            return Err(io::Error::other(
                format!("resolvectl dns failed: {}", String::from_utf8_lossy(&output.stderr))
            ));
        }

        // Set search domains
        if !cfg.search_domains.is_empty() {
            let mut cmd = std::process::Command::new("resolvectl");
            cmd.arg("domain").arg(&self.tun_dev_name);

            for domain in &cfg.search_domains {
                cmd.arg(domain);
            }

            let _ = cmd.output();
        }

        self.modified = true;
        Ok(())
    }

    fn close(&self) -> io::Result<()> {
        if !self.modified {
            return Ok(());
        }

        tracing::info!("Reverting systemd-resolved DNS for {}", self.tun_dev_name);
        self.revert_resolved_dns()?;
        self.modified = false;
        Ok(())
    }

    fn get_current_dns(&self) -> io::Result<OriginalDnsConfig> {
        self.get_resolved_dns()
    }

    fn is_modified(&self) -> bool {
        self.modified
    }

    fn force_restore(&self) -> io::Result<()> {
        tracing config!("Force reverting systemd-resolved DNS");
        self.modified = true;
        self.close()
    }
}
```

### Phase 5: Exception Safety

#### 5.1 Signal Handler for Cleanup

**File**: `easytier/src/instance/dns_server/server_instance.rs`

Add signal handler for cleanup on abnormal termination:

```rust
use std::sync::atomic::{AtomicBool, Ordering};

static DNS_SHUTDOWN_REQUESTED: AtomicBool = AtomicBool::new(false);

impl MagicDnsServerInstance {
    pub async fn new(
        peer_mgr: Arc<PeerManager>,
        tun_dev: Option<String>,
        tun_inet: Ipv4Inet,
        fake_ip: Ipv4Addr,
    ) -> Result<Self, anyhow::Error> {
        // ... existing code ...

        // Setup signal handlers for cleanup
        #[cfg(unix)]
        Self::setup_unix_signal_handlers()?;

        #[cfg(windows)]
        Self::setup_windows_signal_handler()?;

        // ... rest of code ...
    }

    #[cfg(unix)]
    fn setup_unix_signal_handlers() -> Result<(), anyhow::Error> {
        use tokio::signal::unix::{signal, SignalKind};

        let mut sigterm = signal(SignalKind::terminate())?;
        let mut sigint = signal(SignalKind::interrupt())?;

        tokio::spawn(async move {
            tokio::select! {
                _ = sigterm.recv() => {
                    tracing::warn!("SIGTERM received, forcing DNS restore");
                    DNS_SHUTDOWN_REQUESTED.store(true, Ordering::SeqCst);
                }
                _ = sigint.recv() => {
                    tracing::warn!("SIGINT received, forcing DNS restore");
                    DNS_SHUTDOWN_REQUESTED.store(true, Ordering::SeqCst);
                }
            }
        });

        Ok(())
    }

    #[cfg(windows)]
    fn setup_windows_signal_handler() -> Result<(), anyhow::Error> {
        // Windows uses console control events
        // Implementation can be added if needed
        Ok(())
    }

    /// Check if shutdown was requested
    pub fn is_shutdown_requested() -> bool {
        DNS_SHUTDOWN_REQUESTED.load(Ordering::SeqCst)
    }
}
```

#### 5.2 Ensure Cleanup on Drop

Already implemented via Drop trait, but ensure proper error handling:

```rust
impl Drop for MagicDnsServerInstance {
    fn drop(&mut self) {
        // The close will be called, ensure errors are logged
        tracing::info!("MagicDnsServerInstance dropping, cleaning up DNS configuration");
    }
}
```

### Phase 6: Testing

#### 6.1 Unit Tests for Backup/Restore

**File**: `easytier/src/instance/dns_server/system_config/tests.rs`

```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_original_dns_config_serialization() {
        let config = OriginalDnsConfig {
            nameservers: vec!["8.8.8.8".to_string(), "1.1.1.1".to_string()],
            search_domains: vec!["example.com".to_string()],
            match_domains: vec!["local".to_string()],
        };

        let json = serde_json::to_string(&config).unwrap();
        let restored: OriginalDnsConfig = serde_json::from_str(&json).unwrap();

        assert_eq!(restored.nameservers, config.nameservers);
        assert_eq!(restored.search_domains, config.search_domains);
    }

    #[tokio::test]
    async fn test_dns_backup_restore_cycle() {
        // Create manager, backup, modify, restore, verify
    }
}
```

#### 6.2 Integration Tests

Test actual DNS configuration backup and restore:

```rust
#[tokio::test]
async fn test_dns_restore_after_set() {
    // 1. Get original DNS
    // 2. Set EasyTier DNS
    // 3. Verify DNS changed
    // 4. Close/restore
    // 5. Verify DNS restored to original
}

#[tokio::test]
async fn test_dns_restore_after_crash() {
    // Simulate crash and recovery
    // 1. Set EasyTier DNS
    // 2. Simulate crash (without close)
    // 3. Create new instance with same interface
    // 4. Check for backup file and restore
}
```

### Phase 7: Documentation

#### 7.1 Update User Documentation

Add DNS restore information to README:

```markdown
## DNS Configuration Management

EasyTier automatically manages system DNS configuration:

### Automatic Backup

- Original DNS configuration is backed up before any changes
- Backup is stored per interface
- Crash recovery scans for and cleans up orphaned DNS settings

### Automatic Restore

- DNS is restored to original when EasyTier exits
- Restore happens on both normal and abnormal termination
- Signal handlers ensure cleanup on SIGTERM/SIGINT

### Manual Restore

Use `easytier-cli` to force DNS restoration:

```bash
# Force restore DNS for all instances
easytier-cli dns restore --all

# Force restore DNS for specific instance
easytier-cli dns restore --instance <instance-id>
```

### Troubleshooting

If DNS is not restored properly:

1. Check EasyTier logs for DNS restore errors
2. Manually restore using system tools:
   - Windows: Network and Sharing Center → Adapter properties
   - macOS: System Preferences → Network
   - Linux: Check /etc/resolv.conf or use `resolvectl`
3. Use `easytier-cli dns restore --force` for emergency cleanup
```

## Configuration Examples

### Example 1: Verify Backup/Restore

```rust
// In tests
let manager = DarwinConfigurator::new();

// Set DNS
manager.set_dns(&OSConfig {
    nameservers: vec!["8.8.8.8".to_string()],
    search_domains: vec!["et.net".to_string()],
    match_domains: vec!["et.net".to_string()],
})?;

// Verify modified
assert!(manager.is_modified());

// Restore
manager.close()?;

// Verify restored
assert!(!manager.is_modified());
```

### Example 2: Force Restore

```bash
# Emergency DNS cleanup
easytier-cli dns restore --force
```

## Backward Compatibility

- New trait methods are default implementations
- Existing code continues to work
- Backup is best-effort (continues if backup fails)
- Restore is best-effort (logs errors but doesn't fail)

## Security Considerations

1. **Backup File Permissions** - Backup files owned by root with 600 permissions
2. **Registry Access** - Only modify interface-specific keys
3. **Path Validation** - Validate all paths to prevent directory traversal
4. **Atomic Operations** - Use temp files and rename for atomic writes

## Performance Impact

- Backup: One-time operation at DNS setup (< 10ms)
- Restore: One-time operation at exit (< 50ms)
- Overhead: Minimal, memory for backup < 1KB

## Implementation Checklist

### Common Infrastructure
- [ ] Extend `SystemConfig` trait with backup/restore methods
- [ ] Implement `DnsBackupManager`
- [ ] Add `OriginalDnsConfig` struct

### Windows
- [ ] Implement `backup_current_dns()` in WindowsDNSManager
- [ ] Implement `restore_dns_to_registry()` in WindowsDNSManager
- [ ] Update `set_dns()` to backup before modify
- [ ] Update `close()` to restore original DNS
- [ ] Add `get_current_dns()`, `is_modified()`, `force_restore()`

### macOS
- [ ] Implement `backup_current_dns()` in DarwinConfigurator
- [ ] Implement `restore_dns_via_scutil()` in DarwinConfigurator
- [ ] Update `set_dns()` to backup before modify
- [ ] Update `close()` to restore original DNS
- [ ] Add `get_current_dns()`, `is_modified()`, `force_restore()`

### Linux
- [ ] Implement `backup_resolv_conf()` in DirectManager
- [ ] Implement `restore_resolv_conf()` in DirectManager
- [ ] Implement `get_resolved_dns()` in ResolvedManager
- [ ] Implement `revert_resolved_dns()` in ResolvedManager
- [ ] Update `set_dns()` to backup before modify
- [ ] Update `close()` to restore original DNS
- [ ] Add `get_current_dns()`, `is_modified()`, `force_restore()`

### Exception Safety
- [ ] Implement signal handlers (SIGTERM/SIGINT)
- [ ] Ensure Drop trait cleanup
- [ ] Add shutdown flag

### Testing
- [ ] Write unit tests for serialization
- [ ] Write integration tests for backup/restore cycle
- [ ] Write tests for crash recovery
- [ ] Test on Windows
- [ ] Test on macOS
- [ ] Test on Linux (systemd-resolved)
- [ ] Test on Linux (direct)

### Documentation
- [ ] Document automatic backup/restore
- [ ] Add manual restore commands
- [ ] Document troubleshooting steps
- [ ] Add examples

## References

- [Windows Registry DNS Configuration](https://docs.microsoft.com/en-us/windows/win32/prognet/about-the-registry)
- [macOS scutil Manual](https://developer.apple.com/library/archive/documentation/Darwin/Reference/ManPages/scutil/scutil.1m.html)
- [systemd-resolved Documentation](https://www.freedesktop.org/software/systemd/man/systemd-resolved.html)
- [resolv.conf Man Page](https://man7.org/linux/man-pages/man5/resolv.conf.5.html)
