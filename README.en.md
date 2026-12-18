<div align="center">

# tokens-economy

**Cut Claude Code token spend without losing quality: dense answers, layered reading, cheap delegation and session handoff.**

[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)](CHANGELOG.md)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-compatible-orange.svg)](https://code.claude.com/docs/en/skills)
[![No network](https://img.shields.io/badge/network-none-lightgrey.svg)](SECURITY.md)
[![Validar](https://github.com/LEANDRO2025-OFICIAL/tokens-economy/actions/workflows/validar.yml/badge.svg)](https://github.com/LEANDRO2025-OFICIAL/tokens-economy/actions/workflows/validar.yml)

[Português](README.md) · [Instalar / Install](#install-in-one-command) · [SKILL.md](skills/tokens-economy/SKILL.md)

</div>

---

## What it solves

- Answers padded with preamble, recaps and sign-offs that you pay for as output tokens.
- An agent reading a whole file when 3 lines were enough (input tokens).
- Subagents inheriting the full history and multiplying cost.
- Long sessions losing the thread: the HANDOFF block keeps what you decided.

## Before and after

Prompt: "why does the login test fail?"

**Before** (typical answer):
> Sure! I'll look into it. You want to understand why the login test is failing. After reading the code, I think maybe the issue is an expired token... To summarize, what I did was...

**After** (with the skill):
> Cause: `auth.test.ts:42` uses a hardcoded expired token. ∴ generate it in `beforeEach`.
> CHECK: `npm test auth` → 12 passed.

*Illustrative example of format, not a benchmark. To measure your own case, see section 11 of SKILL.md.*

## Install in one command

Pick one option. None downloads anything beyond this repository.

**Option A: Claude Code plugin (marketplace)**

```
/plugin marketplace add LEANDRO2025-OFICIAL/tokens-economy
/plugin install tokens-economy@ls-agi-tokens-economy
```

From the shell: `claude plugin marketplace add LEANDRO2025-OFICIAL/tokens-economy` and `claude plugin install tokens-economy@ls-agi-tokens-economy`. As a plugin the skill is prefixed with the plugin name (`/tokens-economy:tokens-economy`), and Claude can also trigger it from the description.

**Option B: script (Linux and macOS)**

```bash
git clone https://github.com/LEANDRO2025-OFICIAL/tokens-economy.git && cd tokens-economy && ./install.sh
```

**Option B: script (Windows, PowerShell)**

```powershell
git clone https://github.com/LEANDRO2025-OFICIAL/tokens-economy.git; cd tokens-economy; powershell -ExecutionPolicy Bypass -File .\install.ps1
```

The script copies `skills/tokens-economy` to `~/.claude/skills/tokens-economy`. It is idempotent (safe to re-run), uses no sudo, no network, and backs up a previous copy that is not its own.

Options: `--dry-run` (preview only), `--dir DIR` (another skills folder), `--uninstall` (uninstalls). Windows: `-DryRun`, `-Dir`, `-Uninstall`.

**Option C: manual install (no script)**

```bash
mkdir -p ~/.claude/skills/tokens-economy
cp -R skills/tokens-economy/. ~/.claude/skills/tokens-economy/
```

Windows (PowerShell): `New-Item -ItemType Directory -Force $HOME\.claude\skills\tokens-economy; Copy-Item -Recurse -Force skills\tokens-economy\* $HOME\.claude\skills\tokens-economy`

To uninstall manually, delete the `~/.claude/skills/tokens-economy` folder. Restart Claude Code or open a new session to load the skill.

## Step-by-step usage

1. Install (above) and open Claude Code.
2. Check the skill loaded: it should show in Claude Code's skill list.
3. Use one of these commands or prompts:

1. **`tokens-economy`**
   Turns the mode on. The agent confirms in one line: "tokens-economy ativo".
2. **`/scout where is file upload handled`**
   Index-first search (grep), returns up to 15 lines with file:line anchors, no whole-file reads.
3. **`/handoff`**
   Emits the DONE / DECIDED / OPEN / ANCHORS block so you can continue in a fresh session without the history.

4. Read the checklist at the end of the task and, if you like, adapt `SKILL.md` to your workflow (it is a text file).

## FAQ

**Does it work outside Claude Code?**
The SKILL.md format is a Claude Code one. In claude.ai chat you can paste it as instructions (see section 13 of SKILL.md), without subagents.

**Are savings guaranteed?**
No. The reduction ranges of the original method are unmeasured estimates. Compare with and without the skill (section 11 of SKILL.md).

**Does it hurt answer quality?**
Compression applies to technical work. For text an outside human will read, the skill tells the agent to switch compression off.

**Do I need another skill?**
No. There is an optional multi-agent section that can use a workflow skill if you have one. Without it everything else works the same.

**How do I turn it off?**
Say "desligar tokens-economy" in the session, or uninstall with `./install.sh --uninstall`.

## Security

- **What it does:** the skill is plain text (`SKILL.md`) that instructs the agent. The installers only copy files from this repository into `~/.claude/skills/`.
- **What it does not do:** no network calls, no telemetry, does not ask for or send secrets, no sudo, installs no packages.
- **Good practice:** read `SKILL.md` and `install.sh` before running. A skill is an instruction to the agent and can carry prompt injection if it comes from an untrusted source.
- Vulnerabilities: see [SECURITY.md](SECURITY.md).

## Credits and licenses

The lean-code block (section 4A) is inspired by the **Ponytail** method (https://github.com/DietrichGebert/ponytail), MIT license, Copyright (c) 2026 DietrichGebert. License text in [NOTICE.md](NOTICE.md).

Repository license: MIT, Copyright (c) 2026 LS AGI Brasil. See [LICENSE](LICENSE).

## Contributing

Issues and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) and the issue templates. Version history is in [CHANGELOG.md](CHANGELOG.md).

## Like it? Give it a star

If the skill saved you time, a star helps other people find it. Tell us in the issues how you use it.

⭐ **[Star this repo](https://github.com/LEANDRO2025-OFICIAL/tokens-economy)**

<sub>Maintained by LS AGI Brasil.</sub>
