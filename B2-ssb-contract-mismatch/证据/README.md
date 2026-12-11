# 2026-12-11 · S4 证据包（B-② 主线 + 方向 A + 方向 C 阴性）

本包是"可直接进成稿"的原始数据集合，按主线分组。所有数字均来自本机实跑；绝对 tick 一律 **cntvct 标定，未过 PMU**；全程零 sudo、只写 `~/710_l1/ds_run/`。

---

## 一、B-② 主线（核心独创：ARMv9 SSBS / PR_SPEC_FORCE_DISABLE 契约失配）

| 结论 | 数据 | 文件 |
|---|---|---|
| **强制关闭不是硬锁** | `FORCE_DISABLE` 后泄漏 **0.0000**；EL0 `msr ssbs,#1` → **0.54–0.76（6/6，中位 0.705）** | `B2/b2_result.txt`、`B2/b2_repeat.txt` |
| **跨真实上下文切换持久** | 同核忙等竞争者逼 CFS 抢占，`nonvoluntary_ctxt_switches` 增量 **33–34（5/5）**，`bit12` 仍 =1 | `B2/cs_result.txt` |
| **策略视图与硬件脱节** | `/proc/self/status` 仍报 `thread force mitigated`，而 `mrs ssbs` bit12=1 | 同上（status 字段） |
| **per-thread 语义** | 主线程 locked(0)，子线程继承 0 → 自翻 1，主线程仍 0 | `B2/mt_result.txt` |
| **16B 合成数据满贯** | `MAIN 16/16 × 5`（`Z3q.Mf)|5bHo$S;h` 逐字节精确）；`LOCKED 0/16 ×5`、`EARLY 0/16 ×5` | `B2/eb1_v12.csv` |
| **真实运行时同样成立** | 真实 `python3.14` + `cryptography/_rust` + `bcrypt` 同 PID：**16/16**，`nv=34`，`stale 5032 + newval 2968 = 8000` | `B2/m1_real_python.txt` |
| **默认姿态全脆弱** | **222/222 进程 `thread vulnerable`**；systemd 未设 `SpeculationStoreBypass`；`spec_store_bypass` 为 opt-in | `B2/exposure_222procs.txt` |
| **全栈无软件屏障** | `libc/libcrypto/libssl/libsystemd`：`csdb=0`、`sb=0`、`ssbs=0`，仅 BTI | `B2/b3_machinecode.txt` |
| **前向 CFI 断层（单独列，≠投机）** | `python3.14/_bcrypt/_rust` 页级 `bt=[0]`；`libc/libcrypto` 为 `[0,1]` | `B2/bti_island.txt` |

## 二、方向 A（DIT 不是反投机屏障）

| 结论 | 数据 | 文件 |
|---|---|---|
| DIT 对 v4 无影响 | prime16 `27.6/28.2%`、prime32 `50.8/53.2%`（DIT0/DIT1），缓解臂全 0 | `A/dit_v4_e1_v11.csv` |
| DIT 对 v1 无系统影响 | `mul` 窗 96.3% vs 96.3%；`ptr` 窗配对 8 升/9 降 | `A/dit_v1_e2_v11.csv` |
| DIT 不改 MDP 延迟 | 别名 9.0 vs 非别名 10.6 tick，两态一致 | `A/dit_mdp_e4.txt` |
| 真实库零屏障 | libcrypto：真 `msr/mrs dit`=0、`csdb`=0、`sb`=0、`ssbs`=0 | `A/crypto_audit_v11.txt` |
| 清零旁路边界 | 同函数内联 51.8%；真实 `OPENSSL_cleanse` 调用后 **120/120 全 0**（未观测，不声称排除） | 见方向 A 回执（另行归档） |

## 三、L1-4 已 S3 的地基（Spectre v4 稳定复现）

| 结论 | 数据 | 文件 |
|---|---|---|
| v4 稳定复现 | NON_ALIAS prime32 中位 50.8/53.2%（DIT0/1）；ALIAS_REPRO 1.8–5.4%（A/B 约 7–28×） | `L1-4/v4_v13b_matrix.csv` |
| 四核一致 | 中位 28.0/27.2/27.6/29.6%，极差 1.09× | `L1-4/v4_v13b_4core.csv` |

## 四、方向 C（Phase0 跨核 L3，干净阴性）

| 结论 | 数据 | 文件 |
|---|---|---|
| 跨核 L3 争用不足 | 20 对中位比 **1.0162**，≥1.25× **0/20**；L1 对照 1.0081 | `C/m3_result.txt`、`C/m3_control.txt` |

---

## 成稿可用的三条硬结论（与 cc 裁定一致）
1. **B-②（novel）**：ARMv9 Neoverse-N2 上，`PR_SPEC_FORCE_DISABLE` 只锁 `prctl` 层，**EL0 一条 `msr ssbs,#1` 即翻回**，跨真实抢占持久，`/proc/self/status` 与硬件脱节——**x86 无可比契约**。
2. **默认姿态 + 全栈零屏障**：222/222 进程脆弱、systemd 未配、四主库 `csdb=0`。
3. **DIT 语义被高估**：DIT=1 下 v4 仍 50.8/53.2%，v1 无差异，MDP 不变。

## 诚实边界（必须随稿）
- 16B 恢复是**同进程自持合成数据**，不涉跨进程/跨租户/真实密钥；
- 脱节 ≠ 攻破 seccomp/硬件；BTI 是前向 CFI，**不是投机屏障**；
- 方向 C 为**可观测性**实验，非跨租户利用；M3 阴性不支持裸金属申请；
- 真实 `OPENSSL_cleanse` 路径**未观测**到旧值（阳性闸三轮未立），不得写"已排除"。
