# Context Handoff: Building My Own Open-Source Coding Agent (like Claude Code)

> **How to use this file:** Attach or paste this into a new chat and say: "This is the full context from a previous conversation. Continue helping me build my own open-source coding agent from where we left off."

---

## About me and my goal

- **Name:** Neil, works at Kemjet.
- **Machine:** Windows laptop. Main repo: `C:\KEMJET\Repo\Nagaland-ilp-frontend` (a frontend project).
- **Goal:** Build my **own** coding agent / tool like Claude Code that:
    - handles my daily tasks and heavy coding,
    - is **fully owned by me** and open source, with no dependency on Claude Code or paid APIs,
    - runs on **local, open-weight models** (I may buy a GPU later, but want to start small now).
- I also want to learn **professional inference engineering** along the way.

---

# FULL CONVERSATION

---

## Question 1

> **Me:** how can we make our own claude code

### Answer 1

A tool like Claude Code is mostly one simple loop. The model gets a task and a set of tools. It asks to call a tool, your code runs it and sends back the result, and this repeats until the model stops asking for tools. The hard parts are the tools, the context management and the safety rails around that loop.

You can build one at three levels of effort:

**1. Use the Claude Agent SDK (fastest, recommended)**

This is the same agent harness that Claude Code runs on, offered as a library. It already includes file read, write and edit, bash, search, subagents, MCP support, permissions and context compaction. You write your own interface, prompts and custom tools on top.

```bash
pip install claude-agent-sdk        # or: npm install @anthropic-ai/claude-agent-sdk
```

```python
import asyncio
from claude_agent_sdk import query, ClaudeAgentOptions

async def main():
    options = ClaudeAgentOptions(
        system_prompt="You are Kemjet's coding agent. Follow our React conventions.",
        allowed_tools=["Read", "Edit", "Write", "Bash", "Grep", "Glob"],
        cwd="C:/KEMJET/Repo/Nagaland-ilp-frontend",
    )
    async for msg in query(prompt="Add form validation to the ILP application page", options=options):
        print(msg)

asyncio.run(main())
```

**2. Build from scratch with the Messages API (most control, most work)**

You write the loop and the tools yourself:

```python
import anthropic, subprocess
client = anthropic.Anthropic()

tools = [{
    "name": "bash",
    "description": "Run a shell command",
    "input_schema": {"type": "object", "properties": {"cmd": {"type": "string"}}, "required": ["cmd"]},
}]
messages = [{"role": "user", "content": "Find and fix failing tests"}]

while True:
    resp = client.messages.create(model="claude-opus-5-5", max_tokens=4096, tools=tools, messages=messages)
    messages.append({"role": "assistant", "content": resp.content})
    if resp.stop_reason != "tool_use":
        break
    results = []
    for block in resp.content:
        if block.type == "tool_use":
            out = subprocess.run(block.input["cmd"], shell=True, capture_output=True, text=True)
            results.append({"type": "tool_result", "tool_use_id": block.id, "content": (out.stdout + out.stderr)[-10000:]})
    messages.append({"role": "user", "content": results})
```

After that, you'd add:

- **Better tools:** read file, search-and-replace edit, grep/glob and a todo list.
- **Permission prompts:** ask before running risky commands.
- **Context handling:** truncate long outputs and summarize old turns.
- **A project instructions file,** like CLAUDE.md.
- **A terminal or web interface.**

**3. Customize Claude Code instead of rebuilding it**

If what you want is "Claude Code, but tuned for Kemjet," you may not need to build anything. You can set it up with:

- **A CLAUDE.md file** with your coding conventions.
- **Custom slash commands and skills** for repeated workflows.
- **MCP servers** to reach your internal APIs and databases.
- **Hooks** to run linting or tests automatically.
- **Subagents** for specialized jobs like review or testing.

**Rough guide:** use option 3 for an internal dev assistant, option 1 for a product or internal platform with its own interface, and option 2 if you need full control or want to learn how it works.

---

## Question 2

> **Me:** is this claude-agent-sdk is free it dose not charge any thing ? is it open source

### Answer 2

The SDK itself is free to download, but using it isn't. It's also only partly open source.

**Cost**

- Installing the SDK costs nothing.
- Every task it runs calls the Claude API, which charges per token: the text sent to the model and the text it sends back. You need an API key from the Claude Console (console.anthropic.com), and the charges go on that account. You can also run it through Amazon Bedrock or Google Vertex AI, which bill you instead.
- Coding agents use a lot of tokens, because they keep re-sending files, command output and the conversation so far. A single task can cost anywhere from a few cents to a few dollars, depending on the model and how big the task is. Smaller models like Haiku or Sonnet cost much less than Opus.
- A Claude Pro or Max subscription doesn't cover an app you build with the SDK. Anthropic's guidance has been that products built on it should use API keys, not a claude.ai login.

**Open source?**

- The SDK code that you call from your program (the Python and TypeScript packages) is on GitHub under the MIT license, so you can read and modify it.
- That code runs Claude Code underneath, and Claude Code is proprietary. It's covered by Anthropic's commercial terms, not an open-source license.
- The Claude models are closed and can only be reached through the paid API.

**If you want it fully open source:** projects like Aider, OpenHands, Cline and OpenCode are open-source coding agents. They still need a model, and you can point them at the Claude API or at open-weight models you host yourself. With self-hosted models you pay no per-token fees, only for your own GPUs or servers.

_(Note: web search was disabled for my organization, so this came from model knowledge up to mid-2026. Confirm current rates on Anthropic's pricing page and the license in the `anthropics/claude-agent-sdk-python` repo.)_

---

## Question 3 (the chosen direction)

> **Me:** how can i make my own claude code like agents or tool for free, i mean i dont want to depend on claude code anymore if i need to buy graphics card then i will buy later but first i want to start build some thing small but like claude code to do my daily task and heavy coding but it should be owned by me, give me the opensource way of building a professional inference engineering tool

### Answer 3

You can own the whole stack. A coding agent like Claude Code has three layers, and each one has a good open-source option:

```
┌─────────────────────────────┐
│  Agent harness (your code)  │  loop + tools: read/edit files, bash, grep, git
├─────────────────────────────┤
│  Inference server           │  Ollama / llama.cpp → later vLLM / SGLang
├─────────────────────────────┤
│  Open-weight model          │  Qwen-Coder, DeepSeek, GLM, Devstral, gpt-oss…
└─────────────────────────────┘
```

The server exposes an OpenAI-compatible API, so your harness works with any model. You can swap models or hardware later without rewriting anything.

### Phase 1: Start today with no GPU

1. **Install Ollama.** It has a native Windows installer and runs on CPU, just slowly.
2. **Pull a small coding model,** for example `ollama pull qwen2.5-coder:7b`. On a CPU-only laptop, 7B is about the limit. It's fine for small edits and scripts, but weak at long multi-file work.
3. **Write your own agent loop.** It's about 60 lines of Python (requires `pip install openai`):

```python
from openai import OpenAI
import subprocess, json, pathlib

client = OpenAI(base_url="http://localhost:11434/v1", api_key="ollama")
MODEL = "qwen2.5-coder:7b"

def run_bash(cmd):
    r = subprocess.run(cmd, shell=True, capture_output=True, text=True, timeout=120)
    return (r.stdout + r.stderr)[-8000:]

def read_file(path):
    return pathlib.Path(path).read_text(encoding="utf-8")[:20000]

def edit_file(path, old, new):
    p = pathlib.Path(path)
    text = p.read_text(encoding="utf-8")
    if text.count(old) != 1:
        return "ERROR: old text must match exactly once"
    p.write_text(text.replace(old, new), encoding="utf-8")
    return "ok"

TOOLS = {"run_bash": run_bash, "read_file": read_file, "edit_file": edit_file}
schemas = [
    {"type": "function", "function": {"name": "run_bash", "description": "Run a shell command",
     "parameters": {"type": "object", "properties": {"cmd": {"type": "string"}}, "required": ["cmd"]}}},
    {"type": "function", "function": {"name": "read_file", "description": "Read a file",
     "parameters": {"type": "object", "properties": {"path": {"type": "string"}}, "required": ["path"]}}},
    {"type": "function", "function": {"name": "edit_file", "description": "Replace exact text in a file",
     "parameters": {"type": "object", "properties": {"path": {"type": "string"}, "old": {"type": "string"},
     "new": {"type": "string"}}, "required": ["path", "old", "new"]}}},
]

messages = [{"role": "system", "content": "You are a coding agent. Use tools to inspect before editing."},
            {"role": "user", "content": input("task> ")}]

while True:
    msg = client.chat.completions.create(model=MODEL, messages=messages, tools=schemas).choices[0].message
    messages.append(msg)
    if not msg.tool_calls:
        print(msg.content); break
    for call in msg.tool_calls:
        args = json.loads(call.function.arguments)
        if call.function.name == "run_bash" and input(f"run `{args['cmd']}`? [y/N] ") != "y":
            out = "user denied"
        else:
            out = TOOLS[call.function.name](**args)
        messages.append({"role": "tool", "tool_call_id": call.id, "content": out})
```

The `input(...)` check before `run_bash` is your permission system: it asks before any command runs.

### Phase 2: Make it professional (still no GPU needed)

Add these one at a time, in this order:

1. **Better tools:** glob/grep search, a directory tree, `git diff`, and running tests.
2. **Project memory:** load an `AGENT.md` file of project rules into the system prompt, like CLAUDE.md.
3. **Context management:** cut down long tool output, and summarize old turns once the conversation gets close to the model's context limit.
4. **Todo / plan tool:** the model writes a checklist and works through it. This helps small models a lot.
5. **Sandboxing:** run commands in Docker or WSL so a bad command can't damage your machine.
6. **Interface:** a terminal UI first (Textual or Rich in Python, Ink in Node), then a VS Code extension later if you want.
7. **MCP support:** lets your agent use the same tool servers the ecosystem already has.

Before you build each piece, read how existing open-source agents did it: **OpenCode**, **Aider** (its edit formats and repo map are excellent), **OpenHands**, **Cline**. You can also fork one instead of starting from zero. That's fully legitimate, as long as you check each project's license.

### Phase 3: Buy a GPU and do real inference engineering

|VRAM|Example cards|What it runs well|
|---|---|---|
|12–16 GB|RTX 3060 12GB, 4060 Ti / 5060 Ti 16GB|7–14B coding models, quantized|
|24 GB|Used RTX 3090, 4090|~30B models, including MoE coding models (the sweet spot)|
|48 GB+|2× 3090, or a Mac with 64–128 GB unified memory|70B-class models, larger MoE|

A used RTX 3090 is the best value for a serious home setup. On VRAM vs. speed, VRAM matters more.

The "inference engineering" skills to learn on that hardware:

- **Serving:** move from Ollama to **vLLM** or **SGLang**, which are much faster when several requests run at once.
- **Quantization:** GGUF (llama.cpp), AWQ/GPTQ and FP8. These trade a little quality for fitting bigger models in less memory.
- **Speed techniques:** prefix caching (big win for agents, since they re-send the same context every turn), speculative decoding, and tuning the context length.
- **Gateway:** **LiteLLM** in front of your models, so you can route easy tasks to a small model and hard ones to a big one.
- **Observability and evals:** **Langfuse** or Phoenix to trace each agent run, plus your own benchmark of 20–50 real tasks from your repos to measure whether a change actually helps.

### Honest expectations

- Open models have improved fast, but for heavy multi-file coding they generally still trail top closed models. A 7B model on CPU will feel far behind Claude Code. A good ~30B coding model on a 24 GB GPU is useful for daily work.
- "Free" means no per-token fees. You still pay for hardware and electricity.
- The harness you build is the part you truly own, and it carries over to every future model. Build it model-agnostic from day one.
- Web search was off, so the newest open model versions weren't checked. Before picking one, look at current coding leaderboards (Aider's polyglot benchmark, SWE-bench) and the Ollama model library.

---

## Question 4

> **Me:** can you give me a document add all this conversation as a context so that i can use it and continue in another chat

### Answer 4

This document.

---

# WHERE WE LEFT OFF / NEXT STEPS

- **Chosen direction:** the fully open-source, self-owned path (Answer 3), not the Claude Agent SDK.
- **Pending offer:** scaffold a proper starter project (agent loop, tools, permission prompts, AGENT.md support) in a new folder on my laptop, runnable with Ollama today.
- **Immediate next steps:**
    1. Install Ollama and pull `qwen2.5-coder:7b`.
    2. Run the starter loop from Answer 3 on a small test folder.
    3. Turn it into a proper project structure, then work through Phase 2 one item at a time.
    4. Decide on a GPU later (used RTX 3090 / 24 GB is the recommended target).