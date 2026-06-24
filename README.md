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

### skillscreate-workplace dev (recommended — symlink)

```bash
bash /path/to/skillscreate-workplace/scripts/link-skills.sh aiforbio-paper-reading
```

Links into `~/.cursor/skills`, `~/.codex/skills`, and `~/.lightest/skills`.

### git clone

```bash
git clone https://github.com/Iayce/aiforbio-paper-reading.git ~/.cursor/skills/aiforbio-paper-reading
```

Or manual symlink:

```bash
ln -s /path/to/skillscreate-workplace/paper-read-recording/aiforbio-paper-reading \
  ~/.cursor/skills/aiforbio-paper-reading
```

### Prerequisites (user-side)

| Input | Notes |
|-------|-------|
| `full.md` | Paper body already converted — **recommended upstream**: [paperdown2md](https://github.com/Iayce/paperdown2md) (`PDF` + `full.md` + `images/` per folder) |
| `images/` | Relative image paths as in `full.md` |
| Code (optional) | Repo or scripts in the paper folder |

This skill does **not** convert PDFs (`mineru` / `pdf`) or run formal peer review (`peer-review`).

## Pipeline with paperdown2md (recommended)

```bash
# 1) Download + MinerU → full.md + images/
bash ~/.cursor/skills/paperdown2md/scripts/run.sh -o "./papers" --name "HE2RNA" "<arxiv-or-doi>"

# 2) Deep reading record (agent invokes this skill)
# → ./papers/HE2RNA/HE2RNArecord.md
```

If the user only has a PDF or URL, **invoke `paperdown2md` first**, then this skill.

## Usage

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

- **[paperdown2md](https://github.com/Iayce/paperdown2md)** — **upstream**: download PDF → `full.md` + `images/` (use before this skill when input is not Markdown yet)
- `mineru` / `pdf` — PDF to Markdown only (no download pipeline)
- `peer-review` — formal manuscript review
- `lightread-cli` — literature search & metadata

## License

MIT — see [LICENSE](LICENSE).
