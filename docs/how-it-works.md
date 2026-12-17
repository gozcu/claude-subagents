# How it works

| Piece | File | What it does |
|---|---|---|
| Agents | `*.md` at the repo root | Each one sets a model, an effort level, tools and instructions |
| Sync hook | `scripts/sync-agents.sh` | Opt-in ([`CLAUDE_SESSION_SYNC=true`](installer.md#the-session-start-sync)). Runs at session start, updates the checkout, copies the agents into `~/.claude/agents/`, and refreshes the router's agent list |
| Risk check | `p2-gozcu-is_risky` on the status402 MCP server | The default. Runs before every shell command and file write or edit, and asks you to confirm high-risk ones |
| Router hook | `p2-gozcu-router` on the status402 MCP server | Opt-in (`CLAUDE_TOOLS=router`). Runs on every prompt and returns a short note naming the agent that matches |
| Routing rules | `setup/routing-rules.md` | Imported into `~/.claude/CLAUDE.md`; tells Claude to delegate when the router adds a note |

With the router installed, a prompt goes like this:

```
You:      "The auth test is failing with a stack trace in login.ts"
Router:   adds "Task routing: this request matches the debugger subagent"
Claude:   follows the routing rules and delegates to debugger
debugger: runs on Sonnet at high effort, fixes the bug, reports back
```

A hook can't switch models by itself, which is why the rules are needed. Only the delegated work runs on the agent's model; your main session keeps its own model and summarises the result.

## The agents

| Agent | Model | Effort | Use for |
|---|---|---|---|
| `Explore` | haiku | medium | Broad read-only code searches; replaces the built-in Explore |
| `quick-fixer` | haiku | medium | Renames, typos, formatting, config values, format conversion, lookups |
| `implementer` | sonnet | medium | Well-specified features with a known approach |
| `test-writer` | sonnet | medium | Tests for existing code: coverage, edge cases, characterisation tests |
| `docs-writer` | sonnet | medium | READMEs, guides, API and config reference, runbooks |
| `debugger` | sonnet | high | Failing tests, errors, regressions, flaky behaviour |
| `architect` | opus | medium | Multi-module refactors, design decisions, performance, API and schema evolution |
| `reviewer` | opus | high | Read-only review of diffs, branches and pull requests |
| `incident-investigator` | opus | high | Read-only diagnosis of running systems: 5xx errors, failing jobs, crash loops, bad deployments |
| `deep-systems` | opus | xhigh | Distributed systems, concurrency, operators, failures that depend on timing or partial failure |
| `data-pipeline` | opus | medium | Spark, Flink, Kafka, Airflow, dbt, lakehouse tables |
| `database-ops` | sonnet | high | Query tuning, indexes, schema design, migrations |
| `devops` | sonnet | medium | CI/CD pipelines, Dockerfiles, Terraform, Helm and Kubernetes manifests |

The effort levels follow Anthropic's guidance for Opus 5.5, Sonnet 5.5 and Haiku 5.5: `medium` for work with a clear scope, `high` where verification matters or edge cases are likely, and `xhigh` only for the hardest problems (`deep-systems`). The same level means a different amount of thinking on each model version, so check them again when a new version comes out.

`Explore` has the same name as Claude Code's built-in search agent, so it replaces the built-in in every project. The built-in runs on your session's model or on Opus; this one runs on Haiku, which costs much less.

Every agent except `reviewer` and `Explore` returns one of two signals instead of guessing (`quick-fixer` and `incident-investigator` only use the first):

- `ESCALATE: <reason>` plus a suggested agent, when the task is outside its scope.
- `DECISION NEEDED: <decision>`, before anything destructive or irreversible.

## Customise

- **Want the most capable model for the hardest work?** Change `deep-systems` to `model: fable` and `effort: high`. Fable costs twice as much per token as Opus, and bills usage credits on some plans.
- **Lower cost:** move `reviewer`, `debugger` and `database-ops` to `medium` effort first, then `architect` and `data-pipeline` to `sonnet`. Lower the effort before you change the model.
- **Higher quality:** raise effort one level on the agent that falls short. Use `xhigh` and `max` only where you see a gain, because they take much longer and use many more tokens.
- **Keep the built-in `Explore`:** delete `Explore.md` from your fork. If you delete only the installed copy, the next install or sync puts it back.
- **Personal tweaks:** don't edit the installed copies. The next sync moves your edited copy to the backup folder and puts the team version back. Instead, copy the agent to a new file name with a new `name` in its frontmatter, or override it for one project in that project's `.claude/agents/`, which takes precedence and which the sync never touches. To let the router pick your own agent, add its name to `CLAUDE_ROUTER_AGENTS`; its description is read from its MD file.
- **One project only:** copy the agent files into that project's `.claude/agents/` and commit them, instead of installing.
- **Turn routing off:** re-run the installer without `CLAUDE_TOOLS` (or with `CLAUDE_TOOLS=risk`), or with `CLAUDE_TOOLS=none` for no hooks on the MCP server at all. The agents still work when you name them.
- **Pin model versions:** the aliases (`haiku`, `sonnet`, `opus`, `fable`) resolve to your provider's default version, so the agents move to new models without an edit. Use a full model ID such as `claude-opus-5-5` to pin one. The [model configuration docs](https://code.claude.com/docs/en/model-config) list the current versions. Two exceptions to know about:
  - On the Anthropic API the aliases mean Haiku 5.5, Sonnet 5.5, Opus 5.5 and Fable 5.2 from Claude Code v2.1.321. Other providers can lag: on Amazon Bedrock, `haiku` and `sonnet` still mean Haiku 4.5 and Sonnet 4.5, which ignore `effort`. Set `ANTHROPIC_DEFAULT_HAIKU_MODEL` and `ANTHROPIC_DEFAULT_SONNET_MODEL` to change that.
  - An agent in the same model family as your session uses your session's version. In a session on Opus 4.8, the `opus` agents run on Opus 4.8.
