# B2 · 软硬安全契约失配:SSB 缓解的静默失效与默认推测暴露面(倚天 710 / N2)

> 平台:Alibaba Yitian 710 / ARM **Neoverse-N2** r0p0 / Ubuntu 26.04 / kernel **7.0.0-42**(`#42 PREEMPT_DYNAMIC`)/ **无 SMT** / `perf_event_paranoid=4`(无用户态 PMU,绝对 cycle 均「`cntvct` 标定,未过 PMU」)。
> 状态:**S4 定稿**。全文见 [`结论_SSB契约失配_方向AB.md`](结论_SSB契约失配_方向AB.md);原始证据见 [`证据/`](证据/)。

## 一句话

在倚天 710 云实例的**默认姿态**下,平台主打的投机存储旁路(SSB)缓解 `PR_SPEC_FORCE_DISABLE` 对**含不可信同进程 EL0 代码**(JIT / 原生插件 / 第三方 `.so` / 脚本扩展)的进程,是一份**非防篡改的软契约**:可被同进程 EL0 **一条指令**静默撤销、跨真实抢占持久、内核监控脱节——且 **x86 无此失配**。

## 核心发现

- **B-②(novel)· SSB 缓解契约失配**:ARMv9 把 `PSTATE.SSBS` 下放为 **EL0 可写**;`prctl(PR_SPEC_FORCE_DISABLE)` 锁死 `prctl` 接口(`PR_SPEC_ENABLE` 返回 `-EPERM`),但一条 **`msr ssbs, #1`(opcode `d503413f`)** 即把硬件 `bit12` 翻回 1、**跨 33–35 次非自愿上下文切换持久留存**;`/proc/<pid>/status` 仍报 `thread force mitigated`(**策略视图与硬件态静态脱节**)。内核侧根因与上游 `ssbs_thread_switch()` 在 `ARM64_SSBS` 全核成立时直接 `return`、不按 `TIF_SSBD` 重放清零的语义一致(本机内核经零 sudo 版本/配置级核对:`7.0.0-42` / `CONFIG_ARM64_ERRATUM_3194386=y`,覆盖 Neoverse-N2 勘误 3324339;**未反汇编本机 vmlinux**)。
- **后果实证**:同一 Spectre-v4 存储旁路 gadget,`FORCE_DISABLE` 后 16B 秘密恢复 `0/16` → EL0 翻回后 **`16/16`**(四臂 × 5,阳性/缓解对照齐全),并在**真实 CPython 3.14.4 进程**内复现。
- **默认暴露面**:全机 **222/222** 进程默认 `thread vulnerable`、**0** 个 `force mitigated`;系统未加固;`libc`/`libcrypto`/`libssl`/`libsystemd` 机器码**零软件投机屏障**(`csdb`/`sb`/`ssbs`=0)。
- **方向 A · `FEAT_DIT` 被高估**:`DIT=1` 不抑制 v4 / v1 / MDP 旁路(属 DIT 规格范围,非"DIT 被攻破");真实 `OPENSSL_cleanse` 三轮共 270 组**未观测**旧值(阳性闸未立,记"未观测"非"已排除")。
- **方向 C · 干净阴性**:本机跨核 L3 争用不足以支撑裸金属申请(PHASE0-WEAK)。

## 修复建议(两层,供讨论)

1. **现行 Linux(可立即落地)**:在 `ssbs_thread_switch()` 及退出边界按 `TIF_SSBD` 强制重放清零 `SSBS` 位;令 `/proc` 如实反映硬件位与策略位偏离,并在 `prctl(2)` / `spec_ctrl.rst` 明确 ARM64 语义。
2. **长期 ISA**:建议 ARM 增加受内核控制的 EL0 `MSR SSBS` 写禁止/陷入位,补齐与 x86 `IA32_SPEC_CTRL.SSBD` 的权限对等。

## 诚实边界

- 全部泄漏实证为**同进程 + 自植合成秘密**(无 SMT,v4/SSB 本就限同进程);**不涉跨进程/跨租户/真实密钥**。
- "脱节" = `prctl` 策略视图 vs 硬件位,**seccomp 本身工作正常**,非"攻破 seccomp/硬件";`HWCAP_SSBS` 被勘误 workaround 屏蔽属能力通告位,**非写权限闸**。
- BTI = 前向 CFI,**非投机屏障**。内核根因为**版本/配置级**核对,非本机二进制反汇编。一切绝对 cycle/tick「`cntvct` 标定,未过 PMU」;零 sudo;单租户自持 ECS。

## 证据目录

| 子目录 | 内容 |
|---|---|
| [`证据/B2/`](证据/B2/) | B-② 翻回/持久/脱节、后果矩阵、真 python、暴露面 237→222、零屏障/CFI 岛 |
| [`证据/A/`](证据/A/) | 方向 A(DIT 不防 v4/v1/MDP、cleanse 未观测) |
| [`证据/C/`](证据/C/) | 方向 C(跨核 L3 PHASE0-WEAK 阴性) |
| [`证据/L1-4/`](证据/L1-4/) | L1-4 Spectre-v4 地基矩阵(已 S4 入库 `8d20bd7`) |
