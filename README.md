# Claude Automation with Trello & Jira

End-to-end workflow automation demos using **Claude** with **MCP (Model Context Protocol)** connectors for industry-standard tools: Jira, Trello, and GitHub.

## What This Project Demonstrates

Modern engineering teams juggle multiple tools - issue trackers, code repositories, project boards. Switching between them and manually syncing information costs real time. This project shows how Claude, connected via MCP, can act as a unified interface that reads from and writes to all of them through natural language.

Instead of clicking through Jira to create a task, then opening GitHub to file an issue, then going back to update statuses - you describe what needs to happen, and Claude orchestrates it across the tools.

## Architecture

```
┌─────────────┐
│   Claude    │  ← natural language interface
└──────┬──────┘
       │
       ├─── MCP Protocol ───┐
       │                    │
┌──────▼──────┐      ┌──────▼──────┐
│  Composio   │      │   GitHub    │
│  (bridge)   │      │ (official)  │
└──────┬──────┘      └─────────────┘
       │
   ┌───┴────┐
   │        │
┌──▼──┐  ┌──▼──┐
│Jira │  │Trello│
└─────┘  └─────┘
```

**Why two connection methods?**
- **Atlassian (Jira/Trello):** Connected via [Composio](https://composio.dev) as a custom MCP server. Composio handles OAuth and exposes a clean tool interface, avoiding the need to provision a full Atlassian site for the official MCP endpoint.
- **GitHub:** Connected via Anthropic's official GitHub connector - no custom setup required.

## Security & Privacy by Design

This demo was built with a deliberate "sterile environment" approach:

- **Dedicated accounts** - separate email and accounts for each tool, isolated from any personal or production data
- **Empty workspaces** - Jira project, Trello board, and GitHub repo are all purpose-built for this demo
- **Minimal scope** - GitHub access is restricted to this single repository (`Only select repositories`)
- **OAuth-based** - no credentials stored; access can be revoked at any time from each provider

The result: Claude has exactly the access it needs to demonstrate automation, and nothing more.

## Demo Scenarios

### 1. Cross-tool task creation
> "Create a Jira task in my project for fixing the login bug, and open a corresponding GitHub issue with the same details."

Claude creates both, links them, and confirms.

### 2. Status synchronization
> "Move the authentication task in Jira to In Progress and add a comment on the linked GitHub issue."

### 3. QA workflow
A custom Jira workflow with statuses tailored to a real QA process: `Open → To Do → In Progress → Resolved → Reopened`. Claude can move tasks through this flow based on conversation context.

### 4. Issue triage
> "Look at the open GitHub issues and create Jira tasks for the ones labeled 'bug', with priority based on the issue body."

## Tools & Versions

| Tool | Connection | Purpose |
|------|------------|---------|
| Jira (Cloud) | Composio MCP | Project & task management |
| Trello | Composio MCP | Lightweight kanban board |
| GitHub | Anthropic official | Code & issue tracking |

## What I Learned Building This

- **MCP is the right abstraction.** Once a tool is exposed via MCP, Claude can use it without custom code per integration.
- **Connector strategy matters.** The official Atlassian MCP server requires a full Site setup; Composio offered a faster path for a focused demo. Choosing between official and community connectors is a real engineering decision.
- **Sterile environments aren't optional for AI integrations.** Giving an LLM access to production tools without scoping is a security anti-pattern. Dedicated accounts and minimal permissions should be the default.

## Screenshots

_(to be added)_

---

Built by [Liran Raphael](https://github.com/liranraphael) - open to roles in automation, AI integration, and developer tooling.
