# LKM4YAAP

基于 GitHub Actions 的自动化构建工作流，专为 **OnePlus 12（SM8650 / pineapple）YAAP 官方原版内核（`seventeen` 分支）** 编译对齐内核符号表的 KernelSU 可加载内核模块（LKM，`.ko`）。

无需替换手机里的 YAAP 原版内核，也不必在本地搭建 Android 内核编译环境；只需将编出的单个 `.ko` 模块注入 `init_boot.img`，即可在保留 YAAP 全部内核特性的同时启用 KernelSU LKM 模式。

## 核心特性

* **直连官方上游源码**：直接拉取 YAAP 官方 [kernel_oneplus_sm8650](https://github.com/yaap/kernel_oneplus_sm8650) 与 [kernel_oneplus_sm8650-modules](https://github.com/yaap/kernel_oneplus_sm8650-modules)（`seventeen` 分支），并使用 Google AOSP 官方预编译的 [clang-r596125](https://android.googlesource.com/platform/prebuilts/clang/host/linux-x86/+/refs/heads/mirror-goog-main-llvm-toolchain-source/clang-r596125/)，不依赖任何第三方转存链接。
* **每日自动追更，无变更跳过**：每天北京时间 04:00（UTC 20:00）定时比对 YAAP 内核、模块及 5 个 KernelSU 上游仓库的最新 12 位 Commit SHA 与上次 Release 记录；任意上游有新提交即自动编译并发布，无变动则在几秒内退出。
* **双层缓存提速**：使用 `actions/cache@v5` 缓存 AOSP `clang-r596125` 工具链与 `ccache`（3 GB 压缩缓存），YAAP 内核小幅更新或仅 KernelSU 上游更新时可大幅缩短编译时间。
* **严格符号与兼容性校验**：
  * 保留 YAAP 默认的 `CONFIG_MODULE_SIG_PROTECT=y` 与 `CONFIG_MODVERSIONS=y`，通过修补 `modpost` 构造空 `__versions` 段，满足 YAAP 模块加载器格式校验并交由 `ksud` 通过 `/proc/kallsyms` 动态完成符号重定位。
  * 发布前自动校验 AArch64 架构、`vermagic`、`modversions` 标志，并使用 `check_symbol` 逐一确认 `.ko` 的所有未定义导入符号均存在于编译出的 YAAP `vmlinux` 中，随后剥离调试符号并生成 `SHA256SUMS` 与 `manifest.json`。

## 构建产物一览

工作流采用单次共享内核准备 + 多矩阵并行构建（关闭 `fail-fast`，单分支失败不影响其他分支发布），覆盖以下 5 个分支：

| 产物文件名 | 上游仓库 | 跟踪分支 | 针对 YAAP 原版内核的构建说明 |
| :--- | :--- | :--- | :--- |
| `kernelsu.ko` | [tiann/KernelSU](https://github.com/tiann/KernelSU) | `main` | 官方基准 LKM 实现，推荐追求高稳定性用户首选 |
| `kernelsu_next.ko` | [KernelSU-Next/KernelSU-Next](https://github.com/KernelSU-Next/KernelSU-Next) | `dev` | 紧跟上游，适配 KernelSU-Next 管理器生态 |
| `bakasu.ko` | [Baka-SU/BakaSU](https://github.com/Baka-SU/BakaSU) | `main` | 启用 Tracepoint Hook 与多管理器支持，关闭 Manual Hook 与 SUSFS（YAAP 未合入 SUSFS 内核补丁） |
| `kowx712.ko` | [KOWX712/KernelSU](https://github.com/KOWX712/KernelSU) | `master` | 适配 KowSU 生态，构建前自动校验 `KPROBES`、`EXT4_FS` 与 `HAVE_SYSCALL_TRACEPOINTS` |
| `sukisu.ko` | [SukiSU-Nova/SukiSU-Nova](https://github.com/SukiSU-Nova/SukiSU-Nova) | `main` | SukiSU 官方继任仓库，面向原版 YAAP LKM 模式关闭 `CONFIG_KSU_SUSFS` 与 `CONFIG_KPM` |

## 使用方法

### 1. Fork 并启用 GitHub Actions

1. Fork 本仓库到你的 GitHub 账号，并进入 **Actions** 页面启用工作流。
2. 打开仓库 **Settings → Actions → General → Workflow permissions**，勾选 **Read and write permissions** 并保存（用于自动创建 GitHub Release）。

### 2. 手动触发或等待定时构建

* **手动触发**：进入 **Actions → Build YAAP KernelSU LKM → Run workflow**，保持默认参数即可直接启动（手动触发会跳过上游变更比对强制构建）：
  * `release_tag`：Release 标签名，默认 `auto`（格式为 `UTC日期-运行序号`）。
  * `publish_release`：是否自动发布到 GitHub Releases，默认 `true`。
  * `module_sig_protect`：是否保留 `CONFIG_MODULE_SIG_PROTECT=y`，默认 `y`（与 YAAP 原版内核一致，请勿随意改为 `n`）。
* **定时构建**：推送到默认分支（`main`）后，每天北京时间 04:00 自动检测上游更新并按需构建。

### 3. 下载并修补 `init_boot.img`

1. 在仓库 **Releases** 页面（或当次运行的 **Artifacts** 中）下载**你需要的唯一一个 `.ko` 文件**，并核对 Release 说明里的内核版本（`Kernel release`）和 YAAP 内核 Commit 是否与手机当前系统一致。
2. 提取当前 YAAP ROM 对应的原版 `init_boot.img` 并做好本地备份。
3. 使用与所选 `.ko` 分支完全匹配的 KernelSU 管理器（或 `ksupatcher`）将 `.ko` 注入 `init_boot.img`，再通过 Fastboot 刷入修补后的镜像。

## 注意事项与免责声明

* **严格绑定内核版本，非通用 GKI 模块**：产物仅适用于源码版本、`.config`、符号表与编译器系列一致的 YAAP 官方内核；ROM 随 OTA 升级内核后，请使用对应的新构建重新修补 `init_boot.img`。
* **单分支互斥**：切勿在同一个 `init_boot.img` 中同时注入多个分支的 `.ko` 模块，且手机端安装的管理器 App 必须与所刷 `.ko` 分支完全匹配。
* **安全恢复**：务必保留当前系统版本的原版 `init_boot.img`；若出现加载异常或无法开机，通过 Fastboot 刷回原版 `init_boot.img` 即可无损恢复。
* **GitHub 定时任务休眠**：若仓库连续 60 天没有任何提交活动，GitHub 会自动暂停 `schedule` 定时任务，届时在 Actions 页面重新点击启用即可。

## 致谢

* 工作流架构与 `modpost` 空 `__versions` 适配方案源自 [AkiHaza/LKM4YAAP](https://www.google.com/search?q=https://github.com/AkiHaza/LKM4YAAP)。
* 感谢 [YAAP](https://github.com/yaap) 及各 KernelSU 分支维护者。
