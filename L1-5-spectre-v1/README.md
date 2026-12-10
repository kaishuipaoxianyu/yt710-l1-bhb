# L1-5 · Spectre-v1 EL0（Yitian 710 / Neoverse-N2）

> 维护者：WFY（GitHub [@kaishuipaoxianyu](https://github.com/kaishuipaoxianyu)） · 仓库总览见 [`../README.md`](../README.md)
> 状态：⚠️ **存在性成立，诚实降级**（2026-12-10）—— v1 可观测 + `CSDB`/`DSB` 缓解 100%；但 bimodality、16B 恢复、四核一致性未达判据。

本目录是 `yt710-l1-bhb` 仓库的 **L1-5 子项目**:Spectre-v1 / Bounds Check Bypass 的 EL0 同进程原语复现与缓解验证。

## 文件

| 文件 | 说明 |
|---|---|
| [`L1-5_Spectre-v1_结论卡.md`](L1-5_Spectre-v1_结论卡.md) | 结论卡:一句话结论 / 主矩阵 + 6-seed 复核 / 缓解 / 限制(bimodality) / 复现指针 / 裁决 |
| [`data/v1_matrix.csv`](data/v1_matrix.csv) | 主矩阵 6 臂 × 3 seed × 3 rep |
| [`data/v1_seeds.csv`](data/v1_seeds.csv) | 6-seed 存在性复核(锚定中位 57.4%) |
| [`data/v1_4core.csv`](data/v1_4core.csv) | 四核原始行 |
| [`data/v1_recover_seeds.txt`](data/v1_recover_seeds.txt) | 16B 逐字节恢复(1/6 seed 达标) |
| [`data/disasm_check.txt`](data/disasm_check.txt) | 反汇编复验(csel→csdb→ldrb 插桩合法) |
| [`data/env_vuln_audit.txt`](data/env_vuln_audit.txt) | 环境/漏洞审计 |

## 未随仓附带（服务器 `~/710_l1/ds_run/20261209_spectre_v1/`）

- `spectre_v1_el0.c`、`run_v1_matrix.sh`、`run_v1_4core.sh`、`rework_checks.sh`

## 一句话结论

v1 瞬态越界读在 N2 上**存在**(6-seed 中位 57.4%、最小 30.4%、POS 0.996/CTRL 0.000);`CSDB`/`DSB` **100% 阻断**;但**单次不可复现**(bimodality ~0%↔~95%),16B 恢复仅 1/6 seed 达标,四核极差 >1.3× —— 三项未达判据,如实降级。

> 平台口径与 L1-1/L1-3/L1-4 一致。⚠️ 仅用于授权的安全研究,限本机自测。
