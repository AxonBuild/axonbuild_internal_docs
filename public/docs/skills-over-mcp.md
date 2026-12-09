# Synapse MCP and skills: technical guide

Synapse is an **MCP server**: your AI agent can read and update the board for you, and it gives every connected agent the team's **skills**, reviewed instructions for reviewing code, planning big work, debugging, writing design docs and more. You type `/synapse:<skill>` in Claude Code, and everyone always runs the same, latest version. Nobody installs or pulls anything.

This page is the technical reference: how it works, the versions you need, setup, and maintaining skills. To learn which skill to use when, read [Which skill to use, and when](/p/which-skill-when).

| | |
|---|---|
| **MCP address** | `https://synapse.abruntime.com/api/mcp` |
| **Sign-in** | Your own agent token, from Synapse → avatar menu → **Agent tokens** |
| **Board tools** | Cards, comments, files and notifications, in Claude Code, Codex or any MCP client |
| **Skills** | `/synapse:<skill>` in Claude Code **2.1.331 or later**, e.g. `/synapse:pr-code-reviewer` |
| **Branches** | `development` (13 skills) and `planning` (7 skills) |
| **Where skills live** | `skills/` in the [AxonBuild/synapse](https://github.com/AxonBuild/synapse) repo. A change merged to `main` reaches everyone on their next session. |

```mermaid
flowchart LR
    accTitle: How skills reach your agent
    accDescr: Skills are edited in the Synapse repository, deployed with Synapse, and served to each developer's Claude Code over the Synapse MCP connection.

    repo["AxonBuild/synapse<br/>skills/development<br/>skills/planning"] -->|merge to main| synapse["Synapse<br/>/api/mcp"]
    synapse -->|agent token| you["Your Claude Code<br/>/synapse:skill"]
    synapse -->|agent token| team["Teammates'<br/>Claude Code"]

    style repo fill:#fff4d6,stroke:#d89b00,color:#1a1a1a
    style synapse fill:#e8f1ff,stroke:#315f9b,color:#1a1a1a
    style you fill:#eef8ee,stroke:#3b7a3b,color:#1a1a1a
    style team fill:#eef8ee,stroke:#3b7a3b,color:#1a1a1a
```

## 1. How it works

```mermaid
sequenceDiagram
    accTitle: A board request and a skill request through Synapse
    accDescr: Claude Code sends each request with an agent token. Synapse checks the token, runs board tools through its own API as the user, and serves skills from the skills extension.

    participant CC as Claude Code
    participant MCP as Synapse /api/mcp
    participant API as Synapse /api
    CC->>MCP: request + agent token
    Note over MCP: token guard runs before MCP
    CC->>MCP: tools/call search_tasks
    MCP->>API: GET /api/tasks, as you
    API-->>MCP: only the cards you can see
    MCP-->>CC: card summaries
    CC->>MCP: skills/list
    MCP-->>CC: names, descriptions, file digests
    CC->>MCP: skills/get, resources/read skill://planning/wayfinder/SKILL.md
    MCP-->>CC: the skill's text
```

- **One endpoint.** Synapse's MCP server is mounted inside its FastAPI app at `/api/mcp` and built on the official MCP Python SDK. It uses stateless streamable HTTP with one JSON reply per request, so no session lives on the server between calls.
- **Token first.** Every request passes an agent-token guard before the MCP layer sees it. A missing or wrong token gets a 401, so a bad token fails to connect instead of failing on the first tool. Browser session tokens are refused, which is why all agent work shows as **Agent (name)**.
- **Tools reuse the browser's code paths.** Each tool makes one or two in-process calls to the ordinary `/api` routes with your token. Permissions, validation, the activity log, notifications, Slack news and live updates all behave exactly as when you click in the browser. Edits carry the card's `version`, and the database refuses a stale one.
- **Skills are an MCP extension.** `backend/app/skills.py` implements `io.modelcontextprotocol/skills`. At startup it reads every `skills/<branch>/<name>/SKILL.md` and the files beside it, and serves each file as a resource at `skill://<branch>/<name>/<path>`. `skills/list` returns every skill's frontmatter and its files with sha256 digests and sizes, `skills/get` returns one skill, and `resources/read` returns a file's text. Results carry a 5-minute, per-user cache hint.
- **Claude Code does the rest.** It names each skill `synapse:<name>`, shows the descriptions to Claude so it can choose, and reads supporting files only when a skill points to them. **Allow this version** lasts until the skill's files change.
- **Changes ship with Synapse.** Skills load once at startup, so a change goes live with the next deploy: merge to `main`, and GitHub Actions deploys and restarts the API. A skill with broken frontmatter, or a `name` that differs from its folder, is logged and skipped; the rest keep working.

## 2. Versions you need

| To use | You need |
|---|---|
| The board tools: cards, comments, files, notifications | Claude Code, Codex, or any MCP client that supports streamable HTTP |
| Skills (`/synapse:<skill>`) | Claude Code **2.1.331 or later**, in the terminal, JetBrains or Desktop |
| **View skills** under `/mcp` | Claude Code 2.1.332 or later |
| A model that can load skills | Fable, Claude Opus 4.8, Sonnet 5, Haiku 5.5 or later |

Check your version with `claude --version`, and update with `claude update`.

Skills also need:

- **A supported login.** `/login` with a Pro, Max or Ultra plan has MCP skills on by default. On a Team or Enterprise plan they stay off until an Owner allows them for servers added with `claude mcp add`, through the managed setting `disableDirectMcpSkills: false`. API-key and Console logins are still being rolled out.
- **A direct connection to Anthropic.** Skills don't load through a custom `ANTHROPIC_BASE_URL`, `apiKeyHelper`, `ANTHROPIC_AUTH_TOKEN` or a cloud provider.
- **An interactive session.** Skills aren't available in `claude -p`, the Agent SDK, cloud sessions or GitHub Actions. VS Code support is rolling out.

## 3. Connect Synapse

1. **Create your agent token.** Open [Synapse](https://synapse.abruntime.com), then the avatar menu → **Agent tokens** → create one. It is shown once, and the page shows setup commands with the token already filled in.
2. **Run the command for your client.**

**Claude Code** (once; every folder can then use Synapse):

```sh
claude mcp add --transport http --scope user synapse https://synapse.abruntime.com/api/mcp \
  --header "Authorization: Bearer <your agent token>"
```

**Codex** (Codex can't store a header, so the token goes in the address; keep the command to yourself, and keep the quotes, or zsh rejects the `?`):

```sh
codex mcp add synapse --url "https://synapse.abruntime.com/api/mcp?token=<your agent token>"
```

**Any other MCP client:** add a streamable HTTP server with the address `https://synapse.abruntime.com/api/mcp` and the header `Authorization: Bearer <your agent token>`. A web client that only takes a URL can use the `?token=` address. Treat that URL as a password and add it only for yourself: a connector your whole organisation shares would make everyone act as you.

3. **Check it.** In Claude Code, `/mcp` should list `synapse` as connected. Then ask *"List my Synapse projects."* Skills work only in Claude Code; the board tools work in every client above.

**Your token is you.** Everything the agent does uses your permissions, sees only your projects, and shows on the board as **Agent (your name)**. A token can't open admin pages, change your password or manage tokens. Never commit it or share it. If it leaks or you lose it, regenerate or revoke it under **Agent tokens**, then run `claude mcp remove synapse` and add it again with the new token.

## 4. Work on the board

Ask in plain words. The agent picks the tools.

- *"What's assigned to me in ReSimpli that's In Progress?"*
- *"Create a card in ReSimpli for the sending-hours bug and assign it to me."*
- *"Comment on the sending-hours card: deployed to stage, waiting on QA."*
- *"Attach this screenshot to that card."*
- *"Any new notifications?"*

| Tool | What it does |
|---|---|
| `list_projects` | The projects you can see |
| `get_project_context` | A project's description, notes and the people who can be assigned |
| `list_people` | People and their `@handles` |
| `get_options` | Valid statuses, priorities, labels, and today's date |
| `search_tasks` | Find cards by text, project, status, assignee, priority, label, or "mine" |
| `get_task` | One card in full, with its comments |
| `create_tasks` | Create cards, only after you approve a preview |
| `update_task` | Change a card's fields |
| `add_comment` | Post an update; `@handles` notify people |
| `create_upload_link` | A one-time link that attaches a file straight from disk (up to 25 MB, valid 10 minutes) |
| `upload_attachment` | Attach a small file sent inline (up to 20 MB) |
| `my_notifications` | Your recent notifications |

The agent follows the board's rules:

- **New cards wait for you.** It shows a preview of every card and asks *"Create this card?"* before creating anything. New cards default to **P1** and **Up Next**.
- **Updates go in comments.** A card's description says what the issue is; progress, findings and decisions go in comments.
- **It writes only what you asked.** No added detail or unrequested suggestions on cards.
- **It never overwrites a teammate.** It reads a card before editing, and if someone saved it since, the edit is refused and the agent re-reads it.

## 5. Use a skill

- **Type it.** `/synapse:<skill>`, with anything the skill needs after the name: `/synapse:pr-code-reviewer 482`. A skill you type runs without an approval prompt.
- **Or let Claude reach for it.** Skills marked *You or Claude* below can also be loaded by Claude when the task fits. In manual or accept-edits mode Claude Code asks first, and **Allow this version** remembers your answer until the skill changes. In auto mode Claude Code decides by itself.
- **Control it.** Permission rules work on skills: `Skill(synapse:wizard)` under `deny`, `ask` or `allow` in your settings.

Some skills call others, for example `wayfinder` calls `grilling`, `research` and `prototype`. They do this by their `synapse:` names, so nothing extra is needed.

## 6. The skills

For the situation each one fits, see [Which skill to use, and when](/p/which-skill-when). *You* means you start it by typing it. *You or Claude* means Claude can also start it when the task fits.

### Development

| Skill | Started by | Use it to |
|---|---|---|
| `code-navigation` | You or Claude | Find, map and change code with **CodeGraph** and **ast-grep**. Every planning and implementation skill below follows it. |
| `pr-code-reviewer` | You or Claude | Review a PR, branch or diff across 8 areas (correctness, security, repo rules, checks, data, duplication, quality, tests), then check it against its **Synapse card**. Works on GitHub and Bitbucket. |
| `pr` | You or Claude | Write a PR description: a visual summary, proof it works, and how risky the merge is. |
| `diagnosing-bugs` | You or Claude | Work a hard bug or slowdown: reproduce it, narrow it, test a guess, fix it, add a regression check. |
| `prototype` | You or Claude | Build throwaway UI variants or a logic demo to settle a design question. |
| `codebase-design` | You or Claude | Design modules with small interfaces and clean seams. |
| `improve-codebase-architecture` | You | Find duplicated code and places to simplify, as an HTML report, then work through the one you pick. |
| `research` | You or Claude | Look up API or library facts in primary sources and save cited findings. |
| `wizard` | You or Claude | Generate a step-by-step script for things only a person can do: consoles, secrets, cutovers. |
| `git-guardrails-claude-code` | You or Claude | Install hooks that stop agents running `git push`, `reset --hard`, `clean` or `branch -D`. |
| `retro` | You | After a session, list improvements to CLAUDE.md, checks and tooling. |
| `writing-for-agents` | You or Claude | Write or edit CLAUDE.md, AGENTS.md and skills. |
| `resimpli-prompts` | You or Claude | Write, audit or iterate on REsimpli LLM prompts and their test kits. |

### Planning

| Skill | Started by | Use it to |
|---|---|---|
| `wayfinder` | You | Plan work too big for one session as a map of decision cards on Synapse, and resolve them one at a time. |
| `grill-me` | You | Get questioned about a plan until every open decision is settled. |
| `grilling` | You or Claude | The questioning method behind `grill-me` and `wayfinder`. |
| `tech-doc-reviewer` | You or Claude | Review a design doc: 2–3 page budget, required sections, diagrams, decisions and risks. Writes a Markdown report. |
| `to-questionnaire` | You | Turn a decision you can't make alone into a short questionnaire for the person who can. |
| `handoff` | You | Write a handoff document so a fresh agent can continue the work. |
| `wait-what` | You | Ask for the last answer again, in plain words. |

## 7. Conventions the skills rely on

### Code navigation

Every skill that plans or changes code uses CodeGraph to find symbols and their callers, and ast-grep to find look-alike code and make repeated edits. Each repo needs a CodeGraph index once:

```sh
codegraph init --local-only
```

The agent asks you to run this; indexing is your call. A git worktree needs its own index. If CodeGraph or ast-grep isn't installed, the agent tells you and never installs it itself.

### Code review against the card

`pr-code-reviewer` checks the change against its Synapse card. Help it find the card by putting the card's id in the **branch name**, a **commit message** or the **PR description**. Without one, it searches Synapse by the PR title and asks you to confirm.

It reads the card's description as the spec and its comments as later decisions. It reports spec findings separately from the 8 review areas, and posts to the PR only when you pass `--comment`. On Bitbucket it reuses the credential git already holds.

### Wayfinder on Synapse

Synapse has no wayfinder labels, so a map works through card names, the first lines of each card, and statuses:

- **Map card:** named `Map: <effort>`. Its description holds the destination, notes and open fog. Each decision is added as a comment on it.
- **Ticket card:** its description starts like this:

```text
Wayfinder: grilling
Map: Map: Sending hours (<map card id>)
Blocked by: Choose the queue (<card id>)

## Question

Which timezone decides when a step may send?
```

- **Statuses:** **Blocked** while waiting on another ticket, **Up Next** when anyone can take it, **In Progress** once claimed, **Done** when answered or ruled out.

Synapse still asks you to approve new cards. When a map is first drawn up, you approve the whole batch once.

### Design-doc reviews

`tech-doc-reviewer` writes `<doc-name>-review.md` in a fixed layout, so approvers always know where to look. It never installs anything; if you need a PDF, convert the Markdown with a tool you already have.

## 8. Change or add a skill

Skills are files in the Synapse repo, reviewed like code. A skill steers every teammate's agent, so read each change as carefully as a code change.

1. **Edit** `skills/development/<name>/SKILL.md` or `skills/planning/<name>/SKILL.md`. To add a skill, create a new folder.
2. **Frontmatter.** `name` must equal the folder name. `description` says what the skill does and when to use it, because Claude chooses skills by it. Add `disable-model-invocation: true` for a skill people should only start by typing it.
3. **Supporting files** sit next to `SKILL.md` and are linked by relative path, for example `references/checklist.md`.
4. **Open a PR** to Synapse with a changelog entry, which the repo requires. `backend/tests/test_skills.py` checks that every skill loads and that no two share a name.
5. **Merge.** Synapse deploys, and teammates get the new version on their next session.

```markdown
---
name: release-notes
description: Write release notes from merged PRs. Use when the user asks for release notes or a changelog for a version.
disable-model-invocation: true
---

# Release notes

...
```

A broken skill, such as one with bad frontmatter or a name that doesn't match its folder, is skipped and logged. The other skills and the board keep working.

## 9. Troubleshooting

| Symptom | Fix |
|---|---|
| `/synapse:` shows no skills | Check the version, model, login and plan setting in section 2. Then run `/mcp` and reconnect `synapse`. |
| Synapse won't connect (401) | Your agent token was revoked or regenerated. Create a new one under **Agent tokens**, run `claude mcp remove synapse`, and add it again. |
| `zsh: no matches found` when adding Synapse to Codex | Keep the address in quotes, as in section 3. |
| The agent didn't create the card | It is waiting for you to approve its preview. |
| An edit was refused | Someone changed the card first. The agent re-reads it and tries again on the current version. |
| A skill asks for approval again | Expected after the skill changes in manual or accept-edits mode. Add an `allow` rule such as `Skill(synapse:pr-code-reviewer)` to stop it. |
| "CodeGraph not initialized" | Run `codegraph init --local-only` in the repo root. |
| The review can't find the card | Put the card id in the branch, a commit or the PR description, or tell the agent which card it is. |
| Bitbucket returns 401 during a review | Check that git can still fetch from Bitbucket; the review uses the same credential. |

## Credits

Most skills are adapted from Matt Pocock's [skills](https://github.com/mattpocock/skills), under the MIT License. `pr-code-reviewer`, `tech-doc-reviewer`, `resimpli-prompts` and `code-navigation` are our own.
