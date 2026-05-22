# PaperMate

**[English](./README.md) | [简体中文](./README.zh-CN.md)**

> An academic companion skill for Claude Code — blending lightweight companionship with practical research workflows.
> 学术陪伴 Agent — 把轻量陪伴与实用研究工具深度融合的 Claude Code skill。

**License**: [CC-BY-NC 4.0](./LICENSE)
**Author**: Honglei LIU (Renee LIU)
**Status**: Active · v1.2
**Last updated**: 2026-05-19

---

## What PaperMate Is

PaperMate is a **wrapper / companion layer** that sits on top of four upstream academic skills authored by Cheng-I Wu (`deep-research`, `academic-paper`, `academic-paper-reviewer`, `academic-pipeline`). PaperMate adds:

- **Lightweight companionship** — customizable address pair (user + companion) with crisis-aware emotional protocols. No persona catalog, no character entity.
- **Cross-session memory** — a three-layer file architecture that survives session boundaries
- **Lazy infrastructure** — scaffolding files are created only when actually needed
- **Multi-LLM cost-optimized routing** — Tier 0-3 layering across local Gemma, GLM, DeepSeek, Kimi, and Claude
- **Unified orchestration** — single entry point (`/papermate`) that internally routes to the right academic skill
- **Relationship hook (optional)** — plug in your own companion / relationship-layer skill for tone baseline; no built-in character roles

**Important:** PaperMate does **not** bundle or modify the upstream academic skills. It calls them via Claude Code's Skill tool. End users must install those skills separately. See [Installation](#installation).

---

## Architecture

```
┌──────────────────────────────────────────────────────────┐
│  PaperMate (this repo, CC-BY-NC 4.0, © Honglei LIU)     │
│                                                          │
│  • Startup protocol (lazy load, 1-file boot)            │
│  • 5-rule emotion detection                             │
│  • Relationship hook (3-tier: profile / hook / daemon)  │
│  • Cross-session memory architecture                    │
│  • Mode router (today / note / deadline / write /       │
│    research / review / pipeline / chat)                 │
│  • Multi-LLM cost routing (Tier 0-3)                    │
└────────────────────┬─────────────────────────────────────┘
                     │ calls via Claude Code Skill tool
                     ▼
┌──────────────────────────────────────────────────────────┐
│  Upstream Academic Skills (CC-BY-NC 4.0, © Cheng-I Wu)  │
│  • deep-research v2.5                                   │
│  • academic-paper v2.5                                  │
│  • academic-paper-reviewer v1.5                         │
│  • academic-pipeline v2.8                               │
└──────────────────────────────────────────────────────────┘
```

---

## Features

### ① Lazy Startup Protocol
- **Phase 1**: Boot reads exactly one file (`companion_profile.md`). No directory scans, no proactive progress reports.
- **Phase 2**: 5-rule emotion detection (escalation / crisis / tired / motivated / neutral) with emotional stickiness within a session.
- **Phase 3**: Paper routing is triggered only when the user mentions a paper alias — files are read on demand, not at boot.
- **Phase 4**: Mode dispatch.

### ② Cross-Session Memory
- `companion_profile.md` — single boot-required file (role / user / language preferences)
- `companion_papers_index.md` — paper index (read on demand)
- `companion_paper_<slug>.md` — per-paper archive (read on demand)
- Files are created **only when first used**, not pre-scaffolded.

### ③ Relationship Hook (Optional, No Built-in Personas)

PaperMate intentionally does **not** ship a 5-persona catalog. Sharing a character catalog across all users would contradict the "relationship-not-character" design principle this project is built on. Instead:

- **Customizable address pair**: `companion_profile.md` stores `user_name` and `companion_name` — the user writes any name they want (no preset list). Defaults to neutral `User` / `PaperMate` when unset.
- **Optional `relationship_skill` field**: If the user has their own companion / relationship-layer skill, set this field to its name and PaperMate will call it for tone baseline (e.g. during crisis response, deep persona dialogue, or post-academic-skill wrap-up).
- **Default behavior without hook**: lightweight neutral tone + address-pair anchor. No fake intimacy, no character role-play.
- **Crisis-aware emotional protocol** (5-rule detection + hotline) is preserved as a safety primitive — independent of any persona system.

### ④ Mode Router

| Mode | Trigger | What It Does |
|------|---------|--------------|
| `today` | `/papermate today` | Time-aware greeting + active paper snapshot |
| `note` | `/papermate note <idea>` | Writes an inspiration to user's external inspirations folder, sniffs existing format |
| `deadline` | `/papermate deadline` | Add / list / complete deadlines |
| `write` | `/papermate write` | Injects research context → calls `academic-paper` |
| `research` | `/papermate research` | Calls `deep-research` |
| `review` | `/papermate review` | Calls `academic-paper-reviewer` |
| `pipeline` | `/papermate pipeline` | Calls `academic-pipeline` (full 10-stage flow) |
| `chat` | (default) | Pure companion conversation, no academic skill |

### ⑤ Multi-LLM Cost Routing (Tier 0-3)

PaperMate routes sub-tasks across heterogeneous LLM backends along three axes: **language × task type × context length**.

- **Tier 0 (local, free)**: Gemma 4 26B MLX + Nomic Embed → citation normalization, format conversion, classification, semantic search
- **Tier 1 (cheap API)**: GLM-5.1 for Chinese polish, DeepSeek V4 Flash for English polish
- **Tier 2 (expensive, only when needed)**: Kimi 2.6 for 200K-context full-paper coherence passes
- **Tier 3 (Claude, most expensive)**: relationship layer + taste judgment only — fed paragraphs, not full papers

The three-step polish pipeline (draft polish via cheap APIs → full-paper coherence via Kimi → taste judgment via Claude) is estimated to cut Claude token consumption by 80%+ without quality loss on the final output.

### ⑥ Unified Orchestration
- `/papermate` is the single entry point; internally dispatches to the right upstream academic skill.
- Within a session, PaperMate takes precedence over direct skill invocation.
- Companion wraps academic skill output with one-sentence opening + one-sentence closing — **never modifies the academic content itself**.

---

## Installation

PaperMate depends on four upstream skills not bundled in this repository. Install them first:

1. **Upstream academic skills** (Cheng-I Wu, CC-BY-NC 4.0):
   Source: https://github.com/Imbad0202/academic-research-skills
   - `deep-research`
   - `academic-paper`
   - `academic-paper-reviewer`
   - `academic-pipeline`

   Place each in `~/.claude/skills/<skill-name>/`.

2. **PaperMate** (this repo):
   ```bash
   cd ~/.claude/skills/
   git clone --recurse-submodules <papermate-repo-url> papermate
   cd papermate
   # if already cloned without --recurse-submodules:
   git submodule update --init --recursive
   ```

3. **Symlink CLI-Anything sub-tools into place** (after submodule init):
   ```bash
   cd ~/.claude/skills/papermate
   ln -s vendor/cli-anything/cli-anything-plugin plugins/cli-anything
   ln -s vendor/cli-anything/zotero/agent-harness skills/zotero
   ```
   (`vendor/cli-anything/` is a git submodule pointing to https://github.com/HKUDS/CLI-Anything, Apache 2.0.)

4. **Configure your profile**:
   ```bash
   cp companion_profile.md.example ~/.claude/projects/<your-user-dir>/memory/companion_profile.md
   # edit user_name / companion_name / relationship_source / inspirations_folder
   ```

5. **(Optional) LLM backends for cost routing**:
   - Local: [LM Studio](https://lmstudio.ai/) with `gemma-4-26b-a4b-it-mlx` + `text-embedding-nomic-embed-text-v1.5`
   - Remote: API keys for GLM-5.1 (Zhipu), DeepSeek, Moonshot Kimi as needed. Configure via your own environment files.

6. **Invoke**:
   ```
   /papermate
   ```
   or
   ```
   /papermate today
   ```

---

## License

This project is licensed under **CC-BY-NC 4.0** — see [LICENSE](./LICENSE).

You are free to:
- Share and adapt for **personal, academic, and community use**
- Fork on GitHub and build derivative works (which inherit CC-BY-NC 4.0)

You may **not**:
- Use this work for commercial purposes (SaaS, paid services, product bundling, etc.)
- Remove attribution to the original author
- Re-license to a permissive license (MIT / Apache, etc.) — NonCommercial restriction is inherited

For **commercial licensing inquiries**, please contact the author directly.

---

## Attribution

This project integrates and depends on four academic skills authored by **Cheng-I Wu** (`deep-research`, `academic-paper`, `academic-paper-reviewer`, `academic-pipeline`), licensed under CC-BY-NC 4.0. See [NOTICE](./NOTICE) for full attribution and dependency information.

---

## Author

**Honglei LIU** (Renee LIU)
GitHub: [@liuhonglei24-lab](https://github.com/liuhonglei24-lab)
Homepage: https://homepage-xi-coral.vercel.app

---

## Disclaimer

PaperMate is a personal research / companion tool. It is not affiliated with, endorsed by, or sponsored by Anthropic, Cheng-I Wu, or any LLM provider mentioned in this documentation. Use at your own discretion.
