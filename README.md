# RTL9617C builder（PT1570-H10-CU 固件构建）

独立构建仓库：**只放定制件，不放 OpenWrt 源码**。源码在 Actions 里从自己的 fork
`hanley520/rtl9617c-immortalwrt` 现拉到 `openwrt/` 子目录，再用本仓库的文件单向覆盖。
这样上游随便更新、fork 随便 Sync，**本仓库永不产生同步冲突**。

## 文件清单

| 路径 | 作用 |
|---|---|
| `.github/workflows/build.yml` | 构建 workflow。已含三处关键改造：① clone 源码到 `openwrt/`；② 覆盖 config/feeds；③ apt 403 删微软源 + 打包路径 `bin/targets/rtl9617c generic` |
| `configs/pt1570_h10_cu.config` | 单板 defconfig（`rtl9617c/generic`，设备 `youhua_pt1570_h10_cu_2p5g`） |
| `feeds.conf.default` | feed 配置；`rtl9617c` 锁在 `^1633aeb8…` 修 submodule 构建失败，含上游新增的 `rtl9617c_toys` |

## 首次配置（一次性）

1. 本仓库 **Settings → Secrets and variables → Actions → New repository secret**：
   - 名字 `RTL9617C_APK_PRIVATE_KEY`
   - 值 = 本地 `rtl9617c-云构建/private-key.pem` 的**全文**（含 `-----BEGIN...END-----`）
   - ⚠️ 私钥绝不入库，只走 Secret
2. 确认 `.github/workflows/build.yml` 里 clone 的源码地址是自己的 fork（当前 `hanley520/rtl9617c-immortalwrt`）。

## 触发构建

Actions → **Build RTL9617C Firmware** → Run workflow → 填 tag（如 `v0.1`）→ 运行。
构建产物在本次 run 的 Artifacts 和对应 GitHub Release（`rtl9617c-pt1570_h10_cu.tar.zst` + `sha256sums`）。
`SOURCE.txt` 记录了源码来自 fork 的哪个 commit，方便复现。

## 与 fork 的关系（重要）

- **源码 fork** `hanley520/rtl9617c-immortalwrt`：保持跟随上游即可（网页 Sync fork，冲突就命令行 merge），
  **不要再往里塞 build.yml / config / 锁 sha 的 feeds**——那些已经搬到本仓库。
- **本仓库** `hanley520/rt9617c-builder`：只改这里的文件，每次构建覆盖到现拉的源码副本上。

## 已知坑（workflow 里已处理）

- 微软 apt 源 403 → `Free build space` 步删 4 个 `.list/.sources`
- `feeds update` submodule 失败 → feeds 锁 sha
- 打包找不到目录 → 打整个 `generic` subtarget 目录，不按设备名找子目录
- 空仓库 checkout 不到源码 → 第一步显式 `git clone` fork

## 相关文档

- `../README.md` — PT1570 目录总说明
- `../原厂备份与恢复手册.md` — 刷机前原厂数据留档
- `../../RTL9617C-Actions构建方案调研.md` — 云构建加速方案调研
