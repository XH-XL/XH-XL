# SSH Dynamic Port Forwarding Proxy Architecture

![Architecture Diagram](./architecture.jpeg)

## 1. Client Application Layer (Client-Side Browser)

- **Environment**: Chrome Browser
- **Core Component**: Zero Omega Proxy Extension
- **Current Profile**: `proxy`
- **Proxy Configuration**: `SOCKS5`, `127.0.0.1:1080`
- **Advanced**: Proxy DNS via SOCKS (Checked)
- **Bypass List**: `127.0.0.1`, `::1`, `localhost`

## 2. Local Proxy & Tunnel Management Layer (Windows Local Host)

- **Core Process**: `ssh.exe` Background Process (Listening `127.0.0.1:1080`)
- **Start (D+N+f)**: `ssh -D 1080 -N -f root@<Remote Server IP>`
- **Check**: `netstat -ano | findstr :1080 | findstr LISTENING`
- **Stop**: `taskkill /F /IM ssh.exe`
- **Main Path (Proxied Traffic)**: Browser traffic sent to `127.0.0.1:1080`, received by Local SOCKS5 (`ssh.exe SOCKS5`) and forwarded into the encrypted tunnel
- **Bypass Path (Direct Access)**: Traffic matching `127.0.0.1/::1/localhost` directly accesses localhost

## 3. Encrypted Transport Layer (SSH Tunnel)

- **Transport**: Encrypted Tunnel (Local Random Port -> Remote SSH 22)
- **Forwarding Mode**: SSH Dynamic Port Forwarding (`-D 1080`)
- **Encapsulation**: Browser Traffic Encapsulated in SSH

## 4. Remote Exit Layer (Linux Jump/Exit Server)

- **Core Service**: `sshd` Service (root User)
- **Processing Pipeline**:
  1. sshd Decapsulator: decapsulating SOCKS5 requests
  2. Remote DNS Resolver: performing remote DNS queries
  3. Final Leg Initiator: initiating final outbound requests

## Target Network

- **Target**: Internet Services/External Websites, Target Server
- **Interaction**: Outgoing Request and Incoming Response
