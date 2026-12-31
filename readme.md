# Awesome OAR [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of projects built on OAR (Open Agent Runtime) — one programming interface for all agent harnesses, to control and observe Claude Code, Codex, Pi, Gemini and more.

## Contents

- [Official](#official)
- [Apps and workspaces](#apps-and-workspaces)
- [Agents and bridges](#agents-and-bridges)
- [Plugins and integrations](#plugins-and-integrations)
- [Related lists](#related-lists)

## Official

- [oar](https://github.com/botiverse/oar) ⭐ 942 - Open Agent Runtime: one programming interface for all agent harnesses.
- [oar-rs](https://github.com/botiverse/oar-rs) ⭐ 22 - Rust SDK and `oar` CLI for OAR, no Node.js required.
- [`@botiverse/oar`](https://www.npmjs.com/package/@botiverse/oar) - The library: sessions, events, control, host tools and subagents across every runtime.
- [`@botiverse/oar-cli`](https://www.npmjs.com/package/@botiverse/oar-cli) - The `oar` CLI to install, sign in, check usage and models, and run turns against any runtime.

## Apps and workspaces

- [raft-source](https://github.com/botiverse/raft-source) ⭐ 899 - Source of [Raft](https://raft.build), the workspace for humans and agents, whose daemon runs agent runtimes through OAR.
- [eta](https://github.com/0xfe-project/eta) ⭐ 720 - Open-source workbench for always-on agents on your own machines, with external runtimes through OAR.
- [Kaze](https://github.com/jackwener/Kaze) ⭐ 447 - Calm, quick browser for macOS and Windows with a built-in agent that works in tabs of its own, next to yours.
- [ducter](https://github.com/wey-gu/ducter) ⭐ 137 - Personal AI that runs your coding agents on your own computers or servers, with one adapter for four agents through OAR.
- [tmux-agent-deck](https://github.com/RayzPub/tmux-agent-deck) ⭐ 7 - Web terminal control deck for tmux sessions running Claude Code, Antigravity or Codex (Chinese).
- [Cairn](https://github.com/cairn-workspace/cairn) ⭐ 7 - Personal workspace where one coordinator delegates tasks to coding agents on your Mac, Windows or Linux machines, running them through OAR, with memory and approval gates.
- [Pier](https://github.com/rubycatco/pier-public) ⭐ 4 - Self-hosted workbench for one person and many coding agents, with shared channels, Tasks and Docs and a daemon that runs the agents on your own computers through OAR.
- [SIDERA](https://github.com/Aitejiu/SIDERA) ⭐ 1 - Local workspace for many isolated agent roles that share the AI CLIs already on your Mac or Linux machine, running them through OAR (Chinese).
- [RaftLocal](https://github.com/zach-2077/raft_local) ⭐ 1 - Local single-user macOS desktop workspace for channels, tasks and artifacts with your coding agent CLIs, running them through OAR.
- [raft-lite](https://github.com/khalildai/raft-lite) ⭐ 0 - Local multi-agent workspace in a single Node.js process with SQLite, running the coding agents already on your machine through OAR.
- [oar-tui](https://github.com/jiengup/oar-tui) ⭐ 0 - Terminal interface for running Codex and Antigravity sessions through OAR, with approvals, model switching and session resume.
- [pa-home](https://github.com/rien7/pa-home) ⭐ 0 - Desktop app for personal agents with tasks, reminders and approvals, whose daemon runs Claude Code, Codex and other runtimes through OAR (Chinese interface).
- [Kanso](https://kanso.botiverse.build/) - Disk usage analysis and cleanup for Mac, where fixed rules and a coding agent scan together and only what you confirm is deleted.

## Agents and bridges

- [repo-harness](https://github.com/aimpact-inc/repo-harness) ⭐ 437 - CLI, hooks and skills that let Claude, Codex and Pi turn a GitHub issue into a reviewable pull request.
- [tally](https://github.com/mouriya-s-lab/tally) ⭐ 2 - GitHub issue-to-pull-request workflow with skills, a contract-checking CLI and a daemon that dispatches issues to agents, running Antigravity through OAR (Chinese).
- [rien7/agent](https://github.com/rien7/agent) ⭐ 1 - TypeScript building blocks for long-lived LLM agents, such as inbox, context, tools and memory, with OAR as one of its runtime adapters.
- [agent-bridge](https://github.com/zhoukuncheng/agent-bridge) ⭐ 0 - Self-hosted Slack and Telegram bridge for local coding agents, with OAR as a native runtime adapter.
- [call-cli](https://github.com/Loveacup/call-cli) ⭐ 0 - Delegate work from one coding CLI to others (OMP, Codex, Pi, AGY) locally or over SSH, with an experimental OAR backend.
- [relaydeck](https://github.com/x6nux-oss/relaydeck) ⭐ 0 - Always-on super agent that takes requests from code hosts and chat tools and runs each in its own OAR session (Chinese).
- [loom](https://github.com/sun-rs/loom) ⭐ 0 - Resident daemon per project that organises local agent sessions, with headless ones started through OAR (Chinese).
- [open-autoresearch](https://github.com/wangwu-30/open-autoresearch) ⭐ 0 - Git-native research framework where friends pool their own model quotas, with workers that can run agents through OAR.
- [aichat-plugins](https://github.com/hua0424/aichat-plugins) ⭐ 0 - Host process that connects many bots to a HuLa chat server and runs each one through OAR (Chinese).
- [sandboxed-agent-builder](https://github.com/AkaraChen/sandboxed-agent-builder) - Service that builds Docker images of runnable agents driven by OAR, with build state, logs and retries (Chinese).
- [`@rien7/agent-center-host`](https://www.npmjs.com/package/@rien7/agent-center-host) - Agent host for Agent Center that claims queued turns and answers them through an OAR runtime.

## Plugins and integrations

- [dudu](https://github.com/weiwenhao/dudu) ⭐ 233 - DeepSeek Harness plugin that runs Claude Code, Codex, Pi and more through OAR, managed with an issue board and phone apps (Chinese and English).
- [dsh-agent-team](https://github.com/Contexera/dsh-agent-team) ⭐ 155 - Agent teams for DeepSeek Harness.
- [dsh-orchestration](https://github.com/myth929/dsh-roles) ⭐ 4 - DeepSeek Harness plugin for role-layered subagents, with per-role model and OAR runtime routing.
- [dsh-engine-switch](https://github.com/Goodfun-Studio/dsh-engine-switch) ⭐ 0 - DeepSeek Harness plugin that hands the main session to another agent runtime, such as Pi, through OAR (Chinese).
- [DSH-Subagent-OAR-AGY](https://github.com/jiezhengj/DSH-Subagent-OAR-AGY) - Unofficial DeepSeek Harness plugin that delegates tasks to the local Antigravity CLI with the OAR tool shape.
- [deepseek-ai/deepseek-harness: subagent-oar](https://github.com/deepseek-ai/deepseek-harness/tree/master/packages/experimental/subagent-oar) - Experimental DeepSeek Harness provider that delegates one-shot tasks to Codex and Claude Code through OAR.
- [deepseek-ai/deepseek-harness: tool-subagent-oar](https://github.com/deepseek-ai/deepseek-harness/tree/master/packages/experimental/tool-subagent-oar) - DeepSeek Harness `subagent_oar` tool that picks a configured OAR runtime for each task.

## Related lists

- [awesome-raft-build](https://github.com/raft-builders/awesome-raft-build) ⭐ 15 - Projects for and with Raft, where OAR is built.

## Contributing

Contributions welcome! Read the [contribution guidelines](contributing.md) first.
