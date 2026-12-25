# SSH 动态端口转发代理架构

![架构图](./architecture.jpeg)

## 1. 客户端应用层（客户端浏览器）

- **运行环境**：Chrome 浏览器
- **核心组件**：Zero Omega 代理扩展
- **当前配置文件**：`proxy`
- **代理配置**：`SOCKS5`，`127.0.0.1:1080`
- **高级设置**：已勾选通过 SOCKS 代理 DNS（Proxy DNS via SOCKS）
- **绕过列表**：`127.0.0.1`、`::1`、`localhost`

## 2. 本地代理与隧道管理层（Windows 本地主机）

- **核心进程**：`ssh.exe` 后台进程（监听 `127.0.0.1:1080`）
- **启动（D+N+f）**：`ssh -D 1080 -N -f root@<Remote Server IP>`
- **检查**：`netstat -ano | findstr :1080 | findstr LISTENING`
- **停止**：`taskkill /F /IM ssh.exe`
- **主路径（代理流量）**：浏览器流量发往 `127.0.0.1:1080`，由本地 SOCKS5（`ssh.exe SOCKS5`）接收并送入加密隧道
- **绕过路径（直连）**：匹配 `127.0.0.1/::1/localhost` 的流量直接访问本地主机

## 3. 加密传输层（SSH 隧道）

- **传输方式**：加密隧道（本地随机端口 -> 远程 SSH 22 端口）
- **转发模式**：SSH 动态端口转发（`-D 1080`）
- **封装方式**：浏览器流量封装在 SSH 隧道中

## 4. 远程出口层（Linux 跳板/出口服务器）

- **核心服务**：`sshd` 服务（root 用户）
- **处理流程**：
  1. sshd 解封装器：解封装 SOCKS5 请求
  2. 远程 DNS 解析器：执行远程 DNS 查询
  3. 最终链路发起器：发起最终请求

## 目标网络

- **访问目标**：互联网服务/外部网站、目标服务器
- **数据交互**：发出请求（Outgoing Request）与接收响应（Incoming Response）
