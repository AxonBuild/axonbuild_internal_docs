# Which skill to use, and when

Skills are ready-made instructions for your AI agent. Each one makes it do one job well, the way our team does it. You run one by typing its name in Claude Code:

```text
/synapse:grill-me
```

Here is which one to reach for.

## Pick by situation

| When you… | Type |
|---|---|
| Are starting a task and want a clear plan first | `/synapse:grill-me` |
| Have a big piece of work that will take many days | `/synapse:wayfinder` |
| Need an answer that only someone else can give | `/synapse:to-questionnaire` |
| Wrote a design doc and want it checked before approval | `/synapse:tech-doc-reviewer` |
| Aren't sure how something should look or behave | `/synapse:prototype` |
| Have something broken, failing or slow | `/synapse:diagnosing-bugs` |
| Need facts about an API or library | `/synapse:research` |
| Are designing a new part of the code | `/synapse:codebase-design` |
| Feel the code has grown messy or repeats itself | `/synapse:improve-codebase-architecture` |
| Finished coding and are about to open a PR | `/synapse:pr-code-reviewer` |
| Need to write the PR description | `/synapse:pr` |
| Need a person to click through a console or set up secrets | `/synapse:wizard` |
| Are working on a REsimpli AI prompt | `/synapse:resimpli-prompts` |
| Are ending a long session and someone will carry on | `/synapse:handoff` |
| Want to know what would make the next session go better | `/synapse:retro` |
| Didn't understand what the agent just said | `/synapse:wait-what` |
| Are writing a CLAUDE.md or a new skill | `/synapse:writing-for-agents` |
| Want to stop the agent from pushing or deleting with git | `/synapse:git-guardrails-claude-code` (once) |

You never need to call `code-navigation` or `grilling`. The other skills use them for you.

## A normal task, start to finish

1. **Pick up the card** in Synapse.
2. **Plan it.** Run `grill-me`. It asks you questions until the plan is clear. For work that spans many days, use `wayfinder` instead: it splits the work into decision cards on Synapse.
3. **Write the design doc**, if the task needs one, and check it with `tech-doc-reviewer`.
4. **Build it.** Use `prototype` when you're unsure of the shape, and `diagnosing-bugs` when something breaks.
5. **Review it.** Run `pr-code-reviewer`. It checks your changes for bugs and against the card.
6. **Describe it.** Run `pr` for the PR description, then ask a teammate to review.

## Tips

- **Put the card id in your branch name.** Then `pr-code-reviewer` can check your work against the card.
- **Claude may start some skills by itself** when they fit. You can always type the one you want.
- **Approve before anything is created.** The agent shows you each new card and waits for your yes.
- **Skills update on their own.** You always get the team's latest version.

Setting up, or curious how it works? See the [technical guide](/p/skills-over-mcp).
