# L1-5 · Spectre-v1 EL0 结论卡（Yitian 710 / Neoverse-N2）

> 维护者：WFY（GitHub [@kaishuipaoxianyu](https://github.com/kaishuipaoxianyu)） · 仓库总览见 [`../README.md`](../README.md)
> 状态：⚠️ **存在性成立，但诚实降级**（2026-12-10）—— Spectre-v1(边界检查绕过)在 N2 上**可观测**、`CSDB`/`DSB` 缓解 **100% 有效**;但存在 **bimodality**(跨 run 在 ~0% 与 ~95% 间跳),16B 逐字节恢复与四核一致性**未达判据**。
> 平台口径与 L1-1/L1-3/L1-4 一致：删-fence / `cntvct_el0`(20 ns/tick) / `taskset -c 3` / 无 SMT / 无 sudo / 无用户态 PMU。

本目录是 `yt710-l1-bhb` 仓库的 **L1-5 子项目**:在倚天 710(N2)上复现 **Spectre-v1 / Bounds Check Bypass** 的 EL0 同进程原语(条件分支误预测 → 越界读 secret → Flush+Reload 旁路),并验证 `CSDB`/`DSB` 缓解。

---

## 一句话结论

Spectre-v1 的瞬态越界读在这颗 N2 上**存在且可观测**(6 seed `MAIN` 命中率中位 **57.4%**、最小 30.4%、`POS` 0.996 / `CTRL` 0.000);`CSDB`(置于 `csel` 与首条 `ldrb` 之间)与 `DSB` 对其 **100% 阻断**(均 0.000)。但**单次不可复现**(bimodality:同二进制同 seed 跨进程 run 在 ~0% 与 ~95% 间跳),16B 逐字节恢复仅 1/6 seed 达 ≥13/16,四核极差比 >1.3×——这三项**未达判据,如实降级**,不宣称"稳定复现 / 稳定恢复"。

---

## 二、结果（`data/v1_matrix.csv`、`data/v1_seeds.csv`）

### 2.1 主矩阵(6 臂 × 3 seed × 3 rep,N=500,core 3)

| arm | 中位 | 最小 | 最大 | 判定 |
|---|---|---|---|---|
| POS | 0.996 | 0.992 | 0.998 | 读出链有效 |
| CTRL | 0.000 | 0.000 | 0.000 | NOISE_FLOOR_OK |
| MAIN | 0.956 | 0.002 | 0.974 | 存在(**bimodal**,见限制) |
| NOSPEC-HOT | 0.034 | 0.000 | 0.058 | 窗口闭合 |
| MIT-CSDB | **0.000** | 0.000 | 0.000 | MITIGATED_OK |
| MIT-DSB | **0.000** | 0.000 | 0.002 | MITIGATED_OK |

> 注:矩阵 `MAIN` 中位 0.956 是那 3 个 seed 恰好落在 bimodal 的"高档";**存在性以更广的 6-seed 复核为准**(下)。

### 2.2 存在性以 6-seed 复核锚定(`data/v1_seeds.csv`,N=500)

| seed | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| MAIN 命中 | 0.304 | 0.648 | 0.446 | 0.500 | 0.794 | 0.866 |

**中位 57.4%,最小 30.4%**(判据 ≥50% 中位达成;最小档未达)。

### 2.3 缓解(disasm 实查 → `data/disasm_check.txt`)

`victim_csdb`:`csel → csdb → ldrb(secret) → ldrb(probe)`——`csdb` 位于 `csel` 之后、两条 `ldrb` 之前(合法插桩)。`MIT-CSDB` 与 `MIT-DSB` 实测 0.000 → 缓解 100%。

---

## 三、限制（诚实保留,照带）

1. **Bimodality 未解**(核心限制):同一二进制、同一 seed,跨进程 run 会在 ~0% 与 ~95% 间跳。6-seed 复核把"存在性"钉在 30%+,但**"单次可复现"不成立**。
2. **16B 逐字节恢复不稳定**:6 seed 的 `--recover` 仅 seed5 达 **15/16**(≥13/16 判据);其余 11/16、5/16、1/16、1/16、0/16 → **仅 1/6 seed 达标**,故不宣称"稳定恢复"。
3. **四核极差比 >1.3×**(未达 ≤1.3× 判据),与 (1) 同源。
4. 绝对 cycle 一律「cntvct 标定,未过 PMU」。
5. `false_pos=1.0` 的那一档系 `csel` 把越界索引钳到 0(槽 `'a'`)后该槽被真实 prime 的架构预期行为,已在标签区分,非信号污染。

---

## 四、复现指针

- 数据(随仓):[`data/v1_matrix.csv`](data/v1_matrix.csv)、[`data/v1_seeds.csv`](data/v1_seeds.csv)、[`data/v1_4core.csv`](data/v1_4core.csv)、[`data/v1_recover_seeds.txt`](data/v1_recover_seeds.txt)、[`data/disasm_check.txt`](data/disasm_check.txt)、[`data/env_vuln_audit.txt`](data/env_vuln_audit.txt)
- 源码/脚本(服务器):`~/710_l1/ds_run/20261209_spectre_v1/{spectre_v1_el0.c, run_v1_matrix.sh, run_v1_4core.sh, rework_checks.sh}`

---

## 五、裁决

**Spectre-v1 存在性成立 + `CSDB`/`DSB` 缓解 100% 有效;但 bimodality、16B 恢复、四核一致性三项未达判据,判级"存在但单次不可复现(exists / not-single-run-reproducible)",不升级为"稳定复现"。** 与 L1-4(v4 稳定可复现)形成对照:v1 的瞬态窗口在 N2 上更不稳定。

> ⚠️ 仅用于授权的安全研究与复现,限本机同进程/同核自测;结论绑这批二进制 + 倚天 710 的 N2 核。
