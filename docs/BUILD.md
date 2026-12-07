# 编译与验证指南

本文档记录 `cepheus-droidspaces-kernel` 的标准构建流程（CI 与本地）、版本串规则以及实测踩坑清单。

---

## 1. 推荐方式：GitHub Actions 云端一键编译

仓库内置 `.github/workflows/build.yml`，已固定全部变量（源码 commit、KernelSU-Next commit、AOSP Clang `r547379` 与缓存、`configs/cepheus_droidspaces_defconfig`、镜像后置校验门禁）：

```bash
# 仅编译测试并产出 Artifact（不发 Release）
gh workflow run build.yml --repo lgpay/cepheus-droidspaces-kernel \
  -f release_tag=v7 \
  -f publish_release=false

# 编译并发布正式 Release
gh workflow run build.yml --repo lgpay/cepheus-droidspaces-kernel \
  -f release_tag=v7 \
  -f release_title="v7 — cepheus Droidspaces kernel (crDroid 16)" \
  -f publish_release=true

# 查看运行状态与下载 Artifact
gh run list --repo lgpay/cepheus-droidspaces-kernel --limit 5
gh run download <RUN_ID> --repo lgpay/cepheus-droidspaces-kernel --name kernel-zip
```

CI 会自动：
1. 根据 `release_tag` 注入 `CONFIG_LOCALVERSION="-Droidspaces-<tag>"`，生成版本串 `4.14.355-openela-Droidspaces-<tag>`；
2. 用真实 git 检出 `sidex15/KernelSU-Next @ 00cb93e0`（带完整 tags 与历史）；
3. 运行 `scripts/apply-kernel-fixes.py` 打入 `close_range()` 修复；
4. 使用 `configs/cepheus_droidspaces_defconfig` 执行 `olddefconfig` 并做硬门禁检查（全部必需项 `=y`、零 `=m`、`CONFIG_SCHED_WALT` 关闭）；
5. 使用缓存的 AOSP Clang `r547379`（Clang 20.0.0）构建 `Image.gz-dtb`；
6. 解压 `Image.gz-dtb` 校验内核版本串、KernelSU 内嵌版本串、`extract-ikconfig` 关键符号以及 `fs/file.c` 补丁锚点；
7. 打包 `cepheus-crDroid-Droidspaces-<tag>.zip` 并输出 `SHA256SUMS` 与最终 `build-config.txt`。

---

## 2. 本地 Linux 复现构建

```bash
# 1) 拉取锁定基线源码
git clone --depth=1 --single-branch -b 16.0-ksun \
  https://github.com/raystef66/kernel_xiaomi_cepheus.git kernel
cd kernel
test "$(git rev-parse HEAD)" = "6ad047b70d809d7dee1fc090dbe2c252ff43b7eb"

# 2) 用真实 git 检出 KernelSU-Next（不要用 tarball，否则 Kbuild 无法通过 git 生成版本号）
rm -rf KernelSU-Next && mkdir -p KernelSU-Next
git -C KernelSU-Next init
git -C KernelSU-Next remote add origin https://github.com/sidex15/KernelSU-Next.git
git -C KernelSU-Next fetch --tags origin
git -C KernelSU-Next fetch origin 00cb93e0bc8bf3ca3680c7e8a3d7cf11d0b59071
git -C KernelSU-Next checkout 00cb93e0bc8bf3ca3680c7e8a3d7cf11d0b59071

# 3) 打入 close_range() 修复
python3 /path/to/cepheus-droidspaces-kernel/scripts/apply-kernel-fixes.py .

# 4) 复制配置（必须在 KernelSU-Next 就位之后再 olddefconfig）
mkdir -p out
cp /path/to/cepheus-droidspaces-kernel/configs/cepheus_droidspaces_defconfig out/.config
make ARCH=arm64 SUBARCH=arm64 O=out olddefconfig

# 5) 使用 AOSP Clang r547379 编译 Image.gz-dtb
export ARCH=arm64 SUBARCH=arm64
export PATH=/path/to/clang-r547379/bin:$PATH
export LLVM=1
export CROSS_COMPILE=aarch64-linux-gnu-
export CROSS_COMPILE_ARM32=arm-linux-gnueabi-
make -j"$(nproc)" O=out \
  CC=clang AR=llvm-ar LD=ld.lld NM=llvm-nm \
  OBJCOPY=llvm-objcopy OBJDUMP=llvm-objdump STRIP=llvm-strip \
  HOSTLOADLIBES_dtc=-lyaml \
  KBUILD_BUILD_USER=lgpay \
  KBUILD_BUILD_HOST=local \
  Image.gz-dtb
```

---

## 3. 刷机后验证清单

```bash
# 1) 核对内核版本串与 KSU
adb shell uname -r
# 期望: 4.14.355-openela-Droidspaces-v7
adb shell "su -c 'id'"

# 2) Droidspaces 环境自检
adb shell "su -c '/data/local/Droidspaces/bin/droidspaces check'"

# 3) 容器内验证 systemd + Docker（需确保容器启用 force_cgroupv1=1）
adb shell "su -c '/data/local/Droidspaces/bin/droidspaces --name=ubuntu run \"
  systemctl is-system-running
  docker info | grep -iE \"Storage Driver|Cgroup|WARNING|Kernel Version\"
  iptables-nft -L -n | head -n 5
  docker run --rm --device-read-bps /dev/null:10mb alpine echo blkio_ok
  docker network create -d ipvlan test-ipvlan && docker network rm test-ipvlan
\"'"
```

---

## 4. 关键踩坑清单

1. **KernelSU-Next 必须用真实 git 检出**：`kernel/Kbuild` 通过 `git rev-list --count HEAD` 和 `git describe --tags` 计算 `KSU_VERSION` / `KSU_VERSION_TAG`，tarball 会导致版本号退化或缺失。
2. **KernelSU-Next 必须与树内 SUSFS v2.1.0 配对**：
   - 官方主线 Release（`v3.4.2` 等）已删除 Non-GKI `MANUAL_HOOK`；
   - 官方 `v3.4.0-legacy` 不含 `CONFIG_KSU_SUSFS`；
   - `sidex15/KernelSU-Next` 2026-05 之后的新提交引用 `susfs_extra_works`，与树内 SUSFS v2.1.0 链接冲突。
3. **先放 `KernelSU-Next`，再跑 `olddefconfig`**：否则 `drivers/kernelsu/Kconfig` 被跳过，`CONFIG_KSU*` 会被静默删除。
4. **`drivers/kernelsu` 是软链接**：必须在 Linux 环境下克隆与编译，避免 Windows 无符号链接导致构建失败。
5. **Linux 4.14 的 `dtc` 链接变量是 `HOSTLOADLIBES_dtc=-lyaml`**（不是新版内核的 `HOSTLDLIBS_dtc`），若宿主装了 `libyaml-dev` 必须传它。
6. **不要强行开启 `LLVM_IAS=1`**：4.14 老树汇编与 Clang 集成汇编器存在兼容问题。
7. **禁止改动 `ak3/` 文件换行符**：`.gitattributes` 已标记 `ak3/** -text`，脚本/配置/补丁强制 LF。
8. **Docker 容器必须保持 `force_cgroupv1=1`**：4.14 缺少 Linux 4.15 引入的 `BPF_CGROUP_DEVICE`，走 cgroup v2 会导致 `runc` 无法创建容器。
