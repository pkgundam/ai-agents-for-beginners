# AI Agents for Beginners: the code

Code for my free YouTube course **AI Agents for Beginners**. In the course we build an AI assistant for a clinic, step by step, in Python. First comes a theory video for each idea, then a code video where I write it.

- Course trailer: https://www.youtube.com/watch?v=IXmZAJOgu-Y
- Full playlist: https://www.youtube.com/playlist?list=PLQFjNiH6hzC0
- The clinic assistant that the later videos build lives in its own repos: [clinic-assistant](https://github.com/pkgundam/clinic-assistant) and [clinic-ui](https://github.com/pkgundam/clinic-ui).

## How the branches work

Every code video has its own branch, named after the lesson. Each branch contains the whole project as it stands at the end of that video, so you can check out a branch and compare it with the one before. The default branch is `00-setup`. Start from this table.

| Branch | Topic | Video |
|---|---|---|
| `00-setup` | Project setup: uv, Python 3.12, a `.env` file, a first check | [00 Code: Project Setup](https://www.youtube.com/watch?v=fQrvNmLa9nY) |
| `01-claude-code` | Using Claude Code | [01 Code: Claude Code](https://www.youtube.com/watch?v=z5ylOGAbBBY) |
| `02-what-is-an-llm` | First LLM call | [02 Code: First LLM Call](https://www.youtube.com/watch?v=_VMBaZt1e7A) |
| `03-structured-output` | Structured output | [03 Code: Structured Output](https://www.youtube.com/watch?v=d6zJ4OKUyfo) |
| `04-tool-calling` | Tool calling | [04 Code: Tool Calling](https://www.youtube.com/watch?v=BkBMao27i10) |
| `05-short-term-memory` | Short-term memory | [05 Code: Short-Term Memory](https://www.youtube.com/watch?v=IlHR_yUpVuA) |
| `06-long-term-memory` | Long-term memory | [06 Code: Long-Term Memory](https://www.youtube.com/watch?v=pLvnkaXGX1A) |
| `07-basic-prompting` | Basic prompting | [07 Code: Basic Prompting](https://www.youtube.com/watch?v=DnMn6W_kfoY) |
| `08-workflow-prompting` | Workflow prompting | [08 Code: Workflow Prompting](https://www.youtube.com/watch?v=g5RhQf7TAf8) |
| `09-ai-agent` | The agent loop, no framework | [09 Code: AI Agent](https://www.youtube.com/watch?v=NgZBNTvCEaU) |
| `12-lc-plain-llm-call` | LangChain: plain LLM call | [12 Code: LangChain First LLM Call](https://www.youtube.com/watch?v=Z3QvBq_HLLc) |
| `13-lc-structured-output` | LangChain: structured output | [13 Code: LangChain Structured Output](https://www.youtube.com/watch?v=gmPWi4dZ-AU) |
| `14-lc-tools` | LangChain: tools | [14 Code: LangChain Tools](https://www.youtube.com/watch?v=2Cb02oTse6U) |
| `15-lc-middleware` | LangChain: middleware | [15 Code: LangChain Middleware](https://www.youtube.com/watch?v=QAYD88cx5f8) |
| `16-lc-short-term-memory` | LangChain: short-term memory | [16 Code: LangChain Short-Term Memory](https://www.youtube.com/watch?v=nYsUcDQomaI) |
| `17-lc-long-term-memory` | LangChain: long-term memory | [17 Code: LangChain Long-Term Memory](https://www.youtube.com/watch?v=wRIGftfthkE) |
| `19-lc-cricket-agent` | LangChain: a full agent (cricket ground booking) | [19 Code: LangChain Cricket Agent](https://www.youtube.com/watch?v=VIKaXoj8pA4) |
| `19.1-lc-human-in-the-loop` | LangChain: human in the loop | [19.1 Code: LangChain Human in the Loop](https://www.youtube.com/watch?v=9oYUt8M1WfY) |

There is no branch for lessons 10, 11, 18 and 20. They are theory or recap only, or have no code of their own in this repo.

The clinic-assistant lessons (21 onward) have their own repo: [clinic-assistant](https://github.com/pkgundam/clinic-assistant).

## Run it

You need [uv](https://docs.astral.sh/uv/) and Python 3.12 or newer (`pyproject.toml` says `>=3.12`) and an OpenAI API key.

```bash
git clone https://github.com/pkgundam/ai-agents-for-beginners.git
cd ai-agents-for-beginners
git checkout 00-setup            # or any branch from the table
uv sync
cp .env.example .env             # then put your own keys in .env
uv run check_setup.py            # on 00-setup: checks Python, the openai package and the key
```

- `.env` is in `.gitignore`. Never commit your keys. `.env.example` lists the variable names: `OPENAI_API_KEY`, and from the LangChain branches also `DEEPSEEK_API_KEY`.
- On the other branches the lesson's file sits in the project root, for example `uv run 02_first_call.py` on `02-what-is-an-llm`. The file names are in the branch.

## Stack

Python 3.12, uv, the OpenAI SDK, LangChain (`langchain`, `langchain-openai`, `langchain-deepseek`).

## About

By Phani Gundamraj. The code is written for beginners: plain functions and short names.
