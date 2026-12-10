# L1-4 · Spectre-v4 / SSB（Yitian 710 / Neoverse-N2）

> 维护者：WFY（GitHub [@kaishuipaoxianyu](https://github.com/kaishuipaoxianyu)） · 仓库总览见 [`../README.md`](../README.md)
> 状态：✅ **定案（2026-12-10）** —— 稳定可复现的 Spectre-v4（SSB）旧值瞬态泄漏 + MDP 训练态门控 + `SSBS=0`/`DSB` 100% 阻断。

本目录是 `yt710-l1-bhb` 仓库的 **L1-4 子项目**:在倚天 710(N2)上验证 **Spectre-v4 / Speculative Store Bypass(SSB)** 旧值瞬态泄漏是否存在、强度受何门控、架构缓解是否有效。与 [`../L1-3-mdu/`](../L1-3-mdu/) 同属 N2 MDU/MDP 家族:L1-3 证预测状态"可测 + 可跨进程",L1-4 证该预测器的训练态直接**门控 SSB 瞬态泄漏的可利用强度**。

## 文件

| 文件 | 说明 |
|---|---|
| [`L1-4_Spectre-v4_结论卡.md`](L1-4_Spectre-v4_结论卡.md) | 结论卡(定案):一句话结论 / 方法 / 六项硬门控 / 按剂量分列结果 / MDP 门控机制 / 缓解 / 限制 / 复现指针 / 裁决 |
| [`data/v4_v13b_matrix.csv`](data/v4_v13b_matrix.csv) | 主矩阵(150 行):各臂×剂量×延迟变体的 stale/newval/pos/ctrl 逐轮数据 |
| [`data/v4_v13b_4core.csv`](data/v4_v13b_4core.csv) | 四核一致性(20 行,prime16 CHASE3) |
| [`data/disasm_check.txt`](data/disasm_check.txt) | 本次实跑二进制反汇编(63.6 KB):六项硬门控逐条可核 |
| [`data/ssbs_state.txt`](data/ssbs_state.txt) | SSBS/prctl 状态自检 |

## 未随仓附带（在服务器 `~/710_l1/ds_run/20261210_spectre_v4_v13b/`）

- `v4_v13b.c`(装置源码)、`smoke_v13b.sh`、`full_v13b.sh`、`state_v13b.sh`

## 一句话结论

`SSBS=1` + 真非别名预置 + 存储地址未决窗口下,加载瞬态读到旧值并经 F+R 落地:**prime16≈28% / prime32≈51%**(四核一致 1.09×、10/10 非零);强度受 **Load-PC MDP 训练态门控**(同址别名压到 0.6%,约 56–85×);**`SSBS=0` 与 `DSB` 100% 阻断**。

> 平台口径与 L1-1/L1-3 一致:删-fence / `cntvct`(20 ns/tick) / 无 SMT / 无 sudo / 无用户态 PMU。
> ⚠️ 仅用于授权的安全研究,限本机自测;结论绑这批二进制 + 倚天 710 的 N2 核,跨型号/跨厂商/跨机器未测。
