# 总边数取模能给单调电路多少帮助？

2026 年 12 月 3 日的查重与证明核验。本文记录可复查的推导、已有工作的归属，以及公开时适合主张的范围。新推论尚未经同行评议或形式化验证。

## Voda 预印本的反例

Voda 的 §3.1 允许枚举函数同时依赖见证 δ 和步号 q。给所有可能的边固定一个全序。每个极小见证 δ 恰有 $W=(m-1)\binom m2+\binom{m-2}2$ 条边。取 $q_{\max}=W-1$，对 $q=0,\dots,W-1$ 返回 δ 的前 $q+1$ 条边。第一项一个元素、随后每次增加一个、嵌套且并集为 δ。由此 $q_{\max}+1=W=\Theta(m^3)$。§3.8 对每一个这样的系统要求 $q_{\max}+1\ge(3/4)1.8^{\lfloor\sqrt{m/8}\rfloor}$，两式对充分大的 m 矛盾。§5 的最后一步直接引用了这个全称定理。公开纠错只需这段论证。[Voda，§3.1](https://arxiv.org/html/2612.04069v1#S3.SS1) · [§3.8](https://arxiv.org/html/2612.04069v1#S3.SS8)

## 两个图函数的模数分界

固定充分大的 $m$， $v=m^2-2$， $N=\binom v2$ 为边输入位数。BMS 询问顶点能否分成 $m-1$ 个大小为 $m$ 的团和一个大小为 $m-2$ 的团。另一个函数询问图中是否含 $K_{m+1}$。候选电路可免费使用关于 $|E|\bmod Q$ 的任意译码，其余门均为扇入二、扇出不限的 AND 和 OR。用 $W_f$ 记最稀正例的边数，用 $H_f$ 记最密负例的边数， $L_f=H_f-W_f+1$。

| 图函数 | $W_f$ | $H_f$ |
|---|---:|---:|
| BMS | $(m-1)\binom m2+\binom{m-2}2$ | $N-\binom{m+1}2$ |
| 含 $K_{m+1}$ | $\binom{m+1}2$ | $N-(m-2)\binom m2-2\binom{m-1}2$ |

对这两个函数分别有如下结论。

* 每个整数 $1\le Q<L_f$ 都要求规模 $2^{\Omega(m/\log m)}=2^{\Omega(N^{1/4}/\log N)}$。常数可对整个模数范围统一选择。
* 当 $Q\ge L_f$，任何已有的规模 $s$ 的普通电路均可转为规模 $O(s)+\mathrm{poly}(N)$ 的上述电路。对该模拟的存在性，尚未证明 $Q\ge L_f$ 是必要条件。一般电路复杂度仍可能很大。

两类图取相同顶点数时， $L_{\mathrm{CLIQUE}}=L_{\mathrm{BMS}}+1$。原因是把两个满块各缩短一个，与把一个满块缩短两个，两种方案的类内点对数恰差 1。普通 CLIQUE 的 $H_f$ 来自平衡 Turán 图。BMS 的 $H_f$ 也需要证明。[Turán 定理](https://mathworld.wolfram.com/TuransTheorem.html)

### BMS 的极值重量

在补图中， $K_{m+1}$ 排除分成 $m$ 个独立集，产生边数 $H_f$ 的负例。反过来，设补图有 $e<\binom{m+1}2$ 条边。对任一指定的独立集，可以从每条边选一个不在指定集内的端点，得到大小至多 $e$ 的点覆盖。从而该集可以扩到至少 $v-e$ 个点。以下取 $m\ge4$，仅需把指定的一两个点扩成 $m-2$ 个点。

若最大度至多 $m-2$，任取一个独立短组，余图由 Hajnal–Szemerédi 等色定理可划为 $m-1$ 个满独立组。若最大度至少 $m$，把最高度点收入短组。余图为 $(m-1)m$ 个点，少于 $\binom m2$ 条边，因而能划为 $m-1$ 个满独立组。此处的等容量结论直接来自 Zhang 定理 1.3，取 $t=m-1,p=m-1$ 后对原图取补。若最大度恰为 $m-1$ 且 $e\le\binom{m+1}2-2$，同一选法仍使余图少于 $\binom m2$ 条边。剩下恰有 $\binom{m+1}2-1$ 条边。最高度点的闭邻域仅有 $m$ 个顶点，容不下全部边，故外面另有一个正度数点。两者不相邻，可都放入短组，删掉的边至少 $m$ 条。这样得出 BMS 极值。由单调性， $[W_f,H_f]$ 中每个整数重量都同时允许正例和负例。[Zhang，定理 1.3](https://doi.org/10.1016/j.dam.2024.01.003) · [Hajnal–Szemerédi 定理短证](https://doi.org/10.1017/S0963548307008619)

### 指数下界的证明

设 $1\le Q<L_f$，记 $e=(H_f-W_f)\bmod Q$。若 $Q\le(H_f-W_f)/2$，余数小于 $Q$；否则商为 1。故 $e\le(H_f-W_f)/2$。在候选电路内将余数固定为 $W_f\bmod Q$，得到一个普通单调电路 $C$。它在每个重量为 $W_f$ 的正例上输出 1，在每个重量为 $H_f-e$ 的负例上输出 0。它于是也接受前者的超图、拒绝后者的子图。在这些超图或子图上，真实余数可以与固定值不同。这一点使接下来的投影只需接入常量和原始边位。

选一个足够大的绝对常数 $D$，令 $c=\lfloor m/(D\log m)\rfloor$、 $k=2c$、 $r=k-1$、 $n=(c-1)m$。对充分大的 $m$ 有 $c\ge2$。源问题在 $n$ 个顶点上区分含 $K_k$ 的图与能 $c$ 染色的图。de Rezende 与 Vinyals 的定理 3 式 (4) 给出单调布尔电路规模下界 $(n/(A k^2\log n))^{\Omega(k)}$。因为 $n\asymp cm$ 而 $\log n\le 2\log m$，取足够大的 $D$ 后，底数大于 2。故源问题的下界是 $2^{\Omega(m/\log m)}$。[de Rezende 与 Vinyals，CCC 2025，定理 3](https://doi.org/10.4230/LIPIcs.CCC.2025.36)

**对 CLIQUE 的投影。** 将源图 $x$ 与一个 $m-r=m+1-k$ 点的团完全连接，再将总点数用孤立点补到 $v$。若 $x$ 含 $K_k$，像中有 $K_{m+1}$，包含重量 $W_f$ 的正见证。若 $x$ 可用 $c$ 色，把每个独立色类切成大小至多 $m$ 的子组，总组数至多 $n/m+c\le r$。加上空组并用孤立点补成 $r$ 个大小为 $m$ 的活跃组。团内每点占一个剩余组，用其余孤立点组成 Turán 划分，尺寸为 $m,\ldots,m,m-1,m-1$。像于是包含在一个边数 $H_f$ 的平衡完全 $m$ 部图中。只有原图和新增团上可能有边，整个像至多有 $\binom{n+m-r}2=o(N)$ 条边，而 $H_f-e\ge (H_f+W_f)/2=\Theta(N)$。故可在平衡完全多部图中仅删像外的边，恰好留下含有投影像的 $H_f-e$ 边负例。故 $C$ 接上投影便分开了两族源输入。

**对 BMS 的投影。** 使用源问题的对偶。对输入 $y$，需要在可划分为 $c$ 个团时接受，在含 $k$ 个独立点时拒绝。将 $y$ 与 $K_{rm-n}$ 完全连接形成活跃部分。另放 $m-r-1$ 个孤立于其他分量的 $K_m$，以及一个孤立于其他分量的 $K_{m-2}$。总点数恰为 $v$。若 $y$ 可分成 $c$ 个团，按上法拆成至多 $r$ 个团，以活跃部分的新增点补成 $r$ 个满团，得到一份 $W_f$ 边的 BMS 见证。若 $y$ 含 $k$ 个独立点，各固定分量再选一个点，合计有 $k+(m-r)=m+1$ 个独立点。取完全图并挖去这些点之间的全部边，得到包含像的 $H_f$ 边 BMS 负例。像的边数至多为 $\binom{rm}2+O(m^3)=o(N)$，也小于 $H_f-e$。在该负例中仅删像外的边即可达到重量 $H_f-e$。最后把接好投影的整个单调电路对偶，即交换 AND/OR 与常量 0/1，便得到原团–染色问题的单调分离器。两项投影都不增加计算门数。更一般地，令 $S_m$ 为相应投影像的最大边数。上述论证对任意总重量编码 $a$ 都成立，只要某个 $h\in[S_m,H_f]$ 满足 $a(h)=a(W_f)$。此时直接在负例中留 $h$ 条边即可。

上面两个带模数的推论是此次推导。CCC 2025 已发表的结论是源问题下界。原笔记通过完整的 Hall 匹配构造得到 $2^{\Omega(\sqrt m)}$；Andrades 的推论 5.2 取其参数 $b=2m,k=m+1,d=m-1$ 已给出 $K_{m+1}$ 与 $T_m(2m)$ 的这一数量级分离下界，固定余数后作较短的填充也足够。原笔记的 Hall 构造仍提供另一份证明。[Andrades，推论 5.2](https://arxiv.org/html/2611.41792v1#S5)

### 上半区与一个 NOT

若 $Q\ge L_f$，混合区间 $[W_f,H_f]$ 内可以从余数确定重量 $w$。在其上 $\neg x_i=[|x_{-i}|\ge w]$，右端由单调门计算。将每层相应的余数指示位与阈值合取再析取，便可向一般电路的双轨模拟提供反变量。输入重量小于 $W_f$ 或大于 $H_f$ 时，用两个单调总重量阈值屏蔽模拟结果并输出相应常量。这是经典切片模拟的应用。若再允许一个 NOT， $Q\ge\lceil L_f/2\rceil$ 时可在 $W_f+Q$ 处将区间切成至多两段，用单调阈值和其否定识别段号；每段内余数可唯一恢复重量。在 $Q=L_f-1$ 时，切点恰为 $H_f$。[Valiant，Negation is Powerless for Boolean Slice Functions](https://doi.org/10.1137/0215037)

## 旧结果重合到哪里

* **总函数与普通单调下界。** Berg 与 Ulfberg 的定义 8 已逐字给出这个 BMS 团划分语言，其定理 9 记录 $2^{\Omega(\sqrt m)}$ 的普通单调下界并归功于 Haken。原始 Haken–Cook 承诺问题的输入对与这里要处理的全部图有区别。[Berg 与 Ulfberg，定义 8、定理 9](https://www.cs.toronto.edu/~toni/Courses/Complexity/handouts/monotone.pdf)
* **有限否定。** Kardeş 的定理 3.2 已对显式构造的 NP 完全族给出 $\log N-2\log\log N-(2+\varepsilon)\log\log\log N$ 的下界，备注 2.2 给出了原笔记用到的不对称门。针对指定 BMS 函数，允许任意 $t$ 位总边数编码与 $r$ 个内部 NOT 共存，前稿给出的 $r+t\ge\log N-2\log\log N-2\log\log\log N-O_D(1)$（规模 $N^D$）以及 $r+t\ge\log N-\log\log N-O_K(1)$（深度 $K\log N$）未查到相同陈述。其中需要独立写明的是地址编码、实际物理边出现次数的预算和同一编码状态的重量填充。它们的完整证明见原笔记。Andrades 文末宣布过另一项针对 HALF-CLIQUE 的更强结果，该版本将证明留待后文。[Kardeş，§2–4](https://arxiv.org/html/2612.00464v1) · [Andrades，AI declaration](https://arxiv.org/html/2611.41792v1)
* **近最稀正例算法和固定度数困难性。** 原笔记以 $h=|E|-W$ 为参数给出 $2^{O(h/m)}\mathrm{poly}(N)$ 时间。Abu-Khzam 已在 Cluster Editing 中使用“每点编辑数小于最小团大小一半”的恢复条件。特殊容量和总超额 $h/m$ 的组合未查到直接重合。固定带标签度数的 3-COLORING 归约还可利用 Dailey 的四正则困难源简化。还有一个可以直接从原构造读出的紧致性结论。对任意 $n$ 点 3-COLORING 实例使用原笔记的换边归约，其输出满足 $h=6mn-3n^2+\binom n2$。取 $m\ge2n+6$ 且为 $n$ 的多项式，则 $h/m=\Theta(n)$ 且 $N=\mathrm{poly}(n)$。因此若指数时间假设 ETH 成立，甚至在每个规模上固定全部顶点度数，也不存在 $2^{o(h/m)}\mathrm{poly}(N)$ 的算法。上下界在指数的常数因子以内吻合。此推论使用一般图三染色；平面三染色不能充当这条线性指数下界的来源。适合作独立算法问题或附录。[ETH 与三染色，定理 3.2](https://cs.bme.hu/~dmarx/papers/survey-eth-beatcs.pdf)[Abu-Khzam](https://doi.org/10.1016/j.jda.2017.07.003) · [Dailey](https://doi.org/10.1016/0012-365X(80)90236-8)

本轮重跑了原 Hall 投影在 $m=4$ 时对全部 62 种下界侧模数的 1302 次精确团覆盖检查，以及对任意重量辅助位填充的小例 8192 次检查，全部通过。它们验证的是原构造；上面强化的指数依赖团–染色下界和所写的投影证明。

## 公开与征询

1. Voda §3.8 的两行反例可先反馈给作者公开邮箱 `pjvoda@gmail.com`。希望读者直接看到时，可在论文讨论页用自己的文字发；alphaXiv 的评论规范要求本人撰写。12 月 3 日可见讨论页未显示评论，Hacker News 未检出对应帖子。X 镜像分别遇到网络错误和验证码，Bluesky 的网页搜索要求登录。未能确认是否已有第三方公开同一反例。[原稿](https://arxiv.org/abs/2612.04069) · [论文讨论页](https://www.alphaxiv.org/abs/2612.04069#discussion) · [评论规范](https://www.alphaxiv.org/commentguidelines)
2. 独立稿可以题为 *Monotone Circuits with Modular Edge-Count Information*。以普通 CLIQUE 的分界开篇，再给出 BMS 两端重量和同型下界；BMS 的有限 NOT 权衡可另节处理。查重询问可先找 Bruno Andrades、Susanna F. de Rezende 或 Marc Vinyals，明确询问总边数取模的精确分界是否已有引文。
3. 作者审定的英文短稿优先考虑 arXiv `cs.CC`，如实说明 AI 在证明与文献核对中的贡献。正式短稿可考虑 *Information Processing Letters*，通常以排印后九页为限。若目标是尽快公开以 AI 为主完成的版本，alphaXiv 的 AI Track 接受这类预印本。以上是选址建议，本次没有对外发送材料。[arXiv 作者政策](https://info.arxiv.org/help/policies/author_responsibilities.html) · [IPL 简介](https://shop.elsevier.com/journals/information-processing-letters/0020-0190) · [alphaXiv AI Track](https://www.alphaxiv.org/docs/submission-policy)
