# RuleGate

**When a shopper adds conditions, AI picks start breaking them. A rule check grounded in verified findings catches every break.**

A shopper asks for running shoes and says: *"I run regularly, several times a week. My feet are wide. I log high mileage. My budget is at most $180. I want a light shoe."* A frontier model picks a shoe with a 6 mm heel-to-toe drop. The Product.ai running-shoe guide cites a 553-runner trial in which low-drop shoes (6 mm and 0 mm) were linked to a higher injury risk in regular runners (finding `RS.L3.Altra.1.1.RD.1`). The pick breaks the very condition the shopper stated first.

RuleGate checks every condition with plain code, against the shoe's published spec and the evidence finding behind the condition. No model grades another model.

## Results (run 2026-11-28)

669 answers from Claude Opus 5.5, GPT-5.6 Sol and Gemini 3.8 Flash on 223 shopper questions over 21 real shoes. The live app shows each figure with its 95% interval and the recorded answers behind it.

| Picks that meet every condition | 1 condition | 5 conditions |
|---|---|---|
| Model's first pick | 93% | 50% (Gemini 3.8 Flash: 14%) |
| Rule check after the model | 100% | 88% (the rest: "cannot verify") |
| Rule check before the model (filter first) | 100% | 100% |

In 669 answers the rule check never returned a shoe that breaks a condition. The condition models broke most often is the one backed by a Product.ai finding: "I run regularly" (heel-to-toe drop above 6 mm).

## How it works

```
shopper question (1-5 conditions)
        |
        v
any model ranks 3 shoes  ----->  rule check (code)  -----> verified pick
                                  finding -> field, op, value      or "cannot verify"
                                  spec sheet -> pass / fail / unknown
```

- **Rules are data.** Each rule is a record: the shopper's sentence, a product field, an operator, a value and the evidence id it rests on (`data/rules_running_shoes.json`). A new category or condition is a new data file; the engine knows no rule by name.
- **Unknown is never a pass.** A shoe with an unpublished spec never counts as meeting a rule.
- **Findings become rules.** A separate step turns evidence findings into rule rows, and each proposed rule is checked against the finding's own text before it is used. On the running-shoe guide it produced 7 distinct rules from 43 findings.
- **Any model provider.** Model calls go to any OpenAI-compatible chat endpoint set in the environment, with a hard spend cap and resumable runs.
- **Runs are versions.** Each run lives in `results/runs/<run_id>/` with the hashes of the rule and spec files it used, and is never overwritten.

## What is in this repository

- `site/`: the live app (static, no login or key).
- `results/runs/2026-11-28/`: every question, every model answer, the scored verdicts (`answers.csv`, `scored.jsonl`) and the summary.
- `data/`: the 21 shoe specs with their sources, the rules with their evidence, and the field-by-field brand-page check.

The rule engine, measurement code and finding-to-rule extraction are not published; they are delivered as part of a paid engagement.

## Data and limits

- Evidence: quoted from the [Product.ai running-shoe guide](https://product.ai/guides/running-shoes/) evidence table (checked by Product.ai on 2026-11-02).
- Specs: 21 shoes whose drop, widths, foam, price and men's US 9 weight are all published; each row links to the page it was read from. Every shoe was also compared with the brand's own US product page on 2026-11-28 ([brand_check_2026-11-28.csv](data/brand_check_2026-11-28.csv)): drop matched wherever stated, widths were corrected for four shoes, and weights stay on one scale (Running Warehouse, men's US 9).
- This is an independent, smaller measurement, not a reproduction of any other benchmark. Models pick from a short list, which is easier than answering from memory, so the drop is milder than in open chat.

## Author

Vahit FERYAD · vahit.feryat@gmail.com
