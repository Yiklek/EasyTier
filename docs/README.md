# EasyTier Documentation

本目录包含 EasyTier 项目的技术文档。

## 文档列表

### DNS 相关文档

#### [custom-tun-dns-implementation.md](custom-tun-dns-implementation.md)
**自定义 TUN 设备 DNS 实现计划**

完整实现计划，包含 9 个阶段：
1. **配置基础设施** - Flags、命令行参数、环境变量
2. **DNS 转发服务器配置** - 支持自定义 DNS 转发
3. **系统 DNS 配置** - 支持 Windows/macOS/Linux
4. **Linux 完整实现** - DirectManager 和 ResolvedManager
5. **远程配置 (ConfigRpc)** - 通过 RPC 远程管理 DNS
6. **点对点 DNS 配置 (Magic DNS RPC)** - 节点间共享 DNS 配置
7. **DNS 配置备份与恢复** - 确保无残留
8. **测试** - 单元测试、集成测试、跨平台测试
9. **文档** - 用户文档、API 文档

**关键特性**：
- 本地配置：命令行、配置文件、环境变量
- 远程配置：ConfigRpc + Magic DNS RPC
- 各平台完整实现：Windows/macOS/Linux
- 备份恢复机制：确保系统 DNS 配置无残留
- 异常安全：信号处理和析构函数

#### [dns-restore-implementation.md](dns-restore-implementation.md)
**DNS 恢复实现详细方案**

独立的 DNS 恢复实现详细文档，包含：
- 当前状态分析
- 设计原则
- 各平台完整实现代码
- 异常安全机制
- 测试方案

## VPN Portal 相关文档

### [wireguard-vpn-portal-routing.md](wireguard-vpn-portal-routing.md)
WireGuard VPN Portal 路由配置文档。

## 如何使用这些文档

### 对于开发者

1. **开始实现前**：
   - 阅读 `custom-tun-dns-implementation.md` 了解整体架构
   - 参考 `dns-restore-implementation.md` 实现备份恢复功能

2. **按阶段实现**：
   - 每个阶段都有明确的任务清单
   - 可以分阶段进行开发和测试

3. **跨平台测试**：
   - 在 Windows/macOS/Linux 上测试备份恢复功能
   - 确保无残留问题

### 对于用户

1. **配置自定义 DNS**：
   ```bash
   # 本地配置
   easytier-core --tun-dns 8.8.8.8,1.1.1.1 --use-custom-dns

   # 远程配置
   easytier-cli patch tun-dns add 8.8.8.8 1.1.1.1
   easytier-cli patch use-custom-dns true
   ```

2. **手动恢复 DNS**：
   ```bash
   # 强制恢复 DNS（紧急清理）
   easytier-cli dns restore --all
   ```

## 文档贡献指南

添加新文档时请遵循以下规范：

1. **Markdown 格式**：使用标准 Markdown 语法
2. **代码示例**：提供可运行的代码示例
3. **架构图**：使用 ASCII 或 Mermaid 图表
4. **测试指南**：包含每个功能的测试方法
5. **跨平台说明**：说明不同平台的实现差异

## 文件结构

```
docs/
├── README.md                              # 本文件
├── custom-tun-dns-implementation.md   # 自定义 DNS 实现计划
├── dns-restore-implementation.md       # DNS 恢复详细方案
└── wireguard-vpn-portal-routing.md     # VPN Portal 路由文档
```
