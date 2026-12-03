# Parthasarathi — a Claude Code kit

Parthasarathi ("the charioteer") is a set of rules and setup scripts for [Claude Code](https://claude.com/claude-code).
Like the charioteer, Claude steers and you decide: it finds the real need, works in small checked steps,
asks before anything irreversible, and answers in short, plain words.

**Download:** [`parthasarathi-claude-kit.zip`](parthasarathi-claude-kit.zip)

**New here? Read the guide:** [`parthasarathi-kit-guide.zip`](parthasarathi-kit-guide.zip) holds a beginner-friendly guide in two forms: `GUIDE.md` (plain text, readable anywhere) and `guide.html` (open in your browser: search, a "What do I want to do?" finder, collapsible sections, reading tracker). It explains every rule, every tool and 35 everyday scenarios in plain English. Same password as the kit.

> The zip is password protected (AES-256). Ask the owner for the password.
> Built-in unzip tools can't open AES zips. Use a free tool: [7-Zip](https://www.7-zip.org/), PeaZip or WinRAR on Windows; [Keka](https://www.keka.io/) or The Unarchiver on macOS; `7z x` (p7zip) on Linux.

## What it does

- **Understand first:** reads the cheapest evidence before asking; one batch of questions only when a wrong guess means a redo.
- **Contract before work:** goal, what must not change, and 1–3 pass/fail checks. Risky work (auth, money, data, deletes, publishing) waits for your "go", with a rollback.
- **Guardrails:** never invents files, numbers or sources; never opens secret files; never bends research or safety rules.
- **Short replies:** answer first, at most 5 bullets or one table, then a status line: what worked, what is unsure, your one next move.
- **Fewer tokens:** a small main rule file; topic rules (code, research, handover, tools, product) load only when needed. Haiku by default; Claude says when to switch to a bigger model and back.
- **Fresh review:** after risky code or a full research draft, a cheap second look by a separate reviewer (say "skip review" to opt out).

## What's inside

| File | Purpose |
|---|---|
| `CLAUDE.md` | Main rules, loaded in every session |
| `framework/code.md` | Writing code, debugging, checks that prove something |
| `framework/research.md` | Sourced writing, citations, honest results, decision log |
| `framework/handover.md` | Commits, pull requests, working in a teammate's repo |
| `framework/tools.md` | Which tool to use, long chats, installs, mods, task end |
| `framework/product.md` | Building a product with BMAD |
| `framework/qartez.md` | Very large repositories |
| `skills/grill-me/SKILL.md` | `/grill-me <plan>`: stress-tests a plan one question at a time (you type it; never automatic) |
| `meter.py` | Hook and status line: shows model and context size; saves the last replies so "continue" survives `/clear` |
| `kit_setup.py` | Installer and checker (Windows, macOS, Linux; Python 3.8+, no extra packages) |
| `hooks-setup.md` | Manual setup, if you can't run the installer |
| `kit.sha256` | Checksums to detect changed kit files |
| `krishna.md` | Optional long-form reference rules (trial). Not installed or loaded by default |

## Tools it works with

| Tool | Role | Default |
|---|---|---|
| [Serena](https://github.com/oraios/serena) | Reads and edits code by symbol | On |
| [Context Mode](https://github.com/mksglu/context-mode) | Keeps long output out of the chat | On |
| Context7 | Current library documentation | Optional |
| [Qartez](https://github.com/kuberstar/qartez-mcp) | Maps repositories over ~2,000 files | Per repository |
| [BMAD Method](https://github.com/bmad-code-org/BMAD-METHOD) | Product planning, idea to release | Per product folder |
| [Cache Tax](https://github.com/karanb192/cache-tax) mod | Warns before a costly message after a break (set Auto keepwarm to `off`) | Optional, terminal only |

The rules are written to survive tool updates: each tool's own instructions decide names and usage; the kit decides safety and checks.

## Install

1. Download `parthasarathi-claude-kit.zip`, unzip it with the password (see above), then open a terminal in the `parthasarathi-claude-kit` folder.
2. See what would change (changes nothing):
   ```
   python kit_setup.py --check
   ```
3. Install. It backs up first and asks before every change:
   ```
   python kit_setup.py
   ```
   It copies the kit files, installs missing tools, and merges `settings.json`: Haiku as default model, the meter hook, the status line, thinking effort per model (Opus high, Haiku low) and a block on reading secret files.
4. Restart your editor or terminal, open Claude Code, and send a message: a `Context: Nk tokens` line should appear.

Prefer to do it by hand? Follow `hooks-setup.md`.

**Check the kit files later** (in `~/.claude`): `sha256sum -c kit.sha256` — every line should say `OK`.

## Uninstall

The installer saves a backup in `~/.claude/kit-backups/<date>/`. Restore those files, or delete the kit files and remove the `meter.py` lines (hooks and `statusLine`) from `~/.claude/settings.json`.
