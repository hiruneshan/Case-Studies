# AI Code Reviewer - Multi-Agent CLI

A command-line tool that reviews staged Git changes, or a single file, with three AI agents and saves an HTML report.

> School project (Seneca, AIP444). The code is private because it is coursework. This page covers the design and the results.

---

## What It Does

1. Reads the staged Git diff or a file
2. Sends it to two reviewers at the same time, one for security and one for maintainability
3. Sends both sets of findings to a judge, which removes duplicates and wrong claims
4. Saves an HTML report sorted by severity, and prints token use and cost

---

## Architecture

```mermaid
flowchart TD
    A[Staged Git diff or file] --> B[Security reviewer<br/>read files, search code]
    A --> C[Maintainability reviewer<br/>read files]
    B -->|JSON findings| D[Judge<br/>read files]
    C -->|JSON findings| D
    A --> D
    D --> E[HTML report]
```

---

## Key Design Decisions

### Two reviewers with separate jobs

Each is told to ignore the other's area. They run at the same time using `asyncio`.

### A judge checks the reviewers

It is told to compare each finding with the original code, merge duplicates, fix wrong severities, settle disagreements and drop weak claims. It is also told not to add findings of its own. The reviewers use Claude Haiku and the judge uses Gemini Flash.

### Each agent has its own tools

| Agent | Read files | Search codebase |
|---|---|---|
| Security | Yes | Yes |
| Maintainability | Yes | No |
| Judge | Yes | No |

Code checks this list before running any tool.

### Findings follow a fixed format

Reviewers must return JSON with the file, line, severity, category and issue.

### API failures and long inputs are handled

Calls that hit rate limits, timeouts or server errors are tried up to 5 times with increasing waits. Each agent gets 8 turns, and the last one must be its final answer. Long inputs and tool results are cut to a set size.

---

## Results

- **On a deliberately bad test file:** one run caught two SQL injections, an unsafe `eval()`, a hardcoded API key and password, and a missing import
- **It still makes mistakes:** the same report called an import unused when it was used, and miscounted its own total
- **On its own code:** it found that its file reader was not limited to the project folder, so a malicious diff could trick it into reading secrets

---

## Limits

- File access is not yet limited to the project folder, so it should only be run on trusted code
- Accuracy has not been measured on a larger set of known bugs
- The judge writes the HTML itself, so the report layout changes between runs
- Very large diffs are cut off at 60,000 characters

---

## Tech Stack

`Python` · `asyncio` · `OpenAI SDK` · `OpenRouter` · `Git` · `ripgrep`
