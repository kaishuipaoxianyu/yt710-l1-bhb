# L1-6 · MDS 对等核验（Yitian 710 / Neoverse-N2）

> 维护者：WFY（GitHub [@kaishuipaoxianyu](https://github.com/kaishuipaoxianyu)） · 仓库总览见 [`../README.md`](../README.md)
> 状态：⚠️ **条件性免疫**（2026-12-10）—— M1/M2/M3 本机未观测到泄漏(哨兵全 0、真故障 500/500)+ sysfs `Not affected`;阳性铁闸 POS-SPEC 不稳定,故不出 `immune-verified`。

本目录是 `yt710-l1-bhb` 仓库的 **L1-6 子项目**:对 MDS(Microarchitectural Data Sampling)类泄漏在 N2 上做对等核验。

## 文件

| 文件 | 说明 |
|---|---|
| [`L1-6_MDS_结论卡.md`](L1-6_MDS_结论卡.md) | 结论卡:一句话结论 / 7 臂结果 / 为何只判"条件性免疫" / 限制 / 复现指针 / 裁决 |
| [`data/mds_matrix.csv`](data/mds_matrix.csv) | 主矩阵 7 臂 × 3 seed × N=500 |
| [`data/slot256_hist.csv`](data/slot256_hist.csv) | 256 槽直方图(max_other_slot ≤ 0.002) |
| [`data/disasm_check.txt`](data/disasm_check.txt) | 反汇编复验 |
| [`data/env_vuln_audit.txt`](data/env_vuln_audit.txt) | 环境/漏洞审计(sysfs Not affected) |

## 未随仓附带（服务器 `~/710_l1/ds_run/20261209_mds_audit/`）

- `mds_audit.c`、`audit_mds.sh`

## 一句话结论

M1(CSV3)/M2(MSBDS)/M3(MFBDS)哨兵命中全 0.000、真故障 500/500、无尖峰,sysfs `Not affected`、无 SMT → **未观测到 MDS 泄漏**;但同运行阳性铁闸 POS-SPEC(0.17/0.97/0.95,臂内 0.0–0.2%)不稳定,按"阴性结论须有稳定阳性铁闸"原则**判「条件性免疫」**,不升 `immune-verified`。

> 平台口径与 L1-1/L1-3/L1-4/L1-5 一致。⚠️ 仅用于授权的安全研究,限本机自测。
