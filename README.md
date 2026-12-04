### Hi, I'm Igor Gazzola

I build software with AI coding agents (Claude Code and Codex) and the tooling that keeps them
honest: a hook that won't let an agent say "done" until its checks have run, a guard that asks
before any data leaves the machine, and a second model that reviews the first one's UI work.

**Start here → [agent-harness](https://github.com/gazzolaig-dev/agent-harness).** These are the hooks,
loops and limits I run every day with up to six agent sessions in parallel. Each part follows
problem → approach → numbers from its own logs, and it has 37 tests.

**Also building (private for now)**
- **Alinha**: an Android calisthenics form trainer with 111 authored 3D motion clips and
  progression steps.
- **Lyra**: a voice assistant that runs locally on one RTX 4080. Self-hosted TTS starts on demand
  so the GPU is free otherwise; about 2.5 s to first audio.

**How I work.** Every build starts with written, runnable acceptance gates. Agents build, I
check and decide. Everything I publish is AI-assisted, and I'll say so.
