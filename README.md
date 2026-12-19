# huddle

An AI skill in which expert personas discuss a problem you are stuck on and sort out the agreements, the open issues and what you need to decide.
I use it in the Claude app as well as in Claude Code.

## Why I made it

When you ask an AI once, it is easy to accept a one-sided answer as it is.
Here, different points of view first write their opinions separately, and a dedicated challenger looks for the weak spots.

## Flow

1. Choose 3 to 5 participants who suit the topic. A **red team** that only challenges is always included.
2. The user approves the topic and the participants. This is the only time it stops to ask.
3. The participants write their opinions **independently**, without seeing each other's.
4. There is one round of rebuttal, only if opinions clash or a serious point was raised.
5. The recommendation, agreements, open issues and decisions to make are saved to a file.

## Usage

| Input | What it does |
|---|---|
| `/huddle topic` | Start a discussion |
| `/huddle Round 1: A / Round 2: B` | Discuss several topics in turn |
| `/huddle --continue` | Continue from the last discussion |
| `/huddle --make ID instructions` | Have a participant make something from the result |

It replies in the language you use.

## Installation (Windows PowerShell)

Claude Code:

```powershell
git clone https://github.com/cho-00/huddle-skill.git "$HOME\.claude\skills\huddle"
```

Codex, Gemini CLI and VS Code Copilot (shared folder):

```powershell
git clone https://github.com/cho-00/huddle-skill.git "$HOME\.agents\skills\huddle"
```

The folder must be named `huddle`. Some tools cannot load a skill whose folder name differs from its skill name.

## Using it with other AI tools

It follows [Agent Skills](https://agentskills.io/specification) (`SKILL.md`), an open format shared by several tools.

| Tool | How to call it |
|---|---|
| Claude Code, VS Code Copilot | `/huddle` |
| Codex | `$huddle` |
| Gemini CLI | Say "use the huddle skill" |

In tools without subagents, the opinions are written one after another, and the result notes that independence is low.
Looking up past conversations works only in Claude.

I use it with Claude. For the other tools I followed their official documentation but have not run it there myself.

## Limits

This is one model discussing in different roles, not an independent review by real experts.

The rules are in [SKILL.md](SKILL.md) and the persona formats in [persona.md](persona.md).
