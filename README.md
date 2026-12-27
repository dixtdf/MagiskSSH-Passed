# MagiskSSH-Passed

这是一个只保存本项目变更的 MagiskSSH 补丁仓库，不复制或直接维护上游源码。

GitHub Actions 会在构建时固定检出上游 `d4rcm4rc/MagiskSSH` 的提交
`7594c5fe6a96df6167c83763505c8d6d32fca9e5`，先应用模块文件补丁，再让上游
构建流程下载并准备 OpenSSH 10.5p1，最后应用 OpenSSH 源码补丁并构建 ZIP。

## 本项目的功能变更

- 允许 `root` 通过 SSH 密码登录。
- 首次安装、且尚未设置密码时，默认密码是 `password`。
- 密码认证仅允许 root；`shell` 用户仍可按上游配置使用公钥登录。
- 密码不以明文保存，存储为 `/data/ssh/root/password` 中的随机盐
  PBKDF2-HMAC-SHA256 记录。
- root 登录后运行 `sshpasswd`，交互式输入两次新密码即可修改密码；新密码至少 8 个字符。
- 新增的 `sshpasswd` 通过模块 `/system/bin` 入口提供，并且只允许 root 执行。

## 兼容性与恢复

- 目标设备：Xiaomi MiTV4A，Android 6.0.1，`armeabi-v7a`，已安装 Magisk。
- ZIP 同时包含 `arm`、`arm64`、`x86` 和 `x86_64` 架构；电视使用 `arm` 架构。
- 模块 ID 仍为 `ssh`，版本号为 `v0.28-passed.2`、`versionCode=2802`，用于覆盖同 ID 的旧安装。
- 本模块不要和提供同一 SSH 服务/端口的旧 `c-module` 并存；升级前先停止或卸载旧模块。
- 如果启动后异常，先在 Magisk 中禁用/移除本模块。能用 root ADB 时也可以执行
  `adb shell su -c 'touch /data/adb/modules/ssh/disable'` 后重启；需要永久移除时将
  `disable` 换成 `remove`。模块被禁用后，原有 `/data/ssh` 数据是否保留由卸载脚本的
  `KEEP_ON_UNINSTALL` 文件决定。

首次登录后应立即修改默认密码：

```sh
ssh root@<device-ip>
sshpasswd
```

默认密码 `password` 仅用于首次进入。请勿把该模块暴露到公网或不可信 Wi-Fi；密码 SSH 会扩大攻击面，且 root 登录拥有完整设备权限。

## 构建和发布

本仓库不包含上游源码，也不在本地复制上游源码进行提交。构建和发布完全由
`.github/workflows/build.yml` 完成：

- Pull Request 和手动运行：构建、应用补丁、检查 ZIP 内容并上传 Actions artifact。
- 推送 `v*` 标签：在上述检查通过后创建 GitHub Release，并上传 Magisk ZIP。

上游版本、补丁顺序和 NDK 版本都写在工作流中。补丁无法应用时工作流会失败，不会静默构建未修改的上游版本。
