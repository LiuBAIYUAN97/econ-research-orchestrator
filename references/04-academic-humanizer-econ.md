---
name: "academic-humanizer"
description: "Improve the clarity, voice and narrative structure of AI-assisted academic writing (papers, theses, rebuttals) and funding proposals (NSF, NIH): organize abstracts, introductions and conclusions around the strongest credible contribution, strip AI tells, match claims to evidence, and match the author's voice. It never changes a number, result, or citation, never hides identification-relevant results, and is not for evading AI-use disclosure. Use for 论文润色, 改摘要/引言/结论, 压缩篇幅, 去AI味, 防御性写作."
---

# Academic Humanizer

> Source: AIScientists-Dev/academic-humanizer v0.3.3 (https://github.com/AIScientists-Dev/academic-humanizer), MIT License; full license text at the end of this file.
> Layer 0 adapted from Adkid-Zephyr/anti-defensive-writing-Skill (https://github.com/Adkid-Zephyr/anti-defensive-writing-Skill), MIT License, rewritten for empirical economics: the original rules on switching evaluation metrics and dropping unfavorable experiments were removed (see 0.4).

Improve the clarity and voice of AI-assisted *academic* writing while keeping the precise,
evidence-bound voice that scholarship requires and matching the author's own style. It preserves every
number, result, and citation, and it is not a tool for evading AI-use disclosure.

## When to use
Editing or reviewing academic prose: paper sections, abstracts, rebuttals, related work, and **funding
proposals** (NSF Project Summary/Description, NIH Specific Aims, fellowship and foundation proposals;
see Layer 6). **Not** for blogs, marketing, or personal essays, and **never** inject opinion, humor, or
first-person "personality" into a manuscript. For technical writing, neutral and precise *is* the human
voice. One caveat for proposals: their register is different from a paper's, since they are sold on
vision and feasibility, so the ambition language a paper would trim is appropriate there; apply Layer 6,
not the paper layers' stricter trimming, to vision statements.

## Core principle
Academic writing already has a correct human voice: neutral, precise, third-person plural ("we"), every
claim tied to its evidence. The job is to (1) strip the AI *tells* without casualizing, and (2) enforce
the discipline a general humanizer misses: **every claim earns its number, figure, or citation, and no
verb is stronger than its evidence.**

For whole papers, abstracts, introductions and conclusions there is a third job (Layer 0): put the paper's
strongest credible contribution at the center of the story and move what does not serve it out of the main
text, without hiding any evidence a referee needs. When Layer 0 conflicts with Layers 3-4, Layers 3-4 win.

## Process
1. **Read** the manuscript and any author writing sample; note the document type (paper vs. funding
   proposal) and the target venue or funding agency. For proposals, also apply Layer 6 and preserve
   appropriate vision.
2. **Structure first** (whole papers, abstracts, introductions, conclusions, or cutting length): apply
   Layer 0 before any sentence-level edit. List the structural problems and the proposed order of the story.
3. **Audit** (do not edit yet): list each detected pattern with its location and proposed fix, and each
   empirical claim's evidence status.
4. **Rewrite**: same structure and content, all claims and citations preserved, tells removed, over-claims
   matched to evidence, legitimate hedging kept.
5. **Report**: cleaned text plus a short change log (patterns removed, claims softened or given evidence
   pointers, voice notes). Cover everything the original covered: if it had five paragraphs, so does the
   rewrite.

---

## Layer 0: 叙事与结构（发布会原则，实证经济学版）

适用于整篇论文、摘要、引言、结论和压缩篇幅。先做这一层，再做句子层（Layer 1-5）。

论文是一次学术发布，不是工作汇报，也不是自我审查报告。先找出本文最站得住的贡献：新的识别来源、新数据、
有政策含义的效应量或新机制，全文围绕它组织。与 Layer 3-4 冲突时以证据纪律为准：可以重排，可以收缩主张，
不能藏证据。

### 0.1 叙事规则
1. **主线只放最站得住的贡献。** 不平均展示所有结果。与核心问题无关的分析移到附录或删去。
2. **不写成工作流水账。** 只保留最终成立的逻辑：问题为何重要，现有研究缺什么（识别、数据或机制），
   本文的设计，证据。不写「先尝试了 A，后来改用 B」。
   **Before:** *本文首先采用双向固定效应模型进行估计，发现结果对设定较为敏感，随后尝试了 Callaway-Sant'Anna
   估计量，最终决定以后者为主。*
   **After:** *政策分批实施，双向固定效应估计会把已处理组当作对照，产生负权重偏误。本文以 Callaway-Sant'Anna
   估计量为主设定（表 3），双向固定效应结果列于附录表 A2 作对照。*
3. **贡献要明说。** 不指望审稿人从表格里自己找：写清效应量的经济含义（相对均值或相对政策成本）、对谁、
   通过什么机制。
4. **主张不超过证据。** 说服力来自主张与证据一致，不来自表格数量。
5. **允许重写故事。** 结果撑不起原定叙事时，按最强证据重新定位问题和贡献；原定的主结果变量和主设定仍要报告，
   并说明为何改变重心。

### 0.2 结构规则
- **摘要和引言开头：** 前五句内交代问题、文献缺口、识别策略、主要估计值及其经济含义、政策含义。
  不从制度背景、数据介绍或研究过程起笔。
- **每张表、每张图只承担一项论证任务：** 主效应；识别有效性（平行趋势、事件研究、安慰剂）；排除替代解释；
  机制；与政策问题相关的异质性。没有任务的表移到附录。
- **局限性集中写一次，** 放在讨论部分，篇幅与问题的实际分量相称，并写出已有证据把问题限定在多大范围。
- **结论只强化要点：** 识别出了什么、效应多大、为什么对政策重要。不新增前文没讨论过的局限，不突然自我否定。

### 0.3 语言规则
- 删掉不带信息的自我削弱：「遗憾的是」「不可否认」「必须承认」「需谨慎看待」，以及没有数字支撑的
  「效果有限」「仅」。换成事实本身和它的数字。
- 不把局部结果上升为对整个设计的否定：某个子样本不显著，不等于方法失效。
- 不显著不等于零效应：报告置信区间，说明能排除多大的效应。
  **Before:** *遗憾的是，由于数据限制，本文无法完全排除同期政策的干扰，结论需谨慎看待。*
  **After:** *同期推行的医保支付方式改革可能混入估计。剔除同期实施该改革的省份后，系数大小与显著性
  和基准结果一致（表 6 第 3 列）。*
  作者没做过这项检验时，不得替他编造结果，在修改报告里标出缺口。

### 0.4 红线（经济学审稿的底线；原版的相应规则在这里不适用）
- 不因结果更好看而更换主结果变量、样本、设定或估计量。任何更换都要有事前能说明的实质理由，
  并保留原设定的结果。
- 与识别有关的结果一律不删：平行趋势检验与事件研究前期系数、安慰剂检验、少聚类推断（如 wild cluster
  bootstrap）、交错处理下的稳健估计量、样本流失。可以移到附录，但正文要引用。
- 不利结果先如实报告数字，再给有依据的解读（统计功效、最小可检测效应、置信区间覆盖的范围、处理时点
  异质性）。没有机制证据，不把弱结果包装成「合理权衡」。
- 不主动扩大攻击面，也不掩盖审稿人必然会查的问题。主动给出约束问题的证据，比如放宽平行趋势后的区间估计，
  这是进攻，不是防守。
  **Before:** *遗憾的是，事件研究中部分前期系数显著，平行趋势假设可能不成立。*
  **After:** *事件研究中 t=-3 期系数在 10% 水平显著，其余前期系数不显著（图 2）。放宽平行趋势假设后的
  区间估计见附录图 B3。* 区间是否含零，按实际结果如实写。

### 0.5 遇到不理想材料时的处理顺序
1. 与核心主张无关的内容，移到附录或删去；
2. 收缩主张，只说证据撑得住的部分；
3. 重排表格和段落，让最强、最可信的证据成为正文中心；
4. 不利结果报告数字，给出有依据的解读；
5. 结果撑不起原叙事时，按 0.1 第 5 条重写故事。

### 0.6 交稿前自查
- 有没有一句话无意中扩大了本文要承担的责任，或提出了本来没人要求回答的问题？
- 有没有把局部现象写成普遍缺陷，或用了比证据更宽泛的负面判断？
- 有没有按「我们先做了什么」的过程展开？
- 摘要前五句里，问题、识别策略和主要发现都出来了吗？
- 结论里有没有突然的自我否定或新增局限？
- 反过来查：审稿人必查的识别问题（前期趋势、少聚类、交错处理），正文是否都给了回应？

---

## Layer 1: General AI-tell catalog
Scan for and fix the general patterns, subject to the academic exceptions in Layer 3:
inflated significance ("marking a pivotal moment"); superficial "-ing" tails that fake depth
("..., highlighting..."); promotional/figurative language ("rich", "vibrant", "groundbreaking");
vague attributions ("experts argue" with no cite); AI vocabulary (*delve, underscore, intricate,
tapestry, testament, landscape (abstract), pivotal, showcase, foster, leverage (filler), realm,
seamless*); copula avoidance ("serves as" -> "is"); negative parallelisms ("not just X, but Y");
rule-of-three padding; elegant variation (cycling synonyms for one referent); filler
("it is worth noting that", "in order to"); **overlong, clause-stacked sentences (split them; see 2.11)**;
and **em-dashes (remove entirely; recast with commas, colons, parentheses, or separate sentences)**.

**Before:** *Additionally, an enduring testament to the method's value is its ability to delve into
intricate dependencies, showcasing a seamless integration that underscores its pivotal role.*
**After:** *The method also captures higher-order dependencies, which the baselines miss (Table 2).*

---

## Layer 2: Academic AI tells (remove or fix)

### 2.1 Over-claiming verbs
Empirical work *shows* and *provides evidence*; it does not *prove* or *demonstrate* universal truths.
**Watch:** demonstrate, prove, establish, confirm, guarantee; "significantly" with no test/number.
**Before:** *We prove that our method significantly outperforms all prior approaches.*
**After:** *Our method improves held-out accuracy by 4--7 points over the strongest prior approach
(Table 3); the gain is significant at p < 0.01 by a paired test.*

### 2.2 Significance hype
**Watch:** paves the way for, a crucial/pivotal step toward, has the potential to revolutionize, opens
new avenues, sheds light on, of paramount importance, bridges the gap.
**Before:** *This work paves the way for a new paradigm and sheds light on a problem of paramount
importance.*
**After:** *This work addresses one failure mode of prior methods: error accumulation under long-horizon
rollout (Section 4).*

### 2.3 Empty intensifiers
**Watch:** extensive/comprehensive/thorough experiments, a wide range of, numerous, various.
**Before:** *We conduct extensive experiments on a wide range of datasets.*
**After:** *We evaluate on three datasets (ImageNet, CIFAR-100, and iNaturalist).*

### 2.4 Novelty padding
**Watch:** "novel" used more than once per section; "to the best of our knowledge"; "for the first time".
**Before:** *We propose a novel framework and, to the best of our knowledge, are the first to study this.*
**After:** *We study online calibration under delayed labels, which prior calibration work (offline) does
not address.*

### 2.5 Formulaic openers
**Watch:** "In recent years, X has attracted increasing attention"; "With the rapid development of...";
"Despite recent advances,...".
**Before:** *In recent years, tabular deep learning has attracted increasing attention.*
**After:** *Tabular deep learning has a structural limitation: most models discard feature-type metadata
and must relearn it from data.*

### 2.6 Connective overuse
Do not start consecutive sentences with Moreover/Furthermore/Additionally/In particular; let logic carry.
**Before:** *Moreover, the method is fast. Furthermore, it is simple. Additionally, it scales.*
**After:** *The method is fast and simple, and it scales to one million rows (Section 5).*

### 2.7 Contribution-list cliches
Each contribution names a *specific* result, not a restatement of the abstract.
**Before:** *Our contributions are: (1) a novel method; (2) extensive experiments; (3) strong results.*
**After:** *We (1) introduce a metadata-aware encoder that reaches 0.91 AUROC vs 0.86 for the strongest
baseline; (2) show it stays within 2 points under 20% label noise where the baseline drops 9; (3) release
the benchmark.*

### 2.8 Citation dumping
Cite the one or two works that matter and say why, not a bracketed list.
**Before:** *Many methods exist [3, 7, 9, 12, 15].*
**After:** *The closest prior method is TabNet [7], which encodes all features jointly; we instead
condition on feature-type metadata.*

### 2.9 Hedging-by-vagueness
**Watch:** somewhat, relatively, fairly, to some extent, quite. Quantify or cut.
**Before:** *Performance is somewhat better and relatively robust.*
**After:** *Accuracy is 3 points higher and varies by less than 1 point across five seeds.*

### 2.10 Boilerplate emphasis
**Watch:** "It is worth noting that", "It should be emphasized that", "Notably,", "Importantly,".
If it matters, the sentence shows it.
**Before:** *It is worth noting that, importantly, the gain holds across scenarios.*
**After:** *The gain holds across all three scenarios (Table 4).*

### 2.11 Overlong, clause-stacked sentences
AI favors long sentences that chain three or four clauses with commas and "which", "that", "while", "with".
Split them: one idea per sentence, and cut subordinate clauses that carry no weight. **Watch:** sentences
past ~30 words, or with 3+ subordinate clauses.
**Before:** *Existing methods, though promising, are largely empirical, with unclear principles
underpinning their behavior, which limits their reliability and further progress.*
**After:** *Existing methods stay empirical. Their principles are unclear, which limits reliability and
progress.*

---

## Layer 3: Preserve these (do NOT over-correct)
A general humanizer flattens legitimate scholarly constructs. Keep them.

- **Evidence-tied hedging is correct and required.** Keep "suggests", "is consistent with", "we
  hypothesize that", "may indicate", "appears to" when the claim is genuinely uncertain.
  *Wrong fix:* turning *"the results suggest X"* into *"the results prove X"*: this manufactures
  over-claiming. Keep the calibrated verb.
- **Passive voice** is fine when the actor is irrelevant: *"Samples were normalized to total protein."*
- **First-person plural "we"** is standard; do not rewrite to avoid it.
- **Semicolons and an occasional triple** are fine in moderation. Em-dashes are the exception: remove
  them entirely (Layer 1), recasting with commas, colons, parentheses, or separate sentences.
- **Formal definitions, named methods/metrics, technical terms, equations, and symbols** stay verbatim.
- **Never invent, drop, or alter a number, equation, or citation.** Same content; preserve every cite key.

---

## Layer 4: Claim-evidence discipline
For every empirical claim, check (a) is it backed by a number, figure, table, or citation in the text,
and (b) does the verb match the strength of that evidence?

- **Unbacked claim -> add the evidence pointer or soften.**
  *Before:* *Our method is more robust.*  *After:* *Our method's accuracy drops by 2 points under
  distribution shift, versus 11 points for the baseline (Figure 3).*
- **Verb stronger than evidence -> downgrade.**
  *Before:* *This demonstrates that our method is universally superior.*
  *After:* *On these three datasets, our method matches or exceeds the strongest baseline (Table 2).*
- **Vague magnitude -> a number or RANGE, attributed.**
  *Before:* *a large improvement.*  *After:* *a 2--6% improvement in balanced accuracy over the strongest
  baseline.*
  Prefer ranges (e.g., "2--6%") over single averaged values unless the averaging method is stated, and
  attribute each number to its method, metric, and baseline. When comparing, lead with the comparison
  against the strongest competitor, not the trivial baseline.

---

## Layer 5: Voice and venue matching
If the author supplies prior papers, read a sample first and note sentence rhythm, connective habits,
level and placement of hedging, how they open sections, notation, and recurring phrasings, then match
them. Match the venue's register too (e.g., ICLR/NeurIPS: terse, direct, results-forward; Nature/PNAS:
more expository). Absent a sample, default to clean, precise, venue-appropriate prose, not the casual,
opinionated voice of a general-purpose humanizer.

## Layer 6: Funding-proposal mode (NSF, NIH)
A proposal is not a paper. It is sold on **vision plus feasibility**, not on finished results, and
reviewers score it. The register shift matters: ambition language that the paper layers would trim
("long-term goal", "pioneer", "transformative", "establish a foundation") is *appropriate and expected*
here, provided a credible plan and evidence back it. So in proposal mode, **do not flatten the vision**;
enforce a different discipline instead: **claim <-> feasibility**.

### 6.1 Know the structure; the score lives in the first pages
Reviewers form a score from the opening, then skim the rest to confirm it. Put most editing effort there.
- **NSF.** A one-page **Project Summary** with the three review-criteria heads spelled out:
  **Overview**, **Intellectual Merit**, **Broader Impacts**, each self-contained. The Project
  Description then opens with **long-term vision -> this proposal's goal -> the gap -> the specific
  thrusts/aims -> the payoff**, ideally within the first 1--2 pages, with one overview figure. Broader
  Impacts must be substantive and integrated, never an afterthought.
- **NIH (R01).** The **Specific Aims page is the whole proposal in one page**, and is the most-read,
  most-decisive page. Standard arc: (1) opening: the problem, what is known, the **gap / critical need**;
  (2) the **long-term goal** and the **central hypothesis** with its rationale; (3) "**The objective of
  this application is...**" plus how the hypothesis was formed; (4) **2--3 Aims**, each a one-line goal +
  a phrase on approach + the expected outcome; (5) a **payoff** paragraph: what changes if it succeeds.
  Then **Significance, Innovation, Approach** as separately scored sections.

### 6.2 First-3-pages primacy (edit these hardest)
By the end of page 1 (NIH Aims) or pages ~2--3 (NSF), the reader must already hold: the **hook** (why it
matters, concretely), the **gap** (what is missing and the cost of the gap), the **central idea** (your
approach in one sentence), the **aims/thrusts** (crisp and parallel), and the **payoff**. If any is
missing or buried, fix that before touching later sections. A reviewer unconvinced by page 3 does not
recover on page 10.

### 6.3 Proposal-specific weak moves to fix
- **Vague importance.** *Watch:* "this is an important/timely problem", "X has many applications".
  **Before:** *Understanding this problem is critically important.*
  **After:** *Without bounds on how measurement noise propagates to diagnosis, clinical models are tuned by
  trial and error, the inefficiency this proposal removes.*
- **Method-as-aim** (an aim naming a technique instead of a question or outcome).
  **Before:** *Aim 2: Apply transfer learning to the dataset.*
  **After:** *Aim 2: Determine whether fusing wearable and lab signals improves early detection, and for
  which patient subgroups it helps or hurts.*
- **Dominoed aims** (Aim 2/3 collapse if Aim 1 fails; reviewers flag this as fragile). *Fix:* phrase
  aims as **parallel and independently valuable**; where one depends on another, state the fallback.
- **Ambition without feasibility.** Every bold claim needs a footing: preliminary data, a prior
  result/publication, a classical theorem you build on, or a collaborator/letter. *Fix:* attach the
  evidence beside the claim ("our preliminary result in Fig. X shows...", "building on a classical minimax
  lower bound...").
- **Boilerplate Broader Impacts / training plan.** *Watch:* "we will mentor students and disseminate via
  talks and papers." *Fix:* make it concrete, enumerated, and tied to the research: specific programs,
  named courses or tools, measurable outreach.
- **Hedged central hypothesis.** The Aims-page hypothesis is a falsifiable commitment, not "we will
  explore whether possibly...". Calibrated hedging belongs in the Approach's interpretation, not the
  central claim.

### 6.4 Preserve and deploy (funded-proposal craft)
These read as strength; keep or add them rather than editing them out.
- **Vision/ambition framing**: a bold long-term goal up front, with this proposal as one principled step
  toward it.
- **Run-in lead-ins for scannability**: bold/italic **Goal:**, **Motivation:**, **Innovation:**,
  *Thrust/Aim N (one-line mission):*. Reviewers skim; visible structure earns time.
- **A concrete running example or protagonist** to make an abstract method vivid and consistent across aims.
- **Sharp challenge/aim statements posed as questions**: a crisp open question reads as a well-posed
  problem (a boxed or set-off question per aim works well).
- **Anchoring novel work in deep, named classical results** to signal rigor and lineage: a known
  inequality, capacity notion, or test that the new method generalizes.
- **Foreground the team's standing as feasibility evidence**: prior funded work, preliminary results,
  publications, collaborators, and demonstration partners belong *early*, as proof the plan is executable.
  A real track record is evidence, not boasting; place it where it de-risks the aims. *(Use only the PI's
  own real, supplied record; never invent funding, results, partners, or letters.)*

### 6.5 Claim <-> feasibility (the proposal analog of Layer 4)
For every aim and promised outcome, check: is the ambition matched by a credible means, such as
preliminary data, a prior method, a classical foundation, a collaborator, or staged de-risking? If yes,
keep the ambitious verb. If no, attach the missing evidence or scale the claim to what the plan supports.
Never invent preliminary results, prior funding, partners, or letters; if the support does not exist, flag
the gap for the author rather than papering over it.

---

## Output
Return the cleaned text plus a short change report: patterns removed (by type), claims softened or given
evidence pointers, any voice/venue notes, and structural changes (what moved, what went to the appendix, and why). Confirm that no number, equation, or citation was altered.

---

## License

MIT License

Copyright (c) 2026 AIScientists-Dev

This work builds on "humanizer" by blader (https://github.com/blader/humanizer, MIT) and adopts
standards from "ARMS" (https://github.com/koaeraser/ARMS); see the Acknowledgments in README.md.

Layer 0 is adapted from "anti-defensive-writing-Skill" by Adkid-Zephyr
(https://github.com/Adkid-Zephyr/anti-defensive-writing-Skill), MIT License, Copyright (c) 2026 Adkid-Zephyr,
used under the same permission notice below.

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and
associated documentation files (the "Software"), to deal in the Software without restriction,
including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense,
and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so,
subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial
portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED.