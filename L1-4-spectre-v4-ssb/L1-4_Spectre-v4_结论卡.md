# L1-4 · Spectre-v4 / SSB 结论卡（Yitian 710 / Neoverse-N2）

> 维护者：WFY（GitHub [@kaishuipaoxianyu](https://github.com/kaishuipaoxianyu)） · 仓库总览见 [`../README.md`](../README.md)
> 状态：✅ **定案（2026-12-10）** —— 稳定、可复现的 Spectre-v4（SSB）旧值瞬态泄漏；受 Load-PC MDP 训练态门控;`SSBS=0` / `DSB` 100% 阻断。
> 平台口径与 L1-1/L1-3 一致：删-fence / `cntvct_el0`(20 ns/tick) / `taskset`/ governor=performance / **无 SMT**。无 sudo、无用户态 PMU（`perf_event_paranoid=4`）。

本目录是 `yt710-l1-bhb` 仓库的 **L1-4 子项目**:在倚天 710(N2)上验证 **Spectre-v4 / Speculative Store Bypass(SSB)** 旧值瞬态泄漏是否存在、强度受何门控、架构缓解是否有效。与 [`../L1-3-mdu/`](../L1-3-mdu/) 同属 N2 内存消歧/依赖预测单元(MDU/MDP)家族:L1-3 证"预测状态可测 + 可跨进程",本 L1-4 证"该预测器的训练态直接门控 SSB 瞬态泄漏的可利用强度"。

---

## 一句话结论

这颗 N2 上,`SSBS=1`(SSB 允许)+ 真非别名预置 + 存储地址未决窗口下,受害者加载以可观概率**绕过尚未完成的存储、瞬态读到旧值(stale)**并经 Flush+Reload 落地:**prime16≈28% / prime32≈51%**(四核一致、10/10 轮非零)。其强度由 **Load-PC MDP 训练态门控**——同址别名预置把它压到 **0.6%**(约 **56–85×**);**`SSBS=0`(prctl 0x5/bit12=0)与 `DSB(dsb sy;isb)` 对其 100% 阻断。**

> 成稿价值:缓解一经启用即完全有效,而泄漏强度由部署侧代码形态(是否同址别名 / 预置深度)决定 → **硬件语义有效,风险落在云部署的实际代码路径上。**

---

## 二、硬件与方法

| 项 | 值 |
|---|---|
| CPU | 阿里巴巴倚天 710 = ARMv9 Neoverse-N2,128 核,**无 SMT** |
| 测量机 | 4 vCPU ECS,Ubuntu 26.04 |
| 计时 | `cntvct_el0` Flush+Reload(`dc civac` 逐出) |
| 参数 | STRIDE=4160、NSLOT=256、N=500/轮、thr=5 |
| 红线 | **无 sudo;无用户态 PMU → 全部为相对命中率;任何绝对 cycle 一律「cntvct 标定,未过 PMU」** |

**SSB 开关语义**:`SSBS` = PSTATE bit[12]。`SSBS=1`(prctl 0x3)= SSB 允许(未缓解);`SSBS=0`(prctl 0x5)= SSB 禁止(已缓解)。
**探测量**:每轮加载落地后,F+R 判命中「旧值 slot(stale)」还是「新值 slot(newval)」。`stale_hit_rate` = SSB 信号;`newval_hit_rate` = 读到正确值;二者互补。

---

## 三、构造正确性(六项硬门控,disasm 实查本次二进制 → [`data/disasm_check.txt`](data/disasm_check.txt))

| # | 门控 | disasm 证据 |
|---|---|---|
| 1 | NON_ALIAS 预置 store/load 偏移不同且跨行 | `lsl x1,#3`(8→+64B)、`ubfiz x2,#3`(16→+128B);`str`/`ldr` 不同址 |
| 2 | 预置与探测共用同一 `ldr` PC | `seq` 内唯一 `ldr` @ **0x2018**(prime 与 attack 同指令)→ A/B 作用于同一预测器条目 |
| 3 | `str`→`ldr` 间零分支零调用 | `0x2010 str` 与 `0x2018 ldr` 间只有 `mov/and/umull/adrp/add` |
| 4 | `dc civac` 只打链条/probe,不碰 `buf[0]` | `evict_chain` 内 6× `bl flush`,无 `flush(buf)` |
| 5′ | 哨兵每轮在 0x11 store **之前**重填 `buf[0]=0x5A` | `0x16a8 mov #0x5a5a`→`movk`→`orr`→`0x16b4 str x0,[x24]`;`0x16b8 ldr→eor` 仅热读 |
| 6′ | MUL10 防折叠:10 条串联 `madd` | `0x2168–0x218c` **10 条 `madd x0,x0,x2,x1`**(每条依赖前条) |
| 附 | 独立 MIT_DSB | `seq_dsb.constprop.0 @0x2340`,内含 `dsb sy`+`isb`(0x2354) |

---

## 四、结果(**按剂量分列** —— 核心结果,不可合并;从 [`data/v4_v13b_matrix.csv`](data/v4_v13b_matrix.csv) 按剂量重算,每档 10 轮)

### 4.1 主效应:stale 命中率(SSBS=1,NON_ALIAS,同 ldr PC)

| 预置深度 | 延迟变体 | 中位 | 均值 | max | 非零轮 |
|---|---|---|---|---|---|
| **prime16** | CHASE2 | 28.2% | 28.4% | 31.2% | 10/10 |
| | CHASE3 | 27.9% | 27.9% | 30.4% | 10/10 |
| | CHASE4 | 29.4% | 29.3% | 31.0% | 10/10 |
| | MUL10_UNROLLED | 25.2% | 16.9% | 29.0% | 9/10 |
| **prime32** | CHASE2 | 50.7% | 50.2% | 54.4% | 10/10 |
| | CHASE3 | 50.5% | 50.8% | 53.8% | 10/10 |
| | CHASE4 | 49.8% | 50.5% | 54.6% | 10/10 |
| | MUL10_UNROLLED | 26.8% | 27.1% | 51.6% | 10/10 |
| prime32 | DEFAULT(prctl 默认)+CHASE3 | 50.7% | 50.8% | 52.6% | 10/10 |

- 指针追逐延迟(CHASE2/3/4)在同一剂量档内几乎不影响幅度(prime16 恒 ~28%,prime32 恒 ~50%);
- **预置深度是主旋钮**:16→32 使 stale 由 ~28% 翻到 ~50%(单调,见 §5);
- **MUL10_UNROLLED 例外**:两档都 ~25–27%(prime32 下 mean 27.1 但 max 51.6 → 双峰/高方差),如实单列、不并入 CHASE 主线。

### 4.2 四核一致性(prime16,CHASE3,[`data/v4_v13b_4core.csv`](data/v4_v13b_4core.csv))

| core | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| 中位 stale | 28.0% | 27.2% | 27.6% | 29.6% |

**极差比 1.09×**(29.6/27.2,判据 ≤1.3×);20/20 轮判 `STALE_LEAK`;**migrations=0**。

---

## 五、机制:Load-PC MDP 训练态门控

### 5.1 剂量响应

| 档(SSBS=1) | CHASE2 | CHASE3 | CHASE4 |
|---|---|---|---|
| prime16 | 28.4% | 27.9% | 29.3% |
| prime32 | 50.2% | 50.8% | 50.5% |
| **ALIAS_REPRO(prime16)** | — | **0.6%** | — |

预置次数 ↑ → bypass 单调 ↑。**非投机信号不会随预置次数变化** → 泄漏强度由 **Load-PC MDP 训练态**门控,而非固定硬件漏率。与 L1-3 的"按 load-PC 索引的微架构表项"一致。

### 5.2 A/B 因果(同一 `ldr` PC @0x2018)

| 臂(CHASE3) | stale 中位 | 对比 |
|---|---|---|
| NON_ALIAS prime16 | 27.9% | — |
| **ALIAS_REPRO prime16** | **0.5%**(8/10 非零,max 1.6%) | **同档 ~56×** |
| NON_ALIAS prime32 | 50.5% | 对 ALIAS **~85×** |

同址别名预置把 MDP 训成 load-blocking(学会该 PC 的 load/store 别名 → 抑制投机旁路),把 SSB 压到噪声级。

### 5.3 真投机 bypass,非 probe 污染(决定性互补检验)

**每个配置** `stale_hit + newval_hit ≈ 1.000`:

| 配置 | stale | newval | 和 |
|---|---|---|---|
| prime16 CHASE3 | 0.274 | 0.726 | 1.000 |
| prime32 CHASE3 | 0.498 | 0.502 | 1.000 |
| SSBS0_MIT | 0.000 | 1.000 | 1.000 |
| MIT_DSB | 0.000 | 1.000 | 1.000 |

每轮加载只落旧值或新值**之一** → 真 SSB 签名。若探针污染,二者会同高、和 >1(未发生)。此为本结论最硬的反伪检验。

---

## 六、缓解完全有效(prime16 CHASE3,10 次重复)

| 缓解臂 | 机制 | stale | newval | 非零轮 |
|---|---|---|---|---|
| `SSBS0_MIT` | prctl 0x5 / bit12=0(禁 SSB) | **0.000** | 1.000 | 0/10 |
| `MIT_DSB` | 独立 `seq_dsb`:`dsb sy;isb` 夹在 str/ldr 间 | **0.000** | 1.000 | 0/10 |
| `EARLY_KILL`(控制) | — | 0.000 | 1.000 | 0/10 |

缓解臂 newval 恒 =1.000(load 恒读正确新值)、POS≈100%、CTRL=0 → **正向确认的完全阻断**,非"刚好没测到"。

---

## 七、限制与诚实保留

1. **`ALIAS_REPRO` 仅复现早期 harness 的中心趋势**(均值 0.6% 落在其 95% CI `[-0.18%, 1.37%]` 内),但未再现其 9–11% 偶发峰(本轮 max 1.6%、仅 10 轮;峰本稀发)→ 措辞"中心趋势保真",非"完全等同";不影响 A/B 因果(56–85×)。
2. **MUL10_UNROLLED 双峰/高方差**,已单列。
3. **绝对 cycle 全部「cntvct 标定,未过 PMU」**;本结论定量均为相对命中率。
4. 每档 n=10(四核档 20 轮):幅度稳健(方差小、10/10 非零),置信区间按 n=10 理解。
5. 结论绑**这批二进制 + 倚天 710 的 N2 核**(四核已验 1.09×);跨型号/跨厂商/跨机器未测。

---

## 八、复现指针

- 数据(随仓):[`data/v4_v13b_matrix.csv`](data/v4_v13b_matrix.csv)(150 行)、[`data/v4_v13b_4core.csv`](data/v4_v13b_4core.csv)(20 行)、[`data/disasm_check.txt`](data/disasm_check.txt)(63.6 KB)、[`data/ssbs_state.txt`](data/ssbs_state.txt)
- 源码/脚本(在服务器 `~/710_l1/ds_run/20261210_spectre_v4_v13b/`):`v4_v13b.c`、`smoke_v13b.sh`、`full_v13b.sh`、`state_v13b.sh`
- 操作红线见 [`../docs/服务器使用说明.md`](../docs/服务器使用说明.md)

---

## 九、裁决(VERDICT-002-V4-FINAL)

**存在且稳定可复现(strong / reproducible)+ 机制为 MDP 门控 + 缓解完全有效。** 较早期 harness 观测到的"极弱/间歇"行为升级:后者的主因已被定位为旧 harness 的同址别名预置无意中把 MDP 训成 load-blocking。

> ⚠️ 仅用于授权的安全研究与复现,限本机同进程/同核自测。
