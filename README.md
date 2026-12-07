# cepheus Droidspaces Kernel (crDroid 16)

A Droidspaces- and Docker-ready Linux **4.14.355** kernel for the **Xiaomi Mi 9 (`cepheus`)** running **crDroid 16 (Android 16)**, packaged as an [AnyKernel3](https://github.com/osm0sis/AnyKernel3) flashable zip.

- **Kernel release string**: `4.14.355-openela-Droidspaces-v7`
- **Upstream source**: [`raystef66/kernel_xiaomi_cepheus`](https://github.com/raystef66/kernel_xiaomi_cepheus) (`16.0-ksun` @ `6ad047b7`, InfiniR `v2.02_A16_KSUN`)
- **Source diff**: 1 minimal 5-line fix (`fs/file.c::__range_close()` fd-table clamp for container `close_range(3, ~0U)` hangs — see [`docs/PATCH_NOTES.md`](docs/PATCH_NOTES.md))
- **Root & hiding**: [`sidex15/KernelSU-Next`](https://github.com/sidex15/KernelSU-Next) (`legacy-susfs-v2` @ `00cb93e0`, tag `v3.2.0-legacy-susfs-v2`) + [SUSFS](https://gitlab.com/simonpunk/susfs4ksu) `v2.1.0` (`MANUAL_HOOK`)
- **Latest validated stack**: Xiaomi Mi 9 (`cepheus`) + **crDroid 16.0 v12.14 (2026-11-22)** + **Droidspaces v7.3.0** + **Ubuntu 22.04.5 LTS** + **Docker 29.1.3**
- **Device scope**: **cepheus + crDroid 16 only.** Always back up your `boot` partition before flashing.

---

# 小米 9（cepheus）Droidspaces & Docker 内核 — crDroid 16

适用于 **小米 9（`cepheus`）+ crDroid 16（Android 16）** 的 Droidspaces / Docker 内核及可复现 CI 构建仓库，产物为 [AnyKernel3](https://github.com/osm0sis/AnyKernel3) 卡刷包（仅替换 `Image.gz-dtb`，保留原厂 ramdisk / dtb / cmdline）。

## 1. 版本与内核版本串规范

从 **v7** 起统一规范内核版本串，刷机后通过 `uname -r` 即可直接区分版本：

| 项目 | 规范值 |
|---|---|
| 内核版本串（`uname -r`） | `4.14.355-openela-Droidspaces-<tag>`（如 `4.14.355-openela-Droidspaces-v7`） |
| Recovery 横幅（`kernel.string`） | `cepheus Droidspaces <tag> (4.14.355-openela-Droidspaces-<tag>)` |
| 刷机包命名 | `cepheus-crDroid-Droidspaces-<tag>.zip` |
| 构建者标识 | `lgpay@github-actions`（AOSP Clang `r547379` / Clang 20.0.0） |

> 历史版本 `v5` / `v6` 共用旧版本串 `4.14.355-openela-Droidspaces`；完整演进见 [`docs/CHANGELOG.md`](docs/CHANGELOG.md)。

---

## 2. 源码血统（认版本号 355，不认组织名）

- **真实基线源码**：[`raystef66/kernel_xiaomi_cepheus`](https://github.com/raystef66/kernel_xiaomi_cepheus) 分支 `16.0-ksun`（commit `6ad047b70d809d7dee1fc090dbe2c252ff43b7eb`）。这是 crDroid 16 官方包（实测至 `v12.14-20261122`）内置的 InfiniR 内核（`v2.02_A16_KSUN`）的真实源码。
- ⚠️ **避坑提醒**：`crdroidandroid/android_kernel_xiaomi_sm8150`（`4.14.356`）是**另一棵树**，在其上编译的内核在本机无法开机（已实测）。判断血统以 **4.14.355** 为准。
- **源码补丁**：仅包含一处 5 行修复（[`patches/0001-fs-clamp-max_fd-in-close_range-backport.patch`](patches/0001-fs-clamp-max_fd-in-close_range-backport.patch)），在 `fs/file.c::__range_close()` 补回上游 Linux 5.9 的 `max_fd` 裁剪，修复 Ubuntu 容器内 glibc / systemd 调用 `close_range(3, ~0U)` 死循环的问题（完整定位过程见 [`docs/PATCH_NOTES.md`](docs/PATCH_NOTES.md)）。

---

## 3. KernelSU-Next 与 SUSFS 说明

- **集成方式**：`CONFIG_KSU_MANUAL_HOOK=y`（内置编入内核，零外部 `.ko` 模块）
- **实测版本（从 `Image` 提取）**：KernelSU-Next **`v3.2.0-legacy-susfs-v2`**（commit `00cb93e0`；此前 v5/v6 从上游仓拉 tag 时显示为 `v3.0.1-legacy-88-g00cb93e0`，实为同一 commit）+ SUSFS **`v2.1.0`**
- **仓库与锁定 Commit**：[`sidex15/KernelSU-Next`](https://github.com/sidex15/KernelSU-Next)（`legacy-susfs-v2` 分支 @ `00cb93e0bc8bf3ca3680c7e8a3d7cf11d0b59071`）
- **为什么锁定该 Commit 而不是官方最新 Release？**
  1. 官方主线 Release（`v3.0.0` ~ `v3.4.2`）已移除 Non-GKI `MANUAL_HOOK` 与 4.14 兼容层，仅面向 GKI 5.10+ / LKM。
  2. 官方 `*-legacy` tag（如 `v3.4.0-legacy`）虽支持 4.14，但不含 `CONFIG_KSU_SUSFS` 集成代码，无法对接基线树内深度集成的 SUSFS v2.1.0。
  3. `sidex15/KernelSU-Next` 的更新提交（2026-05 起，如 `d999a2af`）已改用新版 SUSFS 导出的 `susfs_extra_works` 符号，与基线树 `fs/susfs.c`（v2.1.0）存在链接 API 断层。
  4. **Manager 匹配提醒**：管理器 `versionCode` 须 `<=` 内核侧版本号（实测配合 KernelSU-Next Manager **v3.2.0** 正常）。

---

## 4. Droidspaces 与 Docker 内核支持项

统一配置文件归档在 [`configs/cepheus_droidspaces_defconfig`](configs/cepheus_droidspaces_defconfig)，全部驱动与网络特性均内置（`=y`），零外部模块（`=m` 为 0）：

- **基础容器能力**：PID / UTS / USER / IPC / NET / CGROUP Namespace、`CONFIG_CFS_BANDWIDTH`（`--cpus`）、`CONFIG_POSIX_MQUEUE`（无需 runc wrapper）、`CONFIG_OVERLAY_FS`、`CONFIG_SCHED_WALT` 关闭、TCP 默认 BBR。
- **v7 新增 Docker 完整度补齐（+48 项内置选项）**：
  - **Blkio 限速**：`CONFIG_BLK_DEV_THROTTLING=y`（彻底消除 `docker info` 的 4 条 `blkio throttle` 警告，支持 `--device-read-bps` / `--device-write-iops`）
  - **OverlayFS 完善**：`CONFIG_OVERLAY_FS_REDIRECT_DIR=y`、`CONFIG_OVERLAY_FS_INDEX=y`
  - **完整 nftables**：`CONFIG_NF_TABLES_{INET,IPV4,IPV6,BRIDGE}=y`、`CONFIG_NFT_{COMPAT,CT,NAT,MASQ,REDIR,COUNTER,LIMIT,REJECT,LOG,META,EXTHDR,HASH}=y` 等（原生支持 `iptables-nft` 与 `nft`）
  - **高级容器网络**：`CONFIG_NET_L3_MASTER_DEV=y`、`CONFIG_IPVLAN=y`、`CONFIG_VXLAN=y`、`CONFIG_VLAN_8021Q=y`、`CONFIG_BRIDGE_VLAN_FILTERING=y`、`CONFIG_NETFILTER_XT_TARGET_CHECKSUM=y`、`CONFIG_IP_VS=y`（含 TCP/UDP/RR/NFCT/`XT_MATCH_IPVS`）
  - **扩展 cgroup**：`CONFIG_NET_CLS_CGROUP=y`、`CONFIG_CGROUP_NET_CLASSID=y`、`CONFIG_CGROUP_PERF=y`

### ⚠️ Linux 4.14 + Android 宿主能力边界（实机必读）

以下三项属于 **Linux 4.14 内核 / Android 宿主挂载机制限制**，不是内核漏编配置：

1. **在 Ubuntu 容器内运行 Docker 必须开启 `--force-cgroupv1`（`force_cgroupv1=1`）**：
   - Linux 4.14 没有 `BPF_CGROUP_DEVICE`（4.15 才引入）。若以 cgroup v2 启动容器，`docker run` / `runc` 会报错：`bpf_prog_query(BPF_CGROUP_DEVICE) failed: invalid argument`。
   - 开启 `force_cgroupv1=1` 后，Docker 使用 `cgroupfs`（v1），容器创建、网络、OverlayFS、I/O 限速全部正常。
2. **`--memory` / Swap 限额与 `docker stats` 内存统计不可用**：
   - 虽然内核已开启 `CONFIG_MEMCG=y`、`CONFIG_MEMCG_SWAP=y`，但 crDroid 的 `/vendor/etc/cgroups.json` 将 `memory` 独占绑定到了宿主 cgroup v2，Linux 规定同一控制器无法同时挂入 v1；资源管控请使用 `--cpus`、`--pids-limit`、`--device-read-bps`。
3. **`--cpuset-cpus` 不可用**：
   - Android 挂载 `/dev/cpuset` 带有 `noprefix`（文件名为 `cpus` / `mems` 而非 `cpuset.cpus` / `cpuset.mems`），导致 `dockerd` 读取不到可用 CPU 列表。

---

## 5. 实机测试记录

### v7 — 2026-12-07（当前推荐）
- **环境**：小米 9（`cepheus`）+ **crDroid 16.0 v12.14（2026-11-22，安全补丁 2026-11-01）** + **Droidspaces v7.3.0** + Ubuntu 22.04.5 LTS + **Docker 29.1.3** + KernelSU-Next Manager 3.2.0
- ✅ 刷入一次开机，零 Oops / BUG，KernelSU-Next 正常（`uid=0 context=u:r:ksu:s0`）。
- ✅ `droidspaces check` 全部 `[MUST HAVE]` 与 `[OPTIONAL]`（含 v7.3.0 真实 seccomp filter 探测与 CPU pinning）全绿。
- ✅ Ubuntu 容器（`force_cgroupv1=1`）：`systemd` 状态 `running`、`0 failed units`。
- ✅ Docker 实测全通过：`docker info` 原有 4 条 `blkio throttle` 警告彻底消失；`--device-read-bps`、`iptables-nft -L -n`、`docker network create -d ipvlan`、`hello-world`、容器内 DNS/外网、`uptime-kuma` 3001 端口转发（本机与局域网访问）全部通过。

### v6 — 2026-10-22 / v5 — 2026-10-20
- 在 crDroid 16.0 v12.12（2026-09-12）+ Droidspaces v7.0.0 上完成首次开机与 `close_range()` 修复验证。

| 环境概览 | 运行要求检查 | 容器运行状态 |
| :---: | :---: | :---: |
| <img src="docs/img/droidspaces-home.png" width="290" alt="Droidspaces 主页：内核与运行环境"> | <img src="docs/img/droidspaces-requirements.png" width="290" alt="Droidspaces 运行要求检查全绿"> | <img src="docs/img/droidspaces-container.png" width="290" alt="ubuntu 容器信息"> |

---

## 6. 仓库目录结构

```text
.
├── .github/workflows/build.yml        # GitHub Actions 自动编译、校验门禁与 Release 打包
├── configs/
│   └── cepheus_droidspaces_defconfig  # 完整的 v7 实机验证内核配置（0 模块）
├── patches/
│   └── 0001-fs-clamp-max_fd-in-close_range-backport.patch
├── scripts/
│   └── apply-kernel-fixes.py          # 幂等补丁脚本（找不到锚点即报错中止）
├── ak3/                               # 实机验证的 AnyKernel3 刷机包骨架
└── docs/
    ├── BUILD.md                       # 编译复现、CI 触发与踩坑清单
    ├── CHANGELOG.md                   # v5 → v6 → v7 版本变更记录
    ├── PATCH_NOTES.md                 # close_range() 死循环完整证据链
    └── img/                           # 实机测试截图
```

---

## 7. 刷机与回滚

1. **先备份 `boot` 分区**（重要）：
   ```bash
   adb shell "su -c 'dd if=/dev/block/bootdevice/by-name/boot of=/data/local/tmp/boot-backup.img bs=4M'"
   adb pull /data/local/tmp/boot-backup.img .
   ```
2. **在 TWRP / OrangeFox 中刷入**：
   - 若 TWRP 无法解密 Android 16 的 `/data`（`/sdcard` 看不到明文文件），直接推到内存盘 `/tmp` 刷入即可（AnyKernel3 刷 `boot` 不依赖 `/data`）：
     ```bash
     adb push cepheus-crDroid-Droidspaces-v7.zip /tmp/
     adb shell twrp install /tmp/cepheus-crDroid-Droidspaces-v7.zip
     adb reboot
     ```
3. **验证**：
   ```bash
   adb shell uname -r
   # 预期: 4.14.355-openela-Droidspaces-v7
   ```
4. **回滚**：在 Fastboot 模式下刷回备份的 `boot` 即可：`fastboot flash boot boot-backup.img`。

---

## 8. 源码与许可（GPLv2）

本内核遵循 **GPLv2**。完整对应源码 = [`raystef66/kernel_xiaomi_cepheus`](https://github.com/raystef66/kernel_xiaomi_cepheus) @ `6ad047b7` + [`sidex15/KernelSU-Next`](https://github.com/sidex15/KernelSU-Next) @ `00cb93e0` + [`patches/0001-fs-clamp-max_fd-in-close_range-backport.patch`](patches/0001-fs-clamp-max_fd-in-close_range-backport.patch) + [`configs/cepheus_droidspaces_defconfig`](configs/cepheus_droidspaces_defconfig)，可通过本仓库 CI 一键复现构建（详见 [`docs/BUILD.md`](docs/BUILD.md)）。

## 致谢

- **[raystef66](https://github.com/raystef66)** — InfiniR 内核与 crDroid cepheus 维护者
- **[KernelSU-Next](https://github.com/KernelSU-Next/KernelSU-Next)** & **[sidex15](https://github.com/sidex15/KernelSU-Next)** — 内核级 Root 与 Non-GKI SUSFS 集成
- **[SUSFS](https://gitlab.com/simonpunk/susfs4ksu)** — 隐藏与补丁框架
- **[Droidspaces](https://github.com/ravindu644/Droidspaces-OSS)** — Android 原生容器运行时
- **[crDroid](https://github.com/crdroidandroid)** — ROM 维护
- **[AnyKernel3](https://github.com/osm0sis/AnyKernel3)**（[osm0sis](https://github.com/osm0sis)）— 刷机包格式
