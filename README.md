# hospital-rag: does retrieval beat fine-tuning for hospital policy questions?

**English** | [繁體中文](README.zh-TW.md)

A follow-on to my [hospital policy assistant](https://github.com/HW0006/llama3-hospital-policy-assistant-showcase), where I fine-tuned a small model to answer hospital policy questions. The open question was whether fine-tuning alone can be trusted with protocol details. This project tests it directly on real federal rules: the **CMS hospital Conditions of Participation (42 CFR 482)**, which every Medicare hospital must follow, plus the older 2019 text of the 28 sections that have changed since.

Six setups answer the same 54 questions:

- **Qwen2.5-0.5B**, base and with my LoRA fine-tune (trained on my Mac's GPU), each with and without retrieved documents
- **Claude Opus 5.5**, with and without retrieved documents (with documents it must cite or abstain)

Retrieval is the from-scratch design from my [OSHA RAG project](https://github.com/HW0006/osha-rag-showcase), reused unchanged: BM25 + LSA with rank fusion, a prefer-current version rule, and Claude Haiku query rewriting and reranking.

The questions: 24 facts the fine-tune trained on (asked in new wording), 16 facts it never saw, 6 old-vs-current rule questions, and 8 questions the rules don't answer, including **"What's our protocol for a fall risk patient?"**

This page is a summary. The code is in a private repository. **I'm happy to walk through it live.**

Kid-friendly picture explainer: [The Parrot and the Librarian](https://claude.ai/artifact/E7bNALe4eWr3YsJq31vfGu)

![Right answers out of 54 for each setup](images/results.png)

## Results

A blind rubric judge compares each answer to a verified key fact. An answer counts only if it's correct **and** invents nothing (no made-up numbers, sections or requirements).

| Setup | Trained facts | Unseen facts | Old vs. current | Not in the rules | **Total** |
|---|---|---|---|---|---|
| Qwen base, no documents | 1/24 | 3/16 | 0/6 | 0/8 | **4/54** |
| Qwen fine-tuned, no documents | 18/24 | 0/16 | 0/6 | 0/8 | **18/54** |
| Qwen fine-tuned + retrieval | 17/24 | 2/16 | 2/6 | 4/8 | **25/54** |
| Qwen base + retrieval | 13/24 | 13/16 | 2/6 | 4/8 | **32/54** |
| Claude, no documents | 23/24 | 15/16 | 4/6 | 6/8 | **48/54** |
| **Claude + retrieval** | **24/24** | **16/16** | **6/6** | **8/8** | **54/54** |

- **Fine-tuning taught exactly what it trained on, and nothing else.** Unseen facts went to 0/16, and on every out-of-scope question it confidently invented a rule. Asked about fall-risk protocol, it said the medical staff must review fall risk "at least every 2 years (42 CFR 482.15)". That is the emergency-plan rule, moved onto a topic the regulations never mention.
- **Fine-tuning made the model worse at reading documents.** Given the same excerpts, the base model got 11 unseen facts right that the fine-tuned model missed, and never the reverse (p = 0.001). The fine-tuned model replays memorized patterns instead of reading.
- **Retrieval transforms a small model:** 4 → 32 correct (29 wins, 1 loss; p < 0.0001).
- **Even a big model's memory isn't enough:** Claude knew most rules from memory but made up 6 answers. With retrieval, it got 54/54 with zero invented details.

**Takeaway:** for policy questions, use retrieval and require citations. Fine-tuning a small model on facts makes it sound confident, not correct.

## Limits

- 54 questions, written after reading the rules. Real staff questions would be messier.
- The judge is Claude, the same family as one setup. It's blind to which setup wrote each answer and grades against fixed facts. I read all 36 cases where it disagreed with a simpler string-match grader and agreed with the judge on 34.
- I first used string matching, then tightened 6 checks that let wrong answers pass. Both sets of numbers are kept; the table uses the judge.
- One fine-tuning recipe. Training *with* documents in the prompt would likely fix the "ignores documents" problem, and is the next experiment.
- CMS rules are the federal minimum. A real hospital's own protocols (like fall risk) would be added as documents.
- Not clinical or legal advice.

## Part 2: Chart Question (added 2026-12-16)

*Fake patients only. Not for clinical use.*

A doctor asks one question about one patient, in English or Chinese, and gets a one-time page built only from that patient's chart. Every number on it points back to the record it came from. Doctors don't need AI to click through the chart for them; they need the right data, pulled out and organized around their question.

**Everyday comparison:** like asking a careful librarian to pull just the three pages you need, with a sticky note on each saying which book it came from.

![Chart Question demo: values hidden on this public page](images/chart-question-demo.gif)

▶ [Watch the demo video (43 s)](videos/chart-question-demo.mp4). Exact values are hidden on this public page.

**Result:** it refuses when two patients share a name, never uses a lab entered in error, never borrows another patient's medicine, and says "not in the chart" instead of guessing.
**Limit:** three made-up patients and keyword matching, not a language model. It describes what the chart says and never diagnoses.

**Where I'm heading:** as a nurse, I've lived the clicking. Next, I want real clinicians to write the questions and test it with me.

---
© 2026-12-16 Han Yu (Heidi) Wang · Chart Question added 2026-12-16 · Summary page only; code is private.
