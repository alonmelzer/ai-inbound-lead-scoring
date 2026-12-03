# AI Inbound Lead Scoring & Routing

**I run my own job search like a GTM motion: job alerts are inbound leads, I'm the product, and every lead is scored on how well I fit.**

An n8n + Claude system that reads my LinkedIn job-alert emails, researches each role with an AI agent, scores it against my CV and routes it: **Apply now / Research / Skip**. Code checks what the AI decides. A daily digest lands in my inbox, and I make the final call.

Built by [Alon Melzer](https://www.linkedin.com/in/alon-melzer/), a RevOps leader (Pentera, $10M → $100M+ ARR) · Portfolio: [alonmelzer.github.io](https://alonmelzer.github.io)

![Architecture: the live n8n workflow](architecture.png)

## Built with
- **n8n** workflow automation (self-hosted)
- **Claude API**: Haiku 5.5 for extraction, pre-scoring and the agent; Sonnet 5.5 for the final score
- **AI agent with tool use**: web search and page extraction (Tavily)
- **Structured JSON output** from every model step
- **JavaScript code nodes** for dedupe, verification, tiering and routing
- **Gmail & Google Sheets APIs** (intake, pipeline, digest)

## How it works
| # | Stage | What happens | Who decides |
|---|---|---|---|
| 1 | Intake | A LinkedIn job-alert email starts the workflow (live trigger or manual backfill) | – |
| 2 | Extract & dedupe | Claude Haiku turns each email into structured jobs; repeats are dropped before any AI spend | AI + code |
| 3 | Qualify | Haiku pre-scores every job A/B/C on title and company; only A/B continue | AI |
| 4 | Research | An autonomous AI agent decides where to look, reads the right pages and brings back the full job description (one job at a time, within a search budget) | AI agent |
| 5 | Verify | Code accepts the description only if its link is a page the agent actually opened | Code |
| 6 | Score | Claude Sonnet scores each role 0–100 against my CV on five weighted criteria: role fit (40), requirements (25), seniority (20), domain (10), location (5), with hard caps for known traps | AI |
| 7 | Route | Code sets the tier from the score (A 75+ / B 55–74 / C <55) and the next step | Code |
| 8 | Deliver | One row per job in the pipeline sheet; a daily digest email to me | Human |

## What I get every morning
![Daily digest email](digest.png)

## Judgment, not keyword matching
Taboola's "Revenue Operations Director" alert **pre-scored A** on the title. The agent found and read the full job description. Claude saw that the real job is revenue close, billing and rev rec, a finance role and not RevOps. It scored the job **38 → C, Skip** and wrote down why. A title-only filter would have sent me to apply.

## What broke and how I fixed it
**1. The agent claimed sources it hadn't read.** The pipeline showed jobs marked "found" with zero tool calls: the agent never searched or opened a page. Language models try to finish the task, so they may make up an answer that sounds right. **Fix:** a code check. "Found" requires a link to a page the agent actually opened and real text; otherwise the job is scored on title only, capped at 70.

**2. It worked on one job and failed at scale.** The run logs showed every job in a batch hitting the agent's step limit. It kept searching in circles and never returned an answer. **Fix:** a loop that hands the agent one job at a time, plus a code check that stops the run if results and jobs don't line up.

## Design principles
- **AI for judgment, code for rules.** The model decides fit; tiers and routing are set in code.
- **Agents only where the path isn't predictable.** Everything else is a plain workflow.
- **Cheap model on every record, strong model only on qualified ones.** Dedupe runs before any paid step.
- **Trust, but verify.** Code only accepts a source the agent actually opened.
- **A human approves before anything reaches a person.** The digest goes to me only.

## Repo contents
- `A-job-alert-triage.json` – the n8n workflow export (import via n8n → Import from file)
- `architecture.png`, `digest.png` – architecture and a sample digest

**Not included, on purpose:** API keys and credentials (n8n never exports them), my CV text (replaced with a placeholder), email content, and my Google Sheet and Gmail label IDs (replaced with placeholders).

## Run it yourself
1. Import the workflow into n8n.
2. Add your own credentials: Anthropic, Tavily, Gmail and Google Sheets.
3. Replace `<YOUR_GMAIL_LABEL_ID>`, `<YOUR_SHEET_ID>` and the CV placeholder.
4. Edit the scoring criteria in the `Pre-Score` and `Final Score` prompts to match your own target roles.

## How this maps to a GTM team
The same pattern is inbound lead routing: swap job alerts for form fills, my CV for your ICP, the sheet for your CRM and the digest for Slack. A safe pilot: run it in shadow mode for two weeks, compare the AI's tier with SDR outcomes, and turn on routing only above an agreed agreement rate.
