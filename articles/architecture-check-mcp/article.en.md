---
layout: default
title: "Agents Can Lie. Checks Don’t."
description: "How I turn architecture review feedback into executable checks that coding agents run through MCP and CI enforces with the same command-line tool."
date: 2026-11-19
lang: en
locale: en_US
translation_key: architecture-check-mcp
permalink: /en/articles/architecture-check-mcp/
nav_exclude: true
image: /articles/architecture-check-mcp/assets/cover.en.png
---

# Agents Can Lie. Checks Don’t.

![Two sheets show the same mistake. On one, it’s circled in pencil. On the other, it’s marked with a FAIL stamp.]({{ '/articles/architecture-check-mcp/assets/cover.en.png' | relative_url }})

I released a small tool called [architecture-check-mcp](https://github.com/hram/architecture-check-mcp) on GitHub. It turns feedback from architecture reviews into checks an AI agent can run itself. The idea came from Lauren Tan’s work at SpaceX AI.

## The bottleneck shifted from running agents to trusting them

In the summer and fall of 2026, two words kept coming up in conversations about AI agents: “loops” and “graphs.”

In a loop, the agent writes code, runs a check, and tries again if the check finds a problem.

A graph describes how tasks depend on each other. It shows what can run in parallel and where a task needs to wait for a result or pass a check.

A write → check → fix loop is only as good as the check. If the check misses a mistake, the loop can reproduce it. This article is about one small layer of checking.

## Where the idea came from: Lauren Tan and pstack

Lauren Tan, who goes by poteto, works on Grok Bot at SpaceX AI and previously worked at Cursor. In her [AI Engineer talk](https://www.teamday.ai/ai/lauren-tan-spacexsi-grok-bot-11000-agent-prs-lint-rules), she says her team merges about 11,000 PRs per month and reverts about 0.5% of them. She shipped about 3,000 PRs herself in a month after spending six months building the environment her agents worked in. She published her practices as [pstack](https://www.theneuron.ai/explainer-articles/pstack-explained-lauren-tans-system-for-trustworthy-ai-agents/), an open-source Cursor plugin with playbooks, skills, and subagents.

One idea stuck with me. When you correct an agent, turn that correction into a deterministic check. A new line in a rules file or in AGENTS.md is still an instruction the agent has to interpret. Tan puts automated checks such as lint rules, type checks, compilation, and tests ahead of prose instructions, which she treats as the thinnest layer. A lint rule gives you a reproducible result.

Her other observation is that agents copy patterns from the codebase, workarounds and technical debt included. The codebase itself becomes their biggest prompt.

I know Tan’s approach through her public material, and it goes well beyond what my tool does. I took one idea, turning corrections into checks, and built a tool for my own projects. Any misreading is mine.

## Why AGENTS.md and tests leave a gap

An agent learns about a project from two sources. One is instructions and skills. The agent can misread that prose or lose track of it over a long session. The other is builds, linters, and tests. They reliably check the things you’ve configured them to check.

Project-specific conventions can fall through the gap. The code compiles and the tests pass, yet review still turns up things like these:

- A class gets a dependency through `GlobalContext.get()` instead of taking it in the constructor.
- The code uses fully qualified package names where it should use `import`.
- A UI test wraps an assertion in `flakySafely`, masking instability with retries.

All three came from reviews of agent-written code in my projects. I could put each one in AGENTS.md. The next time it happens, I’d still have to spot it in review.

## architecture-check-mcp: turning review feedback into a check

I put a project’s architecture conventions into executable rules next to the code, in `.architecture/`. The agent runs them through the `architecture_check` MCP tool. CI runs the same CLI. The server works with Codex, Claude Code, and any stdio MCP client.

Here’s what happens to a review finding:

1. I spot an agent’s mistake in review and describe the rule it breaks.
2. I write a check in `.architecture/` and confirm that it returns `fail` on the original change.
3. The agent calls `architecture_check`, reads the report with the file, line, and reason, fixes the code, and runs the check again.
4. The rule stays in the repository. The next time, the agent can catch the same mistake on its own.

![Check loop. A pass proceeds to CI, a failure sends the agent back to fix the code and rerun the check, and an incomplete result goes to a human.]({{ '/articles/architecture-check-mcp/assets/check-cycle.en.png' | relative_url }})

On `fail`, the agent fixes the code and checks again. A human looks into `incomplete`. Only `pass` proceeds to CI, where the same check acts as a gate.

The report has three statuses:

| Status | Meaning | CLI exit code |
| --- | --- | --- |
| `pass` | The declared rules were satisfied within their stated coverage | 0 |
| `fail` | At least one error-level violation was found | 1 |
| `incomplete` | The check could not be completed or its result could not be confirmed | 2 |

The third status matters most to me. A rule that finds no applicable files returns `incomplete`. A check that silently examines nothing gives you the same false confidence as an agent that says “done” and gets it wrong.

Every check reports its coverage, including which files it examined, and its limitations. For example, a rule might report “lexical analysis without Kotlin type resolution.” Both the agent and the person reviewing the result can see where the guarantees end.

The violation messages tell the agent how to fix the problem, following the pattern in Tan’s lint rules. Here’s a finding from `DI-001`. The message recommends passing the dependency through the constructor and wiring up `get()` in the DI module, or using `by inject()` in an Android component that uses Koin.

```json
{
  "rule_id": "DI-001",
  "code": "global-service-locator",
  "message": "GlobalContext.get()/getOrNull() скрывает зависимость за service locator. Передайте зависимость через конструктор и настройте get() в DI-модуле; для Android/Koin-компонента используйте by inject().",
  "evidence": "get() = GlobalContext.get().get<RecommendationAnalytics>()"
}
```

The server checks the current working tree, including uncommitted changes, independently of Git. The checker itself, `.architecture/cli.cjs`, also runs without MCP. It takes one JSON input, returns one JSON output, and uses the exit codes above. The same check gives the agent quick feedback and serves as a CI gate.

## What I already check in my projects

The tool runs on two projects: an Android app and its Kotlin BFF. They share the MCP server and each project keeps its own `.architecture/` directory. I’ve kept the rule set small. Every rule started with something I flagged in a review of agent-written code.

![One MCP server checks two projects, an Android app and a Kotlin BFF. Each has its own .architecture/ directory.]({{ '/articles/architecture-check-mcp/assets/shared-mcp-server.en.png' | relative_url }})

Here are the Android app’s rules:

| Rule | Requirement |
| --- | --- |
| `UI-001` | Names of `step…` functions contain `AndCheck` |
| `UI-002` | A step performs an action and then checks it in a non-empty `expected()` block. Steps cannot be nested |
| `UI-003` | One action per step. Any exception needs a reason and a limit |
| `UI-004` | Every `@Test` declares its own `createTest(...)` call. Scenario factories cannot be shared |
| `UI-005` | Steps return no values and do not pass data to each other |
| `UI-006` | Avoid `flakySafely`. Check the screen before checking analytics |
| `KOTLIN-001` | Use `import` rather than fully qualified package names in code |
| `DI-001` | Inject dependencies through the constructor or `by inject()`. The global service locator is disallowed |

Six of the eight rules cover UI tests. There’s a reason for that. Agents write tests that pass while checking less than they appear to. A test with `flakySafely` around an analytics assertion passes because it retries the assertion until it succeeds. A test without `expected()` passes because it asserts nothing.

I check each rule against the project’s history. It should fail on the old code and pass on the fix.

- Before the fix, `UI-006` finds 8 `flakySafely` calls in steps and 3 analytics assertions that run before the screen is checked. It passes on the commit that fixes them.
- Across the 17 files in the fix, `DI-001` finds 16 calls to the service locator before the change and 0 afterward. Running the check on the whole project also uncovered older violations in two files that had gone unnoticed.

The rules have their own tests (`node --test .architecture/*.test.cjs`). Each exception uses an exact `path#functionName` key, with a reason and an upper limit. Invalid or expired exceptions return `incomplete`, and the exception list starts empty. Violations remain visible even when there are many of them.

## What a passing check can tell you

A `pass` tells you that the listed rules were satisfied within their coverage. Judging the overall architecture still takes a separate review.

- **The analysis is lexical.** My rules use tokens and regular expressions, masking strings and comments. They run without the Kotlin compiler or type resolution. They can miss violations or flag valid code, and new DSL constructs may require changes to the analyzer. That’s why every check reports its limitations.
- **Existing analyzers can plug into the process.** A project’s checker can invoke ArchUnit, Konsist, or detekt and return the result in the same format. The process is what I’m interested in: review feedback → a rule → a report the agent can act on.
- **The agent may skip the tool.** “Run this before you finish” is another prose instruction. CI enforces the check through the same `cli.cjs`. MCP gives the agent quick feedback while it works.
- **The agent can weaken a rule.** It edits the same repository, including `.architecture/`. A human should approve changes to the rules. Code ownership is a better place to enforce that.
- **The check executes project code.** The server runs `.architecture/cli.cjs` with your permissions. Run it only on projects you trust. Use `--allow-root` and `--project-manifest` to restrict the scope.
- **This covers static checks.** The tool leaves running the app and proving the feature works to other checks. Verifying the running product is where Tan spends most of her effort.

## How to try it

You’ll need Node.js 22+ and a stdio-capable MCP client.

```sh
git clone https://github.com/hram/architecture-check-mcp.git
cd architecture-check-mcp
npm ci
npm test
```

Here’s an example client configuration for Codex:

```toml
[mcp_servers.architecture-check]
command = "node"
args = ["/path/to/architecture-check-mcp/src/mcp-server.js"]
```

Copy the example `.architecture/` directory into your project and replace the example rules with your own. Add one line to the agent’s instructions telling it to run `architecture_check` before finishing a change, rerun it after any fixes, and report the final status. Add the same `cli.cjs` to CI.

Start with one rule for an agent mistake you had to correct in review this week. I’d be glad to see issues and examples of rules from your projects.

## Sources

- [architecture-check-mcp on GitHub](https://github.com/hram/architecture-check-mcp)
- [Lauren Tan: 11,000 Agent PRs a Month, 0.5% Reverted](https://www.teamday.ai/ai/lauren-tan-spacexsi-grok-bot-11000-agent-prs-lint-rules), a write-up of the AI Engineer talk
- [pstack explained: Lauren Tan's system for trustworthy AI agents](https://www.theneuron.ai/explainer-articles/pstack-explained-lauren-tans-system-for-trustworthy-ai-agents/), The Neuron
- [pstack in the cursor/plugins repository](https://github.com/cursor/plugins/tree/main/pstack)
