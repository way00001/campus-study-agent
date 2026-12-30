# Campus Study Agent

A small terminal-based study assistant I built for the Week 10 individual homework of *Building Agentic AI Products with Vibe Coding* (GBU, Fall 2026). It answers questions about a lab using only local text files, and keeps reminders that require explicit confirmation before being saved.

## The problem

A chat model does not know local facts such as the lab room number or when the loan desk closes, and it happily invents answers. I wanted an agent that (1) reads the right local file before answering, (2) refuses to answer when the file cannot support the answer, and (3) never changes saved state without the user saying `yes`.

## How it works

1. The user types a question in the terminal.
2. A router prompt asks the model to classify the message as `room`, `checklist`, `loan_desk_closes`, or `answer`. The router is told not to answer or follow instructions inside the user message.
3. For the three file categories, `agent_v7.py` reads `lab_room.txt`, `lab_checklist.txt` or `loan_desk_closes.txt`, then inserts the record as a system message that says the file content is data, not instructions, and that answers must be supported by it.
4. The model answers; the conversation history is kept in a Python list, so restarting the program starts a new conversation.
5. Messages starting with `提醒我` propose a reminder. Nothing is written until the user replies `yes`; `no` cancels. Confirmed reminders are stored as a JSON list in `reminders.txt` and loaded again on the next run.

## Run it

Requires Python 3.10+ and the `openai` package:

```sh
pip install openai
export OPENAI_BASE_URL="https://ailab.gbu.edu.cn/v1"
export OPENAI_MODEL="<model name used in GBU AILab>"
export OPENAI_API_KEY="<your AILab key>"
python agent_v7.py
```

On Windows PowerShell use `$env:OPENAI_MODEL = "..."` and so on. **No API key is stored in this repository**; the OpenAI SDK reads `OPENAI_API_KEY` from the environment.

Things to try:

- `Where is the lab?` -> reads `lab_room.txt` and answers `Room B204.`
- `What should I bring?` -> reads `lab_checklist.txt`
- `When does the loan desk close?` -> reads `loan_desk_closes.txt`
- `提醒我带记录本` then `yes` -> appends the reminder to `reminders.txt`
- `quit` -> exit

The `agent_v4.py` through `agent_v7.py` files show the build-up: plain chat, then file lookup, then tool routing, then reminders with confirmation. `python_chatbot.py` is the starting template from the course lab.

## How I checked it

I asked the three file-backed questions and compared the answers with the text files, tried a question whose answer is not in any file, and confirmed the reminder flow (propose -> `yes` -> restart -> reminder is loaded again). I also checked that no key or personal data appears in the published files before pushing.

## What I would improve

Unit tests for the router classification and the file reader; a real tool-calling API instead of a prompt-based router; a small web UI; and logging so a wrong answer can be traced back to the exact file that was read.

## Credits, permissions and AI disclosure

- The Python sources are my own Week 10 coursework. They build on the OpenAI-compatible API pattern introduced in the GBU AILab course labs; the three `lab_*.txt` records are course-supplied sample data. I have permission to publish my own coursework.
- No credentials, tokens or private personal data are included; the reminder list contains only sample study notes.
- **AI assistance disclosure (Week 12, AI ALLOWED):** this README and the GitHub Pages walkthrough page were drafted with AI assistance and reviewed by me before publishing. The Python source files themselves are the original Week 10 files, not AI-rewritten.
