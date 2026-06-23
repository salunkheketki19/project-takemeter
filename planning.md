# planning.md — r/television Discourse Classifier

---

## 1. Community

**Chosen community:** [r/television](https://www.reddit.com/r/television/)

r/television is a general-purpose TV discussion subreddit with roughly 18 million members. It covers every genre — prestige drama, network procedurals, streaming originals, reality TV, and classic sitcoms — which means the discourse is naturally heterogeneous. On any given day you can find a structured argument about why *The Wire*'s fourth season represents a turning point in American television sitting next to "I just finished *Severance* and I cannot breathe," sitting next to "Hot take: prestige TV peaked in 2013 and we've been coasting since." That variance in depth, tone, and argumentative rigor is exactly what makes the community a good fit for a classification task.

**Why it's a good fit:**

The community has implicit but real norms around discourse quality. Members regularly distinguish "actually argued" posts from "low-effort takes," and the subreddit's own flairs and moderation reflect a value system around substantive engagement. The distinction between a post that *reasons about* a show versus one that just *reacts to* it is one that regular members would recognize and care about — which means the labels aren't arbitrary; they map to something the community already treats as meaningful.

**Scope note:** The dataset will include only self-text posts and top-level comments that express an opinion or argument about a show, genre, or TV trend. Excluded: pure news/link posts (e.g., cancellation announcements with no commentary), recommendation-request threads ("what should I watch next?"), and episode discussion threads where the body is a single sentence.

---

## 2. Labels

Three labels are used. News posts and recommendation requests are excluded from the dataset entirely — they don't participate in the discourse quality spectrum being modeled.

---

### `critique`

**Definition:** A post that makes a structured argument about a show's writing, direction, performances, pacing, or themes — grounding its claims in specific scenes, episodes, character arcs, structural choices, or comparisons to other works.

The key test: if you removed the opinion framing (words like "overrated," "genius," "disappointing"), would a checkable argument remain? If yes → `critique`.

**Example 1 (clear):**
> "The Pitt works because it returns to something network TV forgot: bottle episodes with procedural stakes. Each hour is one real-time hour in an ER. That constraint forces character economy — you learn who someone is through what they do under pressure, not through backstory dumps. Compare this to Grey's Anatomy season 10+, where characters exist to narrate their own psychology."

*Why it's clear:* Names a specific structural choice (real-time constraint), explains the mechanism (character economy under pressure), and makes a falsifiable comparison to another show.

**Example 2 (clear):**
> "Angel's 'Five by Five' reframes Faith entirely by the final scene. The cold-blooded killer persona collapses and you realize the aggression has been self-destruction all along. The direction mirrors this physically — she's always moving, never still, until she breaks. It's the rare episode where the staging does the psychological work the script doesn't spell out."

*Why it's clear:* Cites a specific episode by name, identifies a directorial choice, and makes an interpretive claim that is grounded and verifiable by rewatching.

---

### `hot_take`

**Definition:** A confident, often contrarian opinion about a show or TV trend stated without supporting reasoning — the post asserts a position rather than arguing for it, and the claim would collapse if you removed the opinion framing.

**Example 1 (clear):**
> "The Shield is one of the greatest TV shows ever made and it's criminal how little people talk about it."

*Why it's clear:* The entire post is an assertion. There are no named scenes, structural arguments, or comparisons that could survive removing the opinion framing.

**Example 2 (clear):**
> "Prestige TV peaked in 2013. Everything since has been trying to replicate that era and mostly failing. We're in a content drought disguised as a golden age."

*Why it's clear:* Makes sweeping claims about an entire era of television without naming a single show, season, or episode as evidence. The "2013" cutoff is asserted as obvious rather than argued.

---

### `reaction`

**Definition:** An immediate, emotionally-driven response to something recently watched, announced, or cancelled — expresses excitement, grief, frustration, or hype in the moment with little to no analytical content.

The key test: is the post primarily *reporting a feeling* triggered by a specific event, rather than making a claim about quality or meaning?

**Example 1 (clear):**
> "The Lincoln Lawyer just got cancelled and I am genuinely devastated. I was so invested in Mickey and the show kept getting better. This is why I don't start new shows on Netflix anymore."

*Why it's clear:* Triggered by a specific announcement, expresses an emotional state, and the Netflix frustration is venting rather than argument.

**Example 2 (clear):**
> "Just finished The Wire, Dark, GOT, Sopranos, True Detective, BB, and BCS back to back. What show ruined TV for you? Because I cannot watch anything normal anymore."

*Why it's clear:* The post is sharing a feeling (post-prestige-TV dissatisfaction) and soliciting a social experience, not making an argument about any show's qualities.

---

## 3. Hard Edge Cases

### The primary ambiguity: `hot_take` vs. `critique`

The hardest posts to label are ones that use contrarian framing ("overrated," "actually bad," "unpopular opinion") but do include *some* specific evidence. Example:

> "Breaking Bad's finale is overrated — Walter White's death felt inevitable and earned, but the show spent so much time on fan service (the Schwartz scene, the machine gun, Lydia's death) that it lost the quiet devastation it needed. Compare to the Sopranos cut to black: no catharsis, just absence."

**Why it's ambiguous:** The opener ("overrated") and accusatory tone read as `hot_take`. But the post names specific scenes, articulates a tonal argument (fan service vs. quiet devastation), and makes a structural comparison. 

**Decision rule:** Ask — *if you deleted the opinion framing, would a checkable argument remain?* Here: yes. The claim is that specific named scenes prioritized fan satisfaction over tonal consistency, and this can be evaluated by anyone who watched both finales. → **`critique`**.

Contrast with: *"Breaking Bad's finale is overrated and everyone who disagrees is blinded by nostalgia."* No named scenes, no structural claim. → **`hot_take`**.

The bright line: **specificity of evidence determines the label, not tone or framing.**

### The secondary ambiguity: `reaction` vs. `hot_take`

Some posts express a feeling that has hardened into a general stance:

> "I've given up on Netflix originals. They always cancel at the worst time and never give shows room to breathe. Done."

**Why it's ambiguous:** Feels like a reaction (venting, emotionally triggered) but is framed as a general position (Netflix originals are bad) that applies beyond any single event.

**Decision rule:** Is the post primarily *time-stamped to a recent event* (cancellation, finale, episode drop) and expressing an immediate feeling? → `reaction`. Is it a generalized stance that could have been posted any day, even without a triggering event? → `hot_take`.

The post above would likely be written right after a cancellation, so the emotional trigger is present → **`reaction`**.

---

## 4. Data Collection Plan

### Source

Reddit's public API (PRAW) and/or Pushshift for historical data. Target: r/television self-text posts and top-level comments from the past 12 months. Filter out: posts with `[link]` flair, posts under 50 characters, and posts in weekly recommendation megathreads.

### Target distribution

| Label | Target count | Notes |
|---|---|---|
| `critique` | ~70 | Likely underrepresented; may need to search for essay-style posts |
| `hot_take` | ~80 | Common; easiest to find |
| `reaction` | ~70 | Common around premiere/finale seasons |
| **Total** | **220** | Buffer of 20 for annotation disagreements / discards |

Aim for roughly balanced classes (~33% each), since the classifier should generalize across all three — not just detect the majority class.

### If a label is underrepresented after 200 examples

The most likely underrepresented label is `critique`, since high-effort posts are rarer than hot takes and reactions.

Mitigation strategies, in order:
1. **Search by keyword:** Filter for posts containing words like "because," "specifically," "in episode," "compare," "whereas" — these correlate with argumentative structure.
2. **Expand to related subreddits:** r/TrueFilm, r/TVCriticism, and r/HBOmax attract more analytical posters; collect from there and label with the same taxonomy.
3. **Extend time window:** Pull from a longer historical period (2+ years).
4. **Oversample, then note imbalance:** If after all of the above `critique` is still underrepresented, oversample it to balance classes and document this in the experiment log. Use class-weighted loss during training to compensate.

### Annotation process

- Annotate 200 posts solo, guided by the decision rules in Section 3.
- Track label distribution after every 50 posts; flag drift early.
- For posts that feel genuinely uncertain after re-reading the decision rules, log them separately and review in a batch — pattern analysis on uncertain cases often reveals a missing label or a decision rule that needs sharpening.

---

## 5. Evaluation Metrics

Accuracy alone is insufficient for two concrete reasons:

- **Class imbalance:** If the dataset ends up 50% `hot_take`, a model that always predicts `hot_take` achieves 50% accuracy while being completely useless. Macro F1 penalizes this because it averages F1 per class equally — a class the model ignores gets F1 = 0, which drags the average down.
- **Asymmetric cost of errors:** Miscategorizing a `critique` as a `hot_take` is a worse failure than other confusions, because surfacing substantive discourse is the core purpose of the classifier. Per-class metrics make this visible; aggregate accuracy hides it.

**Metrics, each reported on the held-out test set (20% of annotated data, stratified by label):**

| Metric | How it's computed | Why it's needed |
|---|---|---|
| **Macro F1** | Unweighted mean of per-class F1 scores | Primary metric. Treats all three classes equally regardless of frequency. |
| **Per-class precision** | TP / (TP + FP) for each label | Tells you how often the model is right when it fires a label. Low `hot_take` precision = too many false accusations of low-effort. |
| **Per-class recall** | TP / (TP + FN) for each label | Tells you how much of each class the model finds. Low `critique` recall = model is missing substantive posts. |
| **Confusion matrix** | 3×3 count table | Required to see *which* pairs of labels are confused most — diagnosis before any fix. |
| **Majority-class baseline F1** | Computed on same test set | Sets the floor. The model must beat this to be considered useful at all. |

Accuracy is recorded as a secondary number for reference, not used for any pass/fail decision.

**How metrics are computed in practice:** `sklearn.metrics.classification_report` with `average='macro'` for macro F1; `confusion_matrix` for the confusion table. Both run on the same stratified 20% hold-out. No metric is reported on training data.

---

## 6. Definition of Success

All thresholds below are evaluated on the held-out test set only. The verdict (pass/fail) is determined before looking at error patterns — not adjusted retroactively.

### Objective pass/fail criteria

**The classifier passes if ALL of the following are true:**

| Condition | Threshold | Rationale |
|---|---|---|
| Macro F1 > majority-class baseline macro F1 | By ≥ 0.10 | Must meaningfully beat doing nothing |
| Macro F1 (absolute) | ≥ 0.65 | Floor for a classifier worth reporting |
| `critique` recall | ≥ 0.65 | Core use case: find substantive posts |
| `hot_take` precision | ≥ 0.65 | Avoid mislabeling good posts as low-effort |
| No single class F1 | < 0.50 | Model must not completely fail any label |

**The classifier is deployment-ready (beta, human in the loop) if ALL of the following are true:**

| Condition | Threshold |
|---|---|
| Macro F1 | ≥ 0.72 |
| `critique` recall | ≥ 0.70 |
| `hot_take` precision | ≥ 0.70 |
| No single class F1 | < 0.60 |

**The classifier is deployment-ready (autonomous, no human check) if ALL of the following are true:**

| Condition | Threshold |
|---|---|
| Macro F1 | ≥ 0.78 |
| `critique` recall | ≥ 0.75 |
| `hot_take` precision | ≥ 0.75 |
| No single class F1 | < 0.68 |

### What failure looks like — and what to do

| Failure mode | Diagnosis | Next step |
|---|---|---|
| `critique` F1 < 0.50 | Model can't distinguish analysis from assertion | Collect 30 more `critique` examples; re-examine decision rule for the `hot_take`/`critique` boundary |
| `hot_take` precision < 0.55 | Model over-fires on `hot_take` | Review false positives: are opinionated `critique` posts being caught? Tighten specificity rule |
| Macro F1 ≤ majority-class baseline | Model learned nothing useful | Check for label leakage, annotation inconsistency, or feature engineering failure |
| Single class dominates confusion matrix | Systematic bias toward one label | Check class balance in training split; apply class-weighted loss |

If macro F1 cannot reach 0.65 after one round of fixes, the fallback is to simplify to a binary task (`substantive` = critique vs. `non-substantive` = hot_take + reaction) and treat the 3-label version as a stretch goal.

---

## 7. AI Tool Plan

AI tools are used in three specific places in this workflow: stress-testing labels before annotation begins, optionally pre-labeling examples before human review, and diagnosing failure patterns after evaluation. Each use is documented here for disclosure and reproducibility.

---

### 7a. Label Stress-Testing (before annotation)

**What:** Before annotating a single example, give Claude the label definitions and edge case decision rules from Sections 2 and 3, and prompt it to generate 10–15 posts that sit at the boundary between two labels — specifically `hot_take`/`critique` (the primary ambiguity) and `reaction`/`hot_take` (the secondary ambiguity).

**Prompt template:**
```
Here are my label definitions for an r/television discourse classifier:

[paste Sections 2 and 3 verbatim]

Generate 8 posts that sit at the boundary between `hot_take` and `critique` — posts where a reasonable annotator could go either way. Then generate 5 posts at the boundary between `reaction` and `hot_take`. Make them realistic: they should sound like actual r/television posts, not obviously constructed test cases.
```

**What to do with the output:**
- Attempt to label each generated post using the decision rules as written.
- If any post cannot be cleanly resolved in under 30 seconds: the decision rule is underspecified. Stop, diagnose which part of the rule failed, and revise the definition before touching real data.
- If all 13 posts resolve cleanly: proceed to annotation with confidence the rules are operational.

**Success signal:** Every generated boundary post lands in exactly one label with a clear justification drawn from the written decision rule. No post requires inventing a new rule on the spot.

**This step is complete when:** The decision rules have been revised (or confirmed) based on the stress-test results, and the revised definitions are committed to this document before any real annotation begins.

---

### 7b. Annotation Assistance (during annotation)

**Decision: Yes — use LLM pre-labeling for a subset, with strict tracking.**

**Workflow:**
1. Annotate the first 80 examples manually, with no AI assistance. This establishes a personal baseline and catches any remaining definition problems early.
2. For examples 81–200, use Claude (claude-sonnet-4-6 via claude.ai) to pre-label each post before reviewing it. The prompt will include the full label definitions and decision rules, the post text, and a request for a label plus a one-sentence justification.
3. **Review every pre-label before accepting it.** The AI label is a starting point, not a final answer. Override freely — especially on boundary cases.
4. Track which examples were pre-labeled: add a column `ai_prelabel` (Y/N) and `ai_suggested_label` to the annotation CSV alongside the final `label` column.

**Why pre-label at all:** Pre-labeling forces an explicit comparison — "do I agree with this, and if not, why not?" — which is often faster and more consistent than labeling from scratch. It also surfaces cases where the AI and human disagree, which are exactly the hard cases worth examining.

**Disclosure:** The AI usage log (which examples were pre-labeled, and what the suggested label was) will be included in the repo as `annotation_log.csv`. The model used is Claude Sonnet 4.6. Final labels are always human-decided.

---

### 7c. Failure Analysis (after evaluation)

**What:** After computing the confusion matrix on the test set, export the list of misclassified examples (true label + predicted label + post text) and give them to Claude with the following prompt:

```
Here are [N] posts that my r/television discourse classifier got wrong. Each entry shows the true label, the predicted label, and the post text.

[paste misclassified examples]

Identify 2–4 patterns in the errors. For each pattern: name it, give 2–3 examples from the list that illustrate it, and explain what property of the post might be confusing the model. Be specific — don't just say "the model confuses hot_take and critique"; say what linguistic feature or structural property seems to be driving the confusion.
```

**What to look for:** Common patterns in r/television misclassifications are likely to include:
- Posts with a single specific citation (one scene, one episode) that look like `critique` but are actually assertion-with-decoration → `hot_take`
- Emotionally charged `critique` posts that the model routes to `reaction` because of affective language
- Short `hot_take` posts that the model routes to `reaction` because they reference a specific show without expressing a general position

**How to verify the patterns:** For each AI-identified pattern, manually check that at least 3 of the provided examples genuinely fit the pattern description. Discard patterns that don't hold up on inspection. Only patterns verified by manual review are reported in the writeup.

**Disclosure:** AI-assisted failure analysis will be noted in the evaluation section of the final writeup, with the exact prompt used and the patterns that survived manual verification.
