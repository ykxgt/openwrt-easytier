# OpenWrt EasyTier (easytier-next + luci-app-easytier-next)

从 [0x5826/openwrt-packages-extras](https://github.com/0x5826/openwrt-packages-extras) 裁剪而来的独立仓库，只保留 EasyTier 相关的两个软件包，并内置了参考 [0x5826/openwrt-packages-extras-builder](https://github.com/0x5826/openwrt-packages-extras-builder) 实现的 GitHub Actions 自动编译发布流水线。

## 仓库内容

| 路径 | 说明 |
| :--- | :--- |
| `easytier-next/` | EasyTier 后端程序包（预编译二进制 `easytier-core` / `easytier-cli` / 可选 `easytier-web`） |
| `luci-app-easytier-next/` | LuCI2 管理界面（状态总览、节点信息、拓扑图、TOML 在线编辑、日志、i18n） |
| `version.mk` | EasyTier 上游版本号的唯一入口（当前 `2.7.2`） |
| `.github/workflows/build.yml` | 自动编译并发布 APK / OPKG 包的 GitHub Actions 工作流 |

## 作为 Feed 源使用（源码编译）

在 OpenWrt / ImmortalWrt 源码根目录编辑 `feeds.conf.default`，加入：

```bash
src-git easytier https://github.com/ykxgt/openwrt-easytier.git
```

然后更新并安装：

```bash
./scripts/feeds update easytier
./scripts/feeds install -a -p easytier
make menuconfig
```

- LuCI 界面：`LuCI -> 3. Applications -> luci-app-easytier-next`
- 后端程序：`Network -> VPN -> easytier-next`
- 简体中文语言包 `luci-i18n-easytier-next-zh-cn` 会随 LuCI 包自动生成并选中。

适用于 OpenWrt 23.05+ / 24.x / 25.x（`fw4` / `nftables` + `ucode` rpcd 后端）。

## 使用自动发布的预编译包

工作流会维护两个滚动 Release（每次成功构建后整体覆盖）：

| Release 标签 | 包格式 | 目标架构 |
| :--- | :--- | :--- |
| `latest-apk` | `.apk`（OpenWrt 25.12+） | `x86_64` / `aarch64_generic` / `aarch64_cortex-a53` / `noarch` |
| `latest-opkg` | `.ipk`（OPKG） | 同上 |

每个 Release 中包含：

- 各架构的单包文件（`.apk` 会带架构后缀，如 `luci-app-easytier-next_..._x86_64.apk`）
- 分架构压缩包 `openwrt-<版本>-easytier-<apk|ipk>-<架构>.tar.gz` 与 `...-noarch.tar.gz`
- `SHA256SUMS.txt`

路由器上直接安装示例（按实际架构与版本替换文件名）：

```bash
# APK 系统：下载同一架构的 tar.gz 与 noarch 包后解压安装（文件名以 Release 页面实际为准）
wget https://github.com/ykxgt/openwrt-easytier/releases/download/latest-apk/openwrt-25.12-easytier-apk-x86_64.tar.gz
wget https://github.com/ykxgt/openwrt-easytier/releases/download/latest-apk/openwrt-25.12-easytier-apk-noarch.tar.gz
mkdir -p et_apk && tar -xzf openwrt-25.12-easytier-apk-x86_64.tar.gz -C et_apk \
  && tar -xzf openwrt-25.12-easytier-apk-noarch.tar.gz -C et_apk
apk add --allow-untrusted et_apk/*.apk

# OPKG 系统
opkg install easytier-next_*.ipk luci-app-easytier-next_*.ipk luci-i18n-easytier-next-zh-cn_*.ipk
```

> 建议优先使用对应架构的 `tar.gz` 总包整包解压安装，避免遗漏依赖或语言包。

## 自动编译发布流程

工作流 `.github/workflows/build.yml` 的触发方式：

- **推送触发**：`main` 分支上改动 `easytier-next/`、`luci-app-easytier-next/`、`version.mk` 或工作流本身时自动触发。
- **定时检测**：每日 UTC 02:00 检查 `main` 最新提交，与 Release 标题中的 commit 不一致时自动构建。
- **手动触发**：在 Actions 页面执行 `Build EasyTier OpenWrt Packages (.apk & .ipk)`，可填写 `openwrt_25_ver` 覆盖 OpenWrt 25.x 版本号（默认 `25.12.6`）。

构建矩阵（6 个任务）：`apk` 与 `ipk` 两种包格式 × `x86_64` / `aarch64_generic` / `aarch64_cortex-a53` 三个架构。流程为：下载官方 OpenWrt SDK → 添加本仓库为 feed → 仅选中 EasyTier 相关包与中文语言包 → 编译 → 按架构收集产物并打包 → 生成 `SHA256SUMS.txt` 并覆盖发布 `latest-apk` / `latest-opkg`。

### 升级 EasyTier 版本

只需修改根目录 `version.mk` 中的 `EASYTIER_VERSION`，提交并推送到 `main`，即可自动触发编译发布；`easytier-next/Makefile` 会优先读取该文件，未找到时回退到内置默认版本。

### 首次推送前检查

仓库 `Settings -> Actions -> General -> Workflow permissions` 需允许 `Read and write permissions`（工作流已声明 `permissions: contents: write`，若组织策略限制导致创建 Release 403，请在此处放开）。

## 相对上游的改动

- 仓库裁剪：仅保留 `easytier-next`、`luci-app-easytier-next` 两个包及 `version.mk`。
- LuCI 界面：状态总览的 Core Service Status 新增 **启动 / 停止** 按钮（此前仅运行中可重启，停止后无法直接在界面启动），并补充对应简繁中文 i18n 文案。
- 自动化：新增 `.github/workflows/build.yml`，仅针对本仓库构建与发布 `latest-apk` / `latest-opkg`。
- 版本管理：新增根目录 `version.mk` 统一管理 EasyTier 上游版本号。

## 致谢

- 软件包原始实现：[0x5826/openwrt-packages-extras](https://github.com/0x5826/openwrt-packages-extras)（原作者 Dante / 0x5826）
- 自动构建流程参考：[0x5826/openwrt-packages-extras-builder](https://github.com/0x5826/openwrt-packages-extras-builder)
- EasyTier 上游：[EasyTier/EasyTier](https://github.com/EasyTier/EasyTier)

本仓库为个人学习与自用目的的分支修改，原软件包及相关资源的版权归原作者所有。
