# MagiskSSH-Passed

本版本基于上游 `d4rcm4rc/MagiskSSH` 提交
`7594c5fe6a96df6167c83763505c8d6d32fca9e5` 构建。

变更：

- root SSH 密码登录已启用。
- 无密码记录时的初始密码为 `password`。
- 增加 `sshpasswd` 用于 root 登录后的密码修改。
- 密码文件使用随机盐 PBKDF2-HMAC-SHA256，原子替换并设置为 0600。

安全提醒：安装后应立即执行 `sshpasswd` 修改默认密码，并仅在隔离内网使用。
