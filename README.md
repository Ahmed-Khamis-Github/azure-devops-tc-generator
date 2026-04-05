# Azure DevOps TC Generator

AI-powered test case generator for Azure DevOps — from user story to complete test cases in minutes.

---

## The Problem

Writing test cases manually takes up to **4 hours per user story**. Read the story, write scenarios, review them, then enter every single step in Azure DevOps by hand.

This tool does all of that in under 15 minutes.

---

## What It Does

- Reads your user story directly from ADO (title, description, acceptance criteria)
- Generates complete test cases with steps using AI
- Scores coverage against your acceptance criteria
- Lets you review and edit everything before pushing
- Pushes directly to ADO — linked to the story, placed in the correct test suite

---

## Requirements

- Azure DevOps account with a Personal Access Token
- GitHub account with a Personal Access Token (free tier is enough)
- Any modern browser

---

## How to Use

1. Download `tc_generator.html` and open it in your browser
2. Paste your ADO token and GitHub token
3. Enter your Organization URL, Project Name, Story ID, Plan ID, Suite ID
4. Click **Generate**
5. Review and edit the test cases
6. Click **Push to ADO**

> **Finding your IDs:** Look at your test plan URL
> `https://dev.azure.com/my-org/My-Project/_testPlans/define?planId=42&suiteId=7`
> - Org URL → `https://dev.azure.com/my-org`
> - Project → `My-Project`
> - Plan ID → `42` · Suite ID → `7`

---

## Features

| Feature | Description |
|---|---|
| Preview before push | Edit any TC card before anything goes to ADO |
| Quality scorecard | AC coverage score + gap list |
| Combine TCs | Merge selected TCs into one with AI |
| Regenerate | Rewrite a single TC based on its story context |
| UI Screenshots | Attach screenshots — AI names exact UI elements |
| Templates | Save and reuse prompt templates |
| History | Track every push with scores and ADO IDs |
| Export CSV | Download all test cases as CSV |

---

## Tokens Setup

**ADO Token** — go to ADO → User Settings → Personal Access Tokens
- Scopes needed: `Work Items (Read & Write)` + `Test Management (Read & Write)`

**GitHub Token** — go to [github.com/settings/tokens](https://github.com/settings/tokens)
- Generate a classic token — no special scopes needed
- Free tier: 150 requests/day on GPT-4o Mini

---

## Built By

**Ahmed Khamis** — QA Engineer
[linkedin.com/in/ahmed-ali-khamis](https://www.linkedin.com/in/ahmed-ali-khamis/)

---

## License

MIT — free to use and share.
