# JB³ SuperAgents — Demo Configuration Library

**Sample agent identities and configuration files for the JB³ SuperAgents concept.**

## Purpose

This repository contains example agent configuration structures, not a running agent orchestration service or a deployed management dashboard. The `.agents/` directory currently contains three example agents: **Adam**, **Bobby** and **Vera**.

## Structure

Each agent directory includes example files named `IDENTITY.md`, `SOUL.md`, `USER.md`, `memory.md` and entries for rules, skills, hooks, MCP settings and scheduled tasks.

These files are **demo material**. Their presence does not mean the agent runs automatically or that any integration is connected.

## Related JB³ projects

- [Agent Builder — Base44 application](https://github.com/JB3Ai/agentbuilderbase44): React/Vite application with agent-related pages, repository browsing and synchronisation interfaces.
- [Nexus Command Centre — full-stack prototype](https://github.com/JB3Ai/JB3_Base44_AgentBuilder): a separate React/FastAPI prototype for agent management.

The repositories are related by product concept, but no automatic configuration sync between them has been verified.

## Safety and development status

**Demo configurations / experimental.** Replace example identities and settings before any real deployment. Never commit genuine user memory, passwords, API tokens, connection strings or private customer records.

Part of the wider [JB³ portfolio](https://github.com/JB3Ai/JB3Ai). OS³ integration remains a future option, not a verified feature.
