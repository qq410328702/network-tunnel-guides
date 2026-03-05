# Cloudflare Tunnel 配置流程（Windows 11）

## 1. 目标
- 在没有稳定公网入站（例如家宽 / 动态 IP / CGNAT）场景下，让域名 `mon.oldman.us.ci` 稳定访问本机服务 `localhost:5000`。
- 隐藏真实 IP，不再依赖路由器端口映射和 Windows 入站开放。

## 2. 最终架构
- 访问链路：用户 -> Cloudflare -> Tunnel -> 本机 `localhost:5000`
- DNS 使用 Tunnel CNAME，不再使用直连 `A` 记录到本机公网 IP。

## 3. 前置条件
- Cloudflare 已托管域名（本例：`oldman.us.ci`）
- 本机服务已运行在 `127.0.0.1:5000` 或 `0.0.0.0:5000`
- 本机可出站访问互联网

## 4. 安装 cloudflared
### 方式 A（推荐）
```powershell
winget install --id Cloudflare.cloudflared -e --accept-source-agreements --accept-package-agreements
```

### 方式 B（手动下载）
从 Cloudflare GitHub Release 下载 `cloudflared-windows-amd64.exe`，放到例如：
- `C:\Users\a\cloudflared.exe`

### 验证
```powershell
C:\Users\a\cloudflared.exe --version
```

## 5. 登录 Cloudflare（浏览器授权）
```powershell
C:\Users\a\cloudflared.exe tunnel login
```
成功后会生成：
- `C:\Users\a\.cloudflared\cert.pem`

## 6. 创建 Tunnel
```powershell
C:\Users\a\cloudflared.exe tunnel create mon5000
```
本次实际创建结果：
- Tunnel 名称：`mon5000`
- Tunnel ID：`7b8957b5-b4eb-474c-8d41-04849620bfbc`
- 凭据文件：`C:\Users\a\.cloudflared\7b8957b5-b4eb-474c-8d41-04849620bfbc.json`

## 7. 绑定域名到 Tunnel
```powershell
C:\Users\a\cloudflared.exe tunnel route dns -f mon5000 mon.oldman.us.ci
```
说明：
- `-f` 会覆盖同名旧 DNS 记录（如原 A 记录）
- 执行后 `mon.oldman.us.ci` 会变成 Tunnel CNAME 路由

## 8. 写配置文件
创建文件：`C:\Users\a\.cloudflared\config.yml`

```yaml
tunnel: 7b8957b5-b4eb-474c-8d41-04849620bfbc
credentials-file: C:\Users\a\.cloudflared\7b8957b5-b4eb-474c-8d41-04849620bfbc.json
ingress:
  - hostname: mon.oldman.us.ci
    service: http://localhost:5000
  - service: http_status:404
```

## 9. 启动 Tunnel
```powershell
C:\Users\a\cloudflared.exe tunnel --config C:\Users\a\.cloudflared\config.yml run mon5000
```

## 10. 验收命令
```powershell
curl -I http://mon.oldman.us.ci
curl -I https://mon.oldman.us.ci
```

本次验收结果：
- `http://mon.oldman.us.ci` 返回 `404`（来自你的应用）
- `https://mon.oldman.us.ci` 返回 `404`（来自你的应用）
- 说明链路已通，`522` 已解决

## 11. 开机自启
### 方式 A（管理员，推荐）
```powershell
C:\Users\a\cloudflared.exe service install
```

### 方式 B（无管理员权限）
在启动目录放脚本：
- `C:\Users\a\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup\cloudflared-mon5000.cmd`

脚本示例：
```bat
@echo off
tasklist /FI "IMAGENAME eq cloudflared.exe" | find /I "cloudflared.exe" >nul
if %ERRORLEVEL%==0 exit /b 0
start "" /min "C:\Users\a\cloudflared.exe" --loglevel info --logfile "C:\Users\a\.cloudflared\run.log" tunnel --config "C:\Users\a\.cloudflared\config.yml" run mon5000
```

## 12. 安全建议
- 使用 Tunnel 后可关闭路由器端口映射（80/443/5000）
- 可关闭 Windows 入站 80/443/5000
- 仅保留本机出站网络给 `cloudflared`

## 13. 常见问题
### Q1：还需要动态更新公网 IP 到 DNS 吗？
不需要（针对 Tunnel 域名）。Tunnel 使用 CNAME 到 Cloudflare，不依赖本机公网 IP。

### Q2：域名返回 404 是失败吗？
不是。`404` 说明链路通了，只是应用根路由 `/` 没有页面。

### Q3：什么时候会断？
- 本机关机
- `cloudflared` 进程退出
- 本机无法出站访问 Cloudflare

## 14. 快速排错
```powershell
# 看 cloudflared 是否在跑
Get-Process cloudflared

# 看日志
Get-Content C:\Users\a\.cloudflared\run.log -Tail 100

# 测试本机应用
curl -I http://localhost:5000
```
