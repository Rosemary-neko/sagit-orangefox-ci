# OrangeFox for sagit（Android 16/17 / Linux 4.19）

给小米 6（sagit）构建 OrangeFox Recovery（fox_12.1 / OrangeFox R12.0），
复用 [sagit-twrp-ci](https://github.com/lszaimama-cell/sagit-twrp-ci) 的 4.19.325
内核、Android 16/17 动态 fstab 和解密补丁。

## 与 TWRP/PBRP 版的区别

- 主题、LOGO、配色全部使用 OrangeFox 自带资源，不替换
- 启动页保留 OrangeFox 自带 LOGO 与布局，仅在底部补一行 `by Rosemary`
- 署名：`OF_MAINTAINER := Rosemary`、`TW_DEVICE_VERSION := Rosemary`、
  `FOX_BUILD_TYPE := Rosemary`，构建产物名 `OrangeFox-R12.0-Rosemary-sagit.img`
- 设备树保持 `twrp_sagit-eng`（OrangeFox 从 `TARGET_PRODUCT=twrp_sagit` 取 `sagit`）

## 补丁

官方 OrangeFox 补丁（`of-patches/patch-*fox_12.1.diff`）：

- `patch-manifest-fox_12.1.diff`
- `patch-system-fox_12.1.diff`
- `patch-vendor-twrp-fox_12.1.diff`

设备/解密补丁：

- `0001-vold-fix-default-password-and-spblob-padding.patch`
- `0005-vold-reinstall-fscrypt-keys-idempotently.patch`
- `0004-of-vold-wal-copy.patch`：keystore SQLite WAL/SHM/journal 一并复制，
  并在 PIN 解密前刷新
- `0009-of-vold-cache-systemwide-keys.patch`：缓存系统级密钥，/data remount 后可重装
- `0003-recovery-reload-fscrypt-keys-on-data-mount.patch`
- `0001-of-partitionmanager-reinit-fscrypt-keys.patch`：Decrypt_Device 重新 Decrypt_DE
- `0002-of-twrp-dynamic-fstab-a16-a17.patch`：Android 16/17 动态 fstab；A16 时同时替换
  `/etc/recovery.fstab`（vold 的 `fs_mgr::ReadDefaultFstab()` 读这个文件）
- `0007-of-splash-by-rosemary.patch`：启动页底部加 `by Rosemary`

OrangeFox 自带的	data backup size 优化、硬件按键导航和截图快捷键保持原样。

## 构建

Actions → `Build OrangeFox for sagit (Android 16/17 / Linux 4.19)` → Run workflow。
产物 artifact：`orangefox-sagit-android16-17-4.19`。

## 已知限制

- 尚未在真机测试 OrangeFox 版本；TWRP 版的 PIN 解密已实测
- 非官方 OrangeFox 构建，仅供测试
