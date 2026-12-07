# Changelog

## v7 — 2026-12-07

- **规范内核版本串与项目结构**
  - 统一 `CONFIG_LOCALVERSION="-Droidspaces-v7"`（由 CI 根据 `release_tag` 自动注入），`uname -r` 规范为 `4.14.355-openela-Droidspaces-v7`，构建者标识规范为 `lgpay@github-actions`。
  - 归档完整实机验证配置至 `configs/cepheus_droidspaces_defconfig`；文档统一收口至 `docs/`（`BUILD.md`、`CHANGELOG.md`、`PATCH_NOTES.md`）。
  - CI（`.github/workflows/build.yml`）新增 `clang r547379` 缓存、`publish_release` 开关、全量 Docker 符号门禁与零模块（`=m`）校验，并明确 KernelSU-Next 来源为 `sidex15/KernelSU-Next`（commit `00cb93e0` 真实 tag 为 `v3.2.0-legacy-susfs-v2`）。
- **补齐 48 项 Docker 内核内置配置（`=y`，0 外部模块）**
  - Blkio I/O 限速：`CONFIG_BLK_DEV_THROTTLING=y`（消除 `docker info` 的 4 条 `blkio throttle` 警告）。
  - OverlayFS 完善：`CONFIG_OVERLAY_FS_REDIRECT_DIR=y`、`CONFIG_OVERLAY_FS_INDEX=y`。
  - 完整 nftables：`CONFIG_NF_TABLES_{INET,IPV4,IPV6,BRIDGE}=y`、`CONFIG_NFT_{COMPAT,CT,NAT,MASQ,REDIR,COUNTER,LIMIT,REJECT,LOG,META,EXTHDR,HASH}=y` 等（原生支持 `iptables-nft` / `nft`）。
  - 高级容器网络：`CONFIG_NET_L3_MASTER_DEV=y`、`CONFIG_IPVLAN=y`、`CONFIG_VXLAN=y`、`CONFIG_VLAN_8021Q=y`、`CONFIG_BRIDGE_VLAN_FILTERING=y`、`CONFIG_NETFILTER_XT_TARGET_CHECKSUM=y`、`CONFIG_IP_VS=y`（含 TCP/UDP/RR/NFCT/`XT_MATCH_IPVS`）。
  - 扩展 cgroup：`CONFIG_NET_CLS_CGROUP=y`、`CONFIG_CGROUP_NET_CLASSID=y`、`CONFIG_CGROUP_PERF=y`。
- **实机验证**：小米 9（`cepheus`）+ crDroid 16.0 v12.14（2026-11-22）+ Droidspaces v7.3.0 + Docker 29.1.3 全部通过。

---

## v6 — 2026-10-22

- 新增 `patches/0001-fs-clamp-max_fd-in-close_range-backport.patch`（`fs/file.c::__range_close()` +5 行），修复容器内 glibc / systemd 调用 `close_range(3, ~0U)` 死循环的问题（详见 `docs/PATCH_NOTES.md`）。
- 补齐 GitHub Actions 自动构建、KernelSU 真实 git 检出与 `Image` 版本串回归门禁。
- 配置与 v5 保持一致；实机验证于 crDroid 16.0 v12.12（2026-09-12）+ Droidspaces v7.0.0。

---

## v5 — 2026-10-20

- 首个实机验证开机的 `cepheus` Droidspaces 内核（基于 `raystef66/kernel_xiaomi_cepheus` `16.0-ksun` @ `6ad047b7` + KernelSU-Next `v3.0.1-legacy-88-g00cb93e0` + SUSFS `v2.1.0`）。
- 开启全套容器 Namespaces、`CONFIG_CFS_BANDWIDTH`、`CONFIG_POSIX_MQUEUE`、`CONFIG_OVERLAY_FS`，关闭 `CONFIG_SCHED_WALT`，默认拥塞控制 BBR。
