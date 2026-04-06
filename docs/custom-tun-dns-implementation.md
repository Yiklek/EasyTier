# Custom TUN DNS Implementation Plan

## Overview

This document outlines implementation plan for adding custom DNS server configuration support to EasyTier's TUN device, allowing users to specify their own DNS servers instead of relying solely on default Magic DNS system, including remote configuration capabilities.

## Current Architecture

### Magic DNS System Structure

```
easytier/src/instance/dns_server/
├── server.rs              # DNS server implementation (hickory-dns based)
├── server_instance.rs     # DNS server instance handling TUN packets
├── client_instance.rs     # DNS client for updating DNS records
├── runner.rs             # DNS runner managing server/client
├── config.rs             # DNS configuration structures
└── system_config/         # System-level DNS configuration
    ├── windows.rs         # Windows DNS configuration (registry-based)
    ├── darwin.rs         # macOS DNS configuration (/etc/resolver/)
    ├── linux.rs          # Linux DNS configuration (framework exists, incomplete)
    └── mod.rs            # SystemConfig trait definition
```

### Current DNS Flow

1. **Magic DNS Server** runs on TUN device at `fake_ip` (e.g., 100.100.100.101)
2. **DNS Forwarding** uses system DNS or hardcoded defaults (223.5.5.5, 180.184.1.1)
3. **System DNS Config** sets only `fake_ip` as nameserver
4. **DNS Resolution** goes: Application → System DNS → Magic DNS → Forward DNS

### Current Remote Configuration System

EasyTier has an existing remote configuration infrastructure:

**Protobuf Definition**: `easytier-rpc-build/proto/api_config.proto`
- `ConfigRpc` service with `PatchConfig` and `GetConfig` methods
- `InstanceConfigPatch` message for patching configuration
- `ConfigPatchAction` enum (ADD, REMOVE, CLEAR)
- Various patch types: `PortForwardPatch`, `RoutePatch`, `ExitNodePatch`, etc.

**RPC Service**: `easytier/src/rpc_service/config.rs`
- `ConfigRpcService` forwards requests to instance services

**Instance Handler**: `easytier/src/instance/instance.rs`
- `InstanceConfigPatcher` applies configuration patches
- `patch_vec` utility handles ADD/REMOVE/CLEAR operations
- Existing patch methods: `patch_port`_forwards`, `patch_routes`, `patch_exit_nodes`, etc.

### Current Limitations

- No user control over DNS forwarders
- System DNS always set to `fake_ip` only
- Linux system config implementation incomplete
- No runtime DNS configuration via ConfigRpc
- No peer-to-peer DNS configuration via Magic DNS RPC

## Implementation Plan

### Phase 1: Configuration Infrastructure

#### 1.1 Add Configuration Options

**File**: `easytier/src/common/config.rs`

Add to `Flags` struct:

```rust
#[derive(Serialize, Deserialize, Debug, Clone)]
pub struct Flags {
    // ... existing fields ...

    /// Custom DNS servers for TUN device (comma-separated or array)
    /// Example: "8.8.8.8,1.1.1.1" or ["8.8.8.8", "1.1.1.1"]
    #[serde(default)]
    pub tun_dns_servers: Vec<String>,

    /// Whether to use custom DNS servers instead of Magic DNS fake_ip
    /// If true, system DNS will be set to tun_dns_servers
    /// If false, system DNS will be set to fake_ip (default behavior)
    #[serde(default)]
    pub use_custom_dns: bool,

    /// Custom DNS forwarders for Magic DNS server
    /// These servers will be used for forwarding DNS queries
    /// instead of system DNS
    #[serde(default)]
    pub dns_forward_servers: Vec<String>,
}
```

Update `gen_default_flags()`:

```rust
pub fn gen_default_flags() -> Flags {
    Flags {
        // ... existing fields ...
        tun_dns_servers: Vec::new(),
        use_custom_dns: false,
        dns_forward_servers: Vec::new(),
        // ... rest of fields ...
    }
}
```

#### 1.2 Add Command-line Arguments

**File**: `easytier/src/launcher.rs` or argument parsing module

Add CLI arguments:

```rust
// Add to command line options
.arg(Arg::new("tun-dns")
    .long("tun-dns")
    .help("Set custom DNS servers for TUN device (comma-separated)")
    .value_name("ADDRESSES")
    .action(ArgAction::Append))

.arg(Arg::new("use-custom-dns")
    .long("use-custom-dns")
    .help("Use custom DNS servers instead of Magic DNS fake_ip")
    .action(ArgAction::SetTrue))

.arg(Arg::new("dns-forward")
    .long("dns-forward")
    .help("Set custom DNS forward servers for Magic DNS")
    .value_name("ADDRESSES")
    .action(ArgAction::Append))
```

Parse and apply to flags:

```rust
// In flag processing
if let Some(tun_dns) = matches.get_many::<String>("tun-dns") {
    let servers: Vec<String> = tun_dns
        .flat_map(|s| s.split(',').map(|x| x.trim().to_string()))
        .collect();
    flags.tun_dns_servers = servers;
}

flags.use_custom_dns = matches.get_flag("use-custom-dns");

if let Some(dns_forward) = matches.get_many::<String>("dns-forward") {
    let servers: Vec<String> = dns_forward
        .flat_map(|s| s.split(',').map(|x| x.trim().to_string()))
        .collect();
    flags.dns_forward_servers = servers;
}
```

#### 1.3 Add Environment Variable Support

Support environment variables for configuration:

- `EASYTIER_TUN_DNS` - TUN DNS servers
- `EASYTIER_USE_CUSTOM_DNS` - Boolean flag
- `EASYTIER_DNS_FORWARD` - DNS forward servers

### Phase 2: DNS Forward Server Configuration

#### 2.1 Modify Server Configuration

**File**: `easytier/src/instance/dns_server/server.rs`

Update `RunConfig` to support custom forward servers:

```rust
#[derive(Serialize, Deserialize, Debug, Clone, derive_builder::Builder)]
pub struct RunConfig {
    general: GeneralConfig,

    #[builder(default = HashMap::new())]
    zones: Zone,

    #[builder(default = Vec::new())]
    #[serde(default)]
    excluded_forward_nameservers: Vec<IpAddr>,

    // New field
    #[builder(default = Vec::new())]
    #[serde(default)]
    custom_forward_dns_servers: Vec<String>,
}

impl RunConfig {
    pub fn custom_forward_dns_servers(&self) -> &Vec<String> {
        &self.custom_forward_dns_servers
    }
}
```

Update `Server::try_new` to use custom forward servers:

```rust
impl Server {
    fn try_new(config: RunConfig) -> Result<Self> {
        // ... existing zone setup code ...

        // Use custom DNS forwarders if configured, otherwise use system DNS
        let forward_config = if !config.custom_forward_dns_servers().is_empty() {
            // Build from custom DNS forward servers
            let mut name_servers = Vec::new();
            for dns_str in config.custom_forward_dns_servers() {
                let addr: SocketAddr = dns_str.parse()
                    .with_context(|| format!("Invalid DNS forward server: {}", dns_str))?;
                name_servers.push(NameServerConfig::new(addr, Protocol::Udp));
            }
            ForwardConfig {
                name_servers: name_servers.into(),
                options: Some(ResolverOpts::default()),
            }
        } else {
            // Use system configuration as before
            let system_conf = read_system_conf()
                .unwrap_or((get_default_resolver_config(), ResolverOpts::default()));
            ForwardConfig {
                name_servers: system_conf.0.name_servers().iter()
                    .filter(|&x| !config.excluded_forward_nameservers().contains(&x.socket_addr.ip()))
                    .cloned()
                    .collect::<Vec<_>>()
                    .into(),
                options: Some(system_conf.1),
            }
        };

        let auth = ForwardAuthority::builder_with_config(
            forward_config,
            TokioConnectionProvider::default(),
        )
        .build()
        .context("Failed to create forward authority")?;

        // ... rest of code ...
    }
}
```

#### 2.2 Pass Configuration from Instance

**File**: `easytier/src/instance/dns_server/server_instance.rs`

Modify `MagicDnsServerInstance::new` to pass forward DNS config:

```rust
impl MagicDnsServerInstance {
    pub async fn new(
        peer_mgr: Arc<PeerManager>,
        tun_dev: Option<String>,
        tun_inet: Ipv4Inet,
        fake_ip: Ipv4Addr,
    ) -> Result<Self, anyhow::Error> {
        // ... existing code ...

        // Get DNS forward servers from flags
        let flags = peer_mgr.get_global_ctx().config.get_flags();
        let dns_config = RunConfigBuilder::default()
            .general(GeneralConfigBuilder::default().build()?)
            .excluded_forward_nameservers(vec![fake_ip.into()])
            .custom_forward_dns_servers(flags.dns_forward_servers.clone())
            .build()?;

        // ... rest of code ...
    }
}
```

### Phase 3: System DNS Configuration

#### 3.1 Modify System DNS Setting

**File**: `easytier/src/instance/dns_server/server_instance.rs`

Update `MagicDnsServerInstanceData::do_system_config`:

```rust
impl MagicDnsServerInstanceData {
    fn do_system_config(&self, zone: &str) -> Result<(), anyhow::Error> {
        if let Some(c) = &self.system_config {
            // Get custom DNS configuration from flags
            let flags = self.peer_mgr.get_global_ctx().config.get_flags();

            let nameservers = if flags.use_custom_dns && !flags.tun_dns_servers.is_empty() {
                // Use user-specified custom DNS servers
                flags.tun_dns_servers.clone()
            } else {
                // Default: use Magic DNS fake_ip
                vec![self.fake_ip.to_string()]
            };

            tracing::info!(
                "Setting system DNS: {:?}, search domain: {}, match domain: {}",
                nameservers, zone, zone
            );

            c.set_dns(&OSConfig {
                nameservers,
                search_domains: vec![zone.to_string()],
                match_domains: vec![zone.to_string()],
            })?;
        }
        Ok(())
    }
}
```

#### 3.2 Support Multiple DNS Servers (Windows)

**File**: `easytier/src/instance/dns_server/system_config/windows.rs`

Already implemented with `set_primary_dns` accepting multiple resolvers. Verify functionality.

#### 3.3 macOS DNS Support

**File**: `easytier/src/instance/dns_server/system_config/darwin.rs`

Already implemented in `DarwinConfigurator::do_set_dns`. Supports multiple nameservers.

### Phase 4: Complete Linux Implementation

#### 4.1 Implement Direct DNS Manager

**File**: `easytier/src/instance/dns_server/system_config/linux.rs`

Add `DirectManager` implementation:

```rust
use super::{OSConfig, SystemConfig};

pub struct DirectManager {
    tun_dev_name: Option<String>,
}

impl DirectManager {
    pub fn new(tun_dev_name: Option<String>) -> io::Result<Self> {
        Ok(DirectManager { tun_dev_name })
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

        // Write to /etc/resolv.conf (requires root)
        fs::write(ETC_RESOLV_CONF, content)?;
        Ok(())
    }
}

impl SystemConfig for DirectManager {
    fn set_dns(&self, cfg: &OSConfig) -> io::Result<()> {
        self.set_direct_dns(cfg)
    }

    fn close(&self) -> io::Result<()> {
        // Restore original resolv.conf or clean up
        // For now, just log
        tracing::info!("DirectManager closed for {:?}", self.tun_dev_name);
        Ok(())
    }
}
```

#### 4.2 Implement systemd-resolved Manager

Add `ResolvedManager`:

```rust
use std::process::Command;
use zbus::{Connection, blocking};

pub struct ResolvedManager {
    tun_dev_name: String,
}

impl ResolvedManager {
    pub fn new(tun_dev_name: String) -> io::Result<Self> {
        Ok(ResolvedManager { tun_dev_name })
    }

    fn set_resolved_dns(&self, cfg: &OSConfig) -> io::Result<()> {
        // Use systemd-resolved via D-Bus
        let conn = blocking::Connection::system()
            .map_err(|e| io::Error::other(e.to_string()))?;

        // Convert DNS addresses
        let dns_addrs: Vec<String> = cfg.nameservers.iter()
            .map(|s| s.trim().to_string())
            .collect();

        // Set DNS for interface using systemd-resolved
        let output = Command::new("resolvectl")
            .arg("dns")
            .arg(&self.tun_dev_name)
            .args(&dns_addrs)
            .output()
            .map_err(|e| io::Error::other(e.to_string()))?;

        if !output.status.success() {
            return Err(io::Error::other(
                format!("resolvectl failed: {}", String::from_utf8_lossy(&output.stderr))
            ));
        }

        // Set search domains
        if !cfg.search_domains.is_empty() {
            let output = Command::new("resolvectl")
                .arg("domain")
                .arg(&self.tun_dev_name)
                .arg(cfg.search_domains.join(" "))
                .output()
                .map_err(|e| io::Error::other(e.to_string()))?;

            if !output.status.success() {
                return Err(io::Error::other(
                    format!("resolvectl domain failed: {}",
                           String::from_utf8_lossy(&output.stderr))
                ));
            }
        }

        Ok(())
    }
}

impl SystemConfig for ResolvedManager {
    fn set_dns(&self, cfg: &OSConfig) -> io::Result<()> {
        self.set_resolved_dns(cfg)
    }

    fn close(&self) -> io::Result<()> {
        // Revert DNS settings
        let _ = Command::new("resolvectl")
            .arg("revert")
            .arg(&self.tun_dev_name)
            .output();
        Ok(())
    }
}
```

#### 4.3 DNS Mode Detection and Manager Selection

Implement `new_os_configurator` function:

```rust
pub fn new_os_configurator(interface_name: String) -> Result<Box<dyn SystemConfig>> {
    let env = new_os_config_env();
    let mode = dns_mode(&env).context("Failed to detect DNS mode")?;

    tracing::info!("DNS: using {} mode for interface {}", mode, interface_name);

    match mode.as_str() {
        "systemd-resolved" => Ok(Box::new(ResolvedManager::new(interface_name)?)),
        "network-manager" => {
            // NetworkManager also uses systemd-resolved in most cases
            Ok(Box::new(ResolvedManager::new(interface_name)?))
        },
        "debian-resolvconf" | "openresolv" => {
            Ok(Box::new(ResolvconfManager::new()?))
        },
        _ => {
            tracing::warn!("Unexpected DNS mode {}, using direct manager", mode);
            Ok(Box::new(DirectManager::new(Some(interface_name))?))
        }
    }
}
```

### Phase 5: Remote Configuration via ConfigRpc

This phase integrates custom DNS configuration into EasyTier's existing `ConfigRpc` infrastructure, allowing remote management via CLI, GUI, or API.

#### 5.1 Extend InstanceConfigPatch

**File**: `easytier-rpc-build/proto/api_config.proto`

Add DNS configuration fields to `InstanceConfigPatch`:

```protobuf
message InstanceConfigPatch {
  optional string hostname = 1;
  optional common.Ipv4Inet ipv4 = 2;
  optional common.Ipv6Inet ipv6 = 3;
  repeated PortForwardPatch port_forwards = 4;
  optional AclPatch acl = 5;
  repeated ProxyNetworkPatch proxy_networks = 6;
  repeated RoutePatch routes = 7;
  repeated ExitNodePatch exit_nodes = 8;
  repeated UrlPatch mapped_listeners = 9;
  repeated UrlPatch connectors = 10;

  // New DNS configuration fields
  repeated StringPatch tun_dns_servers = 11;
  optional BoolPatch use_custom_dns = 12;
  repeated StringPatch dns_forward_servers = 13;
}

// Add BoolPatch for boolean values
message BoolPatch {
  ConfigPatchAction action = 1;
  bool value = 2;
}
```

#### 5.2 Add From Implementations

**File**: `easytier/src/proto/api.rs`

Add `From` implementation for `BoolPatch`:

```rust
pub mod config {
    include!(concat!(env!("OUT_DIR"), "/api.config.rs"));

    pub struct Patchable<T> {
        pub action: Option<ConfigPatchAction>,
        pub value: Option<T>,
    }

    // ... existing From implementations ...

    impl From<BoolPatch> for Patchable<bool> {
        fn from(value: BoolPatch) -> Self {
            Patchable {
                action: ConfigPatchAction::try_from(value.action).ok(),
                value: Some(value.value),
            }
        }
    }
}
```

#### 5.3 Implement DNS Patch Methods

**File**: `easytier/src/instance/instance.rs`

Add DNS patch handling methods to `InstanceConfigPatcher`:

```rust
impl InstanceConfigPatcher {
    // ... existing methods ...

    async fn patch_tun_dns_servers(
        &self,
        tun_dns_servers: Vec<StringPatch>,
    ) -> Result<(), anyhow::Error> {
        if tun_dns_servers.is_empty() {
            return Ok(());
        }

        let global_ctx = weak_upgrade(&self.global_ctx)?;
        let mut flags = global_ctx.config.get_flags();

        let patches = tun_dns_servers.into_iter().map(Into::into).collect();
        InstanceConfigPatcher::trace_patchables(&patches);
        crate::proto::api::config::patch_vec(&mut flags.tun_dns_servers, patches);

        global_ctx.config.set_flags(flags);
        tracing::info!("TUN DNS servers patched: {:?}", flags.tun_dns_servers);

        // Trigger DNS reconfiguration if system is running
        self.reconfigure_dns_if_needed().await?;

        Ok(())
    }

    async fn patch_use_custom_dns(
        &self,
        use_custom_dns: Option<BoolPatch>,
    ) -> Result<(), anyhow::Error> {
        let Some(patch) = use_custom_dns else {
            return Ok(());
        };

        let global_ctx = weak_upgrade(&self.global_ctx)?;
        let mut flags = global_ctx.config.get_flags();

        let patchable: Patchable<bool> = patch.into();
        match patchable.action {
            Some(ConfigPatchAction::Add) => {
                if let Some(value) = patchable.value {
                    flags.use_custom_dns = value;
                    tracing::info!("use_custom_dns set to {}", value);
                }
            }
            Some(ConfigPatchAction::Remove) => {
                flags.use_custom_dns = false;
                tracing::info!("use_custom_dns removed (reset to false)");
            }
            Some(ConfigPatchAction::Clear) => {
                flags.use_custom_dns = false;
                tracing::info!("use_custom_dns cleared (reset to false)");
            }
            None => {}
        }

        global_ctx.config.set_flags(flags);

        // Trigger DNS reconfiguration if system is running
        self.reconfigure_dns_if_needed().await?;

        Ok(())
    }

    async fn patch_dns_forward_servers(
        &self,
        dns_forward_servers: Vec<StringPatch>,
    ) -> Result<(), anyhow::Error> {
        if dns_forward_servers.is_empty() {
            return Ok(());
        }

        let global_ctx = weak_upgrade(&self.global_ctx)?;
        let mut flags = global_ctx.config.get_flags();

        let patches = dns_forward_servers.into_iter().map(Into::into).collect();
        InstanceConfigPatcher::trace_patchables(&patches);
        crate::proto::api::config::patch_vec(&mut flags.dns_forward_servers, patches);

        global_ctx.config.set_flags(flags);
        tracing::info!("DNS forward servers patched: {:?}", flags.dns_forward_servers);

        Ok(())
    }

    /// Trigger DNS reconfiguration if DNS server instance is running
    #[cfg(feature = "magic-dns")]
    async fn reconfigure_dns_if_needed(&self) -> Result<(), anyhow::Error> {
        // Check if DNS runner is active and reconfigure
        // This would need to store a reference to DNS runner
        // For now, DNS configuration will be applied on next restart
        tracing::info!("DNS configuration will be applied on next restart");
        Ok(())
    }

    #[cfg(not(feature = "magic-dns"))]
    async fn reconfigure_dns_if_needed(&self) -> Result<(), anyhow::Error> {
        Ok(())
    }
}
```

Update `apply_patch` to call new methods:

```rust
impl InstanceConfigPatcher {
    pub async fn apply_patch(
        &self,
        patch: crate::proto::api::config::InstanceConfigPatch,
    ) -> Result<(), anyhow::Error> {
        let patch_for_event = patch.clone();

        self.patch_port_forwards(patch.port_forwards).await?;
        self.patch_acl(patch.acl).await?;
        self.patch_proxy_networks(patch.proxy_networks).await?;
        self.patch_routes(patch.routes).await?;
        self.patch_exit_nodes(patch.exit_nodes).await?;
        self.patch_mapped_listeners(patch.mapped_listeners).await?;
        self.patch_connector(patch.connectors).await?;

        // New DNS patch methods
        self.patch_tun_dns_servers(patch.tun_dns_servers).await?;
        self.patch_use_custom_dns(patch.use_custom_dns).await?;
        self.patch_dns_forward_servers(patch.dns_forward_servers).await?;

        let global_ctx = weak_upgrade(&self.global_ctx)?;
        if let Some(hostname) = patch.hostname {
            global_ctx.set_hostname(hostname.clone());
            global_ctx.config.set_hostname(Some(hostname));
        }
        if let Some(ipv4) = patch.ipv4 {
            if !global_ctx.config.get_dhcp() {
                global_ctx.set_ipv4(Some(ipv4.into()));
                global_ctx.config.set_ipv4(Some(ipv4.into()));
            }
        }
        if let Some(ipv6) = patch.ipv6 {
            global_ctx.set_ipv6(Some(ipv6.into()));
            global_ctx.config.set_ipv6(Some(ipv6.into()));
        }

        global_ctx.issue_event(GlobalCtxEvent::ConfigPatched(patch_for_event));

        Ok(())
    }
}
```

#### 5.4 CLI Commands for Remote DNS Configuration

Add CLI commands to `easytier-cli` for remote DNS configuration:

```rust
// Add to easytier-cli.rs

/// Set TUN DNS servers remotely
async fn remote_set_tun_dns(
    client: &mut ConfigRpcClient<Channel>,
    instance: &str,
    servers: Vec<String>,
    action: &str,
) -> Result<(), anyhow::Error> {
    let mut patches = Vec::new();
    for server in servers {
        patches.push(StringPatch {
            action: Some(match action {
                "add" => ConfigPatchAction::Add,
                "remove" => ConfigPatchAction::Remove,
                _ => ConfigPatchAction::Add,
            }),
            value: Some(server),
        });
    }

    let request = PatchConfigRequest {
        patch: Some(InstanceConfigPatch {
            tun_dns_servers: patches,
            ..Default::default()
        }),
        instance: Some(instance_identifier(instance)?),
    };

    client.patch_config(request).await?;
    println!("DNS servers updated successfully");
    Ok(())
}

/// Toggle custom DNS mode remotely
async fn remote_toggle_custom_dns(
    client: &mut ConfigRpcClient<Channel>,
    instance: &str,
    enabled: bool,
) -> Result<(), anyhow::Error> {
    let request = PatchConfigRequest {
        patch: Some(InstanceConfigPatch {
            use_custom_dns: Some(BoolPatch {
                action: Some(ConfigPatchAction::Add),
                value: enabled,
            }),
            ..Default::default()
        }),
        instance: Some(instance_identifier(instance)?),
    };

    client.patch_config(request).await?;
    println!("Custom DNS mode set to {}", enabled);
    Ok(())
}

/// Set DNS forward servers remotely
async fn remote_set_dns_forward(
    client: &mut ConfigRpcClient<Channel>,
    instance: &str,
    servers: Vec<String>,
    action: &str,
) -> Result<(), anyhow::Error> {
    let mut patches = Vec::new();
    for server in servers {
        patches.push(StringPatch {
            action: Some(match action {
                "add" => ConfigPatchAction::Add,
                "remove" => ConfigPatchAction::Remove,
                _ => ConfigPatchAction::Add,
            }),
            value: Some(server),
        });
    }

    let request = PatchConfigRequest {
        patch: Some(InstanceConfigPatch {
            dns_forward_servers: patches,
            ..Default::default()
        }),
        instance: Some(instance_identifier(instance)?),
    };

    client.patch_config(request).await?;
    println!("DNS forward servers updated successfully");
    Ok(())
}
```

CLI command examples:

```bash
# Add DNS servers to TUN device
easytier-cli patch tun-dns add 8.8.8.8 1.1.1.1

# Remove a DNS server
easytier-cli patch tun-dns remove 8.8.8.8

# Clear all TUN DNS servers
easytier-cli patch tun-dns clear

# Enable custom DNS mode
easytier-cli patch use-custom-dns true

# Disable custom DNS mode (revert to Magic DNS)
easytieration-cli patch use-custom-dns false

# Add DNS forward servers
easytier-cli patch dns-forward add 8.8.8.8 8.8.4.4

# Remove DNS forward servers
easytier-cli patch dns-forward remove 8.8.8.8
```

#### 5.5 Dynamic DNS Reconfiguration (Advanced)

For runtime DNS reconfiguration without restart, add DNS reconfiguration support:

**File**: `easytier/src/instance/dns_server/runner.rs`

```rust
impl DnsRunner {
    /// Reconfigure DNS servers dynamically
    pub async fn reconfigure_dns(&mut self) -> anyhow::Result<()> {
        tracing::info!("Reconfiguring DNS servers");

        // Clean up existing environment
        self.clean_env().await;

        // Re-run with new configuration
        match self.run_once().await {
            Ok(_) => {
                tracing::info!("DNS reconfiguration successful");
                Ok(())
            }
            Err(e) => {
                tracing::error!("DNS reconfiguration failed: {}", e);
                Err(e)
            }
        }
    }
}
```

Add a method to obtain DNS runner reference:

**File**: `easytier/src/instance/instance.rs`

```rust
// Add field to Instance struct
#[cfg(feature = "magic-dns")]
dns_runner: Option<tokio::sync::mpsc::Sender<DnsReconfigureRequest>>,

#[cfg(feature = "magic-dns")]
enum DnsReconfigureRequest {
    Reconfigure,
}

impl Instance {
    // ... existing code ...

    /// Get DNS runner sender for reconfiguration
    #[cfg(feature = "magic-dns")]
    pub fn get_dns_runner_sender(&self) -> Option<tokio::sync::mpsc::Sender<DnsReconfigureRequest>> {
        self.dns_runner.clone()
    }
}
```

### Phase 6: Peer-to-Peer DNS Configuration (Magic DNS RPC)

For peer-to-peer DNS configuration via Magic DNS RPC system (between EasyTier nodes).

#### 6.1 Define RPC Messages

**File**: `easytier-rpc-build/proto/magic_dns.proto`

Add RPC methods:

```protobuf
message SetTunDnsRequest {
  repeated string dns_servers = 1;
}

message SetTunDnsResponse {
  bool success = 1;
  string message = 2;
}

message GetTunDnsRequest {}

message GetTunDnsResponse {
  repeated string dns_servers = 1;
  string mode = 2;  // "custom" or "magic"
}

service MagicDnsServerRpc {
  // ... existing methods ...

  rpc SetTunDns(SetTunDnsRequest) returns (SetTunDnsResponse);
  rpc GetTunDns(GetTunDnsRequest) returns (GetTunDnsResponse);
}
```

#### 6.2 Implement RPC Methods

**File**: `easytier/src/instance/dns_server/server_instance.rs`

Add RPC implementations:

```rust
#[async_trait::async_trait]
impl MagicDnsServerRpc for MagicDnsServerInstanceData {
    // ... existing methods ...

    async fn set_tun_dns(
        &self,
        _ctrl: Self::Controller,
        input: SetTunDnsRequest,
    ) -> crate::proto::rpc_types::error::Result<SetTunDnsResponse> {
        if input.dns_servers.is_empty() {
            return Ok(SetTunDnsResponse {
                success: false,
                message: "DNS servers list is empty".to_string(),
            });
        }

        // Validate DNS addresses
        for dns in &input.dns_servers {
            if dns.parse::<SocketAddr>().is_err() {
                return Ok(SetTunDnsResponse {
                    success: false,
                    message: format!("Invalid DNS address: {}", dns),
                });
            }
        }

        // Apply DNS configuration
        if let Some(c) = &self.system_config {
            let flags = self.peer_mgr.get_global_ctx().config.get_flags();
            let zone = flags.tld_dns_zone.clone();

            if let Err(e) = c.set_dns(&OSConfig {
                nameservers: input.dns_servers.clone(),
                search_domains: vec![zone.clone()],
                match_domains: vec![zone],
            }) {
                return Ok(SetTunDnsResponse {
                    success: false,
                    message: format!("Failed to set DNS: {}", e),
                });
            }
        }

        Ok(SetTunDnsResponse {
            success: true,
            message: "DNS configuration updated".to_string(),
        })
    }

    async fn get_tun_dns(
        &self,
        _ctrl: Self::Controller,
        _input: GetTunDnsRequest,
    ) -> crate::proto::rpc_types::error::Result<GetTunDnsResponse> {
        let flags = self.peer_mgr.get_global_ctx().config.get_flags();

        let mode = if flags.use_custom_dns {
            "custom".to_string()
        } else {
            "magic".to_string()
        };

        let dns_servers = if flags.use_custom_dns {
            flags.tun_dns_servers.clone()
        } else {
            vec![self.fake_ip.to_string()]
        };

        Ok(GetTunDnsResponse {
            dns_servers,
            mode,
        })
    }
}
```

#### 6.3 Update DNS Runner

**File**: `easytier/src/instance/dns_server/runner.rs`

Support getting system config with custom DNS:

```rust
impl DnsRunner {
    // ... existing code ...
}
```

### Phase 7: DNS Configuration Restore

This phase ensures DNS configuration is properly restored when EasyTier exits, preventing system configuration residue.

#### 7.1 Current State Analysis

| Platform | Backup | Restore | close() Implementation | Issues |
|----------|---------|----------|----------|----------------------|--------|
| **Windows** | ❌ No | ❌ No | Empty `Ok(())` | Registry modified, no restore |
| **macOS** | ❌ No | ⚠️ Partial | Deletes resolver files | Doesn't restore original DNS |
| **Linux** | ❌ No | ❌ No | Not implemented | Framework exists, incomplete |

**Core Problems Identified**:
- No original DNS backup before modification
- Windows registry permanently modified without restore
- Linux no restoration mechanism
- macOS only cleans own files, doesn't restore system DNS
- Process crash leaves DNS configuration residue

#### 7.2 Design Principles

1. **Backup Before Modify** - Always save original DNS before applying changes
2. **Atomic Changes** - All-or-nothing DNS configuration updates
3. **Complete Restore** - Restore exact original DNS on close
4. **Exception Safety** - Use destructors and signal handlers for cleanup
5. **Best Effort Restore** - Attempt restore even if partial failure
6. **No Residue** - Guarantee no EasyTier DNS remains after exit

#### 7.3 Extend SystemConfig Trait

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

#### 7.4 Windows DNS Restore Implementation

**File**: `easytier/src/instance/dns_server/system_config/windows.rs`

```rust
impl WindowsDNSManager {
    /// Backup current DNS configuration from registry
    fn backup_current_dns(&self) -> io::Result<OriginalDnsConfig> {
        let guid = &self.interface_control.interface_guid;
        let mut config = OriginalDnsConfig::default();

        // Backup IPv4 DNS
        if let Ok(key4) = RegistryManager::open_interface_key(
            guid,
            RegistryManager::IPV4_TCPIP_INTERFACE_PREFIX,
        ) {
            if let Ok(nameservers) = key4.get_value::<String, _>("NameServer") {
                config.nameservers = nameservers
                    .split(',')
                    .map(|s| s.trim().to_string())
                    .filter(|s| !s.is_empty())
                    .collect();
            }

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

        tracing::info!("Backed up Windows DNS for {}: {:?}", self.tun_dev_name, config);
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

            key6.set_value("EnableMulticast", &1u32)?;
        }

        // Flush DNS cache
        self.interface_control.flush_dns()?;

        tracing::info!("Restored Windows DNS for {}: {:?}", self.tun_dev_name, config);
        Ok(())
    }
}

impl SystemConfig for WindowsDNSManager {
    fn set_dns(&self, cfg: &OSConfig) -> io::Result<()> {
        // Backup current DNS before modifying (only once)
        if self.original_config.lock().unwrap().is_none() {
            let current_dns = self.backup_current_dns()?;
            *self.original_config.lock().unwrap() = Some(current_dns);
            tracing::info!("Windows DNS backed up");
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
        let original_config = self.original_config.lock().unwrap().clone();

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

    fn is_modified(&(&self) -> bool {
        *self.modified.lock().unwrap()
    }

    fn force_restore(&self) -> io::Result<()> {
        tracing::info!("Force restoring Windows DNS for {}", self.tun_dev_name);
        *self.modified.lock().unwrap() = true;
        self.close()
    }
}
```

#### 7.5 macOS DNS Restore Implementation

**File**: `easytier/src/instance/dns_server/system_config/darwin.rs`

```rust
impl DarwinConfigurator {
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

        tracing::info!("Backed up macOS DNS: {:?}", config);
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

        tracing::info!("Restored macOS DNS via scutil: {:?}", config);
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
                    tracing::warn!("Failed to backup macOS DNS: {}", e);
                    // Continue without backup (best effort)
                }
            }
        }

        // ... existing DNS setting code ...
        self.modified = true;
        Ok(())
    }

    fn fn close(&self) -> io::Result<()> {
        // Remove all EasyTier resolver files
        self.remove_resolver_files(|_| true)?;

        // Restore original DNS if modified
        if self.modified {
            if let Some(ref original) = self.original_config {
                tracing::info!("Restoring original macOS DNS");
                if let Err(e) = self.restore_dns_via_scutil(original) {
                    tracing::error!("Failed to restore macOS DNS: {}", e);
                    // Continue with cleanup even if restore fails
                }
            } else {
                tracing::warn!("No original DNS backup for macOS");
            }
        }

        Ok(())
    }

    fn get_current_dns(&self) -> io::Result<OriginalDnsConfig> {
        self.backup_current_dns()
    }

    fn is_modified(&self) -> bool {
        self.modified
    }

    fn force_restore(&self) -> io::Result<()> {
        tracing::info!("Force restoring macOS DNS");
        self.modified = true;
        self.do_close()
    }
}
```

#### 7.6 Linux DNS Restore Implementation

**File**: `easytier/src/instance/dns_server/system_config/linux.rs`

```rust
impl DirectManager {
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

        tracing::info!("Backed up Linux resolv.conf: {:?}", config);
        Ok(config)
    }

    /// Restore resolv.conf from backup
    fn restore_resolv_conf(&self) -> io::Result<()> {
        if let Some(ref original) = self.original_resolv_conf {
            // Write original content directly
            fs::write(ETC_RESOLV_CONF, original)?;
            tracing::info!("Restored Linux resolv.conf from backup");
            return Ok(());
        }

        // Try to restore from backup file
        if self.backup_path.exists() {
            let content = fs::read_to_string(&self.backup_path)?;
            fs::write(ETC_RESOLV_CONF, content)?;
            tracing::info!("Restored Linux resolv.conf from backup file");
            Ok(())
        } else {
            Err(io::Error::new(
                io::ErrorKind::NotFound,
                "No resolv.conf backup found".to_string()
            ))
        }
    }
}

impl SystemConfig for DirectManager {
    fn set_dns(&(&self, cfg: &OSConfig) -> io::Result<()> {
        // Backup if not already done
        if self.original_resolv_conf.is_none() {
            match self.backup_resolv_conf() {
                Ok(_) => {
                    // Store backup
                    let backup_content = fs::read_to_string(&self.backup_path)?;
                    self.original_resolv_conf = Some(backup_content);
                }
                Err(e) => {
                    tracing::warn!("Failed to backup resolv.conf: {}", e);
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
        tracing::info!("Force restoring Linux DNS");
        self.modified = true;
        self.close()
    }
}
```

#### 7.7 Exception Safety Implementation

**File**: `easytier/src/instance/dns_server/server_instance.rs`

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

    /// Check if shutdown was requested
    pub fn is_shutdown_requested() -> bool {
        DNS_SHUTDOWN_REQUESTED.load(Ordering::SeqCst)
    }
}
```

#### 7.8 CLI Commands for Manual Restore

**File**: `easytier/src/easytier-cli.rs`

```rust
/// Force DNS restoration for all instances
async fn force_dns_restore_all() -> Result<(), anyhow::Error> {
    let client = connect_instance_manager().await?;

    let instances = client.list_instances(ListInstancesRequest::default()).await?;

    for instance in &instances.instances {
        // Send restore request via RPC or signal
        tracing::info!("Requesting DNS restore for instance {}", instance.instance_id);
    }

    Ok(())
}
```

CLI commands:

```bash

# Force restore DNS for all instances
easytier-cli dns restore --all

# Force restore DNS for specific instance
easytier-cli dns restore --instance <instance-id>
```

### Phase 8: Testing

#### 7.1 Unit Tests

Add tests in `easytier/src/instance/dns_server/tests.rs`:

```rust
#[tokio::test]
async fn test_custom_dns_forward_servers() {
    let config = RunConfigBuilder::default()
        .custom_forward_dns_servers(vec!["8.8.8.8:53".to_string(), "1.1.1.1:53".to_string()])
        .build()
        .unwrap();

    let mut server = Server::new(config);
    server.run().await.unwrap();

    // Verify DNS forwarding works
    // ...

    server server.shutdown().await.unwrap();
}

#[tokio::test]
async fn test_bool_patch_conversions() {
    use crate::proto::api::config::BoolPatch;
    use crate::proto::api::config::Patchable;

    let bool_patch = BoolPatch {
        action: Some(ConfigPatchAction::Add),
        value: true,
    };

    let patchable: Patchable<bool> = bool_patch.into();
    assert_eq!(patchable.action, Some(ConfigPatchAction::Add));
    assert_eq!(patchable.value, Some(true));
}
```

#### 7.2 Integration Tests

Test DNS resolution with custom forwarders:

```rust
#[tokio::test]
async fn test_dns_resolution_with_custom_forwarders() {
    // Setup test environment with custom DNS forwarders
    // Query a domain and verify it uses custom forwarder
}
```

#### 7.3 Remote Configuration Tests

Test ConfigRpc DNS patching:

```rust
#[tokio::test]
async fn test_remote_dns_configuration() {
    // Create instance with ConfigRpc service
    // Send PatchConfigRequest with DNS configuration
    // Verify DNS settings are updated
}
```

#### 7.4 Cross-platform Testing

Test system DNS configuration on each platform:

- **Windows**: Verify registry changes and `ipconfig /all` output
- **macOS**: Verify `/etc/resolver/` files
- **Linux**: Test with systemd-resolved, NetworkManager, and direct modes

### Phase 8: Testing

#### 8.1 Unit Tests for Backup/Restore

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
        // 1. Create manager
        // 2. Backup current DNS
        // 3. Apply test DNS
        // 4. Restore original DNS
        // 5. Verify DNS restored to original
    }
}
```

####`8.2 Integration Tests for Backup/Restore

```rust
#[tokio::test]
async fn test_dns_restore_after_set() {
    // 1. Get original DNS configuration
    // 2. Set EasyTier DNS
    // 3. Verify DNS changed
    // 4. Close/restore
    // 5. Verify DNS restored to original
}

#[tokio::test]
async fn test_dns_restore_after_crash() {
    // 1. Set EasyTier DNS
    // 2. Simulate crash (without close)
    // 3. Create new instance with same interface
    // 4. Check for backup file and restore
}
```

#### 8.3 Signal Handler Tests

```rust
#[tokio::test]
async fn test_signal_handler_cleanup() {
    // 1. Start DNS server
    // 2. Send SIGTERM
    // 3. Verify DNS restored
}
```

### Phase 9: Documentation

#### 9.1 Update User Documentation

Add DNS backup/restore information to README.md:

```markdown
## DNS Configuration Management

EasyTier automatically manages system DNS configuration with proper backup and restore capabilities.

### Automatic Backup

- Original DNS configuration is backed up before any changes are applied
- Backup is stored per network interface
- Crash recovery scans for and cleans up orphaned DNS settings
- Backup files stored in: `/var/run/easytier/dns_backup/` (Linux/Unix)

### Automatic Restore

- DNS is restored to original when EasyTier exits normally
- Restore happens on abnormal termination (crash, SIGTERM, SIGINT)
- Signal handlers ensure cleanup on termination signals
- Drop trait ensures cleanup on graceful shutdown

### Manual Restore

Use `easytier-cli` to force DNS restoration:

```bash
# Force restore DNS for all instances
easytier-cli dns restore --all

# Force restore DNS for specific instance
easytier-cli dns restore --instance <instance-id>
```

### DNS Configuration Modes

EasyTier supports configuring custom DNS servers for your TUN device through multiple methods.

### Local Configuration

#### Command Line

```bash
# Set custom DNS servers for TUN device
easytier-core --tun-dns 8.8.8.8,1.1.1.1

# Use custom DNS instead of Magic DNS
easytier-core --tun-dns 8.8.8.8 --use-custom-dns

# Set custom DNS forward servers for Magic DNS
easytier-core --dns-forward 8.8.8.8,1.1.1.1
```

#### Configuration File

```toml
[flags]
# Custom DNS servers for TUN device
tun_dns_servers = ["8.8.8.8", "1.1.1.1"]

# Use custom DNS instead of Magic DNS fake_ip
use_custom_dns = true

# Custom DNS forward servers for Magic DNS
dns_forward_servers = ["8.8.8.8", "1.1.1.1"]
```

### Remote Configuration

EasyTier CLI can remotely configure DNS on any instance in the network:

```bash
# Set TUN DNS servers on remote instance
easytier-cli patch tun-dns add 8.8.8.8 1.1.1.1

# Enable custom DNS mode on remote instance
easytier-cli patch use-custom-dns true

# Set DNS forward servers on remote instance
easytier-cli patch dns-forward add 8.8.8.8 8.8.4.4
```

### DNS Modes

1. **Magic DNS Mode (default)**:
   - TUN device DNS set to Magic DNS fake_ip (e.g., 100.100.100.101)
   - Magic DNS forwards queries to system DNS or custom forwarders
   - Internal hostnames resolved via Magic DNS

2. **Custom DNS Mode**:
   - TUN device DNS set to user-specified servers
   - All DNS queries go to specified servers
   - Magic DNS still available on fake_ip if needed
```

#### 8.2 API Documentation

Document RPC methods for programmatic control:

**ConfigRpc Methods**:
- `PatchConfig` - Apply DNS configuration patches
- `GetConfig` - Retrieve current DNS configuration

**Magic DNS RPC Methods** (peer-to-peer):
- `SetTunDns` - Set DNS configuration from peer
- `GetTunDns` - Get current DNS configuration

## Configuration Examples

### Example 1: Use Cloudflare DNS

```toml
[flags]
tun_dns_servers = ["1.1.1.1", "1.0.0.1"]
use_custom_dns = true
```

### Example 2: Use Google DNS with Magic DNS Forwarding

```toml
[flags]
dns_forward_servers = ["8.8.8.8", "8.8.4.4"]
```

### Example 3: Remote Configuration via CLI

```bash
# Configure remote instance
easytier-cli patch tun-dns add 1.1.1.1 1.0.0.1
easytier-cli patch use-custom-dns true

# Or configure via GUI/Web UI
# (GUI sends ConfigRpc::PatchConfig request)
```

### Example 4: Peer-to-Peer DNS Sharing

```python
# Example Python client using Magic DNS RPC
import grpc

# Connect to peer's Magic DNS server
channel = grpc.insecure_channel('peer-et-address:11010')
stub = magic_dns_pb2_grpc.MagicDnsServerRpcStub(channel)

# Get current DNS configuration
response = stub.GetTunDns(GetTunDnsRequest())
print(f"Current DNS: {response.dns_servers}, Mode: {response.mode}")

# Set new DNS configuration
response = stub.SetTunDns(SetTunDnsRequest(
    dns_servers=["1.1.1.1", "1.0.0.1"]
))
```

## Backward Compatibility

All changes maintain backward compatibility:

- Default behavior unchanged (Magic DNS with system forwarding)
- Empty `tun_dns_servers` → use Magic DNS fake_ip
- Empty `dns_forward_servers` → use system DNS for forwarding
- Existing configuration files work without modification
- Existing ConfigRpc clients continue to work
- New patch fields are optional in InstanceConfigPatch

## Security Considerations

1. **DNS Server Validation**: All DNS addresses are validated before use
2. **Privilege Requirements**: System DNS configuration requires elevated privileges
3. **Configuration Isolation**: DNS settings per-network, not system-wide
4. **Fallback Behavior**: Graceful degradation if custom DNS fails
5. **Remote Configuration Security**: ConfigRpc uses existing authentication/authorization
6. **Peer-to-Peer Security**: Magic DNS RPC uses existing encryption

## Performance Impact

- Minimal: DNS configuration is one-time setup
- Forwarding: Direct queries to custom servers may be faster than Magic DNS
- System DNS: No additional overhead
- Remote config: Same as existing patch operations

## Future Enhancements

1. **DNS over HTTPS/TLS**: Support for DoH/DoT forwarders
2. **DNSSEC**: Enable DNSSEC validation
3. **Split DNS**: Per-domain DNS routing
4. **DNS Metrics**: Add monitoring and metrics for DNS resolution
5. **Dynamic Discovery**: Auto-discover and configure optimal DNS servers
6. **Real-time Reconfiguration**: Hot-reload DNS without restart
7. **DNS Health Monitoring**: Automatic failover to backup DNS servers

## Dependencies

Required dependencies (check if already present):

```toml
# In easytier/Cargo.toml

# For Linux D-Bus (systemd-resolved, NetworkManager)
[target.'cfg(target_os = "linux")'.dependencies]
zbus = { version = "3", default-features = false, features = ["blocking"] }

# For DNS configuration parsing
resolv-conf = "0.2"

# Already present
hickory-resolver = "..."
hickory-server = "..."
```

## Implementation Checklist

### Configuration Infrastructure
- [ ] Add `tun_dns_servers`, `use_custom_dns`, `dns_forward_servers` to Flags
- [ ] Add command-line argument parsing
- [ ] Add environment variable support

### DNS Forward Server Configuration
- [ ] Update `RunConfig` for custom forward servers
- [ ] Modify `Server::try_new` to use custom forwarders
- [ ] Update `MagicDnsServerInstance::new` to pass config

### System DNS Configuration
- [ ] Modify `do_system_config` to support custom DNS
- [ ] Extend `SystemConfig` trait with backup/restore methods
- [ ] Implement `get_current_dns()` for Windows
- [ ] Implement `is_modified()` for Windows
- [ ] Implement `force_restore()` for Windows
- [ ] Implement `get_current_dns()` for macOS
- [ ] Implement `is_modified()` for macOS
- [ ] Implement `force_restore()` for macOS
- [ ] Implement `backup_current_dns()` for macOS
- [ ] Implement `restore_dns_via_scutil()` for macOS

### Linux Implementation
- [ ] Complete Linux `DirectManager` with backup/restore
- [ ] Implement `backup_resolv_conf()` in DirectManager
- [ ] Implement `restore_resolv_conf()` in DirectManager
- [ ] Complete Linux `ResolvedManager` with backup/restore
- [ ] Implement `get_resolved_dns()` in ResolvedManager
- [ ] Implement `revert_resolved_dns()` in ResolvedManager
- [ ] Implement DNS mode detection and manager selection

### Remote Configuration (ConfigRpc)
- [ ] Add `dun_dns_servers`, `use_custom_dns`, `dns_forward_servers` to InstanceConfigPatch
- [ ] Add `BoolPatch` message to proto
- [ ] Implement `From<BoolPatch>` for Patchable<bool>
- [ ] Add `patch_tun_dns_servers` method
- [ ] Add `patch_use_custom_dns` method
- [ ] Add `patch_dns_forward_servers` method
- [ ] Add `reconfigure_dns_if_needed` method
- [ ] Update `apply_patch` to call new methods
- [ ] Add CLI commands for remote DNS configuration

### Peer-to-Peer RPC (Magic DNS)
- [ ] Add `SetTunDns` RPC method to proto
- [ ] Add `GetTunDns` RPC method to proto
- [ ] Implement `set_tun_dns` method
- [ ] Implement `get_tun_dns` method

### Testing
- [ ] Write unit tests for DNS forward servers
- [ ] Write unit tests for BoolPatch conversions
- [ ] Write unit tests for OriginalDnsConfig serialization
- [ ] Write integration tests for DNS resolution
- [ ] Write tests for remote DNS configuration
- [ ] Write tests for DNS backup/restore cycle
- [ ] Write tests for crash recovery
- [ ] Write tests for signal handler cleanup
- [ ] Test on Windows
- [ ] Test on macOS
- [ ] Test on Linux (systemd-resolved)
- [ ] Test on Linux (NetworkManager)
- [ ] Test on Linux (direct)

### Documentation
- [ ] Update README with DNS configuration
- [ ] Add examples for all configuration methods
- [ ] Document ConfigRpc usage
- [ ] Document Magic DNS RPC usage
- [ ] Verify backward compatibility

## References

- [Tailscale DNS Implementation](https://github.com/tailscale/tailscale)
- [systemd-resolved Documentation](https://www.freedesktop.org/software/systemd/man/systemd-resolved.html)
- [macOS resolver(5) Man Page](https://developer.apple.com/library/archive/documentation/System/Conceptual/ManPages_iPhoneOS/man5/resolver.5.html)
- [Windows DNS Configuration](https://docs.microsoft.com/en-us/windows-server/networking/dns/dns-server-management)
- [gRPC Documentation](https://grpc.io/docs/)
- [Protobuf Documentation](https://protobuf.dev/)
