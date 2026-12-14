# AI Job Application Assistant

Team project (5 members), IIM Visakhapatnam. A human-in-the-loop agent that shortlists jobs, tailors resume content, drafts follow-ups and tracks applications. **Test mode only: all data is synthetic and email goes to a test inbox.**

**Interactive demo** (sample data, simulated backend, no AI calls): https://claude.ai/artifact/PhfZpHt8ZrbsrG11fFyyGw

## How it works
| Who | Does what |
|---|---|
| Rules | Fit score (required skills 50, preferred 25, experience 15, location 10), threshold 65, top 5, dedupe, daily cap, fixed recipient |
| LLM (`openai/gpt-oss-120b` on Groq) | Drafts resume summary, bullets and follow-up emails |
| Code checks | Block numbers, skills and terms not supported by the resume |
| Human | Approves or rejects every application and follow-up |

Built with n8n, Groq, JavaScript and HTML.

## Repository
- `app/` web front end
- `workflows/` two n8n workflows: the form version and the web API used by the app
- `data/` synthetic job workbook and seed tracker rows
- `docs/` use case canvas and test results

## Setup
1. In n8n, import both files in `workflows/`.
2. Create a Data Table named `job_tracker` with columns: Run_ID, Job_ID, Company_Name, Job_Title, Resume_ID, Fit_Score (number), Status, Decision_Reason, Approver, Sent_Date, Message_ID, Follow_Up_Count (number), Last_Follow_Up_Date, Review_Minutes (number), Notes, Run_Date, Mode, Duration_Sec (number), Audit_JSON. Import `data/tracker.csv`.
3. Select `job_tracker` in every Data Table node.
4. Add a Groq API credential to the LLM nodes and an SMTP credential to the email node.
5. Replace `team-test-inbox@example.com` (form workflow) and `TEST_INBOX@example.com` (web API) with your test inbox, in both the email node and the code nodes.

**Web app:** activate the web API workflow, open the HTML file, upload `data/Synthetic_Job_Openings.xlsx` and set the run date to **5 Dec 2026**, the date the test data is built around.

**Form version:** run the form workflow, open its test URL and upload the same workbook.

Run locally only. The webhook has no authentication, so do not expose it publicly.

## Testing
Build-time tests on 5 Dec 2026: 12 pass, 3 partly, 2 not run. They were run by the builder, not an independent validator. Details are in `docs/`. The daily send cap was 5 in those tests and is 10 in this version.

## Known limits
- The claim check is lexical, so mild exaggeration or synonym swaps can pass. Human review is the final control.
- The daily follow-up schedule was not tested. It uses a fixed test date; set `RUN_DATE_OVERRIDE` to `''` to use today.
- No automatic applying and no contact with real employers.

## Data note
Some company names are real so the data looks realistic. Every job listing, resume and tracker row is invented.
