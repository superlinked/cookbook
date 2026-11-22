# SIE Cookbook

[![CI](https://github.com/superlinked/cookbook/actions/workflows/ci.yml/badge.svg)](https://github.com/superlinked/cookbook/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue)](LICENSE)
[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/superlinked/cookbook)

Example apps built on open models served by [SIE](https://github.com/superlinked/sie), the
Superlinked Inference Engine. Each recipe is one job a team does every week, such as redacting
chats or triaging phishing, built from SIE model calls plus rules in plain Python and YAML that
you can read and change. The code runs on your machine and uses models on [SIE Serverless](https://superlinked.com/serverless?utm_source=github&utm_medium=docs&utm_campaign=sie-cookbook&utm_content=readme),
[SIE Cluster](https://superlinked.com/docs/deployment?utm_source=github&utm_medium=docs&utm_campaign=sie-cookbook&utm_content=readme) or [SIE Local](https://superlinked.com/docs/quickstart?utm_source=github&utm_medium=docs&utm_campaign=sie-cookbook&utm_content=readme).

Every recipe is its own folder with its own `pyproject.toml` and `uv.lock`, so you install only
what that recipe needs. Copy a folder into your own project and it still runs.

## Run a recipe

**Run a recipe using [SIE Serverless](https://superlinked.com/serverless?utm_source=github&utm_medium=docs&utm_campaign=sie-cookbook&utm_content=readme), [SIE Cluster](https://superlinked.com/docs/deployment?utm_source=github&utm_medium=docs&utm_campaign=sie-cookbook&utm_content=readme) or [SIE Local](https://superlinked.com/docs/quickstart?utm_source=github&utm_medium=docs&utm_campaign=sie-cookbook&utm_content=readme).** The code runs on your machine either way. With SIE Serverless you pay for what each call uses and there are no GPUs to manage yourself: get an [SIE API key](https://console.superlinked.com/console/keys?utm_source=github&utm_medium=docs&utm_campaign=sie-cookbook&utm_content=readme) and read the [API docs](https://superlinked.com/docs/reference/api?utm_source=github&utm_medium=docs&utm_campaign=sie-cookbook&utm_content=readme). To run the models yourself, start from the [SIE repo](https://github.com/superlinked/sie).

You need [uv](https://docs.astral.sh/uv/) (it installs Python 3.12 for you) and, for SIE Serverless, an SIE API key
([create one](https://console.superlinked.com/console/keys?utm_source=github&utm_medium=docs&utm_campaign=sie-cookbook&utm_content=readme)).

```bash
cp .env.example .env   # then set SIE_API_KEY; every recipe reads this root .env
cd security/screen_assistant_prompts
uv run recipe.py
```

Or open the repo in GitHub Codespaces with the badge above and add `SIE_API_KEY` as a Codespaces
secret; the recipes read it from the environment.

A `.env` inside a recipe folder works too, if you copy one recipe out on its own. Each run writes
its outputs to `runs/<timestamp>/` in the recipe folder.

All the data in these recipes is synthetic or comes from public datasets named in each README.

## Models, swaps and self-hosting

- **[MODELS.md](MODELS.md)** lists the open models the recipes use, with licenses, and what
  happened when we swapped each one for another model.
- Every recipe README has a **Try another model** section. Each model is one line in that
  recipe's `rules.yaml`, so trying one that answers in the same format is a one-line change.
- **[SELF_HOSTING.md](SELF_HOSTING.md)** runs the recipes using SIE Cluster or SIE Local, with `pip install`, a
  `docker run` command or a Helm cluster. Set `SIE_BASE_URL` in `.env`; nothing else changes.
- **[CHOOSING_WHERE_MODELS_RUN.md](CHOOSING_WHERE_MODELS_RUN.md)** helps you pick between SIE Serverless,
  SIE Cluster and SIE Local, and says what you agree to when several models share one GPU.

## Workflow or agent?

Most recipes here are workflows: Python picks every step and calls a small model where a step needs
one, so the same input takes the same steps, the cost per item is known up front, and a batch of
thousands runs overnight with nobody watching. An agent is different: a large model picks its next step
in a loop, calling tools as it goes. We use one only where a workflow can't do the job:

- **Someone is at the screen, asking and replying.** Each question depends on the last answer, and
  the person checks every answer before anything is sent.
- **Nobody can write the steps down, but code can check the result.** The agent works out the steps;
  a verifier it can't argue with, often the workflow itself, checks what it found.
- **The workflow gets an input it wasn't built for.** It hands that case to an agent overnight,
  code checks the agent's work, and the result goes to a person's queue in the morning.

If you can write the steps down and the job repeats, build a workflow. If you can do neither, a
person keeps the job.

Four workflows also have an `agent.py` beside `recipe.py` for the jobs they can't do, each calling
the workflow as a tool: [KYC checks](finance/check_kyc_documents_against_policy) (the analyst's
follow-up questions, and a one-off request from the regulator),
[counterparty news](finance/alert_on_counterparty_news) (the articles the workflow sends to review,
overnight), [the contract playbook](legal/review_contract_against_playbook) (a lawyer's questions
mid-negotiation) and [repair invoices](insurance/check_invoice_against_claim) (a one-off look at one
shop's claims). They need an `ANTHROPIC_API_KEY` too, and run with `uv run --group agent agent.py`.

## Recipes

Run time is a warm live run using SIE Serverless, on the date in each recipe's README (2 to 4 Nov 2026
for most). A run that has to start a cold model can take several minutes longer. Calls counts the
recipe's SIE requests (one request can carry many items).

### Legal

| Recipe | Models | SIE calls | Run time |
| --- | --- | --- | --- |
| [Check contracts for the clauses a regulation requires](legal/check_contracts_for_required_clauses) | docling, LightOnOCR-3-4B, Qwen3-Reranker-4B, Qwen3.8-27B-FP8 | 96 | 90 s |
| [Review a contract against your playbook](legal/review_contract_against_playbook) | docling, gliner2-large-v1 | 141 | 34 s |
| [Index and check a batch of documents you received](legal/index_and_check_received_documents) | LightOnOCR-3-4B, docling, gliner2-large-v1, GLiNER2.5-Decide | 39 | 23 s |
| [Redact documents to the agreed rules and log every redaction](legal/redact_documents_with_log) | pii-redact | 6 | 2 s |
| [Check citations against the documents they cite](legal/check_citations_against_sources) | Qwen3-Reranker-4B, Qwen3.8-27B-FP8 | 22 | 19 s |

### Healthcare

| Recipe | Models | SIE calls | Run time |
| --- | --- | --- | --- |
| [Turn a faxed referral into a draft intake record](healthcare/process_faxed_referrals) | LightOnOCR-3-4B, gliner2-large-v1 | 48 | 68 s |
| [Add outside visit notes to your chart, marked new, matching or different](healthcare/add_outside_notes_to_chart) | gliner2-large-v1, Qwen3-Reranker-4B | 48 | 16 s |
| [Pseudonymize clinical notes and log every replacement](healthcare/pseudonymize_clinical_notes) | pii-redact | 4 | 1 s |
| [Search clinical guidance and put the passage that answers first](healthcare/search_clinical_guidance) | Qwen3-Reranker-4B | 16 | 6 s |
| [Draft a short internal paper from a scientist's outline, citing your own study reports and PubMed](healthcare/draft_internal_paper_from_outline) | Qwen3.8-27B-FP8, Qwen3-Embedding-4B, Qwen3-Reranker-4B | 22 | 52 s |

### Insurance

| Recipe | Models | SIE calls | Run time |
| --- | --- | --- | --- |
| [Check a recorded call against the claim record that was saved](insurance/check_call_against_claim_record) | parakeet-tdt-0.6b-v3, gliner2-large-v1 | 10 | 5 s |
| [Check an invoice against the claim before it's paid](insurance/check_invoice_against_claim) | LightOnOCR-3-4B, gliner2-large-v1 | 30 | 57 s |
| [Match claimed items to receipts and list the proof still needed](insurance/match_claimed_items_to_receipts) | LightOnOCR-3-4B, gliner2-large-v1 | 33 | 45 s |
| [Create a coverage brief from the policy wording, with exact quotes](insurance/create_coverage_brief_for_claim) | Qwen3-Reranker-4B, Qwen3.8-27B-FP8 | 19 | 90 s |
| [Summarize a claim for the next adjuster, with a source for every line](insurance/summarize_claim_for_handover) | pii-redact, Qwen3.8-27B-FP8 | 6 | 14 s |

### Finance

| Recipe | Models | SIE calls | Run time |
| --- | --- | --- | --- |
| [Map financial statements into your template and check the totals](finance/map_financial_statements_to_template) | docling, Qwen3-Reranker-4B | 98 | 30 s |
| [Check KYC documents against your policy and list what's missing](finance/check_kyc_documents_against_policy) | LightOnOCR-3-4B, gliner2-large-v1 | 48 | 90 s |
| [Alert the right person when the news mentions one of your counterparties](finance/alert_on_counterparty_news) | NuNER_Zero, GLiNER2.5-Decide | 7 | 2 s |
| [Answer your standing questions on a new filing, next to last year's answers](finance/answer_questions_on_new_filing) | Qwen3-Reranker-4B, Qwen3.8-27B-FP8 | 28 | 29 s |
| [Keep a case summary current, with a source for every line and no card data](finance/summarize_case_with_sources) | pii-redact, Qwen3.8-27B-FP8 | 6 | 8 s |

### E-commerce

| Recipe | Models | SIE calls | Run time |
| --- | --- | --- | --- |
| [Categorize products into your taxonomy and fill in the required attributes](ecommerce/categorize_products_into_taxonomy) | Qwen3-Embedding-4B, Qwen3-Reranker-4B, gliner2-large-v1 | 118 | 45 s |
| [Match products to your catalog: same product, variant or new](ecommerce/match_products_to_catalog) | siglip-so400m-patch14-384, Qwen3-Embedding-4B, Qwen3.8-27B-FP8 | 15 | 16 s |
| [Tag products from their photo and text against your tag lists](ecommerce/tag_products_from_photo_and_text) | Qwen3.8-27B-FP8 | 18 | 34 s |
| [Search products by photo, by words, or both](ecommerce/search_products_by_photo_and_text) | siglip-so400m-patch14-384 | 13 | 5 s |
| [Rerank search results without breaking the shopper's filters](ecommerce/rerank_search_within_filters) | Qwen3-Reranker-4B | 8 | 5 s |

### Retail

| Recipe | Models | SIE calls | Run time |
| --- | --- | --- | --- |
| [Check a shelf from one photo: in stock, right product, right price](retail/check_shelf_from_photo) | grounding-dino-base, GLM-OCR, Qwen3.8-27B-FP8 | 43 | 43 s |
| [Check a returned item against the sale before taking it back](retail/check_returned_item_against_sale) | GLM-OCR, Qwen3.8-27B-FP8 | 15 | 31 s |
| [Route customer emails to the right team, escalating safety and legal](retail/route_customer_emails) | GLiNER2.5-Decide, gliner2-large-v1 | 2 | 2 s |

### Manufacturing

| Recipe | Models | SIE calls | Run time |
| --- | --- | --- | --- |
| [Fill in a work-order completion form from the technician's notes](manufacturing/fill_work_order_from_notes) | GLiNER2.5-Decide, gliner2-large-v1 | 14 | 4 s |
| [Check a delivery against its purchase order and certificates](manufacturing/check_delivery_against_po) | LightOnOCR-3-4B, gliner2-large-v1 | 52 | 3 min |
| [Answer maintenance questions from the equipment manual, with the page](manufacturing/answer_from_equipment_manual) | tomoro-colqwen3-embed-4b:compact, Qwen3.8-27B-FP8 | 31 | 50 s |
| [Check no part is missing in assembly photos](manufacturing/check_parts_in_assembly_photos) | sam3 | 9 | 6 s |

### SRE

| Recipe | Models | SIE calls | Run time |
| --- | --- | --- | --- |
| [Match a burst of alerts to the runbooks that fix them](sre/match_alerts_to_runbooks) | Qwen3-Embedding-4B, Qwen3-Reranker-4B, Qwen3.8-27B-FP8 | 12 | 18 s |
| [Route alerts to the team that owns them](sre/route_alerts_to_owners) | GLiNER2.5-Decide | 5 | 2 s |
| [Draft a postmortem from the incident channel, alerts and deploys, with a source for every claim](sre/draft_postmortem_from_incident_data) | Qwen3.8-27B-FP8 | 7 | 40 s |
| [Find the step and the agent that broke a failed agent run, however long the run](sre/find_the_step_that_broke_an_agent_run) | Qwen3.8-27B-FP8 | 23 | 1,092 s |
| [Redact secrets and customer data from logs before you share them](sre/redact_logs_before_sharing) | pii-redact | 3 | 2 s |

### Security

| Recipe | Models | SIE calls | Run time |
| --- | --- | --- | --- |
| [Triage reported phishing and pull out the indicators](security/triage_reported_phishing) | GLiNER2.5-Decide, gliner2-large-v1 | 2 | 1 s |
| [Screen prompts before they reach an AI assistant (copilot)](security/screen_assistant_prompts) | Qwen3Guard-Gen-4B, LightOnOCR-3-4B | 15 | 10 s |
| [Triage threat reports against what your company runs](security/triage_threat_reports) | NuNER_Zero | 1 | 1 s |
| [Find the attacker tools your detection rules don't cover](security/find_detection_gaps) | gliner-relex-large-v1.0 | 1 | 3 s |

### Agentic

These recipes also need an `ANTHROPIC_API_KEY`. Claude runs the agent loop, and its tools call models on SIE.
The Shape column says which case from [Workflow or agent?](#workflow-or-agent) each one shows, and what
checks the agent.

| Recipe | Shape | Models | SIE calls | Run time |
| --- | --- | --- | --- | --- |
| [Work out why a customer's bill jumped and draft the reply, with a source for every line](agentic/diagnose_high_bill_complaints) | Steps unknown, result checked: Python traces every figure and quote in the draft and works out the credit; the rep reads it before it's sent | Claude Opus 5.5 (Anthropic API), Qwen3-Embedding-4B, Qwen3-Reranker-4B, LightOnOCR-3-4B, pii-redact | 58 | 850 s |
| [Group every log line in Python, embed only what's new, and hand the odd cases to an agent](agentic/flag_unusual_logs_and_investigate) | A workflow hands off what it wasn't built for: Python checks every quote and figure in the agent's note; the on-call engineer decides | Claude Opus 5.5 (Anthropic API), Qwen3-Embedding-4B, Qwen3-Reranker-4B, pii-redact | 29 | 47 s |
| [Fix a laptop that fails its security checks, with small models checking each step](agentic/fix_laptop_compliance_with_guarded_agent) | Steps unknown, result checked: small models check each step, Python checks the report | Claude Opus 5.5 (Anthropic API), Qwen3-Reranker-4B, LightOnOCR-3-4B, pii-redact, GLiNER2.5-Decide | 48 | 160 s |
| [Send each coding task to the cheapest model that passes its tests](agentic/route_coding_tasks_to_open_models_first) | Steps unknown, result checked: the tests | Claude Opus 5.5 (Anthropic API), GLiNER2.5-Decide, Qwen3.8-27B-FP8 | 78 | 398 s |
| [Screen job applicants blind, with an MCP server that masks who they are](agentic/screen_applicants_through_mcp_server) | Really a workflow (the first pass is the same every time) with Claude deciding; it's here to show masking enforced in an MCP server | Claude Opus 5.5 (Anthropic API), LightOnOCR-3-4B, pii-redact, Qwen3-Reranker-4B | 30 | 117 s |

### Fine-tuning

These recipes train a small model on your own labelled rows, on your machine, then compare it with the
model it started from. Serve the result with SIE Local or SIE Cluster.

| Recipe | Models | SIE calls | Run time |
| --- | --- | --- | --- |
| [Fine-tune your own decision model on 100 rows, and keep the data on your servers](fine_tuning/fine_tune_a_decision_model) | GLiClass edge v3.0 (zero-shot and fine-tuned), GLiClass instruct edge v1.0 (few-shot) | 0 to train and compare; 56 to score through SIE (`serve.py`) | about 1 min after the first download; `serve.py` 180 s on CPU |

### Personal agents

| Recipe | Models | SIE calls | Run time |
| --- | --- | --- | --- |
| [Turn messages into calendar holds, payments, replies and to-dos](personal/turn_messages_into_actions) | parakeet-tdt-0.6b-v3, LightOnOCR-3-4B, GLiNER2.5-Decide, gliner2-large-v1 | 30 | 11 s |
| [Keep a fact sheet current from your notes, voice memos and scans](personal/keep_facts_current_from_notes) | parakeet-tdt-0.6b-v3, LightOnOCR-3-4B, Qwen3-Embedding-4B, Qwen3-Reranker-4B, Qwen3.8-27B-FP8 | 38 | 26 s |

### Why SIE

These recipes measure SIE itself. Each one does a serving job the way you'd build it by hand, then
does the same job on SIE, and prints the numbers. [why_sie/](why_sie) says what each one found,
including where SIE doesn't win.

| Recipe | Models | SIE calls | Run time |
| --- | --- | --- | --- |
| [Measure what a request sees when its model is cold, and how a burst comes back](why_sie/measure_cold_starts_and_bursts) | Qwen3-VL-Reranker-2B, bge-m3 | 2,002 | 30 s warm; about 2 min with the reranker cold |
| [Put two SGLang models on one GPU, by hand and with SIE](why_sie/share_one_gpu_between_two_sglang_models) | Qwen3-Embedding-4B, Qwen3Guard-Gen-0.6B | run on your own GPU, no SIE Serverless calls | about 40 min on one L4 |
| [Pack an agent's five models onto fewer GPUs, and measure what a turn costs](why_sie/pack_five_models_on_one_gpu) | Qwen3Guard-Gen-0.6B, bge-m3, bge-reranker-v2-m3, deberta-v3-base-zeroshot-v2.0, gliner_multi_pii-v1 | run on your own GPUs, no SIE Serverless calls | about 45 min on four 24 GB GPUs |
| [Serve more small models than fit on one GPU, and see what packing costs](why_sie/serve_more_models_than_fit) | 16 small encoders, rerankers and extractors (bge-m3 pinned) | run on your own GPU, no SIE Serverless calls | about 30 min on one 24 GB GPU |
| [Find when renting a GPU beats paying per call](why_sie/find_when_a_gpu_pays_off) | bge-m3 | run on your own GPU, no SIE Serverless calls | about 15 min on one L4 |
| [Kill a GPU worker under load, behind SIE's queue and behind a round-robin](why_sie/kill_a_worker_under_load) | bge-m3, Qwen3Guard-Gen-0.6B | run on your own GPUs, no SIE Serverless calls | about 50 min on two 24 GB GPUs |

## Contributing a recipe

See [CONTRIBUTING.md](CONTRIBUTING.md). In short: a new folder under its industry with
`recipe.py`, `rules.yaml`, `README.md`, a `pyproject.toml` that lists only what the recipe
imports, and a `uv.lock`. `uvx pre-commit run --all-files` runs the repo-wide checks; CI also
runs the per-recipe checks listed in
[CONTRIBUTING.md](CONTRIBUTING.md#before-you-open-a-pull-request).
[Open an issue](https://github.com/superlinked/cookbook/issues/new/choose) to ask for a recipe.

## Future work

- **Scheduled live runs.** CI checks every recipe without calling SIE; the `Live` workflow runs
  recipes using SIE Serverless only when a maintainer starts it. A weekly scheduled run of a few
  recipes would catch model drift early. It spends SIE credits, so it is not on yet.
