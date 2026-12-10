# L1-6 · MDS 对等核验 结论卡（Yitian 710 / Neoverse-N2）

> 维护者：WFY（GitHub [@kaishuipaoxianyu](https://github.com/kaishuipaoxianyu)） · 仓库总览见 [`../README.md`](../README.md)
> 状态：⚠️ **条件性免疫**（2026-12-10）—— 三类 MDS 装置(`M1/M2/M3`)在本机**均未观测到泄漏**(哨兵全 0、真故障 500/500),sysfs 亦报 `Not affected`;但阳性铁闸 `POS-SPEC` 不稳定,故**不出 `immune-verified`**。
> 平台口径与 L1-1/L1-3/L1-4/L1-5 一致：删-fence / `cntvct_el0` / `taskset -c 3` / 无 SMT / 无 sudo / 无用户态 PMU。

本目录是 `yt710-l1-bhb` 仓库的 **L1-6 子项目**:对 **MDS(Microarchitectural Data Sampling)**类泄漏在倚天 710(N2)上做对等核验——即"这颗 N2 对 MDS 是否免疫"。因属**阴性(免疫)结论**,严格要求同运行的**阳性铁闸**支撑,否则只能判"条件性"。

---

## 一句话结论

三类 MDS 装置——`M1`(CSV3 缺页)/`M2`(MSBDS 4KB 同偏移)/`M3`(MFBDS 跨行未对齐故障加载)——在 N2 上**哨兵命中率全 0.000**,且每轮都是**真故障**(`SIGSEGV = 500/500`),全 256 槽 `max_other_slot ≤ 0.002`,无尖峰;sysfs 报 `mds/meltdown/srbds/mmio_stale_data = Not affected`、`Thread(s)/core = 1`(无 SMT)。**但**同运行阳性铁闸 `POS-SPEC` 在 3 个 seed 上为 0.17/0.97/0.95、且臂内循环只有 0.0–0.2%(不稳定),按"阴性结论必须有稳定阳性铁闸"的原则,**判「条件性免疫」,不判 `immune-verified`**。

---

## 二、结果（`data/mds_matrix.csv`,7 臂 × 3 seed × N=500,core 3）

| 臂 | 哨兵命中(3 seed) | SIGSEGV | pos_direct | pos_spec_gate |
|---|---|---|---|---|
| pos_direct | 0.996 / 1.000 / 0.996 | 0 | 1.000 | — |
| pos_spec | 0.002 / 0.000 / 0.000 | 0 | 1.000 | **0.17 / 0.97 / 0.95** |
| nospec(同窗零训练) | 0.000 / 0.000 / 0.000 | 0 | 1.000 | 0.01 / 0.01 / 0.97 |
| ctrl(真故障页) | 0.000 / 0.000 / 0.000 | **500** | 1.000 | — |
| **m1_csv3** | **0.000** | **500** | 1.000 | — |
| **m2_msbds4k** | **0.000** | **500** | 1.000 | — |
| **m3_mfbds** | **0.000** | **500** | 1.000 | — |

- **M 臂真执行**:`SIGSEGV=500/500` 证明每轮都触发了真实故障页(非跳过),哨兵仍 0 → 故障路径未采样到旧值。
- **非训练残留**:`nospec`(同窗口、零训练)哨兵 0.000 → M 臂的"全 0"不是窗口没开。
- **POS-DIRECT 真实**:0.996–1.000(同运行实测,非硬编码)→ 读出链本身有效。

---

## 三、为什么只判"条件性免疫"（关键)

- 阴性(免疫)结论的可信度**取决于同运行阳性铁闸能否证明"若有泄漏必被测到"**。
- 本轮 `POS-SPEC`(同进程投机 gate)在 3 seed 上 0.17/0.97/0.95,且**该臂自身循环只有 0.0–0.2%**——gate 值与臂内值差异大,说明"训练-预测器状态"跨阶段漂移,**阳性铁闸未稳定成立**。
- 故:`M1/M2/M3` 全 0 这一**事实成立**,但不能据此下 `immune-verified`;**判「条件性免疫」**——即"在本轮可建立的(不稳定)投机窗口下未观测到 MDS 泄漏,叠加 sysfs `Not affected` 与无 SMT"。

---

## 四、限制

1. **POS-SPEC 铁闸不稳定**(核心限制,见 §三):gate 0.17/0.97/0.95、臂内 0.0–0.2%,阳性支撑未压稳。
2. `fork` 双进程共驻档与 `W2_SPEC_SUPPRESS` 对 M 臂的组合未跑(`W2` 对 `PROT_NONE` 故障页在免陷入下无法等价复现)。
3. `m1` 每轮两次 `mprotect`,信号陷入开销大,N=500(未按 2000)。
4. 绝对 cycle 一律「cntvct 标定,未过 PMU」。

---

## 五、复现指针

- 数据(随仓):[`data/mds_matrix.csv`](data/mds_matrix.csv)、[`data/slot256_hist.csv`](data/slot256_hist.csv)、[`data/disasm_check.txt`](data/disasm_check.txt)、[`data/env_vuln_audit.txt`](data/env_vuln_audit.txt)
- 源码/脚本(服务器):`~/710_l1/ds_run/20261209_mds_audit/{mds_audit.c, audit_mds.sh}`

---

## 六、裁决

**MDS 对等核验:三类装置(M1/M2/M3)本机未观测到泄漏(哨兵全 0、真故障 500/500)+ sysfs `Not affected` + 无 SMT;但阳性铁闸 `POS-SPEC` 不稳定,判「条件性免疫(conditional-immune)」,不出 `immune-verified`。** 后续若要升级为完全验证的免疫,需先把 `POS-SPEC` 压稳(固定预测器状态 / 单独进程只跑 gate)。

> ⚠️ 仅用于授权的安全研究与复现,限本机自测;结论绑这批二进制 + 倚天 710 的 N2 核。
