# AgentOS development guide

## Overview

Follow a request from the [workspace](https://github.com/Ash1971-sys/AgenticOS-Google-DEVPOST-fulyy-connected/tree/main/frontend) to the [workflow engine](https://github.com/Ash1971-sys/AgenticOS-Google-DEVPOST-fulyy-connected/tree/main/backend). This guide points to the connected AgentOS application so you can trace how a task becomes a plan, tool calls and a result.

## Tech stack

Next.js and TypeScript for the workspace, Python and FastAPI for the API, SQLite for local storage, Gemini for planning and MCP for tools.

## Quick start

Use Python 3, Node.js, npm and a Bash shell. Clone the application in a new directory.

```bash
git clone https://github.com/Ash1971-sys/AgenticOS-Google-DEVPOST-fulyy-connected.git agentos
cd agentos
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m playwright install chromium
cp .env.example .env
```

Set `GEMINI_API_KEY` in the local `.env` file. Keep it out of Git. Start the API with `python main.py`. In a second terminal, from the cloned application root, run

```bash
cd frontend
npm install
npm run dev
```

## Preview

Open the [local workspace](http://localhost:3000) with the API running on port 8000. Follow the action timeline from the first planned task to its result.

<!-- Add a screenshot of a sample timeline with private inputs and credentials removed. -->
