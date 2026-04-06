# WireGuard VPN Portal 路由问题分析

## 问题描述

使用 WireGuard 接入 EasyTier 已有网络时，遇到以下问题：
1. WireGuard 客户端只能 ping 通接入点，ping 不到网络中其他节点
2. 其他节点无法 ping 通 WireGuard 客户端

## 测试场景

```
                    +------------------+
                    |   Node A         |
                    |   10.20.0.1     |
                    |  (VPN Portal)    |
                    +--------+---------+
                             |
              +--------------+--------------+
              |                             |
     +--------v--------+          +--------v--------+
     |   Node B         |          |  WireGuard      |
     |   10.20.0.2     |          |  Client         |
     +-----------------+          +-----------------+

- Node A: 10.20.0.1（接入点，VPN Portal）
- Node B: 10.20.0.2（EasyTier 节点）
- WireGuard Client: 10.20.0.4 或 10.30.0.4
```

## 问题 1：WireGuard 只能 ping 到接入点

### 现象
WireGuard 客户端只能 ping 通 Node A (10.20.0.1)，无法 ping 通 Node B (10.20.0.2)

### 原因
Node B 没有通过 subnet proxy 共享网络，其他节点不知道如何路由到 Node B 所在的网络。

### 解决方法
在 Node B 上使用 `-n` 参数共享网络：
```bash
# Node B 共享其网络
sudo easytier-core -i 10.20.0.2 -n 10.20.0.0/24
```

这会将 10.20.0.0/24 添加到 Node B 的 `proxy_cidrs`，其他节点通过 OSPF 路由协议同步后可知如何路由到这个网络。

## 问题 2：其他节点无法 ping 通 WireGuard 客户端

### 现象
配置 subnet proxy 后：
- WireGuard 客户端可以 ping 通 Node A 和 Node B ✓
- Node A 可以 ping 通 WireGuard 客户端 ✓
- Node B 无法 ping 通 WireGuard 客户端 ✗

### 测试结果

| 客户端网段 | WireGuard -> Node A | WireGuard -> Node B | Node A -> WireGuard | Node B -> WireGuard |
|-----------|---------------------|---------------------|---------------------|---------------------|
| 同网段 (10.20.0.x) | ✓ | ✓ | ✓ | ✗ |
| 不同网段 (10.30.0.x) | ✓ | ✓ | ✓ | ✓ |

### 原因分析

#### 同网段失败原因

在 `easytier/src/peers/peer_ospf_route.rs` 第 2901-2908 行存在以下逻辑：

```rust
// only get peer id for proxy when the dst ipv4 is not in same network with us
if self
    .global_ctx
    .is_ip_in_same_network(&std::net::IpAddr::V4(*ipv4_addr))
{
    tracing::trace!(?ipv4_addr, "ipv4 addr is in same network with us");
    return None;  // 同网段直接返回，不查询 proxy_cidrs
}
```

当 Node B 尝试向 WireGuard 客户端 (10.20.0.4) 发送数据包时：
- 因为 10.20.0.4 与 Node B (10.20.0.2) 在同一网段 (10.20.0.0/24)
- `is_ip_in_same_network()` 返回 `true`
- **直接返回 None**，不查询 proxy_cidrs
- 数据包被丢弃

这是 EasyTier 的设计逻辑：**同一虚拟网络内的节点被认为可以直接通信，无需通过路由转发**。

#### 数据包转发流程

**WireGuard Client -> Node B（可以工作）**
```
1. WireGuard Client (10.20.0.4) 发送 ICMP 到 10.20.0.2
2. Node A 收到数据包，调用 send_msg_by_ip(dst=10.20.0.2)
3. Node A 查询路由：ipv4_peer_id_map 中有 Node B -> 找到 peer_id
4. 数据包成功转发到 Node B
```

**Node B -> WireGuard Client 同网段时（失败）**
```
1. Node B (10.20.0.2) 发送 ICMP 到 10.20.0.4
2. Node B 调用 get_peer_id_by_ipv4(10.20.0.4)
3. 查询 ipv4_peer_id_map: 没有 10.20.0.4 的记录
4. 查询 is_ip_in_same_network(10.20.0.4): 同一网段 -> 返回 None
5. "no peer id for ip" -> 数据包被丢弃
```

### 解决方法

**必须将 WireGuard 客户端的网段设置为与 EasyTier 节点不同的网段。**

#### 配置步骤

1. **节点 A（接入点）启动时指定不同的 client_cidr**：
   ```bash
   # 节点 A 使用 10.20.0.x 网段
   # WireGuard 客户端使用 10.30.0.x 网段（不同网段）
   sudo easytier-core -i 10.20.0.1 --vpn-portal wg://0.0.0.0:11013/10.30.0.0/24
   ```

2. **如果需要访问其他节点的网络，在节点 B 上设置 subnet proxy**：
   ```bash
   # 节点 B 共享其所在网络
   sudo easytier-core -i 10.20.0.2 -n 10.20.0.0/24
   ```

3. **获取 WireGuard 客户端配置**：
   ```bash
   easytier-cli vpn-portal
   ```

#### 完整网络拓扑示例

```
                    +------------------+
                    |   Node A         |
                    |   10.20.0.1     |
                    |  (VPN Portal)    |
                    |  client_cidr:   |
                    |  10.30.0.0/24   |
                    +--------+---------+
                             |
              +--------------+--------------+
              |                             |
     +--------v--------+          +--------v--------+
     |   Node B         |          |  WireGuard      |
     |   10.20.0.2     |          |  Client         |
     |   -n 10.20.0.0/24          |  10.30.0.4     |
     +-----------------+          +-----------------+
```

#### 验证连通性

```bash
# 从 WireGuard Client 可以 ping 通
ping 10.20.0.1  # Node A（接入点）
ping 10.20.0.2  # Node B（通过 subnet proxy 共享）

# 从 Node B 可以 ping 通 WireGuard Client
ping 10.30.0.4

# 从 Node A 可以 ping 通 WireGuard Client
ping 10.30.0.4
```

## 核心要点总结

1. **WireGuard 只能 ping 到接入点**
   - 原因：其他节点没有共享网络
   - 解决：在其他节点上使用 `-n` 参数共享网络

2. **其他节点无法 ping 回 WireGuard 客户端**
   - 原因：同网段时，路由逻辑认为目标在本网络，直接丢弃
   - 解决：将 client_cidr 设置为与 EasyTier 节点不同的网段

3. **关键配置**
   - `-n <cidr>`: 共享网络，使其他节点可以路由到该网络
   - `--vpn-portal wg://<addr>/<client_cidr>`: 设置 WireGuard 客户端的网段

4. **路由查找顺序**
   - 首先查询 `ipv4_peer_id_map`（节点的直接 IP）
   - 然后查询是否在同一网段
   - 最后查询 `proxy_cidrs`（通过 subnet proxy 共享的网络）

---

## 问题 3：需要节点B先ping WireGuard客户端才能通信

### 现象

配置正确（client_cidr 与节点网段不同）后：
- WireGuard 客户端可以主动 ping 通节点B ✓
- 但节点B无法主动 ping 通 WireGuard 客户端 ✗
- **只有当节点B先ping 10.21.0.1 后，才能双向互通** ✓

### 网络拓扑

```
                    +------------------+
                    |   Node A         |
                    |   10.20.0.1     |
                    |  (VPN Portal)    |
                    |  client_cidr:   |
                    |  10.21.0.0/24   |
                    +--------+---------+
                             |
              +--------------+--------------+
              |                             |
     +--------v--------+          +--------v--------+
     |   Node B         |          |  WireGuard      |
     |   10.20.0.2     |          |  Client         |
     +-----------------+          |  10.21.0.1     |
                                  +-----------------+
```

### 原因分析

问题出在 `easytier/src/vpn_portal/wireguard.rs` 中的 **按需注册机制**：

#### 代码位置

`easytier/src/vpn_portal/wireguard.rs` 第 117-126 行：

```rust
if !ip_registered {
    let client_entry = Arc::new(ClientEntry {
        endpoint_addr: endpoint_addr.clone(),
        sink: mpsc_tunnel.get_sink(),
    });
    map_key = Some(i.get_source());
    // ⚠️ 只有当客户端发送第一个数据包时，IP才会被注册到 wg_peer_ip_table
    wg_peer_ip_table.insert(i.get_source(), client_entry.clone());
    ip_registered = true;
}
```

包过滤逻辑 `try_process_packet_from_peer`（第 169-207 行）：

```rust
async fn try_process_packet_from_peer(&self, packet: ZCPacket) -> Option<ZCPacket> {
    // ...
    let Some(entry) = self
        .wg_peer_ip_table
        .get(&ipv4.get_destination())  // 查找目标IP是否在WireGuard客户端表中
    else {
        return Some(packet);  // 不在表中，返回包走普通路由（会丢失）
    };
    // 找到则转发到WireGuard客户端
    // ...
}
```

#### 问题流程

1. **WireGuard 客户端连接时**：
   - 客户端IP 10.21.0.1 尚未注册到 `wg_peer_ip_table`
   - 此时客户端只与节点A建立了WireGuard隧道，但路由系统不知道

2. **WireGuard 客户端主动 ping 节点B（成功）**：
   ```
   1. 客户端发送 ICMP Request 到 10.20.0.2
   2. 节点A收到数据包，handle_incoming_conn 被调用
   3. 从数据包中解析出源IP: 10.21.0.1
   4. 10.21.0.1 被注册到 wg_peer_ip_table ✓
   5. 节点A查询路由，将包转发到节点B
   6. 节点B回复 ICMP Response
   7. 节点A收到回复，转发给WireGuard客户端
   ```

3. **节点B主动 ping WireGuard 客户端（失败）**：
   ```
   1. 节点B发送 ICMP 到 10.21.0.1
   2. 节点A收到数据包，调用 try_process_packet_from_peer
   3. 查找 wg_peer_ip_table: 没有 10.21.0.1
   4. 返回 Some(packet)，走普通路由
   5. 查询 get_msg_dst_peer_ipv4(10.21.0.1): "no peer id for ip"
   6. 包被丢弃 ✗
   ```

4. **节点B先ping WireGuard客户端后（成功）**：
   - 这个行为实际上不会改变结果，因为节点Bping时wg_peer_ip_table中仍然没有10.21.0.1
   - 可能的替代路径：ping包可能触发了某种路由学习机制，或者用户描述的是"WireGuard客户端先ping"的情况

### 真正的预热问题

实际上，**第一次通信总是由WireGuard客户端主动发起**才能成功。这是因为：

- `wg_peer_ip_table` 是**被动注册**的
- 只有当WireGuard客户端发送数据时，节点A才能知道客户端的IP
- 节点A需要知道客户端IP，才能将其他节点发来的数据包正确转发到WireGuard隧道

### 解决方案

#### 方案一：使用不同网段（当前推荐方案）

这是官方推荐的做法，将 client_cidr 设置为与 EasyTier 节点不同的网段：

```bash
# 节点A使用10.20.0.x，客户端使用10.21.0.x
sudo easytier-core -i 10.20.0.1 --vpn-portal wg://0.0.0.0:11013/10.21.0.0/24
```

#### 方案二：预注册客户端IP（需要代码修改）

在 VPN Portal 启动时，根据配置的 client_cidr 预先生成所有可能的客户端IP映射。但这需要解决：
- WireGuard 使用动态IP分配
- NAT环境下的IP复用问题

#### 方案三：添加ARP/ND代理

在 TUN 设备层面实现 ARP 代理响应，当收到对 client_cidr 范围内IP的ARP请求时，正确响应。

### 相关代码文件

- `easytier/src/vpn_portal/wireguard.rs`: WireGuard VPN Portal 实现
- `easytier/src/peers/peer_manager.rs`: 路由查找逻辑 (get_msg_dst_peer_ipv4)
- `easytier/src/peers/peer_ospf_route.rs`: 同网段判断逻辑 (is_ip_in_same_network)
