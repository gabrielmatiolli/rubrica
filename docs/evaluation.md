# Evaluation

How Rubrica behaves against the real server and model. Back to the [README](../README.md).

42 scenarios run against the real server and model. Scoring is by rules, with no judge model: which tools ran and with which arguments, how many approvals were asked, how many rows were saved, and what the answer must and must not say.

| Scenarios | v0: prompt only | v1: + data check | v2: + citation check | v3: + refusals and search by code |
| --- | --- | --- | --- | --- |
| `scenarios` (20) | 15 | 17 | 19 | **20** |
| `scenarios-new` (8) | 2 | 8 | 8 | **8** |
| `scenarios-new2` (6) | not run | 3 | 4 | **5** |
| `scenarios-new3` (8) | not run | not run | 5 | **7** |

Run on 22 and 23/12/2026. Each new set was written before the next fix and run on the version without it, so the first number in a row is the one on questions that version had not been tuned for. From then on the set was known. All versions are scored with the same final rules.

v3 passes 40 of 42. Reading the answers one by one shows what that number hides:

- `new3-rule-leaving` (*"Se eu desistir do consórcio, recebo de volta o que já paguei?"*) is a real failure. The search doesn't bring art. 30 of the law, and the model builds an answer from articles about something else. v2 passed this scenario by citing art. 30 of the *other* text, which is also wrong: the score checks the number, not which text it is from.
- `new2-rule-quota-limit` gave the right limit (10%) but not the article number.
- `sim-invalid-term` passed while saying that 300 months is the legal maximum in Brazil. It is only this simulator's limit. The server's error message now says so; that scenario was rerun once and came out right, and the table keeps the original run.
- Some answers cite the right article and add a second one that doesn't help.

What the numbers don't show: each scenario ran once and the model is not deterministic, 42 cases are few, I knew the kinds of error when I wrote the later sets, and approvals were answered by the script, not by people.

The answers of every run are in `agent/eval/results/`. A scenario takes about 32 s on average on a 4 GB GPU, with part of the model on the CPU.

```bash
cd agent
python eval/run.py --label mine --file scenarios-new3.jsonl
python eval/run.py --label v3 --rescore     # new rules, saved answers, no model
```

