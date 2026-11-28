<p align="center">
  <img src="site/og.png" alt="RuleGate" width="820">
</p>

<p align="center">
  <a href="https://vahit19.github.io/rulegate/"><img alt="Live app" src="https://img.shields.io/badge/live%20app-open-8ea2ff?style=for-the-badge"></a>
  <a href="https://vahit19.github.io/rulegate/rulegate-tour.mp4"><img alt="Tour video" src="https://img.shields.io/badge/tour-93%20s-c48bff?style=for-the-badge"></a>
  <img alt="Run" src="https://img.shields.io/badge/run-2026--11--28-3ddc97?style=for-the-badge">
  <img alt="Answers" src="https://img.shields.io/badge/answers-669-555?style=for-the-badge">
</p>

# RuleGate

**When a shopper adds conditions, AI picks start breaking them. A rule check grounded in verified findings catches every break.**

A shopper asks for running shoes and says: *"I run regularly, several times a week. My feet are wide. I log high mileage. My budget is at most $180. I want a light shoe."* A frontier model picks a shoe with a 6 mm heel-to-toe drop. The Product.ai running-shoe guide cites a 553-runner trial in which low-drop shoes (6 mm and 0 mm) were linked to a higher injury risk in regular runners (finding [`RS.L3.Altra.1.1.RD.1`](https://product.ai/guides/running-shoes/#RS.L3.Altra.1.1.RD.1)). The pick breaks the very condition the shopper stated first.

RuleGate checks every condition with plain code, against the shoe's published spec and the evidence finding behind it. No model grades another model.

## Results

Run 2026-11-28: 669 answers from Claude Opus 5.5, GPT-5.6 Sol and Gemini 3.8 Flash, on 223 shopper questions over 21 real shoes.

| Picks that meet every condition | 1 condition | 5 conditions |
|---|:---:|:---:|
| Model's first pick | 93% | **50%** (Gemini 3.8 Flash: 14%) |
| Rule check after the model | 100% | **88%** (the rest: "cannot verify") |
| Rule check before the model (filter first) | 100% | **100%** |

- In 669 answers the rule check never returned a shoe that breaks a condition.
- The condition models broke most often is the one backed by a Product.ai finding: "I run regularly" (heel-to-toe drop above 6 mm).

### Shopper chat: free text in, checked shoes out

Real shoppers do not write templates. In the app's **Shopper chat**, a language model only turns the message into conditions from a fixed list (with the number and unit as written); plain code converts units, asks back when a number is missing or in another currency, lists needs it cannot check (such as knee pain or trail use), and checks every shoe against every condition.

| On 458 held-out shopper messages | Claude Haiku 5.5 (live) |
|---|:---:|
| Same shoes shown as the true needs | **97%** (95% interval 95–98%) |
| Spanish, Turkish, German messages: same shoes | 99% |
| Unsupported need shown as "not checked" | 100% |
| Median reply time · cost per message | 1.2 s · $0.0003 |

The messages were written by two other model families (GPT-5.6 Terra, Gemini 3.8 Flash) in 12 styles, from true needs drawn by code; every message and result is in [`site/chat_eval_heldout.csv`](site/chat_eval_heldout.csv). They are not real chat logs: a pilot on real shopper chats is the next measurement.

<p align="center"><img src="figures/fig_accuracy_by_rules.png" alt="Accuracy by number of conditions" width="720"></p>

## The app

| Overview | Shopper chat | Check a pick |
|---|---|---|
| <img src="docs/screen-overview.jpg" alt="Overview" width="280"> | <img src="docs/screen-chat.jpg" alt="Shopper chat" width="280"> | <img src="docs/screen-build.jpg" alt="Check a pick" width="280"> |
| The drop, the fix and a real broken answer, at a glance. | Write like a shopper, in any language; see the understood conditions, what cannot be checked, and only the shoes that meet every condition. | Enter the shopper's conditions and the model's picks; the check returns the first pick that fits, or "cannot verify". |

Open it at **[vahit19.github.io/rulegate](https://vahit19.github.io/rulegate/)**. No login, no key; every answer and spec table can be downloaded as CSV. **Replay answers** shows every model's pick condition by condition. The **API** page shows the request and response shape for running the check next to any model, including free-text questions (`/v1/ask`).

## How it works

```
shopper message (free text, any language)
        |  language model: words -> conditions from a fixed list (never picks shoes)
        v
conditions (1-5+)  ----------------------------------->  filter first: every shoe that meets every condition
        |
        v
any model ranks 3 shoes  ----->  rule check  ----->  verified pick
                                 finding  -> field, operator, value        or "cannot verify"
                                 spec     -> pass / fail / unknown
```

- **Rules are data.** Each rule is one record: the shopper's sentence, a product field, an operator, a value and the evidence id it rests on ([`data/rules_running_shoes.json`](data/rules_running_shoes.json)). A new category or condition is a new data file; the engine knows no rule by name.
- **Unknown is never a pass.** A shoe with an unpublished spec never counts as meeting a rule.
- **Findings become rules.** Each finding becomes a rule row, and every proposed rule is checked against the finding's own text before it is used. On the running-shoe guide this gave 7 distinct rules from 43 findings.
- **Any model provider.** Model calls go to any OpenAI-compatible endpoint, with a hard spend cap and resumable runs.
- **Runs are versions.** Each run lives in `results/runs/<run_id>/` with fingerprints of the rule and spec files it used, and is never overwritten.

## What is in this repository

| Path | Contents |
|---|---|
| [`site/`](site/) | The live app (static). |
| [`results/runs/2026-11-28/`](results/runs/2026-11-28/) | Every question, every model answer, the scored verdicts ([`answers.csv`](results/runs/2026-11-28/answers.csv)) and the summary. |
| [`data/`](data/) | The 21 shoe specs with sources, the rules with their evidence, and the [field-by-field brand-page check](data/brand_check_2026-11-28.csv). |
| [`figures/`](figures/) | Charts from the run. |

The rule engine, the measurement code and the finding-to-rule step are not published here; they are delivered as part of a paid engagement.

## Data and limits

- **Evidence:** quoted from the [Product.ai running-shoe guide](https://product.ai/guides/running-shoes/) evidence table (checked by Product.ai on 2026-11-02).
- **Specs:** 21 shoes whose drop, widths, foam, price and men's US 9 weight are all published; each row links to the page it was read from. Every shoe was also compared with the brand's own US product page on 2026-11-28: drop matched wherever stated, widths were corrected for four shoes, and weights stay on one scale (Running Warehouse, men's US 9).
- **Scope:** an independent, smaller measurement, not a reproduction of any other benchmark. Models pick from a short list, which is easier than answering from memory, so the drop is milder than in open chat.

## Author

**Vahit FERYAD, PhD** · AI evaluation and reliability · [vahitferyad.com](https://vahitferyad.com/) · vahit.feryat@gmail.com
