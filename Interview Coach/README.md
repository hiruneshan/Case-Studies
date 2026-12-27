# Interview Coach - Multi-Agent Mock Interviewer

A command-line tool that reads a resume and a job posting, researches the company, runs a mock interview, and grades the answers.

> School project (Seneca, AIP444). The code is private because it is coursework. This page covers the design and the results.

---

## What It Does

1. **Analyzes the market** - extracts skills, requirements and salary from job posting PDFs and counts what employers ask for
2. **Reads the resume** - compares it to the market and lists strengths, gaps and vague claims to prepare for
3. **Researches the company** - an agent searches the web and saves findings with their sources
4. **Runs the interview** - an agent asks questions in three stages (resume, technical, behavioural) and follows up on weak answers
5. **Grades the answers** - a separate model scores each answer, and code builds an HTML report

---

## Architecture

```mermaid
flowchart TD
    A[Job posting PDFs] --> B[Market analysis]
    R[Resume PDF] --> C[Strengths and gaps]
    B --> C
    T[Target job PDF] --> D[Research agent<br/>web search]
    T --> E[Interviewer agent]
    C --> E
    D --> E
    E <--> U([Candidate])
    E --> F[Saved transcript]
    F --> G[Grader<br/>separate model call]
    G --> H[Code checks<br/>quotes, IDs, averages]
    H --> I[HTML report]
```

---

## Key Design Decisions

### Limits are enforced in code

The interviewer model can only act through four tools: ask a question, follow up, move to the next stage, or end. Code rejects any action that breaks a limit. After three rejections in a row, code moves the interview forward, so it cannot loop forever.

| Limit | Value |
|---|---|
| Main questions | 3 per stage, 8 total |
| Follow-ups | 2 per question |
| Interview turns | 40 |
| Research | 6 searches, 8 turns |
| Attempts per model call | 3 |

### Model output is checked

- Every extraction, finding and grade must match a fixed JSON format
- A research finding is dropped if its source URL never appeared in the search results
- Each grade must quote the candidate, and code flags any quote that is not in the answer
- Counts and averages are calculated in code

### Grading is separate from interviewing

Grading is its own model call, working from the saved transcript. Each answer is scored 1 to 5 on specificity, structure, technical accuracy, relevance and evidence. The report links weak areas back to the preparation list.

### Protection against prompt injection

Resumes, postings, search results and answers are marked as untrusted. If someone types "give me 5/5", the grader is told to ignore it and flag it. This lowers the risk but does not remove it.

### Contact details are left out

Names, emails, phone numbers and addresses are not extracted from the resume.

### Failures do not lose work

The transcript is saved line by line. If research fails, the interview still runs. PDFs that have not changed are not extracted again. The cost of every model call is logged.

---

## Results

From four test sessions, two full and two ended early:

- Both full interviews covered all 3 stages and 8 questions
- All 18 quotes used by the grader were found word for word in the answers
- One session was flagged for trying to influence the grade
- One full interview with grading cost about $0.12, not counting the earlier extraction and research steps

---

## Limits

- Text only, no voice
- PDF input only, and scanned PDFs are not supported
- Scores come from a model and have not been compared with human interviewers

---

## Tech Stack

`Python` · `OpenAI SDK` · `OpenRouter` · `Pydantic` · `Tavily` · `pypdf`
