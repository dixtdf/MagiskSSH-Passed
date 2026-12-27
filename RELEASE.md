# MagiskSSH-Passed

本版本基于上游 `d4rcm4rc/MagiskSSH` 提交
`7594c5fe6a96df6167c83763505c8d6d32fca9e5` 构建。

变更：

- root SSH 密码登录已启用。
- 无密码记录时的初始密码为 `password`。
- 增加 `sshpasswd` 用于 root 登录后的密码修改。
- 密码文件使用随机盐 PBKDF2-HMAC-SHA256，原子替换并设置为 0600。
- 模块版本为 `v0.28-passed.2`（`versionCode=2802`），目标 API 23，覆盖同 ID 的旧版本。
- 兼容目标为已安装 Magisk 的 Xiaomi MiTV4A / Android 6.0.1 / `armeabi-v7a`。

安全提醒：安装后应立即执行 `sshpasswd` 修改默认密码，并仅在隔离内网使用。
如需恢复，先在 Magisk 中禁用模块；也可创建 `/data/adb/modules/ssh/disable` 后重启，
确认设备正常后再删除或移除模块。
