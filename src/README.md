# Shadow TLS 源码说明

本文档详细说明了 Shadow TLS 项目的代码结构、核心逻辑和功能用途。

## 项目概述

Shadow TLS 是一个 TLS 伪装代理，它通过真实的 TLS 握手和第三方受信任证书来隐藏真实的代理流量。核心思想是：
- **客户端**：与 Shadow TLS 服务器进行 TLS 握手（使用可信域名的 SNI）
- **服务器**：中继握手请求到真实的 TLS 服务器（如 cloudflare.com），并将后续数据流量转发到真实的数据服务器

## 核心模块说明

### 1. `lib.rs` - 库入口

**功能**：定义核心数据结构，统一客户端和服务器接口。

**主要组件**：
- `RunningArgs`：运行参数枚举，区分客户端和服务器模式
- `Runnable`：可运行对象，封装客户端或服务器实例
  - `build()`：根据参数构建客户端或服务器实例
  - `start()`：启动服务，支持多线程并行处理

**代码流程**：
```
用户参数 → RunningArgs → Runnable → 启动服务
```

### 2. `main.rs` - 主程序入口

**功能**：解析命令行参数、配置文件，初始化日志系统，启动服务。

**主要功能**：
- 解析命令行参数（使用 clap）
- 支持从配置文件读取参数（JSON 格式）
- 支持 SIP003 协议（Shadowsocks 插件接口）
- 初始化日志系统（使用 tracing）
- 设置信号处理（Ctrl+C 优雅退出）

**关键函数**：
- `get_sip003_arg()`：从环境变量获取 SIP003 参数
- `get_parallelism()`：获取并行线程数（默认使用系统核心数）

### 3. `client.rs` - 客户端实现

**功能**：实现 Shadow TLS 客户端，负责与服务器建立 TLS 连接并中继数据。

**核心结构**：
- `ShadowTlsClient`：客户端主结构
  - `listen_addr`：本地监听地址
  - `target_addr`：目标服务器地址
  - `tls_names`：TLS 服务器名称列表（SNI）
  - `tls_connector`：TLS 连接器
  - `password`：认证密码
  - `v3`：V3 协议模式

- `TlsNames`：TLS 服务器名称集合，支持随机选择
- `StreamWrapper`（V3 协议）：流包装器，用于提取和修改 TLS 数据

**主要方法**：
- `new()`：创建客户端实例，初始化 TLS 配置
- `serve()`：启动服务，监听连接并处理
- `relay_v2()`：V2 协议的中继逻辑
  - 连接到服务器并完成 TLS 握手
  - 计算握手 HMAC
  - 双向中继数据（包装为 TLS 应用数据）
  
- `relay_v3()`：V3 协议的中继逻辑
  - 使用 `StreamWrapper` 包装连接
  - 提取服务器随机数
  - 生成会话 ID HMAC
  - 使用密钥派生函数（KDF）生成加密密钥
  - 验证中继数据

**V2 vs V3 协议**：
- **V2**：简单的 HMAC 验证，握手后直接转发数据
- **V3**：更强的安全性和流量混淆，支持严格模式检测流量劫持

### 4. `server.rs` - 服务器实现

**功能**：实现 Shadow TLS 服务器，负责中继客户端请求到握手服务器和数据服务器。

**核心结构**：
- `ShadowTlsServer`：服务器主结构
- `TlsAddrs`：TLS 服务器地址映射
  - `dispatch`：SNI 到地址的映射表
  - `fallback`：默认回退地址
  - `wildcard_sni`：通配符 SNI 模式

**主要方法**：
- `new()`：创建服务器实例
- `serve()`：启动服务，监听连接
- `relay_v2()`：V2 协议中继逻辑
  - 从客户端提取 SNI
  - 连接到对应的握手服务器
  - 使用 HMAC 检测握手完成
  - 切换连接到数据服务器
  
- `relay_v3()`：V3 协议中继逻辑
  - 验证客户端 Hello（通过会话 ID HMAC）
  - 提取服务器随机数
  - 逐帧复制并修改数据（XOR 加密 + HMAC）
  - 验证中继数据

**关键辅助函数**：
- `extract_sni_v2()`：从 TLS 握手包中提取 SNI（V2）
- `verified_extract_sni()`：验证并提取 SNI（V3）
- `extract_server_random()`：提取服务器随机数
- `copy_until_handshake_finished()`：复制数据直到握手完成
- `copy_by_frame_until_hmac_matches()`：逐帧复制直到 HMAC 匹配

### 5. `helper_v2.rs` - V2 协议辅助模块

**功能**：为 V2 协议提供数据流处理和 HMAC 计算功能。

**核心组件**：
- `HashedReadStream`：带哈希计算的读取流
  - 在读取数据时计算 HMAC
  - 用于客户端握手时的哈希计算
  
- `HashedWriteStream`：带哈希计算的写入流
  - 在写入数据时计算 HMAC
  - 用于服务器握手时的哈希计算
  
- `HmacHandler`：HMAC 处理器，可以禁用计算
  
- `SessionFilterStream`：会话过滤流
  - 过滤掉握手阶段的应用数据
  - 修复 V2 协议的 bug（服务器可能在切换后仍发送握手数据）

**数据复制函数**：
- `copy_with_application_data()`：复制数据并包装为 TLS 应用数据帧
  - 添加 TLS 帧头
  - 支持可选的前缀数据（如 HMAC）
  
- `copy_without_application_data()`：复制数据并去掉 TLS 帧头
  - 解析 TLS 帧头
  - 只复制实际数据内容

**辅助结构**：
- `ErrGroup`：类似 Go 的 ErrGroup，任一 Future 失败则整体失败
- `FirstRetGroup`：第一返回组，当第一个 Future 完成时返回

### 6. `util.rs` - 工具函数模块

**功能**：提供通用的工具函数和数据结构。

**核心组件**：

- **协议模式**：
  - `V3Mode`：V3 协议模式枚举（Disabled/Lossy/Strict）
  - `WildcardSNI`：通配符 SNI 模式（Off/Authed/All）

- **HMAC 相关**：
  - `Hmac`：HMAC 计算封装（基于 SHA1）
    - `new()`：创建 HMAC 实例
    - `update()`：更新数据
    - `finalize()`：完成计算并返回结果

- **加密相关**：
  - `xor_slice()`：XOR 加密（循环密钥）
  - `kdf()`：密钥派生函数（基于密码和服务器随机数）

- **网络相关**：
  - `resolve()`：解析地址（支持 DNS）
  - `bind_with_pretty_error()`：绑定地址并提供友好错误
  - `mod_tcp_conn()`：修改 TCP 连接参数（保活、延迟）

- **数据流处理**：
  - `copy_until_eof()`：复制数据直到 EOF
  - `copy_bidirectional()`：双向复制两个 TCP 流
  - `verified_relay()`：已验证的中继（双向复制并验证 HMAC）
  - `copy_remove_appdata_and_verify()`：移除应用数据头并验证 HMAC
  - `copy_add_appdata()`：添加应用数据头（包装为 TLS 帧）

- **TLS 相关**：
  - `support_tls13()`：检查是否支持 TLS 1.3
  - `verify_appdata()`：验证应用数据帧的 HMAC
  - `send_alert()`：发送 TLS 告警消息

- **辅助工具**：
  - `CursorExt` trait：扩展 Cursor，提供快速读取和跳过方法
  - `BufferFrameDecoder`：TLS 帧解码器，按帧读取数据

**协议常量**（在 `prelude` 模块中）：
- TLS 版本常量（TLS_MAJOR, TLS_MINOR）
- TLS 帧类型（HANDSHAKE, APPLICATION_DATA, ALERT 等）
- 大小常量（TLS_HEADER_SIZE, TLS_RANDOM_SIZE, HMAC_SIZE 等）
- 索引常量（SERVER_RANDOM_IDX, SESSION_ID_LEN_IDX 等）

### 7. `sip003.rs` - SIP003 协议支持

**功能**：解析 Shadowsocks SIP003 插件选项。

**主要函数**：
- `parse_sip003_options()`：解析 SIP003 选项字符串
  - 格式：`key1=value1;key2=value2;key3`
  - 支持转义字符（`\`）
  - 返回键值对列表

**使用场景**：
当 Shadow TLS 作为 Shadowsocks 插件运行时，通过环境变量 `SS_PLUGIN_OPTIONS` 传递配置。

## 协议版本说明

### V2 协议

**特点**：
- 相对简单，易于实现
- 使用 8 字节 HMAC 验证握手完成
- 握手后直接转发数据，数据包装为 TLS 应用数据帧

**工作流程**：
1. **客户端**：
   - 连接到 Shadow TLS 服务器
   - 完成 TLS 握手（使用可信域名的 SNI）
   - 计算握手 HMAC（前 8 字节）
   - 将后续数据包装为 TLS 应用数据帧发送
   
2. **服务器**：
   - 接收客户端连接
   - 提取 SNI，连接到对应的握手服务器
   - 中继握手数据
   - 计算握手 HMAC，检测握手完成
   - 切换连接到数据服务器
   - 双向中继数据（客户端数据添加 TLS 帧头，服务器数据移除帧头）

**安全性**：
- ✅ 可以防御被动流量分析
- ✅ 使用真实 TLS 握手和可信证书
- ❌ 无法防御主动检测（直接连接到握手服务器）
- ❌ 无法防御流量劫持（如果攻击者冒充握手服务器）

### V3 协议

**特点**：
- 更复杂，但安全性更强
- 使用 4 字节 HMAC 验证数据
- 支持 XOR 加密混淆数据
- 支持严格模式检测流量劫持

**工作流程**：
1. **客户端**：
   - 生成随机会话 ID（前 28 字节）
   - 计算会话 ID HMAC（后 4 字节）
   - 连接到 Shadow TLS 服务器并发送 ClientHello
   - 从 ServerHello 提取服务器随机数
   - 使用 KDF 生成加密密钥
   - 发送数据时：XOR 加密 + 添加 HMAC
   - 接收数据时：验证 HMAC + XOR 解密

2. **服务器**：
   - 验证客户端 Hello（通过会话 ID HMAC）
   - 连接到握手服务器并中继 ClientHello
   - 从 ServerHello 提取服务器随机数
   - 验证客户端授权
   - 使用 KDF 生成加密密钥
   - 双向中继并修改数据（XOR + HMAC）

**安全性增强**：
- ✅ 可以防御被动流量分析
- ✅ 可以防御主动检测（通过 HMAC 验证）
- ✅ 支持严格模式检测流量劫持（如果检测到劫持，发送虚假请求）

**严格模式**：
- 仅在 TLS 1.3 时启用
- 检测到异常时，发送虚假 HTTP 请求
- 用于识别流量劫持攻击

## 代码执行流程

### 客户端启动流程

```
main() 
  → 解析参数/配置
  → RunningArgs::from()
  → RunningArgs::build() 
    → ShadowTlsClient::new()
      → 初始化 TLS 配置
      → 创建 TlsConnector
  → Runnable::start()
    → 创建多线程运行时
    → ShadowTlsClient::serve()
      → 监听连接
      → 对每个连接：
        → relay_v2() 或 relay_v3()
          → 建立连接并中继数据
```

### 服务器启动流程

```
main()
  → 解析参数/配置
  → RunningArgs::from()
  → RunningArgs::build()
    → ShadowTlsServer::new()
  → Runnable::start()
    → 创建多线程运行时
    → ShadowTlsServer::serve()
      → 监听连接
      → 对每个连接：
        → relay_v2() 或 relay_v3()
          → 提取 SNI
          → 连接到握手服务器
          → 中继握手数据
          → 切换到数据服务器
          → 双向中继数据
```

### V2 协议数据流

```
客户端 ←→ Shadow TLS 服务器 ←→ 握手服务器（TLS 握手）
              ↓ (握手完成后)
客户端 ←→ Shadow TLS 服务器 ←→ 数据服务器（应用数据）
```

### V3 协议数据流

```
客户端 → Shadow TLS 服务器 → 握手服务器（TLS 握手）
         ↓ (验证 + 提取 ServerRandom)
客户端 ←→ Shadow TLS 服务器 ←→ 数据服务器（加密应用数据）
         (XOR + HMAC)          (XOR + HMAC)
```

## 关键技术点

### 1. HMAC 计算

- **V2**：SHA1 HMAC，8 字节
- **V3**：SHA1 HMAC，4 字节
- 用于：
  - 验证握手完成（V2）
  - 验证数据完整性（V3）
  - 生成会话 ID（V3）

### 2. 密钥派生

使用 SHA256 哈希：
```
key = SHA256(password || server_random)
```

### 3. XOR 加密

循环使用密钥对数据进行 XOR：
```rust
data[i] = data[i] ^ key[i % key.len()]
```

### 4. TLS 帧解析

TLS 帧结构：
```
[类型(1)][版本(2)][长度(2)][数据(N)]
```

关键操作：
- 读取帧头（5 字节）获取长度
- 读取完整帧
- 解析内部结构（握手类型、扩展等）

### 5. SNI 提取

从 ClientHello 的扩展中提取 SNI：
```
ClientHello
  → Extensions
    → ServerName Extension (type 0)
      → HostName
```

## 注意事项

1. **线程安全**：使用 `Arc` 和 `Rc` 共享数据，使用 `spawn` 并发处理连接

2. **错误处理**：使用 `anyhow::Result` 统一错误类型，提供友好的错误信息

3. **性能优化**：
   - 使用 `monoio` 异步运行时（基于 io_uring）
   - 零拷贝数据传输（使用 slice）
   - 内存池复用（缓冲区管理）

4. **协议兼容性**：
   - V2 和 V3 协议不兼容
   - 客户端和服务器必须使用相同版本

5. **安全性考虑**：
   - V3 协议安全性更强，推荐使用
   - 严格模式可以检测流量劫持，但仅支持 TLS 1.3
   - 密码应足够强，避免被暴力破解

## 测试

测试文件位于 `tests/` 目录：
- `tls12.rs`：TLS 1.2 相关测试
- `tls13.rs`：TLS 1.3 相关测试
- `sni.rs`：SNI 提取测试
- `utils.rs`：测试工具函数

## 扩展阅读

- [协议设计文档](../docs/protocol-zh.md) - V2 协议详细说明
- [V3 协议设计文档](../docs/protocol-v3-zh.md) - V3 协议详细说明
- [快速开始](../docs/quick-start.md) - 使用指南

