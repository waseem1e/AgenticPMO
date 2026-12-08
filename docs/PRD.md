# AgenticPMO V2.1 PRD

Dec 8, 2026 · @Waseem Qureshi · PRD Template for AI Products · Status: Draft for approval

## Problem definition

### What problem is this solving?

Project managers and executives learn late that a project has drifted from its baseline, and then spend days working out why and what to do. The job to be done: after each periodic plan upload, show how far Time and Resource have moved from the baseline and the previous version, show the cost effect, keep risks visible, and give the user the 3 best options to get back to baseline with the least change.

### Who are you solving this problem for?

- **Primary users:** project managers who upload the plan weekly or monthly.
- **Viewers:** CXOs, sponsors and the Steering Committee, who see the project list with Red, Yellow and Green status and the monthly report.
- **Context:** several projects run at once, each with a unique Project ID. This version is a personal learning project for building with n8n and LLMs; selling to customers is a possible later step.

### Why is this problem worth solving?

- Drift is caught at the next upload, and the PM is not left to dig through spreadsheets to find which tasks and resources moved.
- Risks are tied to the tasks that slipped, so exposure is seen early.
- Recovery options are scored against the baseline by fixed rules, so they are comparable and repeatable.
- Differentiator over a general assistant such as Claude or Copilot: stored version history, fixed thresholds, deterministic variance maths, and an audit trail of baseline changes, force-finishes and lessons learnt.

### Why Agentic AI?

Rules and arithmetic do most of the work, so n8n does them without AI: validation, version comparison, variance %, RAG colours, cost effect and option scoring. AI is used only where judgement or language is needed:

- Reading the project brief (project, sponsor, team).
- Deciding which tasks are Must, Should or Could, which needs research and project context that a rule cannot hold.
- Proposing recovery options from the allowed levers and explaining them in plain language.
- Linking risks to slipped tasks, writing weekly and monthly narrative, and drafting lessons learnt.

A pure rule system cannot judge which tasks are optional or write a useful explanation. A pure LLM system would get the maths wrong. The hybrid keeps numbers exact and the language useful.

## Solution definition

### User flows

![AgenticPMO user flow](process-flow.svg)

_Redrawn process flow. Original hand-drawn version: [process-flow-original.png](process-flow-original.png)._

**Input:** Excel plan (fixed template, no merged cells), risk register, project brief, budget. **Output:** project list with RAG, 3-line variance graph, risk view, cost effect, 3 recovery options, monthly Steering Committee report, lessons learnt.

**How AI drawbacks are handled:**

- **Hallucination:** every number (variance, RAG, cost, option scores) is calculated by n8n, never by the LLM. The LLM only receives these numbers and may not change them. A check compares any figures in the LLM text to the calculated ones.
- **Explainability:** each option shows its levers, its scored effect on time, resources and cost, and the LLM's reasoning. Must/Should/Could labels show their reasoning and sources.
- **Human control:** the user picks the option. Baseline changes and lessons learnt need user approval with an explanation. Users cannot edit task status; force-finish needs a written reason.

### Functional requirements

| # | Requirement | Story |
| --- | --- | --- |
| F1 | Fixed Excel template, no merged cells, task IDs and names never change. Other formats are a later version. | As a PM, I upload one standard plan so comparisons always work. |
| F2 | Validate the file; reject with an error list if the template, task IDs or merged cells are wrong, or if it is a duplicate. | As a PM, I get told what to fix before anything is saved. |
| F3 | Highlight tasks missing from, and new in, the latest plan versus the previous version, with the timeline effect. | As a PM, I see what changed in the task list. |
| F4 | Many projects, each with a unique Project ID. First screen is a project list with RAG: 5% to 10% Green, 11% to 20% Yellow, over 20% Red (below 5% is Green). | As a CXO, I see every project's health at a glance. |
| F5 | Project RAG is a weighted mix of Time and Resource variance % (default 60/40, adjustable). | As a CXO, I get one fair health number. |
| F6 | Variance RAG on the project page: 2% to 5% Green, 6% to 10% Yellow, over 10% Red. | As a PM, I see which measure is off. |
| F7 | Line graph with 3 lines: baseline, last version, this version. | As a PM, I see the trend. |
| F8 | Cadence per project, weekly or monthly. Weekly updates roll up to a monthly Steering Committee report. If an update is missing, the dashboard shows "update missing for [date]"; monthly projects are flagged after month end. No reminders or emails. | As a sponsor, I see overdue projects. |
| F9 | Risks always visible, linked to tasks, flagged when linked tasks slip. | As a PM, I see risk exposure with every update. |
| F10 | When variance is Yellow or Red, show 3 recovery options using resources, time and scope cut/defer. n8n scores them; the LLM explains; the user picks one; it is saved and checked at the next upload. | As a PM, I get 3 ways back to baseline. |
| F11 | LLM classifies each task Must, Should or Could, with shown reasoning, to decide what can be cut or deferred. | As a PM, I know which tasks are safe to defer. |
| F12 | Cost effect shown as hours x hourly rate (rates live in the plan sheet). Cost is not its own variance driver. | As a CXO, I see what the variance costs. |
| F13 | Baseline change needs user approval with an explanation. The app shows "Baseline changed by [user], [date], [explanation]". | As a sponsor, I can audit baseline changes. |
| F14 | Project is finished when all tasks are Complete. A user may force-finish with a mandatory explanation, saved. Users cannot change task status in the app. | As a PM, I can close a project with a record of why. |
| F15 | The project brief supplies project, sponsor and team. | As a PM, I set the context once. |
| F16 | At finish, the LLM drafts lessons learnt; the user edits and approves; saved to DB and used in future options. | As a PM, past lessons improve future advice. |

## Success metrics

### How will you know that the problem is solved?

The app reproduces the expected results for the synthetic test project (V00 baseline plus V01 to V16 weekly plans) and gives a PM useful recovery options within one upload cycle. Targets below are starting proposals for you to confirm.

| Level | Metric | Target |
| --- | --- | --- |
| North Star | Weeks between a real deviation and the PM seeing it with options | Same upload cycle (0 weeks) |
| Primary | Variance and RAG results matching the test oracle (Expected_Results_TEST_ONLY.csv) | 100% of versions |
| Primary | Recovery options judged useful by the PM (3 of 3 workable, at least 1 chosen) | At least 80% of Yellow/Red uploads |
| Secondary | Invalid files caught before saving | 100% |
| Secondary | LLM text with a number differing from the calculated figure | 0 |
| Secondary | Time from upload to full result | Under 2 minutes |
| Secondary | Task Must/Should/Could labels accepted by the PM without change | At least 80% |

## Prioritization

### Components of the agentic workflow

A = plain n8n (no AI), L = single LLM call, G = LLM agent with tools.

| # | Component | Type | Job |
| --- | --- | --- | --- |
| C1 | Upload and validation | A | Template, merged cells, task IDs, duplicate check |
| C2 | Version compare | A | Missing and new tasks, vs baseline and previous |
| C3 | Variance and RAG engine | A | Time and Resource variance, weighted project %, cost effect |
| C4 | Brief reader | L (Haiku) | Project, sponsor, team |
| C5 | Task classifier | G (Sonnet) | Must, Should, Could with web research |
| C6 | Risk linker | L (Sonnet) | Link risks to slipped tasks |
| C7 | Option generator and scorer | G (Sonnet) + A | LLM proposes, n8n checks and scores |
| C8 | Narrative writer | L (Sonnet) | Weekly and monthly summary |
| C9 | Lessons learnt drafter | L (Sonnet) | Draft at finish, user approves |
| C10 | Dashboard and screens | A | Web app reading from Supabase |

### Risks by component

| Component | Risk | Comment |
| --- | --- | --- |
| C1 Validation | Low | Fixed rules. Biggest risk is users breaking the template. |
| C2 Version compare | Low | Depends on stable task IDs, which are an app rule. |
| C3 Variance engine | Medium | Wrong formulas would mislead everyone. Test against the oracle CSV. |
| C4 Brief reader | Low | Simple extraction, user can correct. |
| C5 Task classifier | High | Wrong Could label could drop an important task. Show reasoning, log it, user can override with a reason. |
| C6 Risk linker | Medium | Wrong links hide risk. Always show the full risk register too. |
| C7 Options | High | Unrealistic options. n8n checks capacity, dates and costs before showing. |
| C8 Narrative | Medium | Numbers must match. Automated number check. |
| C9 Lessons | Low | User edits and approves. |

Overall ML-needed check: rules cannot judge optional tasks or write advice (so AI is justified in C5 to C9), but they handle all arithmetic (so no AI in C1 to C3). Data to test with exists (the synthetic pack). Accuracy for numbers is 100% by design; for judgement it is measured by PM acceptance.

### Prioritize components and narrow scope

1. **Must (MVP):** C1, C2, C3, C10 with the project list, 3-line graph and risk view. This proves the core value with no AI.
2. **Should:** C4, C6, C8, then C9.
3. **Could (later):** C5 and C7, the two agents, which carry the highest risk and the most learning.
4. **Not now:** reminders and emails, non-Excel file formats.

## Roadmap

Durations are not set yet because this is a part-time learning project. Please give your available hours and I will turn these into dates.

| Release | Features | Duration |
| --- | --- | --- |
| MVP | Upload and validate, save versions, missing and new task flags, variance and RAG engine, project list, 3-line graph, risk view | To be set |
| MVP 1 | Brief reader, risk linker, weekly and monthly narrative, monthly roll-up, update-missing flag | To be set |
| Launch | Lessons learnt, baseline change approval, force-finish, hardening and test against full V01 to V16 pack | To be set |
| Iteration | Task classifier and recovery options agents, MS Project import, reminders | To be set |

## Implementation plan

### Evaluation strategy

- **Ground truth:** the synthetic test pack and its expected-results file for all arithmetic. For judgement outputs, a small set of cases the PM labels by hand (Must/Should/Could, best option).
- **Deterministic checks (automatic, every run):** variance, RAG and cost match expected values; LLM text contains no number that differs from the calculated one; options respect capacity, dates and budget.
- **LLM checks:** compare against the labelled cases; use a second LLM call as judge for narrative quality, spot-checked by you.
- **Monitoring over time:** log every run (inputs, outputs, model, tokens, cost) in the run log table; track option acceptance, task-label overrides and failed checks per month.

### Model requirements

| Criteria | Requirement | Rationale |
| --- | --- | --- |
| Open vs closed source | Closed (Claude) | No hosting skills or hardware needed for a learning project |
| Context window | Large enough for a plan of a few hundred tasks plus the brief | Whole plan summary goes in one prompt |
| Modalities | Text only | Inputs are Excel and text documents |
| Fine-tuning | Not required | Prompting plus the lessons-learnt store is enough |
| Latency | Medium | Results can take up to 2 minutes |
| Accuracy | High for judgement; numbers come from n8n | Wrong advice is costly |
| Model choice | Sonnet for reasoning jobs, Haiku for simple extraction | Your earlier decision |
| Time to market | Medium | Learning pace |

### Evaluations (HHH framework)

| Launch stage | Helpful | Honest | Harmless | Reason |
| --- | --- | --- | --- | --- |
| Measurement launch (1-2%): test pack only | Options are workable | Numbers match calculation | No data leaves your own accounts | Prove the engine |
| Beta (2-10%): one or two real projects | PM uses at least one option | Reasoning is shown and correct | No wrong cut of Must tasks | Test on real data |
| Launch | Metrics in Success Metrics met | Zero number mismatches | Approvals and audit trail work | Go live |

### Launch plan and criteria

Go live only when: all test-pack results match the oracle, validation catches every bad-file case, no number mismatch in 10 consecutive LLM runs, force-finish and baseline-change logs work, and the PM accepts the options in a trial on one real project.

## Data requirements

| Topic | Plan |
| --- | --- |
| Model fine-tuning | None. Prompting only. |
| Data preparation | Test pack: V00 baseline, V01 to V16 weekly plans, risk register, expected-results file used as ground truth. |
| Data quantity | 17 plan versions of one synthetic project to start; a second synthetic project later to test the multi-project list. |
| Iterative data collection | Every upload, option picked, task-label override, baseline change and lessons learnt is stored in Supabase. |
| Iterative fine-tuning | Not applicable. Past lessons and overrides are fed back as examples in prompts. |
| Knowledge base | Approved lessons learnt, project brief and risk register per project. Start with plain database lookups; add RAG only if lessons grow large. |
| Storage | Supabase (13-table design plus the additions listed in the App Design doc). |

### Prompt strategy

- Structured input: the calculated numbers and task lists are passed as JSON; the model may not change them.
- Structured output: JSON schema for options, task labels and risk links, validated in n8n before saving.
- Role prompts per component with a short system prompt and 2 or 3 worked examples (few-shot).
- Options: ask for 3 distinct options with levers, assumptions and reasoning; n8n re-scores them.
- Task classifier: ask for the label, the reason and a confidence; low confidence shows as Should by default.
- Retry once on invalid JSON, then show an error rather than guess.

## Responsible AI risks and mitigation

| Area | Question | Answer |
| --- | --- | --- |
| Accountability | Efficacy and limitations | Numbers are exact. Task labels and options are advice, not decisions, and can be wrong on unusual projects. |
| Accountability | Compliance for sensitive data | Plans, budgets and rates are confidential company data. Apply the company's data policy and Supabase access controls; check any rules before real data is used. |
| Accountability | Managing sensitive data | Login and per-project access, row security in the database, send only the needed fields to the LLM, no personal data beyond names of team and sponsor. |
| Accountability | Human oversight | The user picks options, approves baseline changes and lessons, and can override task labels with a reason. All logged. |
| Transparency | How are results produced | Maths shown step by step; LLM reasoning shown next to each option and label. |
| Transparency | Benchmarks to share | Test-pack match rate and PM acceptance rate. |
| Transparency | Disclosure | AI-written text is marked as AI-drafted. |
| Fairness | Groups the product works poorly for | Projects not planned in the fixed Excel template, and project types far from the model's knowledge. Fairness between people is a risk if option scoring favours cutting named resources; options must be scored on tasks and hours, not on individuals. |
| Reliability and safety | Acceptable error rate | Zero for calculated numbers. For labels and options, tracked by acceptance rate. |
| Reliability and safety | What can go wrong | A bad upload, a wrong Could label, or an unrealistic option. Validation, reasoning display and n8n checks reduce this. |
| Reliability and safety | Recovery plan | If the LLM fails, the dashboard still shows all calculated results without options. |
| Reliability and safety | Monitoring and communication | Run log and failed-check counts reviewed monthly; users are told on screen when AI features are unavailable. |

## Pricing

This is a personal learning project, so market size, revenue and pricing models are not applicable now. The cost view below shows what the app costs to run. I have not put in prices I have not checked; the amounts need to be filled from your actual plans.

### Tech stack and trade-offs

| # | Item | What we use | Why | Trade-offs |
| --- | --- | --- | --- | --- |
| 1 | Process and agents | n8n | Your learning goal; visual and fast | Hosting and updates are on you |
| 2 | LLM | Claude Sonnet and Haiku | Quality for reasoning, low cost for simple jobs | Per-token cost, external service |
| 3 | Database | Supabase (free tier) | Plain SQL, easy start | Free-tier limits; may change for customers |
| 4 | Front end | Published web app | Calls n8n webhooks directly | Needs hosting and login |
| 5 | Input format | Excel template | Simple and strict | PMs must follow the template |

### Development and operating costs

| Item | One-time or ongoing | Cost |
| --- | --- | --- |
| Your build time | One-time | Your own hours, to be set |
| n8n hosting | Ongoing | To be confirmed from your n8n plan |
| Supabase | Ongoing | Free tier now; paid plan if limits are passed |
| Web app hosting | Ongoing | To be confirmed |
| Claude API usage | Ongoing | Depends on uploads per month and tokens per run; estimate once the first prompts are built, from the run log |

### Cost and accuracy trade-offs

Using Haiku for extraction cuts cost with little accuracy loss; Sonnet is kept for options and task labels where mistakes are costly. Doing the maths in n8n costs nothing and removes number errors.
