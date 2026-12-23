# AppTimer LSPosed（公开克隆 + 已编译 APK 归档）

这是 [alearners/magisk-app-scheduler](https://gitcode.com/alearners/magisk-app-scheduler) 的一份公开克隆副本，保留上游 `lsposed` 分支完整源码，并附带已编译好的 APK 与版本/构建记录。

- 源码：与上游 `lsposed` 分支一致（仅新增本文件、`VERSION.md`、`release/`）
- 已编译 APK：`release/apptimer-lsposed-v0.0.004.apk`（推荐，源码 0.0.004 本地编译）、`release/apptimer-lsposed-v0.0.001.apk`（上游 Release 归档）
- 校验值：`release/SHA256SUMS.txt`
- 版本与构建细节：`VERSION.md`
- 使用说明：见上游 `README.md` 与 `lsposed/README.md`

安装：设备需 root + LSPosed，安装 APK 后在 LSPosed 中启用模块并勾选作用域「系统界面 `com.android.systemui`」，重启系统界面，再打开 App 配置计划。

## 与上游的差异

1. 新增 `release/` 存放已编译 APK 与 SHA256 校验文件；新增 `VERSION.md` 记录版本与构建环境。
2. `.github/workflows/build.yml` 与 `build-lsposed-apk.yml` 的触发器改为仅 `workflow_dispatch`，避免 fork 的 push/tag 自动跑 CI 覆盖本仓库已发布的 Release 产物。
3. 上游源码本身未做功能改动。
