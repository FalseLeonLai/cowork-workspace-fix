# Cowork Workspace Fix

适用于 **Claude Desktop Windows 版** 的 Cowork Workspace VM 环境诊断修复技能。

## 适用场景

当 Claude Desktop 出现以下症状时使用：

- 执行 `bash` 命令报错：`Workspace unavailable. The isolated Linux environment failed to start.`
- 日志中出现 `VHDX file not found`
- 日志中出现 `VM connection timeout`
- 日志中出现 `VM is already running`
- 日志中出现 `rootfs.vhdx origin missing`

## 安装

将 `SKILL.md` 复制到你的 Claude skills 目录：

```
%USERPROFILE%\.claude\skills\cowork-workspace-fix\SKILL.md
```

## 工作原理

该技能遵循 `先诊断 → 先修复文件 → 最后执行中断操作` 的安全顺序：

1. **诊断阶段**：检查包名、文件路径、日志，判定根因
2. **修复阶段**：复制 VM 文件、建立 NTFS 硬链接、补全校验文件
3. **清理阶段**：停止残留进程、重启服务（仅最后一步）

## 关键注意事项

- 必须使用 **NTFS HardLink**，不能使用 Junction 或 Symlink
- 不要缺失 `.origin` 校验文件（共 6 个）
- 中断当前会话的操作（停止 Claude、重启服务）统一放在最后执行

## 来源

基于 Claude Desktop 1.5354.0 版本的实战修复经验整理。
