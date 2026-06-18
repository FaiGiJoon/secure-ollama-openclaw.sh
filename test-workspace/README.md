# Agentic Tools Guide: Claude Code, Codex, and Hermes Agent

This workspace is set up to explore the combined power of three advanced AI agentic tools.

## 1. Claude Code
**Command:** `claude`
Claude Code is Anthropic's autonomous coding agent CLI. It can read your codebase, write features, fix bugs, and manage git workflows.

- **Usage:** Run `claude` in your project directory.
- **Role:** High-level coding specialist and architectural reviewer.

## 2. OpenAI Codex
**Command:** `codex`
Codex is OpenAI's coding agent that runs locally. It's excellent for rapid prototyping and one-shot execution tasks.

- **Usage:** `codex exec 'Your prompt here'`
- **Role:** Quick execution and prototyping tool.

## 3. Hermes Agent
**Command:** `hermes`
Hermes is an orchestration layer from Nous Research. It provides persistent memory, tool-use capabilities, and can coordinate other agents.

- **Usage:** Run `hermes` to start a session.
- **Role:** The central coordinator and memory layer for your agentic workflows.

---

## How to use them together
1. **Orchestrate with Hermes:** Use Hermes to manage your task list and remember context across long sessions.
2. **Delegate Coding to Claude:** When a complex feature needs building, ask Hermes to invoke Claude Code.
3. **Execute Small Tasks with Codex:** Use Codex for quick, one-off file edits or script generation.

## Multi-Agent Team Setup
You can configure Hermes to use Claude Code and Codex as "skills" or "sub-agents".
- Use `hermes skill add autonomous-ai-agents/claude-code`
- Use `hermes skill add autonomous-ai-agents/codex`

This allows Hermes to automatically delegate coding tasks to the most appropriate tool.
