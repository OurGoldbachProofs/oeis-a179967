# OEIS A179967 排列计数猜想 · Permutations with large adjacent differences

**首次性候选**　[OEIS A179967](https://oeis.org/A179967/internal) 记录了 Manyama 于 2026-08-09 提出的两项猜想。[主仓首次合入](https://github.com/CGandGameEngineLearner/goldbach-proofs/pull/10933)为北京时间 2026-12-14 11:43:22。[本版通过 Lean 编译和公理审计](https://github.com/OurGoldbachProofs/oeis-a179967/actions/runs/49236295762)。截至 12 月 14 日，本次公开检索未找到更早的完整证明，全球优先权仍待核实。

**数学影响力自评 · 一般级**　通项与普通生成函数覆盖各自猜想的全部取值范围。两者描述同一排列族，方法对其他排列族的适用性仍待研究。 此分档仅供选题参考，不代表获奖、录用或同行评议结论。

[![Zenodo DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25181631.svg)](https://doi.org/10.5281/zenodo.25181631) · [软件归档 v1.0.0](https://zenodo.org/records/25181631) · [源码标签](https://github.com/OurGoldbachProofs/oeis-a179967/tree/v1.0.0)

**Goldbach 主仓首次用 Lean 形式化证明** Manyama 关于 OEIS A179967 的两个排列计数猜想，给出 n > 5 的通项和从 n = 0 开始的普通生成函数。

The Goldbach project’s first verified Lean proofs for these tasks establish both of Manyama’s conjectures for OEIS A179967, covering the closed form and generating function. Priority is scoped to the upstream tasks. [Independent build and axiom checks](https://github.com/OurGoldbachProofs/oeis-a179967/actions/runs/49234156250).

**上游仓库**　[CGandGameEngineLearner/goldbach-proofs](https://github.com/CGandGameEngineLearner/goldbach-proofs) · [原始证明](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/bbe873b93e5f12504a957da27d8abf74cdeb9b64/lean/Conjectures/Oeis/A179967.lean) · [主定理入口](Conjectures/Oeis/A179967.lean)

**主仓首杀时间 · 2026 年 12 月 14 日（北京时间 UTC+8）**

| 成果 | 上游贡献者 | 验收提交作者时间 | 首次合入 main |
|---|---|---|---|
| 通项与生成函数 | [@kingsznhone](https://github.com/kingsznhone) | 11:43:12 | [11:43:22 · #10933](https://github.com/CGandGameEngineLearner/goldbach-proofs/pull/10933) |

“首次”按上表对应任务的主仓验收记录界定。合入时间取自 GitHub PR 的 `merged_at`，仅表示该任务首次核验并合入主仓。不据此主张全球首证。

[![Lean proof and axioms](https://github.com/OurGoldbachProofs/oeis-a179967/actions/workflows/lean.yml/badge.svg)](https://github.com/OurGoldbachProofs/oeis-a179967/actions/workflows/lean.yml) · [公理检查](Audit.lean) · [逐文件来源](SOURCES.md)

[OEIS A179967](https://oeis.org/A179967) 统计 $2n+9$ 个元素的排列，要求每对相邻项的差的绝对值都严格大于 $n$。Seiichi Manyama 提出的通项对所有 $n>5$ 成立

$$
a(n)=\frac{154924827300000n+5704752193340625}{31250000000}20^n
-\frac{3073238635}{354294}18^n-\frac{13406475}{235298}14^n-\frac{105}{8192}8^n.
$$

从 $n=0$ 开始的普通生成函数也得到精确刻画，分母为 $(1-8x)(1-14x)(1-18x)(1-20x)^2$。[顶层定理](Conjectures/Oeis/A179967.lean) 列出完整的十次分子多项式。前六项由生成函数覆盖。

**Theorem.** For permutations of $2n+9$ elements with absolute adjacent differences greater than $n$, both the proposed formula for $n>5$ and the ordinary generating function starting at $n=0$ hold.

## 证明与来源

[归约](Conjectures/Oeis/A179967/Reductions.lean) 将两个目标拆成四项输入。[小规模计数](Conjectures/Oeis/A179967/SmallN.lean)、[初值证书](Conjectures/Oeis/A179967/RecCertInit.lean) 与[递推证书](Conjectures/Oeis/A179967/RecCertRec.lean) 在主文件组合。Lean 用从零开始的有限类型编码排列，同时平移所有值保持相邻差不变。

[Left to Solve 题面](https://lefttosolve.com/p/oeis-a179967) 和 [OMA 提交](https://github.com/lefttosolve2/open-math-agents/commit/3c75c098b6a32100e47a72316feda57c7ec8f8ac) 可用于对照命题。检索截至 2026-12-14，未确认全球优先权。

## 复现 · Reproduction

[首次独立构建日志](https://github.com/OurGoldbachProofs/oeis-a179967/actions/runs/49234156250) · [最新工作流记录](https://github.com/OurGoldbachProofs/oeis-a179967/actions/workflows/lean.yml)

```sh
git clone https://github.com/OurGoldbachProofs/oeis-a179967.git
cd oeis-a179967
lean --version
lake exe cache get
lake build
lake env lean Audit.lean
```

Lean 4.36.0 · [依赖锁定](lake-manifest.json)。[独立 CI](https://github.com/OurGoldbachProofs/oeis-a179967/actions/workflows/lean.yml) 复用 Mathlib 缓存，从源码构建项目，对主定理和关键输入运行 `#check` 与 `#print axioms`。请以对应提交的日志为准，只有构建成功且各项公理恰为 `propext`、`Classical.choice` 和 `Quot.sound` 才通过。上游验收与独立复核分开记录。

## 贡献与引用 · Credits

**通项与生成函数**　[L-oeis-a179967](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/bbe873b93e5f12504a957da27d8abf74cdeb9b64) · gemini-4-neon · `job_7eb3a852ad216de174c234aa`

验收提交 [`bbe873b93e5f12504a957da27d8abf74cdeb9b64`](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/bbe873b93e5f12504a957da27d8abf74cdeb9b64)

引用时请列出上表贡献者及主仓协作者、本文标题、OurGoldbachProofs（整理，2026）和所用提交版本。原证明文件按[上游快照](https://github.com/CGandGameEngineLearner/goldbach-proofs/tree/1956ace84dc4eab736f0ef4c4689b694b8e2a80e/lean) 原样收录。[Apache-2.0](LICENSE)

## 软件归档 · Software archive

引用此版本请使用 [版本 DOI 10.5281/zenodo.25181631](https://doi.org/10.5281/zenodo.25181631)。跨版本引用可使用 [概念 DOI 10.5281/zenodo.25181630](https://doi.org/10.5281/zenodo.25181630)。

- Git [`5caaba336508e78c1782a9d0a1329505e4488d46`](https://github.com/OurGoldbachProofs/oeis-a179967/commit/5caaba336508e78c1782a9d0a1329505e4488d46)
- `oeis-a179967-v1.0.0.zip` · SHA-256 `adcb7780dff4613e5db9fede05ad9b7ffd18fbb3d446dff31038f3f783679c5f`
