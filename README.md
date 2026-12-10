# AI Job Application Assistant

A personal workflow that uses Claude (an AI assistant) plus Google Drive and Google Sheets to turn a job posting into a tailored application in a few minutes, and to keep track of every application in one place.

This is a small, practical project. There is no app to install: the "code" is a set of plain-language instructions that tell the AI exactly how to do the work, plus a spreadsheet with formulas that turn the application log into a dashboard.

> All names, companies, numbers and documents in this repo are made up. The sample candidate is **Alex Example**.

## What it does

You paste a job description. The assistant then:

1. **Assesses the fit** and tells you honestly how well you match.
2. **Builds the documents**: a one-page tailored resume, a short cover letter and a one-page interview prep card.
3. **Logs the application** in a Google Sheets tracker, which feeds a dashboard.

## How the 3-stage workflow works

The assistant works in three stages and **stops after the first two** so a person always stays in control.

| Stage | What happens | Stop? |
|---|---|---|
| 1. Assessment | Checks the tracker for a duplicate application. Reads the candidate's master career file. Scores the job 1 to 5 and against six categories (Consulting, Sales, Light Sales, PM / Delivery, Transformation, Tech). Lists screen-outs, gaps and "stretch skills" (things that can be learned before an interview). Nothing is created yet. | Yes, waits for "go ahead" |
| 2. Documents | Saves a copy of the job posting. Fills a resume template, keeps it to one page and checks it is ATS friendly (single column, standard headings, real bullets). Writes a cover letter in the candidate's own voice and a prep card with likely interview questions. | Yes, waits for "go ahead" |
| 3. Tracking | Adds a row to the tracker, logs the stretch skills to learn, adds any new bullets to the master career file, and saves PDFs. | Done |

The full rules are in [`workflow/instructions.md`](workflow/instructions.md).

### Key ideas

- **One source of truth.** A "master career file" holds every role, bullet, skill and number. The assistant only builds from it, so nothing is invented.
- **Tailor, don't copy.** Experience is mapped to each job's language, not pasted word for word.
- **Stretch skills are tracked.** If a resume mentions a tool the candidate can learn quickly, it is logged with a link to learn it before an interview.
- **Human in the loop.** The assistant never submits or sends anything.
- **Check every write.** After saving anything, the assistant reads it back to confirm it actually worked.

## What the dashboard shows

![Sample job search dashboard](images/dashboard-sample.svg)

*Mock-up built from the fictional sample data. No real applications are shown.*

A variation of the dashboard, laid out like the real Google Sheets version (sample data only, every number is made up):

![Variation of the job search dashboard, sample data only](images/dashboard-sample-variation.png)

The tracker sheet feeds a dashboard tab with:

- Total applications and **applications per day** (overall, and by month for the last 12 months)
- **Callback, interview and offer rates**
- **Rejection rate**, where an application with no reply after 90 days counts as "Aged Out"
- **Average salary** of the roles applied to (uses the candidate's ask when one was given, otherwise the middle of the posted range)
- **Average fit score** and how applications spread across the six categories

Formulas and notes are in [`dashboard/dashboard-notes.md`](dashboard/dashboard-notes.md). Sample data is in [`samples/alex-example/tracker.csv`](samples/alex-example/tracker.csv).

## What's in this repo

```
README.md                         this page
workflow/instructions.md          the full workflow rules given to the AI
dashboard/dashboard-notes.md      tracker columns and dashboard formulas
images/dashboard-sample.svg       picture of the sample dashboard
images/dashboard-sample-variation.png  variation of the dashboard (sample data only)
samples/alex-example/
  job-description.md              a made-up job posting
  resume.md                       tailored one-page resume
  cover-letter.md                 short cover letter
  prep-card.md                    one-page interview prep card
  tracker.csv                     8 sample tracker rows
```

## Tools used

- [Claude](https://claude.ai) (AI assistant) with Google Drive, Docs and Sheets connectors
- Google Docs (resume template, cover letters, prep cards)
- Google Sheets (tracker and dashboard)

## What I learned

- Writing clear, testable instructions for an AI is a lot like writing a process document for a team.
- Small safety rules (stop and ask, read back every change, never overwrite a row) matter more than clever prompts.
- A simple spreadsheet dashboard makes a job search easier to manage and measure.
