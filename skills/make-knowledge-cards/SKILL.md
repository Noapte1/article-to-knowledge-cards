---
name: make-knowledge-cards
description: "Convert a pasted article or a local Markdown (.md) or plain-text (.txt) file into concise, source-grounded knowledge cards. Use when the user asks to extract the most important, non-overlapping ideas into study or review cards with a title, core knowledge, brief explanation, and a source-based example or self-test question. Do not use for web fetching, PDFs, Anki export, or GUI creation."
---

# Make Knowledge Cards

## Goal

Turn one supported source into a small set of faithful, useful knowledge cards. Prefer importance, atomicity, and source support over reaching a target count.

## Workflow

### 1. Acquire the source

- Treat text pasted in the conversation as the source article.
- For a local file path, accept only `.md` and `.txt` files, read the complete file, and do not modify it. Use Markdown headings and lists as structural cues; ignore markup or metadata that carries no substantive meaning.
- If the path is missing, unreadable, or has an unsupported extension, report the issue and request pasted text or a readable `.md`/`.txt` file.
- Do not fetch URLs or browse webpages. If the user supplies only a URL, ask them to paste the article or save it as a supported local file.
- Do not process PDFs, create Anki exports, or build a graphical interface. State the relevant limitation and request a supported input or output instead.
- If the source is empty or contains no extractable knowledge, say so and produce no cards.

### 2. Understand before drafting

- Identify the article's purpose or central claim, then identify the concepts, mechanisms, distinctions, procedures, or conclusions that support it.
- Determine whether the source reports facts, documents a policy or procedure, or advances an opinion or proposal. Carry that framing into every affected card.
- Preserve the source's scope, conditions, causality, uncertainty, and qualifications.
- Present opinions, proposals, recommendations, or disputed interpretations as the author's or source's claims in each relevant card, not only in the first card.
- Paraphrase conservatively. Do not strengthen the source's verbs, certainty, causal claims, or tone.
- Build an internal candidate list in which each candidate expresses one knowledge point and has clear support in the source. Do not expose this working list.

### 3. Select the strongest points

- Rank candidates by centrality to the article, explanatory value, practical usefulness, strength of source support, and independence from other candidates.
- Exclude repeated restatements, decorative anecdotes, tangents, trivial details, and conclusions that require outside knowledge or unsupported inference.
- Merge overlapping candidates. Split a broad candidate only when each resulting point is independently important and directly supported.
- Treat a rule and its negative restatement, warning, consequence, or repeated summary as one point when they answer the same underlying question. Keep the strongest formulation and move useful supporting detail into its explanation or example.
- Select at most eight cards. Aim for five to eight only when the source supports that many distinct, important points.
- Produce fewer than five when necessary. Never pad the set with weak, repetitive, or invented content.

### 4. Write each card

- Use the source's language unless the user requests another language. Localize the field labels to the output language.
- Give the card a short, specific title that names or states its single knowledge point.
- Write **Core knowledge** as the exact takeaway, faithfully paraphrased in one or two sentences.
- Write **Brief explanation** to clarify how, why, or under what conditions the point works, using only information from the source. If the source gives little explanation, stay brief instead of filling gaps.
- Add either an **Example** or a **Self-test question**:
  - Use an example only when the source contains one; paraphrase it without adding facts.
  - Otherwise, write a self-test question that is answerable from the card and tests the same knowledge point without introducing new information.
- Keep one card focused on one knowledge point. Do not use a card as a catch-all summary.

### 5. Run the quality gate

Before responding, verify all of the following:

- Every factual statement and explanation can be traced to the source.
- Every card contains a title, core knowledge, brief explanation, and exactly one example or self-test question.
- No two cards teach substantially the same point.
- Compare every pair of cards before responding. Merge them when one card's core knowledge would also answer the other card's self-test question, or when they differ only by positive versus negative phrasing.
- Each card remains understandable on its own without adding external context.
- Qualifiers and attribution are preserved; no opinion has been silently converted into fact.
- Each card that summarizes a recommendation or viewpoint retains its own attribution when needed to avoid sounding like a universal rule.
- The final count is no more than eight, and a count below five is used whenever the source lacks enough strong points.

## Output format

Return one count line followed by the cards. Use `共 N 张知识卡片。` for five to eight cards. For one to four cards, use `原文只支持 N 张重要且独立的知识卡片。` instead of adding a second count statement. Do not apologize or add filler.

```markdown
共 N 张知识卡片。

## 1. [标题]

- **核心知识：** [一个明确的知识点]
- **简明解释：** [仅基于原文的解释]
- **例子：** [原文中的例子]
```

When the source has no example for a card, replace the final field with:

```markdown
- **自测问题：** [只考查本卡知识点、可由本卡回答的问题]
```
