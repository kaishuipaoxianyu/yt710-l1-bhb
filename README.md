# yt710-l1-bhb · 倚天 710 侧信道原语复现（WFY）

> 维护者：WFY（GitHub [@kaishuipaoxianyu](https://github.com/kaishuipaoxianyu)） · 索引仓 submodule：[`illustager/yt710-sca-hub`](https://github.com/illustager/yt710-sca-hub)（登记为 `Spectre/yt710-l1-bhb`）
> 平台：Alibaba Yitian 710 / ARM **Neoverse-N2** / Ubuntu 26.04 / kernel 7.0.0-42 / **无 SMT** / `cntvct` 50 MHz（20 ns/tick）。

本仓库是 **WFY** 在倚天 710（N2）上的侧信道原语复现与测量工作，**按实验分目录**整理。

## 实验索引

| 实验 | 目录 | 主题 | 状态 |
|---|---|---|---|
| **L1-1** | [`L1-1-spectre-bhb/`](L1-1-spectre-bhb/) | Spectre-BHB 同进程原语（BHB 带偏间接分支 + L1D Flush+Reload） | ✅ 存在性 **success**；BHB 深度待 calib 裁决 |
| **L1-2** | [`L1-2-bhb-n2redesign/`](L1-2-bhb-n2redesign/) | BHB 原理代码与 N2 重设计 | 设计报告 |
| **L1-3** | [`L1-3-mdu/`](L1-3-mdu/) | MDU 可测量性与跨进程可观测性 | ✅ **定案**：可测（四核一致）+ 可跨进程（K=8 → 3.12% @ 78.9 kbps） |
| **L1-4** | [`L1-4-spectre-v4-ssb/`](L1-4-spectre-v4-ssb/) | Spectre-v4 / SSB 旧值瞬态泄漏（MDP 门控 + 缓解） | ✅ **定案**：稳定可复现（prime16≈28% / prime32≈51%，四核 1.09×）；`SSBS=0`/`DSB` 100% 阻断 |
| **L1-5** | [`L1-5-spectre-v1/`](L1-5-spectre-v1/) | Spectre-v1 / Bounds Check Bypass EL0 同进程原语 | ⚠️ **存在性成立但降级**：6-seed 中位 57.4%；`CSDB`/`DSB` 100% 阻断；bimodality / 16B 恢复 / 四核未达判据 |
| **L1-6** | [`L1-6-mds/`](L1-6-mds/) | MDS 对等核验（M1 CSV3 / M2 MSBDS / M3 MFBDS） | ⚠️ **条件性免疫**：M1/M2/M3 哨兵全 0 + 真故障 500/500 + sysfs Not affected；阳性铁闸 POS-SPEC 不稳定，未出 immune-verified |
| **B2** | [`B2-ssb-contract-mismatch/`](B2-ssb-contract-mismatch/) | 软硬安全契约失配：SSB 缓解（`PR_SPEC_FORCE_DISABLE`）可被 EL0 一条 `msr ssbs` 静默撤销 + 默认推测暴露面 + `FEAT_DIT` 不防 v4/v1/MDP | ✅ **S4 定稿**：222/222 进程默认脆弱；翻回跨 33–35 抢占持久、`/proc` 审计失明；真 CPython 3.14.4 内 16/16 恢复；**x86 无此失配** |

## 其它

| 目录 / 文件 | 说明 |
|---|---|
| [`crossref/`](crossref/) | 组内成员交叉验证参考（ZYW 的 `bhb_final` 单一仪器版，**非本仓原创**） |
| [`docs/environment.md`](docs/environment.md) | 目标机环境实测 + THR 稳健性（平台共享） |
| [`docs/服务器使用说明.md`](docs/服务器使用说明.md) | ★ N2 服务器操作规范（最高优先级） |
| [`docs/progress/`](docs/progress/) | 团队进度与结论（含 **zyw·wfy** 协作） |

## 统一口径（各实验共用）

删-fence / `cntvct_el0`(20 ns/tick) / `taskset -c 3` / governor=performance；L1-1 另有 THR=4、HISTORY_SIZE=256、train 32 饱和（见各实验目录与 `docs/environment.md`）。

> ⚠️ 仅用于授权的安全研究与复现，限本机同进程/同核自测。各实验的范围与边界以其目录内的结论卡为准。
