# aiforbio-paper-reading

**Agent Skill** ([`SKILL.md`](SKILL.md)) for structured deep reading of **AI for Bio / Medical** papers — compatible with **Cursor**, Claude Code, Codex CLI, and any agent that auto-loads skills.

Given MinerU-converted `full.md` + `images/` (optional code), produces a Chinese `{ModelName}record.md` in the same paper folder: biomedical context, **formula symbol tables + step-by-step derivations**, **concrete sample data-flow walkthroughs** (with shape/format tracking), figure-to-claim analysis, and reproducibility notes.

## Features

| Capability | Detail |
|------------|--------|
| Paper types | Model papers & dataset/benchmark papers (auto-detected) |
| Formula deep-dive | Per-equation symbol table + derivation steps with stated principles |
| Data-flow example | One concrete sample traced input → preprocessing → train/infer → biological/clinical interpretation |
| Figure-first | Separate observed content vs author claim vs evidence strength |
| Methods pipeline | Ordered workflow reconstruction (reported / inferable / missing) |
| Bio-med cross-cut | Ethics, cohort biology, interpretability, clinical translation |

Fused reading methods from Keshav three-pass, AIPOCH figure-first & methods-reverse-engineer, ARIS formula-derivation, and related open-source skill practices. See [`references/fused-reading-methods.md`](references/fused-reading-methods.md).

## Install

### Cursor (recommended)

```bash
git clone https://github.com/Iayce/aiforbio-paper-reading.git ~/.cursor/skills/aiforbio-paper-reading
```

Or symlink a local checkout:

```bash
ln -s /path/to/aiforbio-paper-reading ~/.cursor/skills/aiforbio-paper-reading
```

### Prerequisites (user-side, before invoking this skill)

| Input | Notes |
|-------|-------|
| `full.md` | Paper body already converted (e.g. via [paperdown2md](https://github.com/Iayce/paperdown2md) / MinerU) |
| `images/` | Relative image paths as in `full.md` |
| Code (optional) | Repo or scripts in the paper folder |

This skill does **not** convert PDFs (`mineru` / `pdf`) or run formal peer review (`peer-review`).

## Usage

Place converted Markdown in a paper folder, then ask the agent, for example:

```
这篇论文目录里已有 full.md 和 images，请按 AI for Bio 规范写 HE2RNArecord.md
```

Output: `{ModelName}record.md` alongside the source files (e.g. `AnewOmnirecord.md`).

## Repository layout

```
SKILL.md                          # Skill entry (frontmatter + workflow)
references/
  model-paper-template.md         # Model-paper record skeleton
  dataset-paper-template.md       # Dataset-paper record skeleton
  bio-medical-checklist.md        # Cross-cutting biomedical checklist
  formula-deep-dive-guide.md      # §2.2 formula requirements
  dataflow-worked-example-guide.md # §5 sample trace requirements
  figure-to-claim-guide.md        # §3.5 figure evidence table
  fused-reading-methods.md        # Method fusion & provenance
evals/evals.json                  # Evaluation prompts
```

## Related skills

- [paperdown2md](https://github.com/Iayce/paperdown2md) — download PDF → `full.md` + `images/`
- `mineru` / `pdf` — PDF to Markdown
- `peer-review` — formal manuscript review
- `lightread-cli` — literature search & metadata

## License

MIT — see [LICENSE](LICENSE).
