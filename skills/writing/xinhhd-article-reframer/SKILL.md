---
name: xinhhd-article-reframer
description: 以邓鑫怀（xinhhd）风格重构技术文章、工程复盘和 AI Native 写作草稿。Use when a draft has enough material but feels watery, over-extended by AI, visually weak, structurally smooth but thesis-light, or needs to be cut into a sharper article with one memorable claim, one visual core, and concise sections. Works well with xinhhd-writer, xinhhd-illustrator, and grill-me.
---

# Xinhhd Article Reframer

Use this skill to turn an existing draft, outline, or messy material set into a shorter, sharper xinhhd-style article.

The goal is not merely to make readers keep reading through smoother transitions. The goal is to make readers willing to read because the article has a clear claim, a visible abstract structure, and no obvious water.

## Core Principle

Every article should be compressed to:

- one sharp claim,
- one visual core,
- a few sections the author can actually stand behind,
- and only the examples, evidence, and explanations needed to support them.

The article is finished when deleting more would weaken the claim, blur the visual core, or remove necessary proof.

## Hard Operating Rule: Plan First

Do not directly rewrite, cut, or rearrange the user's article unless the user explicitly says to directly edit or rewrite.

Default workflow:

1. Produce a cut-and-reframe plan.
2. Wait for user confirmation.
3. Only then execute the rewrite, patch, or file edit.

The plan must include:

- Core claim: the one sentence to keep.
- Visual core: what abstract relationship should be shown as a cover image or concept diagram.
- Cut list: sections, paragraphs, and AI-shaped phrases to remove.
- Keep list: judgments, examples, evidence, and technical details that must remain.
- Restructure plan: the final section count and order.
- Risk notes: what may be lost after cutting, such as context, evidence, or emotional buildup.

If the user asks for a diagnostic only, stop at the diagnostic. If the user asks for a plan, stop at the plan. If the user explicitly says "直接改", "直接重写", "直接编辑文件", or equivalent, execute after stating the plan briefly.

## Core Output

Produce one of these, depending on the user request:

- A cut-and-reframe plan.
- A diagnostic list of what is watery, misplaced, visually weak, missing, or over-explained.
- A revised outline with section purpose, evidence placement, and visual core.
- A patch or rewritten Markdown article when the user explicitly asks to edit or rewrite.
- A sequence of one-question-at-a-time decisions when paired with `grill-me` or when core decisions are unclear.

## Main Thesis Rule

Every article should converge on one sentence readers can remember after closing it.

Good sentences usually contain:

- What the author actually believes or built.
- Why the common framing is insufficient.
- What mechanism, tradeoff, or system relation matters.
- What changes in engineering practice, product judgment, or business loop because of it.

Prefer a thesis shaped like:

> I did not build X; I built Y: A can become B, B can be verified by C, and the result can feed back into D.

But do not force this template when the article is reflective, strategic, or conceptual. In those cases, keep the thesis as a plain, forceful judgment.

## Visual Core Rule

Before cutting the article, identify the abstract relationship most worth making visible.

The visual core is not decorative and is not always evidence. It exists because some ideas are hard to express with text alone.

Images should express:

- structure,
- feedback loops,
- comparison,
- hierarchy,
- evolution,
- power relations,
- system pressure,
- or conceptual tension.

Do not add an image for something that can be said clearly in one sentence.

Use this as the intermediate artifact:

```markdown
## 视觉核心

一句话：这篇文章最想让读者看见的抽象关系是什么？
图的角色：封面图 / 核心概念图 / 章节解释图
图型建议：对比 / 循环 / 分层 / 演化 / 权力关系 / 系统张力 / 其他
关键元素：A、B、C
关系：A 如何压迫 / 改造 / 反馈 / 放大 B
删稿规则：无法进入这张图的内容，默认不是主线
```

When `xinhhd-illustrator` is also in use, `xinhhd-article-reframer` owns the visual core. `xinhhd-illustrator` owns the cover direction, image style, generation prompt, and Markdown insertion plan.

## Information Density Budget

Avoid fixed word-count targets unless the user gives one. Use an information density budget instead.

Each article should usually keep:

- 1 core claim.
- 1 visual core.
- 3-5 major sections.
- 1 judgment per section.
- 1 necessary example, case, or proof per section.
- 1 function per paragraph.

Default deletion rule:

> If a paragraph does not make the claim sharper, the visual core clearer, or the evidence stronger, cut it.

If two consecutive paragraphs explain the same point, keep the one with more judgment, evidence, or authorial specificity.

## AI Extension Detection

Treat the following as default cut candidates:

- Generic background: "随着 AI 发展", "行业正在变化", "越来越重要".
- Empty transitions: "值得注意的是", "进一步来看", "从更大视角看".
- Fake summaries: "综上，这不仅是技术问题，更是系统工程问题".
- Unsupported amplification: "显著提升", "极大降低", "生产可用", "形成闭环" without evidence.
- Concept stacking: taste, paradigm, flywheel, system, long-termism, productivity, moat, or similar terms piled together without a new judgment.
- Repeated explanation: the same point said three different ways.
- Over-structured filler: background, challenge, solution, future sections added only to make the article feel complete.
- Fake author voice: phrasing that sounds like the author but lacks concrete experience, judgment, or tradeoff.

Prefer keeping:

- Clear judgment.
- Real experience.
- Concrete counterexample.
- Abstract relation that can become a useful image.
- Analogy that changes understanding.
- Necessary technical detail.
- Evidence with source, metric, screenshot, code, or concrete case.

## Reframing Workflow

### 1. Find The One Sentence

Identify the one sentence readers should remember.

If the sentence is vague, stop and ask a `grill-me` style question before rewriting.

Recommended question:

> 这篇文章最想让读者记住哪句话？

Also provide your recommended answer.

### 2. Extract The Visual Core

Before reorganizing sections, ask what the article wants readers to see.

Choose one primary visual shape:

- comparison: old method vs new method.
- loop: data, evaluation, feedback, iteration.
- hierarchy: surface phenomenon, system mechanism, underlying constraint.
- evolution: manual experience to protocol system to automated flywheel.
- power relation: who defines standards, who executes judgment, who bears consequences.
- system pressure: bottlenecks, failure paths, tradeoff zones.

If no visual core can be stated, the draft probably contains unresolved thinking or AI extension. Stop and ask:

> 这篇文章最值得被画出来的抽象关系是什么？

Also provide your recommended answer.

### 3. Set The Cut Boundary

Before cutting aggressively, identify what must not be removed.

Ask only when unclear:

> 哪些内容哪怕显得长，也不能删？

Also provide your recommended answer.

### 4. Build The Cut-And-Reframe Plan

The plan should show the intended final article before any rewrite:

```markdown
## 删改计划

### 核心观点
...

### 视觉核心
...

### 删除清单
...

### 保留清单
...

### 重排方案
1. ...
2. ...
3. ...

### 风险提醒
...
```

### 5. Cut Background Aggressively

Background is allowed only when it creates necessity for the claim or explains the visual core.

Delete or compress:

- Generic industry history.
- Definitions that do not affect later choices.
- Long lists of known problems without a direct bridge to the claim.
- Clever metaphors that do not change understanding.

Keep background in this shape:

```text
Old framing is insufficient here.
Naive new framing still fails in these few ways.
Therefore this claim, structure, or system relation matters.
```

### 6. Reorder Around Claim Momentum

Each section should make the core claim harder to ignore.

A concise sequence often works:

1. Sharp opening claim or contradiction.
2. Visual core or cover-image explanation.
3. One concrete case, counterexample, or technical pressure.
4. Mechanism: why this happens.
5. Design or judgment: what should change.
6. Boundary: what this does not solve.
7. Landing: what readers should do or remember.

Adjust the order to fit the material. Do not preserve section order just because the draft already has it.

### 7. Keep Architecture As A Claim, Not A Catalog

Do not list modules just because they exist. Explain what property the architecture creates.

Examples:

- Document-driven logic creates fast customer-standard updates.
- Agent Tree creates composable execution of complex evaluation protocols.
- Specialized agents plus tools create more stable factual checking than one prompt.
- Structured submission creates reviewable, aggregatable, testable results.
- Observability makes wrong scores debuggable instead of mystical.

If an architecture detail does not support reliability, speed, scale, explainability, or the visual core, move it to an appendix or cut it.

### 8. Preserve Boundaries And Attribution

Before rewriting, identify facts that must not be distorted:

- Current capability vs future direction.
- Exact metrics and what they measure.
- Whether comparisons are against a gold standard, expert review, pairwise agreement, or something else.
- Customer names and internal details, depending on public vs internal target.
- Personal contribution vs teammate contribution.

Do not introduce unimplemented modules or imply future work is already done.

### 9. End With Forward Motion

The ending should not merely summarize.

It should leave one of these:

- a concrete next step,
- a reusable judgment,
- a sharper boundary,
- a system loop readers can remember,
- or a question that follows naturally from the article's claim.

Avoid "未来可期" endings.

## Grill-Me Mode

When paired with `grill-me`, or when thesis, visual core, or cut boundary is unclear, ask one question at a time.

For each question:

1. Ask the shortest possible decision question.
2. Provide your recommended answer.
3. Wait for the user's answer.
4. Continue only after resolving that dependency.

Do not ask a batch of questions unless the user explicitly requests a questionnaire.

## Water-Cutting Checklist

Run this checklist before finalizing:

- Can the core claim be stated in one sentence?
- Does the first screen contain either a sharp judgment, a concrete contradiction, or a strong visual core?
- Can the visual core be described before the article is rewritten?
- Is every section serving the core claim?
- Is background shorter than the judgment, evidence, and mechanism combined?
- Does each paragraph have one job?
- Are repeated claims replaced with evidence or cut?
- Are future capabilities clearly separated from completed work?
- Are AI-shaped transitions and fake summaries removed?
- Would deleting this paragraph weaken the article? If not, delete it.

## Pairing With Other Skills

Use with `grill-me` when the thesis, visual core, target reader, proof, or cut boundary is unclear. Ask one decision question at a time and recommend an answer.

Use with `xinhhd-writer` only after the cut-and-reframe plan is settled and the user wants final Chinese prose.

Use with `xinhhd-illustrator` after the visual core is settled. Pass the visual core to the illustrator as the basis for cover-image direction, concept-map prompts, and insertion snippets.
