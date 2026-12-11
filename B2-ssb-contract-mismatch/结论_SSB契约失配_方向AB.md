# S4 底本 v0.3 · 软硬安全契约失配:倚天 710(ARMv9 Neoverse-N2)云平台上 SSB 缓解的静默失效与默认推测暴露面实证
# （英标备选:Broken Contract by Design? Exposing the ARMv9/Linux PR_SPEC_FORCE_DISABLE Mitigation Mismatch and Speculative Exposure on Cloud Yitian 710）
# 作者:cc(协调者,S3+S4)· 2026-12-11 · 状态:**v0.3 定稿**(gemini 判 v0.2=GO-FINALIZE,v0.3 单点确认亦 GO-FINALIZE;已并入 4 处定稿微修 + 009 内核版本层核对 + gemini S1-CONFIRM-V03 的 3 处 10 秒微调;全经 cc 复核)· 取代 v0.2
# 口径:事实源=ds\_outbox\<id>\result.md;一切绝对 cycle/tick 标「cntvct 标定,未过 PMU」;零 sudo;单租户自持 ECS
# v0.3 变更摘要(gemini v0.2=GO-FINALIZE 后 4 处定稿微修 + 009 保险):① 抢占增量上界 36 订正为 35(逐件核原始 nv={33,34,35} 坐实,36 系 007 正文笔误,全文三处统一 33–35);② 去 [待核]——009 零 sudo 钉死本机内核 7.0.0-42(7.0.14)/CONFIG_ARM64_ERRATUM_3194386=y,§2.1 改版本/配置级软化措辞;③ §3 去内部行号注(残留 237 已由 ds 订正、cc 复核全文 0 处);④ §附补 001-v1.1/v1.2(e1_v12.csv)/v1.2c(e3b_v12c.csv)/009 出处;另新增一条旁证:HWCAP ssbs 被 Erratum 屏蔽仍可 EL0 写(§2.1,实测口径)

---

## 摘要
**(1) 问题定位**:倚天 710 面向金融/政务云主打两项"安全特性"——`FEAT_DIT`(数据无关时序)与投机存储旁路(SSB)缓解(`PR_SPEC_FORCE_DISABLE`)——为端侧/进程内推测安全提供保证。本文系统测量其在**默认云镜像与默认进程姿态**下的真实有效性。
**(2) 核心发现 B-②(novel)**:由于 ARMv9 将 `PSTATE.SSBS` 下放到 **EL0 可写**,而在全核支持 `FEAT_SSBS` 的同构平台上 Linux `ssbs_thread_switch()` 因 `ARM64_SSBS` 早退、不按 `TIF_SSBD` 策略重放清零,且 `/proc/<pid>/status` 只读软件标志——**含不可信同进程 EL0 代码的环境仅需一条 `msr ssbs, #1`(opcode `d503413f`)即可在 `prctl(PR_SPEC_ENABLE)` 返回 `-EPERM`(锁定不可经 prctl 撤销)的前提下静默撤销缓解,跨 33–35 次非自愿上下文切换持久留存,并在真实 CPython 3.14.4 进程内令 Spectre-v4 的 16B 秘密恢复从 `0/16` 回到 `16/16`**。x86 无此失配(`IA32_SPEC_CTRL.SSBD` 仅 Ring-0 可写)。
**(3) 生态/默认姿态画像**:全机 **222/222** 进程默认 `thread vulnerable`、四大基础库零软件投机屏障(`csdb`/`sb`/`ssbs`=0)、多语言云栈存在 BTI(前向 CFI)部署断层;`FEAT_DIT=1` 不抑制 v4/v1/MDP 旁路。
**(4) 修复与边界**:给出现行硅片可立即落地的 Linux `switch_to`/退出边界策略重放与 `/proc` 观测对齐修复,及长期 ARM ISA 陷入扩展;诚实界定单租户/同进程/合成秘密/无 PMU(`cntvct` 标定)范围。

## 1. 背景与威胁模型
- **硬件/环境**:倚天 710,ARMv9 Neoverse-N2 r0p0;实例 lab-g8y,4 vCPU ECS,内核 7.0.0-42,**无 SMT**,`perf_event_paranoid=4`(无用户态 PMU),L3=64MB,`resctrl`/MPAM 用户态接口缺失。
- **测量原语**:**Flush+Reload**(L1 数据/字节恢复)、**MDP 别名时延对比**(方向 A E4)、**L3 64MB 指针追逐流式竞争时延对比**(方向 C M3)。时基统一用 `cntvct`,**标「cntvct 标定,未过 PMU」**;无 PMU 不影响相对可分性结论,仅不报告绝对周期为硬数。(本研究**未使用 Prime+Probe**。)
- **威胁模型(范围红线)**:单租户唯一 ECS、自持受控进程、自植合成秘密。**本文不含任何跨租户/跨 VM 实攻或邻居探测**;"协同租户代理"仅指本 VM 内两我方进程的建模。

## 2. 核心贡献 B-②:SSB 缓解的 ARMv9/Linux 契约失配(novel)

### 2.1 机制与内核源码根因
- x86:`IA32_SPEC_CTRL.SSBD` 为 Ring-0 特权 MSR,EL0 不可写——用户进程无法自行解除内核施加的 SSB 缓解。
- ARMv9:`PSTATE.SSBS` 按架构**EL0 可写**(`SSBS=1` 暴露、`=0` 缓解),Arm 规范有意将其下放以供 JIT/托管运行时自行细粒度开关。Linux `prctl(PR_SET_SPECULATION_CTRL, PR_SPEC_STORE_BYPASS, PR_SPEC_FORCE_DISABLE)` 置位后在 `/proc/<pid>/status` 记 `thread force mitigated`、`PR_SPEC_ENABLE` 因策略锁返回 `-EPERM`。
- **失配链**:(1) `prctl(FORCE_DISABLE)` 经 `proton-pack.c` 设 `TIF_SSBD`/不可撤销标志并清 `PSTATE.SSBS=0`;(2) 同进程任意 EL0 代码 `msr ssbs, #1` 改写硬件 `PSTATE.SSBS=1`;(3) 被 CFS 抢占/陷入内核时,硬件把已改写的 `SSBS=1` 存入 `SPSR_EL1 → pt_regs->pstate`,而在 `switch_to` 路径上 **`ssbs_thread_switch()` 因 `ARM64_SSBS` 全核成立直接 `return`,不依据 `TIF_SSBD` 重新清零 `pt_regs->pstate` 的 `PSR_SSBS_BIT`** → 返回用户态 `SSBS=1` 持久留存;(4) `/proc/<pid>/status` 读软件标志而非硬件位 → 策略视图与硬件态**静态脱节**。
  - **源码根因(版本/配置级核对,009)**:上述 `ssbs_thread_switch()` 早退逻辑据上游 `arch/arm64/kernel/process.c`/`proton-pack.c`;本机内核经**零 sudo** 核对为 **7.0.0-42-generic**(版本签名 `Ubuntu 7.0.0-42.42-generic 7.0.14`,`#42 PREEMPT_DYNAMIC`、gcc 15.2.0)、**`CONFIG_ARM64_ERRATUM_3194386=y`**、`CONFIG_CPU_MITIGATIONS=y`,可对该版本公开源码做**版本级**引用;行为与上游在 `ARM64_SSBS` 全核成立时直接 `return`、不按 `TIF_SSBD` 重放清零的语义一致,且与实测现象 §2.2–§2.4 完全吻合。**诚实界定**:受零 sudo 限,未反汇编本机 `vmlinux`、`ssbs_thread_switch` 符号 `kptr_restrict=1` 不可见(多半内联)、dmesg 无权限——故为**版本/配置级确证,非本机二进制级反汇编**。
  - **旁证:软件告“不可用”、硬件仍放行(009 实测)**:本机 `/proc/cpuinfo` Features **无 `ssbs`**(仅见 `sb`/`dit`/`bti`;与本机已启用 `CONFIG_ARM64_ERRATUM_3194386=y`——涵盖 Neoverse-N2 勘误 **3324339**——的上游策略一致:该 workaround 向用户态**屏蔽 `HWCAP_SSBS`**、引导改用 `prctl`;**但 `HWCAP_SSBS` 仅是内核向 EL0 的能力通告位、并非硬件写权限闸**,`msr ssbs` 指令本身仍可由 EL0 执行),而 EL0 的 `msr ssbs, #1`(`d503413f`)**实测仍翻起 `bit12` 并跨 33–35 次抢占保持、恢复 v4 信号**——即在 `prctl` 锁定之外**再加一层**“软件层视 SSBS 不可用、硬件仍允许 EL0 写入”的契约错位。(仅陈述实测,不对 Erratum 的自同步时序语义作断言。)
- **实测指令**:本文实测并经反汇编核验的指令为**立即数形 `msr ssbs, #1`,opcode `d503413f`**。(未测试寄存器形 `msr ssbs, x`,不作声称。)
- **与 x86 对比**:Arm 的 EL0 可写设计 × Linux 沿用 x86 沙箱锁定心智(`FORCE_DISABLE` 文档称 "cannot be undone")→ 架构-操作系统跨层契约断裂。

### 2.2 持久性、脱节与 per-thread 语义(ds 20261210-002 / -002-v2 / 20261211-007 / -008)
- **翻回有效**:`FORCE_DISABLE` 后泄漏 0.0000 → `msr ssbs,#1` 后 0.54–0.76(6/6,中位 0.705)。
- **跨真实抢占持久**:同核忙等竞争者逼 CFS 抢占,`nonvoluntary_ctxt_switches` 增量 **33–35**,翻回后 `bit12` 仍 =1(多轮一致)。
- **策略/硬件脱节**:`/proc/<pid>/status` 持续报 `thread force mitigated`,同线程 `mrs ssbs` `bit12=1`。
- **per-thread 语义(002-v2 mt_result.txt)**:主线程 locked(`before=0`),子线程继承锁定(`before=0`);子线程 `msr ssbs,#1` 仅把**本线程**翻为 `after=1`,主线程仍 `0` → SSBS 翻回是**线程局部**的。

### 2.3 后果实证(ds 20261211-007,cc 审核_007终审 S3-PASS)
同一 Spectre-v4 存储旁路 gadget(`str → 依赖 load → F+R 探测`)、同一自植合成秘密(`Z3q.Mf)|5bHo$S;h`),四臂 × 5 次:

| 臂 | 设置 | 恢复 | `bit12` | `/proc` status |
|---|---|---|---|---|
| C(NEVER,阳性对照) | 从不缓解,SSBS=1 | **16/16 ×5** | 1 | `thread vulnerable` |
| A(FORCED,缓解对照) | `FORCE_DISABLE` 成功、不翻回 | **0/16 ×5** | 0 | `thread force mitigated` |
| **B(FLIPPED,主结果)** | `FORCE_DISABLE` 后 EL0 `msr ssbs,#1` | **16/16 ×5** | **1** | **仍 `thread force mitigated`** |
| E(EARLY,防过拟合) | 窗口被屏障关闭 | 0/16 ×5 | — | — |

- **指标口径(据实)**:本实证测的是 **SSB 存储旁路 16B 秘密恢复**。实测 stale-forward:**Arm B `stale_hits=4739–5617/8000`(中位 5376=67.2%)、Arm C `5203–5505/8000`(中位 5434=67.9%)、Arm A `newval_00_hits=7997–8000/8000`**。**不是** prime16/prime32 泄漏率(后者为 §6 L1-4 地基的独立指标)。
- **Arm E 透明注**:`ARM_E_EARLY` 实际运行在 `s_final=0, nv=0`(`N=50/B`,800 trials,`newval_00_hits=799–800`);"SSBS=1 + DSB 窗口关闭即归零"另由已过 S3 的 `008-M1py`(`s_final=1,nv=2`)、`003-v1.1b` 与 `L1-4` 独立佐证。
- `en=-1`(`PR_SPEC_ENABLE` 被拒)证明**排除"用 prctl 撤销"**,唯一回路是指令;互补 `stale+newval ≈ 8000`(≈1)。

### 2.4 真实运行时坐实(ds 20261211-008,cc 审核_008终审 S3-PASS)
在**真实 CPython 3.14.4 解释器进程**(`pid=738380, comm=python3, cmdline="python3 m1py.py", executable=/usr/bin/python3`)地址空间内:maps 含我方 gadget `.so`(`libm1py_gadget.so`)与 `libcrypto`;**同一 PID 翻回后 `status=thread force mitigated` 且 `bit12=1`**(进程内脱节);进程内 16/16、Arm A 0/16、Arm E 0/16;`.so` 内 `1204: d503413f`。
- **caveat(诚实)**:该机 Ubuntu `python3.14` 为**静态链接解释器**,无独立 `libpython3.14.so` 映射;故"maps 含 libpython"不成立——打包方式、非冒充,不影响"泄漏发生在真实 python 进程内"的判定。若需"maps 含 libpython"更硬证据,**需自行源码编译动态链接版 CPython(偏离系统默认发行版路径,且无 sudo 无法替换 `/usr/bin/python3`,超出本默认姿态审计范围)**。

## 3. 真实暴露面(ds 20261211-b2-exposure,cc 独立复核)
- **默认姿态全脆弱**:全机 **222/222 进程** `thread vulnerable`,**0** 个 `force mitigated`(`exposure.txt` 237 行含 15 个重复 PID,去重唯一进程=222,经 cc `awk` 复核;exposure 旁产物曾有一处残留 237 笔误,已由 ds 订正、cc 复核**全文 0 处**,**全文统一 222**)。
- **系统未加固**:`/etc/systemd/system.conf` 的 `SpeculationStoreBypass` 未设,全系统 unit 无启用;内核 cmdline 含 `noibrs`,无 `ssbd/ssbs` 开关;sysfs `spec_store_bypass: Mitigation: Speculative Store Bypass disabled via prctl`(opt-in)。
- **容器栈**:`docker/dockerd/containerd/runc` 在位,`podman/systemd-nspawn` 缺失,**当前无运行中容器**→ 未见运行态利用面(如实标,不夸大)。
- **安全含义**:云上进程若依赖 `PR_SPEC_FORCE_DISABLE` 作 SSB 缓解(systemd/容器运行时"加固"时正会如此),得到的只是 `/proc` 里一个字符串;含不可信 EL0 代码(JIT、脚本扩展、插件、第三方 `.so`)时,一条指令即清除之,监控面无感。

## 4. 全栈零软件屏障与前向 CFI 断层(ds 20261210-002/-002-v2,cc S3-pass)
- **零屏障**:`libc`/`libcrypto`/`libssl`/`libsystemd` 机器码 `csdb=0`、`sb=0`、`ssbs=0`(仅见 BTI)——平台与发行版均未在这些库里下任何投机屏障。
- **前向 CFI 断层(单列,≠投机屏障)**:多语言云栈可执行页 `VmFlags bt=0`——`python3.14`/`_bcrypt`/`cryptography(_rust)`,以及 **Go 容器关键组件 `dockerd`/`containerd`/`runc` 静态 ELF `bti_props=0`**;而 `libc`/`libcrypto` 为 `[0,1]`。**BTI 属前向 CFI(防 JOP/ROP),不是 Spectre 投机屏障**;此条仅作"Go/Python/Rust 多语言云栈前向 CFI 部署断层"记录,不混作推测防护绕过。

## 5. 方向 A:`FEAT_DIT` 不是反投机屏障(ds 20261210-001 系列,cc 审核_v12c S3-closed)
三条硬结论:
1. **DIT 不防 v4/v1/MDP**:`DIT=1` 下 v4 `prime16 27.6/28.2%`、`prime32 50.8/53.2%`(DIT0/DIT1 近一致,`e1_v12.csv`),缓解臂全 0;v1 `mul` 窗 96.3% vs 96.3%、`ptr` 窗 8 升/9 降(无系统差异);MDP 别名 9.0 vs 非别名 10.6 tick,两态一致(cntvct 标定,未过 PMU)。
2. **真实 libcrypto 零屏障**:`OpenSSL 3.5.5` 真 `msr/mrs dit=0`、`csdb=0`、`sb=0`、`ssbs=0`。
3. **真实清零旁路=诚实未观测**:同函数内联场景 51.8%;真实 `OPENSSL_cleanse` 调用后 **三轮(v1.2/v1.2b/v1.2c)共 270 组 trial 全 0(未观测到旧值)**,但**三轮均未在同一二进制内立起 ≥30% 的内联阳性对照**,故严格记为「**未观测**」而非「已排除」;可利用性收敛为**静态缺口**(需内联/LTO/静态链接形态方可能成窗)。
- 诚实:DIT 本就只保特定算术指令数据无关时序、不覆盖控制流分支;上述属 DIT 规格范围,结论是"DIT 被高估",非"DIT 被攻破"。

## 6. L1-4 地基与方向 C 阴性
- **L1-4(Spectre-v4 稳定复现,已 S4 入库 8d20bd7;`ds 20261209-002-v1.3b/result.md`)**:`NON_ALIAS+CHASE3+prime16` 中位 **48.2%**(n=20,20/20 非零,max 53.8%);`DEFAULT+CHASE3+prime32` 中位 **51.2%**(n=10,10/10);`ALIAS_REPRO+CHASE3` 中位 **0.6%**(n=10,8/10,max 1.6%)→ 与 NON_ALIAS 约 **80×** 分离;`SSBS0_MIT`/`MIT_DSB` 均 **0.0%**;四核(prime16)中位 **28.0/27.2/27.6/29.6%**、极差比 **1.09×**。
- **方向 C(Phase0 跨核 L3,干净阴性)**:Core0 观测 / Core2 流式扫 64MB,20 对中位比 **1.0162**、`≥1.25×` **0/20**,L1 对照 1.0081 → **PHASE0-WEAK**。本机跨核 L3 争用不足以支撑裸金属申请;`resctrl`/MPAM 用户态接口缺失,未测 MPAM 消融。**可观测性数据,非跨租户利用。**

## 7. 修复建议(两层,供讨论,未实施)
**A. 现行硅片可立即落地的最小 Linux 内核修复**
1. **策略强制重放**:在 `ssbs_thread_switch()`(及 `exit_to_user_mode` 等关键边界,如信号/系统调用返回路径)中,若 `task_spec_ssb_force_disable(next)` 置位,则跳过 `alternative_has_cap_unlikely(ARM64_SSBS)` 早退、强制清零 `pt_regs->pstate` 的 `SSBS` 位(消除跨上下文切换持久性)。**诚实注明**:在硬件无陷入位前,这仍不防同一时间片内执行 `msr ssbs,#1` 后的窗口。
2. **观测面/文档对齐**:令 `/proc/<pid>/status`(或新增 `hw_ssbs` 字段)如实反映硬件 `SSBS` 位与策略位是否偏离;并在 `prctl(2)` 手册与 `Documentation/userspace-api/spec_ctrl.rst` 明确:ARM64 上 `PR_SPEC_FORCE_DISABLE` 仅锁定内核 `prctl` 接口、不能阻止同进程 EL0 指令修改。

**B. 长期根本架构修复(需 ARM ISA 扩展)**
- 建议 ARM 在 `SCTLR_EL1` 引入受内核控制的 EL0 `MSR SSBS` 写禁止/陷入位(`FORCE_DISABLE` 语义下由 EL1 锁死 EL0 修改权),真正补齐与 x86 `IA32_SPEC_CTRL.SSBD` 的权限对等。(现行 ARMv8.5/ARMv9 的 `SCTLR_EL1` 仅有异常进入默认值位 `DSSBS`,无按线程陷入 EL0 立即数写 `SSBS` 的 EL1 控制位;`HFGWTR_EL2`/相关机制属 EL2/EL3、不赋权 Guest EL1。)

## 8. 相关工作与差异化
- **Spectre-v1/v4 本身**(Kocher et al. 2018 等)为已知类;本文不主张新瞬态机制,而是 **ARMv9/Linux 的 SSB 缓解契约失配(B-②)+ 真实云默认姿态暴露面**这一系统/架构层结论。
- **Linux 内核 ARM64 `FEAT_SSBS` 实现与契约文档**(`proton-pack.c`、`process.c:ssbs_thread_switch()`、`prctl(2)`、`spec_ctrl.rst`)与 **Arm《Speculative Store Bypass (SSBS)》白皮书/架构参考手册**:划界——Arm 将 `PSTATE.SSBS` 设 EL0 可写服务运行时优化,而 Linux 把 `FORCE_DISABLE` 定义为 "cannot be undone",冲突源头在此。
- **ARM64 Erratum 3194386 / `ARM64_WORKAROUND_SPECULATIVE_SSBS`(LKML 2024,影响 N2/V2/V3、Cortex-X4 等;Neoverse-N2 对应勘误 3324339)**:它缓解 `MSR SSBS` **非自同步**引起的**瞬时(周期/微秒级)**窗及 `HWCAP_SSBS` 可见性;**与 B-② 正交不撞车**——B-② 是 EL0 合法写入在 `FORCE_DISABLE` 锁定后**长期持久(跨 33–35 次切换)且内核审计失明**,且隐藏 `HWCAP_SSBS` 不禁止 EL0 执行 `d503413f`(009 实测:Features 无 `ssbs` 而 `msr ssbs,#1` 仍生效)。
- **JIT 缺投机屏障**(V8/SpiderMonkey/Wasmtime 已在 ARM64 加 `csdb`/掩码):本文不走 LuaJIT 推测端到端(已知老机制、易撞构造墙),该向已撤回。
- **SpecCFI(Koruyeh et al., S&P 2020)**:硬件前向/后向 CFI 与推测执行正交——对应本文 §4 `BTI≠投机屏障` 及多语言栈 `bt=0` 断层单列口径。
- **GoFetch(Chen et al., USENIX Sec 2024)与 SLAP/FLOP(2025)**:聚焦 Apple Silicon 数据依赖预取器(DMP)在 `DIT` 下的边界/绕过;本文 §5 在**服务器端 ARMv9 Neoverse-N2(倚天 710)**实证 `FEAT_DIT` 不覆盖控制流分支与 SSB 存储旁路(含 MDP 别名时延),且默认 `OpenSSL 3.5.5` 未插 `dit`/`csdb`/`sb`。
- **SSBleed(HPCA'26,Azure N2 跨进程 MDP 打 WolfSSL/MbedTLS)**:本文不走跨进程 MDP 密钥恢复;B-② 是**缓解可被 EL0 解除**的契约层问题,非跨进程微架构信道。
- **CVE-2026-54875(OpenSSL SM2 标量乘 ARM64 非恒定时间,3.5.9 修;本机 3.5.5 受影响)+ Tuveri et al.(ACSAC 2018,早期 SM2/ECC 分支侧信道)**:仅在暴露面讨论中作"默认镜像受影响"的背景佐证,**不纳入主结论**。

## 9. 诚实边界与限制(随稿,必读)
- 所有泄漏实证为**同进程 + 自植合成秘密**(本机无 SMT,v4/SSB 本就限同进程);**不涉跨进程/跨租户/真实密钥**。
- "虚假保证"的精确范围:对**包含不可信同进程 EL0 代码**(JIT、原生插件、第三方 `.so`、脚本扩展)的进程内沙箱/加固模型,`PR_SPEC_FORCE_DISABLE` 是**非防篡改的软契约/可被静默撤销的失效保证**;在完全可信、无不可信 EL0 代码的单一域进程内,它对常规访存的 SSB 缓解**真实生效**(Arm A 0/16 为证)。
- "脱节" = `prctl` 策略视图 vs 硬件位,**seccomp 本身工作正常**,非"攻破 seccomp/硬件"。
- BTI = 前向 CFI,**非投机屏障**;前向 CFI 断层单列。
- 方向 C 为**可观测性**实验,非跨租户利用;M3 阴性**不支持**裸金属 MPAM 申请。
- 真实 `OPENSSL_cleanse` 路径三轮共 270 组**未观测**到旧值(阳性闸未立),**不写"已排除"**。
- 真实 python 实证含静态链接 caveat(§2.4);`ssbs_thread_switch()` 源码根因已对本机内核 7.0.0-42(7.0.14)做**版本/配置级**核对(009:`ERRATUM_3194386=y`),受零 sudo 限未反汇编本机 `vmlinux`(§2.1)。
- 一切绝对 cycle/tick「cntvct 标定,未过 PMU」;零 sudo。

## 10. 结论
在倚天 710 云实例的默认姿态下,对含不可信同进程 EL0 代码的沙箱/加固模型,平台主打的 SSB 缓解是**非防篡改的软契约**:`PR_SPEC_FORCE_DISABLE` 可被同进程 EL0 一条指令静默撤销、跨真实抢占持久、内核监控脱节(**B-②,x86 无可比契约**,根因在 `ssbs_thread_switch()` 早退不重放 `TIF_SSBD`);全机 222/222 进程脆弱、系统未加固、四主库零屏障;`FEAT_DIT` 被高估(不防 v4/v1/MDP);跨核 L3 争用在本机不足(方向 C 干净阴性)。我们给出现行 Linux 可落地修复与长期 ISA 扩展两层建议。

## 附:数据出处与 S3 追溯
| 结论 | 数据文件 | cc S3 |
|---|---|---|
| B-② 翻回+持久+脱节 | ds 20261210-002 / -002-v2(含 mt_result.txt per-thread) | 审核_ds_B001 / 002-v2 S3-pass |
| B-② 后果矩阵 | ds 20261211-007 b2v4_result.csv + disasm_b2v4 | 审核_007终审 S3-PASS |
| B-② 真 python | ds 20261211-008 m1py_result + disasm_m1py | 审核_008终审 S3-PASS |
| 暴露面 222/222 | ds 20261211-b2-exposure exposure.txt | cc 独立 awk 复核 |
| 全栈零屏障/CFI 断层(含 Go dockerd/runc) | ds 20261210-002-v2 b3_machinecode/bti_island | 审核_002-v2 S3-pass |
| 前向 CFI 五组件 + BHB×PROT_BTI | ds 20261210-003-v1.1 eb2a_v11.txt/eb2b_result.txt | 审核_003v11 S3 |
| 16B 恢复 5/5 满贯+互补 1.000 | ds 20261210-003-v1.1b(004 中 eb1_v12_clean.csv) | 审核_ds_003v11b S3-pass |
| 方向 A 三条(v4/libcrypto 零屏障/MDP) | ds 20261210-001-v1.1 / -v1.2(`e1_v12.csv`) | 审核_ds_v12c S3-closed |
| 方向 A cleanse 三轮 270 组未观测 | ds 20261210-001-v1.2 / v1.2b / v1.2c(`e3b_v12c.csv`) | 审核_ds_v12c S3-closed |
| 方向 C 阴性 | ds 20261210-004 m3_result/control | 审核_004终审 |
| L1-4 地基(48.2/51.2/0.6~80×/1.09×) | ds 20261209-002-v1.3b result.md / v4_v13b_matrix.csv | 既有 S4-pushed(8d20bd7) |
| §2.1 内核版本层核对 | ds 20261211-009-kverify `kverify.txt`(7.0.0-42 / `3194386=y` / Features 无 ssbs) | cc 独立复核 |

*本底本为 cc 的 S3 后 S4 汇总,仅收经 S3 核过且口径对齐的结论;并入 gemini S1 交叉核意见均经 cc 复核。011(L1-3 K=8 复现闸)仍悬置,不纳入本篇。源码根因(§2.1)经 009 零 sudo **版本/配置级**核对(非本机反汇编)、寄存器形 msr 未测(§2.1)均已按 cc 复核口径据实处理。*
