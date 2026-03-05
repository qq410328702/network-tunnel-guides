# Tailscale + SVN 服务器配置流程（Windows 11）

## 1. 方案概述
- 使用 Tailscale 组建虚拟局域网，无需公网 IP 或端口映射
- 在本机搭建 SVN 服务器，通过 Tailscale 内网 IP 供团队访问
- 安全、快速、免费（个人版支持 100 台设备）

## 2. 架构说明
```
SVN 客户端（办公室） ──┐
                      ├──> Tailscale 虚拟网络 ──> SVN 服务器（家里电脑）
SVN 客户端（笔记本） ──┘
```
- 所有设备通过 Tailscale 获得固定内网 IP（如 100.x.x.x）
- 直连通信，不经过第三方服务器中转（P2P）
- 自动加密，无需配置 VPN

## 3. 前置条件
- Windows 11 电脑（作为 SVN 服务器）
- 有效的邮箱账号（用于注册 Tailscale）
- 所有需要访问 SVN 的设备都能联网

## 4. 第一步：安装 Tailscale

### 服务器端（Windows 11）
1. 下载 Tailscale：https://tailscale.com/download/windows
2. 运行安装程序 `tailscale-setup-x.x.x.exe`
3. 安装完成后会自动打开浏览器，选择登录方式：
   - Google 账号
   - Microsoft 账号
   - GitHub 账号
   - 邮箱（推荐）

4. 登录成功后，系统托盘会出现 Tailscale 图标
5. 点击图标，记录本机的 Tailscale IP（格式：`100.x.x.x`）

### 客户端（其他电脑）
- 在每台需要访问 SVN 的电脑上重复上述步骤
- 使用**同一个账号**登录 Tailscale
- 所有设备会自动加入同一个虚拟网络

## 5. 第二步：安装 SVN 服务器

### 方式 A：VisualSVN Server（推荐，图形化界面）

1. 下载 VisualSVN Server：https://www.visualsvn.com/server/download/
2. 运行安装程序，选择配置：
   - Location：默认 `C:\Program Files\VisualSVN Server\`
   - Repositories：选择仓库存储位置（如 `D:\SVN-Repos\`）
   - Server Port：使用默认 `443`（HTTPS）或改为 `8080`（HTTP）
   - Authentication：选择 `Subversion authentication`

3. 安装完成后打开 VisualSVN Server Manager

4. 创建仓库：
   - 右键 `Repositories` → `Create New Repository`
   - 输入仓库名称（如 `MyProject`）
   - 选择仓库结构：`Regular repository` 或 `Single-project repository`
   - 设置权限：添加用户并分配读写权限

5. 记录仓库 URL（稍后替换为 Tailscale IP）：
   ```
   https://localhost/svn/MyProject/
   ```

### 方式 B：Apache + SVN（命令行方式）

```powershell
# 安装 Chocolatey（如果没有）
Set-ExecutionPolicy Bypass -Scope Process -Force
[System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072
iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))

# 安装 SVN 和 Apache
choco install visualsvn-server -y
```

## 6. 第三步：配置防火墙

### 允许 SVN 端口通过防火墙
```powershell
# 如果使用 VisualSVN Server（HTTPS，端口 443）
New-NetFirewallRule -DisplayName "SVN Server HTTPS" -Direction Inbound -Protocol TCP -LocalPort 443 -Action Allow

# 如果使用 HTTP（端口 8080）
New-NetFirewallRule -DisplayName "SVN Server HTTP" -Direction Inbound -Protocol TCP -LocalPort 8080 -Action Allow

# 如果使用 svnserve（端口 3690）
New-NetFirewallRule -DisplayName "SVN Server" -Direction Inbound -Protocol TCP -LocalPort 3690 -Action Allow
```

## 7. 第四步：测试连接

### 在服务器上测试
1. 打开 Tailscale，确认状态为 `Connected`
2. 记录本机 Tailscale IP（如 `100.64.1.5`）
3. 在浏览器访问：
   ```
   https://100.64.1.5/svn/MyProject/
   ```
   或
   ```
   http://100.64.1.5:8080/svn/MyProject/
   ```

### 在客户端测试
1. 确保客户端已安装 Tailscale 并登录同一账号
2. 安装 SVN 客户端（如 TortoiseSVN）：https://tortoisesvn.net/downloads.html
3. 右键桌面空白处 → `SVN Checkout`
4. 输入仓库 URL（使用服务器的 Tailscale IP）：
   ```
   https://100.64.1.5/svn/MyProject/
   ```
5. 输入用户名和密码（在 VisualSVN Server 中创建的）
6. 点击 `OK`，如果能看到仓库内容，说明配置成功

## 8. 常用 SVN 操作

### 检出（Checkout）
```bash
svn checkout https://100.64.1.5/svn/MyProject/ D:\MyProject
```

### 提交（Commit）
```bash
cd D:\MyProject
svn add newfile.txt
svn commit -m "添加新文件"
```

### 更新（Update）
```bash
svn update
```

### 查看状态
```bash
svn status
```

## 9. Tailscale 管理

### 查看所有设备
1. 访问 Tailscale 管理后台：https://login.tailscale.com/admin/machines
2. 可以看到所有已连接的设备及其 IP

### 设置设备名称
```powershell
# 在 PowerShell 中设置友好名称
tailscale set --hostname svn-server
```

### 共享设备（可选）
- 如果需要让其他 Tailscale 账号的用户访问你的 SVN 服务器
- 在管理后台选择设备 → `Share` → 输入对方邮箱

## 10. 开机自启

### Tailscale 自启（默认已启用）
- Tailscale 安装后会自动设置为开机启动
- 可在 `任务管理器` → `启动` 中确认

### VisualSVN Server 自启（默认已启用）
- 安装时会自动注册为 Windows 服务
- 可在 `services.msc` 中确认 `VisualSVN Server` 服务状态

## 11. 安全建议

1. **使用 HTTPS**：VisualSVN Server 默认启用 HTTPS，保护传输数据
2. **设置强密码**：为 SVN 用户设置复杂密码
3. **最小权限原则**：只给必要的用户分配写权限
4. **定期备份**：定期备份 SVN 仓库目录
5. **启用 Tailscale ACL**（可选）：在 Tailscale 管理后台设置访问控制规则

## 12. 常见问题

### Q1：Tailscale 连接不上？
- 检查网络是否正常
- 尝试重启 Tailscale：右键托盘图标 → `Quit` → 重新打开
- 检查防火墙是否拦截 Tailscale

### Q2：SVN 客户端连接超时？
- 确认服务器和客户端都已连接 Tailscale
- 检查服务器防火墙是否允许 SVN 端口
- 尝试 ping 服务器的 Tailscale IP：
  ```powershell
  ping 100.64.1.5
  ```

### Q3：忘记 SVN 密码？
- 打开 VisualSVN Server Manager
- 右键用户 → `Reset Password`

### Q4：如何迁移 SVN 仓库？
```powershell
# 导出仓库
svnadmin dump D:\SVN-Repos\MyProject > myproject.dump

# 在新服务器导入
svnadmin create D:\SVN-Repos\MyProject
svnadmin load D:\SVN-Repos\MyProject < myproject.dump
```

### Q5：Tailscale 免费版够用吗？
- 免费版支持 3 个用户、100 台设备
- 对于小团队完全够用
- 无流量限制、无速度限制

## 13. 性能优化

### 服务器端
- 定期清理旧版本：`svnadmin pack D:\SVN-Repos\MyProject`
- 使用 SSD 存储仓库
- 增加 VisualSVN Server 内存限制（在配置文件中）

### 客户端
- 使用 `svn update --depth=immediates` 只更新必要的文件
- 避免提交大文件（超过 100MB）
- 使用 `.svnignore` 排除临时文件

## 14. 对比其他方案

| 方案 | 优点 | 缺点 |
|------|------|------|
| Tailscale + SVN | 免费、安全、快速、无需公网 IP | 需要所有设备安装 Tailscale |
| Cloudflare Tunnel | 无需客户端、支持浏览器访问 | 违反 ToS 风险、不支持 svn:// 协议 |
| 公网 IP + 端口映射 | 直连速度快 | 暴露 IP、需要固定 IP、安全风险 |
| 云服务器 | 稳定性高 | 需要付费、维护成本高 |

## 15. 快速排错命令

```powershell
# 检查 Tailscale 状态
tailscale status

# 检查 Tailscale IP
tailscale ip

# 测试连接
ping 100.64.1.5

# 检查 SVN 服务
netstat -ano | findstr :443
netstat -ano | findstr :3690

# 查看 VisualSVN Server 日志
Get-Content "C:\Program Files\VisualSVN Server\logs\VisualSVN.log" -Tail 50
```

## 16. 参考资源

- Tailscale 官方文档：https://tailscale.com/kb/
- VisualSVN Server 文档：https://www.visualsvn.com/server/docs/
- TortoiseSVN 文档：https://tortoisesvn.net/docs/
- SVN 官方手册：https://svnbook.red-bean.com/
