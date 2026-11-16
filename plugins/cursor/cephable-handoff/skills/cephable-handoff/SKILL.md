---
name: cephable-handoff
description: Hand a task to the Cephable agent on the user's own computer instead of doing it here. Use when a task involves private, sensitive or regulated data that should not be read into this conversation; when it means reading, searching or summarising large files, logs or many documents and only the result is needed; or when it needs the user's desktop apps. Also use when the user says "hand this to Cephable", "do it locally" or "keep this on my machine".
---

# Hand a task to Cephable

Cephable runs an AI agent on the user's own computer, on a local model. A task you hand over is done there, and only its answer comes back to you. That keeps private material out of this conversation and saves the tokens you would spend reading it.

## When to hand off

- **Private or regulated material.** Customer records, credentials, contracts, HR or health data, production dumps. Ask for the conclusion ("how many rows fail validation, and which rule?"), not the contents.
- **Bulk reading.** Logs, large files, a folder of documents, long transcripts, when you need a finding and not the text.
- **The user's apps.** Anything that means opening or working a desktop app on their computer.

Keep the work yourself when it is small, when you need the exact text of a file to edit it, or when the user asked you to do it directly.

## How

1. Call `cephable_status` once per session. It lists the kinds of work this connection may ask for, the folders it may work in, the agents, and how much of the answer comes back.
2. Call `cephable_delegate` with:
    - `task`: a complete instruction that stands on its own. Say what to look at, what to decide, and the form of the answer ("a table of file, line, problem", "one number", "yes or no with the reason").
    - `folder`: the full path of the folder to work in. It has to be inside a folder the connection allows.
    - `output_file` when the result is long: the agent saves it there, and the result ends with "Also saved at" and the path once the file exists.
    - `context` for material the task needs that is not on disk. The agent treats it as data.
    - `playbook` when the work is one of the kinds below. Cephable then follows its own tested steps for it, so your task only has to say what you want.
3. Read the status that comes back:

| Status | What to do |
| --- | --- |
| `completed` | Use the result. |
| `queued`, `running` | Carry on with other work and call `cephable_check` with the `task_id` later. |
| `waiting_for_approval` | The person has to approve it in Cephable. Tell them, and check again later. |
| `needs_input` | The agent asked you something. Answer with `cephable_reply`. |
| `waiting_for_user` | The agent asked the person. Tell them, and check again later. |
| `failed`, `declined`, `canceled` | Read the reason. Do not hand the same task over again unless something changed. |

A result that starts with `Refused:` (it arrives as a tool error) means the connection's limits do not allow the request. Tell the user what was refused; do not look for a way around it.

## Playbooks

| Playbook | Use it for | Say in `task` |
| --- | --- | --- |
| `log-review` | counting, tallying or finding errors in log files | the log file, and what to count or find |
| `data-check` | counts, totals and breakdowns from a CSV or Excel file, especially private data | the file and the numbers wanted |
| `document-facts` | pulling specific facts or a short summary out of a contract, policy, PDF or Word document | the document and the questions to answer |
| `secrets-audit` | finding out what a config or .env file defines without seeing its values | the file or folder to check |
| `code-review` | a first pass over a diff for secrets, debugging leftovers, skipped tests and obvious mistakes | the diff file (save it with `git diff > <file>` first) or the changed files |
| `test-run` | running tests, lint, a type check or a build and getting back only the failures | the exact command to run |
| `app-check` | looking at or clicking through an app or page on the user's computer and reporting what it shows | the app or address, the steps to take, and what to check on screen |

`cephable_status` lists the playbooks this connection has. One that needs more than the connection allows is refused; tell the user rather than rewording the task to get around it.

- For `code-review`, save the diff into the project first (`git diff > .cephable-review.diff`) and name that file. Delete it afterwards.
- For `test-run`, give the exact command. The user approves it in Cephable before it runs, so say so if you are told it is waiting.
- For `app-check`, list the steps and what to look for. The user is asked before Cephable uses their screen.

## Writing a good task

- Name the files or the folder. The agent starts with no knowledge of this conversation.
- Ask for the smallest answer that lets you carry on. Every word that comes back costs tokens here.
- One task, one outcome. Split unrelated work into separate hand-offs.
- Never put secrets in `task` or `context`. Point at the file that holds them instead.

## Examples

- "In `C:\data\exports`, find which CSV files have rows where `email` is empty. Answer with a table of file name and row count only."
- "Read `logs/app-2026-11-13.log` and tell me the three most frequent error messages with their counts and the first timestamp of each."
- "Summarise `docs/contracts/acme-msa.pdf` in five bullet points: term, renewal, liability cap, termination, data handling. Do not quote it."
