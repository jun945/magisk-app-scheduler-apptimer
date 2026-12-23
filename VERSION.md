# AppTimer LSPosed — 版本记录

本仓库是 [alearners/magisk-app-scheduler](https://gitcode.com/alearners/magisk-app-scheduler) 的公开克隆与本地构建产物归档，用于保存已编译 APK、构建方法与实际安装版本。

## 版本表

| 版本 | versionCode | 来源 | 产物 | 签名 | 状态 |
| --- | --- | --- | --- | --- | --- |
| v0.0.001 | 1 | 上游 GitHub Release `lsposed-v0.0.001` | `release/apptimer-lsposed-v0.0.001.apk` | 发布密钥（CI） | 归档 |
| **v0.0.004** | **4** | 上游 `lsposed` 分支源码本地编译 | `release/apptimer-lsposed-v0.0.004.apk` | Android Debug（CI 未注入发布 keystore 时同样使用 debug 签名） | **本机已安装并启用** |

上游目前（2026-12-24）在 GitHub Releases 只发布了 `lsposed-v0.0.001`，`lsposed` 分支源码已到 `0.0.004`（R8 压缩版，体积 9.85MB → 2.79MB），因此本仓库按分支源码补出可直接安装的 0.0.004 APK。

## v0.0.004 构建记录

- 构建日期：2026-12-24
- 上游提交：`lsposed` 分支 `fd2f34059cd340804808d16953eedb115e33d936`（`lsposed/app/build.gradle`: versionName 0.0.004 / versionCode 4）
- 构建环境：JDK 17、Gradle 8.7、Android SDK platform 34 / build-tools 34.0.0
- 命令：`gradle -p lsposed :app:assembleRelease --no-daemon`
- APK 校验：
  - 包名 `com.appscheduler.lsposed`，minSdk 26，targetSdk 34
  - `assets/xposed_init` = `com.appscheduler.lsposed.XposedEntry`
  - `classes.dex` 包含入口类
  - APK Signature Scheme v2 已验证
  - SHA-256 `800cd8c81e868c5898c062dd1919a681c86df478d62c039cd22b98b7e82b589f`
- 本机安装结果：KernelSU + Zygisk Next 1.5.3 + LSPosed 2.2.3 (7982, API 102)，模块已启用，作用域勾选 `com.android.systemui`（系统界面）。

## 构建环境补充说明（arm64 宿主机）

AGP 8.5.2 从 Maven 拉的 `aapt2-8.5.2-11315950-linux.jar` 内是 x86_64 ELF，在 aarch64 上直接运行会报 `Exec format error`。本机用 `qemu-user-static` + `libc6-amd64-cross` + `libgcc-s1-amd64-cross` 包装该二进制后正常完成构建；此改动只作用于构建缓存，未改动上游源码。

## 使用须知

- 模块为 LSPosed 版，需要 root + LSPosed/Zygisk，作用域必须勾选「系统界面」并重启 SystemUI。
- 会替你解锁手机、强停并启动 App、可选无操作自动锁屏，配置含明文锁屏密码，请自行评估风险。
- 兼容性、行为与免责声明同上游 GPL-3.0 项目，完整条款见 `LICENSE`。
