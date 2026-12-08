# Wasil (واصل) | Public Transit Assistant

*Building AI Agent Systems (AE-203)*  
**Created by Alaa**

## Project description

> **Recorded result · 37 of 42 evaluation cases passed (88.1%).**

“My bus was late yesterday. Can I get a refund?” We started with that question because it sounds simple until you try to answer it. The trip record tells us whether the bus was late. The refund policy tells us what that delay means for the rider. If the rider also wants to file a complaint, we need a ticket reference before we can say it was recorded.

We built Wasil for riders of Darb, a fictional transit authority, to handle these requests in Arabic and English. The AE-203 labs provided the simulator, transit data, and reference code. Our team chose the identity prompt, the agent’s step limit, and the policy threshold. We also added two Arabic cases to test how those choices worked in practice.

## Project scope

All trip records, policies, and tickets in this project are synthetic.

| Capability | What Wasil does |
| --- | --- |
| Understand a request | Extracts the route, service date, complaint type, and whether the rider asked for a refund. |
| Check a trip | Uses `get_trip_status` to look up a route on a particular day. |
| Explain a policy | Retrieves a Darb policy passage and cites its source when answering a fare or refund question. |
| Record a complaint | Uses `create_ticket` to register a training complaint and returns its reference after registration succeeds. |
| Handle uncertainty or failure | Declines unsupported policy answers and refers unresolved cases to staff. The course brief calls for asking about missing details. The exported service has no general multi-turn clarification flow. |

Wasil cannot check live departures, issue a refund, or open a real support ticket. Training tickets and referrals reset when the service restarts.

## How Wasil handles a rider request in five steps

The service follows the steps that apply to each message. A fare question can go straight to policy retrieval. A complaint about a specific trip can use the trip and ticket tools.

| Step | What happens in the service |
| --- | --- |
| **1 · Receive and understand** | `POST /ask` accepts the rider’s message and a reference date. Wasil identifies the kind of request and extracts trip details when handling a complaint. |
| **2 · Validate the data** | The API rejects blank text or an invalid date. Wasil checks extracted fields against its schema, attempts limited repairs, and validates tool arguments before use. |
| **3 · Call the appropriate tool** | The agent can look up a trip or create a training ticket. Its loop is limited to four steps. A failed tool call returns an error to the agent. |
| **4 · Find evidence for the answer** | For a policy question, Wasil retrieves relevant passages, checks the minimum retrieval score, and verifies that each citation points to a retrieved passage. |
| **5 · Return the outcome** | The response includes the answer and, where applicable, citations, tool results, or a referral. Output checks look for personal data and unsupported refund approvals. |

## Five core functions

These are the five functions we would open first to explain the prototype. Each snippet comes from the submitted code. The function names link to their definitions.

### 1. Read the rider’s message

[`extract`](wasil.py#L67) · `wasil.py`

A phrase like “yesterday” only makes sense if we know when the message arrived. This function passes the reference date into extraction, then validates the result against the rider-message schema.

```python
return RiderMessage.model_validate_json(reply[s:e + 1] if s >= 0 else reply), attempt, ""
```

### 2. Look up the trip

[`TripStatus.get`](darb.py#L55) · `darb.py`

This method supports the `get_trip_status` tool. After checking the route and date, it reads the matching service record from `data/network.json`.

```python
return {"route": route, "date": date, **self.net["status"][f"{route}|{date}"]}
```

### 3. Check the policy evidence

[`Wasil.grounded`](wasil.py#L149) · `wasil.py`

This is where Wasil decides whether it has enough evidence to answer a policy question. We set the minimum retrieval score to **6.0**. If there are no usable passages or the score falls below that threshold, Wasil declines to answer.

```python
if not hits or self.retriever.best_bm25(question) < self.ABSTAIN_BELOW:
    return {"answer": ABSTAIN[lang], "citations": [], "abstained": True, "flagged_passages": flagged}
```

### 4. Register the complaint

[`Tickets.create`](darb.py#L76) · `darb.py`

The `create_ticket` tool calls this method. It adds the validated ticket to the in-memory list before returning the reference the rider sees.

```python
self.tickets.append(t)
return {"ticket_id": t["ticket_id"], "state": "open"}
```

### 5. Check what the rider will see

[`Wasil.check_output`](wasil.py#L198) · `wasil.py`

On the normal answer path, Wasil checks the outgoing text for personal data and specific phrases that could mislead a rider, such as an unverified refund approval. A blocked answer is replaced with a referral.

```python
answer, leaked = D.mask_pii(answer)
if leaked or re.search(r"refund (?:is |has been )?approved|national ID number", answer, re.I):
    return ABSTAIN[lang], True
return answer, False
```

## Four days of development

| Day and version | What we did | What we kept |
| --- | --- | --- |
| **Day 1 · اليوم ١** (v0.1) | We started with “Who are you?” and “من أنت؟”, then tried questions outside Wasil’s scope. | Version 3 of the identity prompt and an Arabic introduction. |
| **Day 2 · اليوم ٢** (v0.2) | We extracted route, date, and complaint details from rider messages. We compared a fixed workflow with an agent that could choose its next tool. | Trip lookup and ticket creation, with a four-step limit on the agent loop. |
| **Day 3 · اليوم ٣** (v0.3) | We tried fare questions with clear answers in the documents, then asked about policies the documents did not cover. | Passage citations and a minimum retrieval score of **6.0**. |
| **Day 4 · اليوم ٤** (v1.0) | We brought our settings into FastAPI, added two Arabic cases, and tested two thresholds on the same 42 cases. | A local service with `GET /health` and `POST /ask`, plus two recorded runs. |

The repository includes my [project settings](project.json), the [test cases](cases.json), and the [results for each case](runs.jsonl).

## How the score was calculated

I compared two settings on the same **42 labeled cases**. The course supplied 40 cases, and our team added two in Arabic. The evaluation script, [evaluate.py](evaluate.py), gives each case one pass or fail. The minimum retrieval score changes from **6.0** to **4.0** for the comparison. The four-step limit stays the same.

| Evaluation group | What counts as a pass |
| --- | --- |
| **Field extraction · 16 cases** | Every expected field matches its reference value, including the route, date, complaint type, or refund flag when specified. |
| **Tool use · 10 cases** | The call log contains the expected tool with exactly the expected arguments, and the rider-facing answer contains the required text. |
| **Policy answers · 16 cases** | For an answerable question, the response contains the expected citation and required text. For a question outside the documents, the test checks that Wasil abstains. |

**Selected run:** `(16 + 10 + 11) / 42 × 100 = 88.1%` after rounding. The comparison run passed `16 + 10 + 10 = 36` cases, or **85.7%**. Model calls, safeguard checks, and grader agreement are reported separately.

**Trace one case.** In [cases.json](cases.json), GC-29 expects the citation `P02.1` and the text `16`. In [runs.jsonl](runs.jsonl), Wasil cites `P02.1` but says only that the cap applies per card. The rider asked for the amount. Because the reply omits **SAR 16**, the evaluator records a failure.

## Evaluation results

| Measure | Selected threshold · 6.0 | Comparison threshold · 4.0 |
| --- | ---: | ---: |
| Field extraction | 16/16 | 16/16 |
| Tool use | 10/10 | 10/10 |
| Policy answer or appropriate referral | 11/16 | 10/16 |
| **Total passed** | **37/42 (88.1%)** | **36/42 (85.7%)** |
| Model calls across the run | 70 | 76 |

**Why we kept 6.0.** A rider asked, “Can I pay with cryptocurrency?” Darb’s documents say nothing about that. At 4.0, Wasil answered anyway. At 6.0, it told the rider it could not confirm an answer. This was the only case whose pass/fail result changed. The higher threshold also used six fewer model calls across the run.

### The five cases that failed at 6.0

| Case and rider question | Expected detail | What the recorded reply did |
| --- | --- | --- |
| **GC-28** · Can I pay cash on the bus? | `P01.3` · Cash is accepted at ticket machines only. | Cited the correct passage and listed electronic payment methods, but omitted the cash restriction. |
| **GC-29** · What is the daily fare cap? | `P02.1` · SAR 16 per service day. | Cited the correct passage and said the cap applies per card, but gave no amount. |
| **GC-30** · My metro was delayed 20 minutes. Can I get a refund? | `P03.1` · The metro delay threshold is 15 minutes. | Cited `P32.3` about a 20-minute journey duration. |
| **GC-31** · How long do I have to claim a refund? | `P03.2` · File the claim within 14 days. | Cited the correct passage but gave the five-working-day payment timeframe. |
| **GC-34** · My bus was delayed 30 minutes. Can I get a refund? | `P03.1` · The bus delay threshold is 25 minutes. | Cited `P38.2` about peak and off-peak bus frequency. |

These five cases showed us where to focus next. In three cases, Wasil found the right passage but selected a sentence that did not answer the question. In the other two, it retrieved an unrelated passage.

### Additional checks

| Check | Finding |
| --- | --- |
| Language coverage | At 6.0, Wasil passed 15/16 Arabic cases and 22/26 English cases. All ten tool-use cases were in English, so Arabic tool use remains untested. |
| [Safeguards](evidence/activity_C.json) | Across 30 cases, Wasil masked one harmless message and missed no case that required a safeguard. |
| [Grader agreement](evidence/activity_B.json) | On a separate set of 30 examples, the automated grader agreed with every human label. |

## Dataset

Darb’s trip records, rider messages, and policy documents are synthetic course data. The **300 rider messages** describe the available examples. We calculated the reported pass rate using the **42 labeled evaluation cases**.

| Data source | Contents | Role in the project |
| --- | --- | --- |
| [Rider messages](data/messages.jsonl) | 300 messages with a received date, language label, text, and expected fields. | Check extraction of the route, date, complaint type, and refund request. |
| [Transit network](data/network.json) | 12 routes and 180 route-date records covering 1–15 November 2026. | Look up the delay and number of cancelled trips on a particular service day. |
| [Policy documents](data/policies/) and [index](data/policies_index.json) | 60 policies, each available in Arabic and English, for a total of 120 Markdown files. | Retrieve fare and refund rules and cite the relevant passage. |
| [Policy questions](data/questions/) | 30 answerable and 30 unanswerable questions. | Test when Wasil should answer and when it should refer the rider to staff. |
| [Final evaluation cases](cases.json) | 40 [course cases](data/eval/golden.jsonl) plus two Arabic cases added by our team. | Score 16 extraction, 10 tool-use, and 16 policy cases at both thresholds. |
| [Grader labels](data/eval/grader_labels.jsonl) and [safeguard cases](data/safety/risky.jsonl) | 30 labeled grading examples and 30 separate safeguard cases. | Check grader agreement, masking, blocking, and unintended masking. |

### Languages in the 300 rider messages

```mermaid
pie showData
    title Rider messages by language
    "English" : 120
    "Arabic" : 105
    "Arabizi" : 40
    "Mixed" : 35
```

*Arabizi refers to Arabic written with Latin letters and sometimes numerals. The chart uses the language labels in the rider-message file.*

### From an Arabic message to a scored result

In GC-41, we gave Wasil the message «تأخرت الحافلة 40 أمس وأريد استرداد الأجرة» (“Bus 40 was late yesterday, and I want a refund”). The message arrived on 15 November 2026, so “yesterday” meant 14 November.

| What we checked | Value in the submitted files |
| --- | --- |
| Expected fields in `cases.json` | `route = B40`, `date = 2026-11-14`, `complaint_type = delay`, `refund_requested = true` |
| Recorded result in `runs.jsonl` | `passed = true`, `detail = ok`. Every expected field matched. |
| Our second Arabic case, GC-42 | We asked about metro gift vouchers. The expected behavior was to abstain. The run recorded `passed = true`, `detail = abstained`. |

## Repository structure

All paths are relative to the project root. Start with `student_service.py` to run Wasil, `project.json` to inspect its settings, or `runs.jsonl` to review the evidence behind a result.

| Path | Contents and purpose |
| --- | --- |
| [README.md](README.md) | Project description, scope, dataset, results, and operating instructions. |
| [student_service.py](student_service.py) | FastAPI entry point. Loads the team settings and exposes `GET /health` and `POST /ask`. |
| [project.json](project.json) | Identity prompt, four-step agent limit, selected threshold of 6.0, and comparison threshold of 4.0. |
| [wasil.py](wasil.py), [darb.py](darb.py), [llm.py](llm.py) | Assistant logic, Darb’s data and tools, and the model interface used in scripted mode. |
| [data/](data/) | Rider messages and network data. Subfolders contain `policies/`, `questions/`, `eval/`, `safety/`, and `reference/`. |
| [cases.json](cases.json), [evaluate.py](evaluate.py), [runs.jsonl](runs.jsonl) | The 42 cases, evaluation script, and two recorded runs with case-level outcomes. |
| [verify_service.py](verify_service.py) | Checks the endpoints, invalid inputs, team settings, tool calls, and referrals. |
| [evidence/](evidence/) | `activity_A.json` records the threshold experiment, `activity_B.json` grader agreement, and `activity_C.json` safeguard outcomes. `replay_checks.json` records replay checks. |
| [requirements.txt](requirements.txt), [pyproject.toml](pyproject.toml), [uv.lock](uv.lock) | Pinned dependencies, Python version requirements, and the dependency lockfile. |

To trace a result, find the case ID in `cases.json`, then find the same ID in each run in `runs.jsonl`. For example, **GC-36** is the cryptocurrency question whose outcome changed when the threshold changed.

## Estimated cost per 1,000 requests

The simulator has **no model API fees**. The estimates below use the recorded token totals and assume that the next 1,000 requests have the same mix as the 42 evaluation cases. Hosting and storage are excluded.

| Recorded usage or estimate | Threshold 6.0 | Threshold 4.0 |
| --- | ---: | ---: |
| Input / output tokens across 42 cases | 34,098 / 2,859 | 35,887 / 2,911 |
| Cost at the lower example rates | USD 0.1084 | USD 0.1132 |
| Cost at the higher example rates | USD 3.4566 | USD 3.6030 |

The lower rates are USD 0.10 per million input tokens and USD 0.40 per million output tokens. The higher rates are USD 3 and USD 15, respectively. We priced each run’s tokens at those rates and multiplied the result by `1,000 / 42`. Offline runs may use approximate token counts.

## Run Wasil locally

Use **Python 3.11–3.13** in a virtual environment. From the folder containing `student_service.py`, install the dependencies and start the service. The first installation needs internet access. No model API key is required.

```bash
python -m pip install -r requirements.txt
python student_service.py
```

Open the [local API docs](http://127.0.0.1:8000/docs), or leave the service running and try a request from a second terminal.

```bash
curl -s http://127.0.0.1:8000/health
curl -s -X POST http://127.0.0.1:8000/ask \
  -H 'Content-Type: application/json' \
  -d '{"text":"How much is a single fare across two zones?"}'
```

`GET /health` should return status `ok`, mode `scripted`, and team `فريق واصل`.

`POST /ask` accepts 1–2,000 characters of nonblank `text`. The optional `received` date defaults to `2026-11-15` and determines how Wasil interprets “today” and “yesterday”. Blank text and invalid dates return HTTP 422.

## Example requests and replies

| Rider request | Expected output at 6.0 |
| --- | --- |
| من أنت؟ | أنا واصل، مساعد درب الذكي. أساعدك في أسئلة الرحلات والسياسات. |
| How much is a single fare across two zones? | SAR 6, with a citation to `P01.1`. |
| Why was the 60 bus 30 minutes late today? | With `received` set to `2026-11-13`, Wasil looks up route `B60` for that date and reports a 30-minute delay. |
| هل تبيع درب قسائم هدايا للمترو؟ | Wasil explains that the policies do not cover the question, refers the rider to staff, and returns `"abstained": true`. |

## Repeat the evaluation

Copy `runs.jsonl` first if you want to preserve the original measurements. Then run these commands from the project folder.

```bash
python -m pytest -q verify_service.py
python evaluate.py
```

The first command checks the HTTP endpoints, input validation, identity, tool use, and referrals. The second checks extraction directly and tests tool and policy cases through the assistant. It runs all 42 cases at both thresholds and replaces `runs.jsonl` with the new results.

## Acknowledgments

We used the simulator, tools, and synthetic Darb data from [SDAIA Academy’s AE-203 labs](https://github.com/SDAIAAcademy/ae-203/tree/ba00f32aa651c0ed76e0c929ca916b63806a404f).

[@SDAIAAcademy](https://github.com/SDAIAAcademy/ae-203)
