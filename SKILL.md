---
name: Cowork-Workspace-Fix
description: Use when Claude Desktop on Windows reports "Workspace unavailable. The isolated Linux environment failed to start" or bash commands fail with workspace errors. Triggers on symptoms: VHDX file not found, VM connection timeout, VM is already running, rootfs.vhdx missing, origin missing.
---

# Cowork Workspace 修复

## 核心原则

**先诊断 → 先修复文件 → 最后才执行中断会话的操作（停止 Claude、重启服务）。**

中断当前 Code 会话的动作（Stop-Process claude、Stop-Service CoworkVMService）统一放到最后一步。

---

## 诊断流程

按顺序执行以下检查，每条命令单独运行：

### 1. 确认包名

```powershell
Get-ChildItem "$env:LOCALAPPDATA\Packages" | Where-Object Name -like "Claude_*" | Select-Object Name
```

记录结果，后续步骤中 `<包名>` 替换为此值（如 `Claude_pzs8sxrjxfjjc`）。

### 2. 检查三个关键路径

```powershell
# 真实 VM 目录
Get-ChildItem "$env:LOCALAPPDATA\Claude-3p\vm_bundles\claudevm.bundle"

# 服务期望的 Package 路径（Claude-3p）
Get-ChildItem "$env:LOCALAPPDATA\Packages\<包名>\LocalCache\Roaming\Claude-3p\vm_bundles\claudevm.bundle"

# 备用 Package 路径（Claude，不带 -3p）
Get-ChildItem "$env:LOCALAPPDATA\Packages\<包名>\LocalCache\Roaming\Claude\vm_bundles\claudevm.bundle"
```

### 3. 读取日志

```powershell
Get-Content "$env:LOCALAPPDATA\Claude-3p\logs\cowork_vm_node.log" -Tail 80
Get-Content "$env:LOCALAPPDATA\Claude-3p\logs\main.log" -Tail 40
```

### 4. 根据日志判定根因

| 日志关键词 | 根因 | 对应修复 |
|-----------|------|---------|
| `VHDX file not found: ...\Claude-3p\...\rootfs.vhdx` | 路径不匹配 | 第三-1 + 第三-2 |
| `rootfs.vhdx origin missing` | .origin 校验文件缺失 | 第三-3 |
| `VM is already running` / `EBUSY` | VM 残留实例 | 第五步 |
| `VM connection timeout after 60 seconds` | VM 启动超时 | 第五步 |
| `ERR_NETWORK_IO_SUSPENDED` | 下载被网络中断 | 文件补全后重启即可 |

---

## 修复步骤

### 第一步：定义路径变量（后续共用）

```powershell
$srcPath = "$env:LOCALAPPDATA\Packages\<包名>\LocalCache\Roaming\Claude\vm_bundles\claudevm.bundle"
$realPath = "$env:LOCALAPPDATA\Claude-3p\vm_bundles\claudevm.bundle"
$linkPath = "$env:LOCALAPPDATA\Packages\<包名>\LocalCache\Roaming\Claude-3p\vm_bundles\claudevm.bundle"
```

### 第二步：复制 VM 核心文件到真实目录

```powershell
$files = @('rootfs.vhdx', 'vmlinuz', 'initrd', 'smol-bin.vhdx')
foreach ($f in $files) {
    Copy-Item -Path (Join-Path $srcPath $f) -Destination (Join-Path $realPath $f) -Force
}
```

### 第三步：创建 Package Claude-3p 路径 + 硬链接

**必须用 NTFS HardLink，不能用 Junction 或 Symlink**（服务会拒绝：`refusing to open symlink or junction`）。

```powershell
New-Item -ItemType Directory -Path $linkPath -Force

foreach ($file in $files) {
    $target = Join-Path $realPath $file
    $link = Join-Path $linkPath $file
    if (Test-Path $link) { Remove-Item -LiteralPath $link -Force }
    New-Item -ItemType HardLink -Path $link -Target $target | Out-Null
}
```

### 第四步：补全 .origin 校验文件

```powershell
$originFiles = @('.initrd.origin', '.initrd.zst.origin', '.rootfs.vhdx.origin',
                  '.rootfs.vhdx.zst.origin', '.vmlinuz.origin', '.vmlinuz.zst.origin')

foreach ($f in $originFiles) {
    Copy-Item -Path (Join-Path $srcPath $f) -Destination (Join-Path $realPath $f) -Force
    $target = Join-Path $realPath $f
    $link = Join-Path $linkPath $f
    if (Test-Path $link) { Remove-Item -LiteralPath $link -Force }
    New-Item -ItemType HardLink -Path $link -Target $target | Out-Null
}
```

### 第五步：验证硬链接

```powershell
fsutil hardlink list "$linkPath\rootfs.vhdx"
```

输出必须同时包含 `$realPath` 和 `$linkPath` 两条路径。

### 第六步：删除自动重装标记

```powershell
Remove-Item "$realPath\.auto_reinstall_attempted" -Force -ErrorAction SilentlyContinue
Remove-Item "$linkPath\.auto_reinstall_attempted" -Force -ErrorAction SilentlyContinue
```

---

## 最后一步：清理与重启（中断当前会话）

**警告：以下操作会导致 Claude Desktop 关闭，当前 Code 会话中断。**

```powershell
# 停止 Claude
Get-Process | Where-Object { $_.ProcessName -eq 'claude' } | Stop-Process -Force

# 停止服务
Stop-Service CoworkVMService -Force

# 清理残留 VM / WSL
Get-Process | Where-Object { $_.ProcessName -match 'vmmem|vmwp|wsl|wslhost|wslrelay' } | Stop-Process -Force
wsl.exe --shutdown

# 重启服务
Start-Service CoworkVMService
```

重新打开 Claude Desktop 后，系统会自动完成剩余初始化。验证：
```bash
echo OK
```

---

## 关键文件清单

真实 VM 目录最终应包含以下 **10 个文件**：

| 文件 | 类型 | 大小量级 |
|------|------|---------|
| `rootfs.vhdx` | 主体 | ~9 GB |
| `vmlinuz` | 主体 | ~15 MB |
| `initrd` | 主体 | ~177 MB |
| `smol-bin.vhdx` | 主体 | ~37 MB |
| `.rootfs.vhdx.origin` | 校验 | 40 B |
| `.rootfs.vhdx.zst.origin` | 校验 | 40 B |
| `.vmlinuz.origin` | 校验 | 40 B |
| `.vmlinuz.zst.origin` | 校验 | 40 B |
| `.initrd.origin` | 校验 | 40 B |
| `.initrd.zst.origin` | 校验 | 40 B |

---

## 常见错误

| 错误 | 原因 | 修复 |
|------|------|------|
| 用 Junction/Symlink 代替 HardLink | 服务拒绝符号链接路径 | 改用 `New-Item -ItemType HardLink` |
| 忘记 .origin 文件 | 4 个主体文件齐全但仍报 `origin missing` | 执行第四步 |
| 忘记删 `.auto_reinstall_attempted` | 服务跳过启动直接失败 | 执行第六步 |
| 不检查 `Claude` 路径（不带 -3p）| 文件可能在非预期路径 | 诊断步骤 2 第三个路径必须检查 |
