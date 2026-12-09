# Skills over MCP: team guide

Synapse now gives every connected agent the team's **skills**: reviewed instructions for reviewing code, planning big work, debugging, writing design docs and more. You type `/synapse:<skill>` in Claude Code, and everyone always runs the same, latest version. Nobody installs or pulls anything.

| | |
|---|---|
| **Where skills live** | `skills/` in the [AxonBuild/synapse](https://github.com/AxonBuild/synapse) repo |
| **How you run one** | `/synapse:<skill>` in Claude Code, e.g. `/synapse:pr-code-reviewer` |
| **Branches** | `development` (13 skills) and `planning` (7 skills) |
| **How they update** | A change merged to Synapse's `main` reaches everyone on their next session |
| **Works in** | Claude Code 2.1.331 or later: terminal, JetBrains and Desktop |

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

## 1. Set up

1. **Update Claude Code.** Run `claude update`, then check that `claude --version` shows 2.1.331 or later.
2. **Connect Synapse**, if you haven't already. In Synapse, open the avatar menu → **Agent tokens**, create a token, and paste the Claude Code command it shows into your terminal.
3. **Check it works.** Start Claude Code and type `/synapse:`. The skills appear in the list. From 2.1.332, `/mcp` → `synapse` → **View skills** lists them too.

<details>
<summary>Requirements, if the skills don't appear</summary>

- **Login:** `/login` with a Pro, Max or Ultra plan has MCP skills on by default. On a Team or Enterprise plan they are off until an Owner allows them for servers added with `claude mcp add`, through the managed setting `disableDirectMcpSkills: false`. API-key and Console logins are still being rolled out.
- **Model:** Fable, Claude Opus 4.8, Sonnet 5, Haiku 5.5 or later.
- **Connection:** directly to Anthropic. Skills don't load through a custom `ANTHROPIC_BASE_URL`, `apiKeyHelper`, `ANTHROPIC_AUTH_TOKEN` or a cloud provider.
- **Not available** in `claude -p`, the Agent SDK, cloud sessions or GitHub Actions. VS Code support is rolling out.

</details>

## 2. Use a skill

- **Type it.** `/synapse:<skill>`, with anything the skill needs after the name: `/synapse:pr-code-reviewer 482`. A skill you type runs without an approval prompt.
- **Or let Claude reach for it.** Skills marked *You or Claude* below can also be loaded by Claude when the task fits. In manual or accept-edits mode Claude Code asks first, and **Allow this version** remembers your answer until the skill changes. In auto mode Claude Code decides by itself.
- **Control it.** Permission rules work on skills: `Skill(synapse:wizard)` under `deny`, `ask` or `allow` in your settings.

Some skills call others, for example `wayfinder` calls `grilling`, `research` and `prototype`. They do this by their `synapse:` names, so nothing extra is needed.

## 3. The skills

*You* means you start it by typing it. *You or Claude* means Claude can also start it when the task fits.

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

## 4. Skills across a task

The skills follow the [Team SOPs](/p/team-sops-current), from card to human review.

```mermaid
flowchart LR
    accTitle: Skills across one task
    accDescr: A Synapse card is planned with grill-me or wayfinder, its design doc is reviewed, the code is built with code navigation, prototype and diagnosing-bugs, then reviewed and described before human review.

    card([Synapse card]) --> plan["Plan<br/>grill-me · wayfinder"]
    plan --> doc["Design doc<br/>tech-doc-reviewer"]
    doc --> build["Build<br/>code-navigation · prototype<br/>diagnosing-bugs"]
    build --> review["AI review<br/>pr-code-reviewer"]
    review --> pr["PR description<br/>pr"]
    pr --> human([Human review])

    style card fill:#e8f1ff,stroke:#315f9b,color:#1a1a1a
    style review fill:#fff4d6,stroke:#d89b00,color:#1a1a1a
    style human fill:#eef8ee,stroke:#3b7a3b,color:#1a1a1a
```

| SOP step | Skill |
|---|---|
| Outline the approach and risks before non-trivial work | `grill-me`, or `wayfinder` for big work |
| Create a design doc | write it, then `tech-doc-reviewer` |
| Ask AI to review the full diff | `pr-code-reviewer` |
| Attach a summary and test checklist | `pr`, plus the testing notes from `pr-code-reviewer` |

## 5. Conventions the skills rely on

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

## 6. Change or add a skill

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

## 7. Troubleshooting

| Symptom | Fix |
|---|---|
| `/synapse:` shows no skills | Check the version, model, login and plan setting in section 1. Then run `/mcp` and reconnect `synapse`. |
| Synapse won't connect (401) | Your agent token was revoked or regenerated. Create a new one under **Agent tokens** and paste the command again. |
| A skill asks for approval again | Expected after the skill changes in manual or accept-edits mode. Add an `allow` rule such as `Skill(synapse:pr-code-reviewer)` to stop it. |
| "CodeGraph not initialized" | Run `codegraph init --local-only` in the repo root. |
| The review can't find the card | Put the card id in the branch, a commit or the PR description, or tell the agent which card it is. |
| Bitbucket returns 401 during a review | Check that git can still fetch from Bitbucket; the review uses the same credential. |

## Credits

Most skills are adapted from Matt Pocock's [skills](https://github.com/mattpocock/skills), under the MIT License. `pr-code-reviewer`, `tech-doc-reviewer`, `resimpli-prompts` and `code-navigation` are our own.
