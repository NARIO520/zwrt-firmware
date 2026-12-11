# zwrt-firmware

统一编译 [fxfall/ZWRT](https://github.com/fxfall/ZWRT) 的 **STAR SG350H**、**ZTE ZXHN F7005MV3** 与 **ZTE ZXHN G7615AV5** 固件。

**纯上游编译**：默认克隆上游 **`next` 分支（ZWRT Next v3.0）**，不打补丁、不注入 `files/`、不改任何源码；仅按需固定 `feeds.conf.default` 里的 `fxfall/luci` commit，并把上游分支与两个 commit 写入构建信息。

> **分支说明**：上游默认分支已由 `master` 改为 `next`。`next` 是 v3.0 架构重构测试分支（ZFP 微码重规划、`zte-core` 拆 7 包），`master` 为稳定版且现已冻结。本仓库默认编 `next`；如需稳定版可在 Run workflow 时把 `upstream_ref` 填 `master`。

## 支持的机型

| 机型 | Target | Profile | 闪存 / 分区 | 内核槽上限 |
|---|---|---|---|---|
| STAR SG350H（含 SG351 / SG350 v1.1） | `zte / zx279133` | `star_sg350h` | `zxboot` 32 MiB 纯 FIT + 共享 UBI | 32256 KB |
| ZTE ZXHN F7005MV3 | `zte / zx279133` | `zte_f7005mv3` | 256 MiB SPI-NAND：16 MiB kernel + 233 MiB 共享 UBI | 16384 KB |
| ZTE ZXHN G7615AV5（FTTR 主网关，HW V2.0） | `zte / zx279133` | `zte_g7615av5` | 256 MiB SPI-NAND：16 MiB kernel @ `0x01700000` + 217 MiB 共享 UBI；原生 MT7916 Wi-Fi 6 | 16384 KB |

> **G7615AV5 刷机注意**：kernel 起点 `0x01700000`，前 23 MiB 为只读原厂分区（含 `wlan` 校准），**切勿套用 F7005MV3 的 `0x00700000` 偏移**。详见上游 [ttl-flash-g7615av5.md](https://github.com/fxfall/ZWRT/blob/next/docs/ttl-flash-g7615av5.md)。

## 工作流

| 文件 | 作用 |
|---|---|
| `.github/workflows/build-firmware.yml` | 一次触发，用 matrix 并行构建 **3 机型 × 2 变体 = 6 个 build job**，再由 1 个 publish job 把 6 套固件合并发布到同一个 Release |
| `.github/workflows/backfill-release.yml` | 构建成功但发布失败时，从指定 run id 的 6 个 artifact 合并补发 1 个 Release（带来源校验） |

**发布结构**：**所有机型 × 变体合进 1 个 Release**，资产加 `sg350h-` / `f7005mv3-` / `g7615av5-` 与 `default-` / `full-` 前缀区分（如 `g7615av5-full-...bin`），一次触发只产出 **1 个 Release**。编译仍是 6 job 并行，不增加总时长。

两个变体：

- **default**：上游默认配置，仅指定 target/device + initramfs。
- **full**：额外编入 6 个插件（8 个 manifest 包）——`luci-app-zte-iptv`（含 `zte-iptv-omcproxy`、`zte-iptv-msd`）、`luci-app-prism`、`luci-app-flowproxy`、`dae`、`mcfast`、`luci-app-lumen`；启用宿主 LLVM/BPF 工具链与内核 `CONFIG_DEBUG_INFO_BTF`。

## 相对旧仓库的改进

1. **6 插件数量在文档与代码中一致**（旧 README 写成了 5 个）。
2. **BTF 校验是硬失败**：full 版内核 BTF 未生效时直接中止，不再发出 dae 不可用的固件。
3. **feed pin 可追溯**：`luci_ref` 可手动固定；构建信息里记录 ZWRT SHA 与 luci SHA，避免 tag 相同但内容不同。
4. **镜像大小红线**：发布前核对 sysupgrade 内 kernel 体积是否超过机型分区上限，超限即失败。
5. **复用 tag 时同步更新 Release notes**（旧流程只 `--clobber` 资产，说明里留着旧 SHA）。
6. **补发 Release 有来源校验**：只接受 `completed success` 的 run，且只挑 `zwrt-*` artifact 中的固件文件，不会把失败日志发出去。
7. **ccache 缓存**：启用 `CONFIG_CCACHE=y` 并缓存 `~/.cache/ccache`，重复构建更快。
8. **单一工作流源**：机型与变体走 matrix，改一次全部生效。
9. **Release 自动回收**：每次发布后合并版 tag 只保留最新 3 个 Release，历史遗留的机型级 / 变体级 tag（如 `zwrt-SG350H-full-...`）全部回收，更旧的连 tag 一起删除，避免无限膨胀。
10. **全部合并发布**：3 机型 × 2 变体共 6 套固件合进同一个 Release（资产加机型+变体前缀区分），一次触发只产出 1 个 Release。

## 触发方式

- **Actions → Build ZWRT firmware → Run workflow**
- 可选输入：
  - `upstream_ref`：上游 ZWRT 分支，默认 `next`（v3.0）；填 `master` 可编稳定版。
  - `tag_prefix`：Release tag 前缀，留空为 `zwrt`。
  - `luci_ref`：固定 `fxfall/luci` 的 commit SHA；留空则用 `feeds.conf.default` 中的 pin（建议正式发布时填固定值）。
- `push` 到 `main` 也会触发，但 `**.md` 与 `.github/**` 的改动不会触发构建。

## 产物

一个 Release 内含 6 套固件（资产带 `sg350h-` / `f7005mv3-` / `g7615av5-` 与 `default-` / `full-` 前缀），并同步上传 Actions artifact（保留 30 天）：

- `*initramfs.itb` — TTL / TFTP 内存引导
- `*squashfs-sysupgrade.bin` — 正式升级包
- `*.manifest`、`profiles.json`、`sha256sums`
- `build-info.txt` — 上游分支与 SHA、luci SHA、机型、变体、内核槽上限、run 链接

Release tag 格式（合并版，不区分机型 / 变体）：`<前缀>-<日期>-<上游sha>`，例如 `zwrt-20261211-a7bdd85`。

**保留策略**：每次发布后只保留最新 3 个合并版 Release，历史遗留的机型级 / 变体级 tag 一并回收。旧 Release 删除不影响 Actions artifact（保留 30 天）。

## 刷机提示

本仓库只负责编译，不保证刷机安全。TTL 串口必须使用 3.3V、仅接 TX/RX/GND，禁止擦写 `boot` / `others` / `parameter tags` / `wlan` / `usercfg` / BBT 等只读与校准分区；首次先 TFTP 引导 `initramfs.itb` 备份，再刷 `sysupgrade.bin`。

- SG350H / F7005MV3：详见上游 [docs/README.md](https://github.com/fxfall/ZWRT/blob/next/docs/README.md)。
- G7615AV5：务必单独阅读 [ttl-flash-g7615av5.md](https://github.com/fxfall/ZWRT/blob/next/docs/ttl-flash-g7615av5.md)；kernel 在 `0x01700000`，首次需先内存引导备份，最后在 U-Boot 改 `mtdparts`/`bootcmd` 并 `saveenv`。
