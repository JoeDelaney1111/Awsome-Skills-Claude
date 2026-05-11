# CLAUDE.md — Awesome Claude Code

## What This Repo Is

A curated, community-maintained list of Claude Code resources: slash commands, CLAUDE.md files, CLI tools, workflows, and guides. The visible README is **auto-generated** from a CSV data source — never edit it by hand.

## Critical Constraint: Never Edit README.md Directly

`README.md` and all files in `README_ALTERNATIVES/` are generated outputs. Editing them directly will be overwritten on the next `make generate` run, and the pre-commit hook will reject commits where the README doesn't match the CSV. Always update `THE_RESOURCES_TABLE.csv` instead.

## Repository Structure

```
awsome-skills-claude/
├── THE_RESOURCES_TABLE.csv      # Single source of truth for all resources
├── acc-config.yaml              # README style config (root style, style order)
├── Makefile                     # All dev commands
├── pyproject.toml               # Python project config, deps, tool settings
├── .pre-commit-config.yaml      # Pre-commit hooks (ruff, tests, readme check)
├── .python-version              # Required Python version (3.11+)
├── README.md                    # GENERATED — do not edit
├── README_ALTERNATIVES/         # GENERATED — style variants
├── scripts/                     # Python package for all tooling
│   ├── readme/                  # README generation pipeline
│   │   ├── generate_readme.py   # Entry: python -m scripts.readme.generate_readme
│   │   ├── generators/          # Per-style README generators
│   │   ├── helpers/             # TOC asset generation, etc.
│   │   ├── markup/              # Markup building blocks
│   │   └── svg_templates/       # SVG badge templates
│   ├── categories/              # Category management
│   │   ├── add_category.py      # Interactive category adder
│   │   └── category_utils.py    # Shared category utilities
│   ├── badges/                  # Badge SVG generation
│   ├── ids/                     # Resource ID generation
│   ├── maintenance/             # Maintenance utilities
│   ├── resources/               # Resource downloading & sorting
│   ├── ticker/                  # Repo ticker (GitHub stats SVG)
│   ├── utils/                   # Shared utilities (git, github, etc.)
│   ├── validation/              # Link validation
│   └── testing/                 # Integration test helpers
├── tools/
│   └── readme_tree/             # Docs tree updater
├── tests/                       # pytest test suite
├── data/
│   ├── repo-ticker.csv          # Current GitHub repo stats
│   └── repo-ticker-previous.csv # Previous snapshot for delta display
├── resources/                   # Hosted copies of submitted resources
│   ├── claude.md-files/
│   ├── slash-commands/
│   ├── official-documentation/
│   └── workflows-knowledge-guides/
├── assets/                      # Static images and visual assets
├── templates/                   # Template files used by generators
├── docs/                        # Documentation
└── .claude/
    └── commands/
        └── evaluate-repository.md  # /evaluate-repository slash command
```

## Development Setup

```bash
python3 -m venv venv
source venv/bin/activate
pip install -e ".[dev]"
pre-commit install
```

Requires Python 3.11+. The Makefile uses `venv/bin/python3` locally and `python3` in CI (detected via `$CI=true`).

## Common Workflows

### Adding a resource

1. Run `make generate-resource-id` to get a unique ID
2. Add the resource as a new row in `THE_RESOURCES_TABLE.csv`
3. Run `make sort` to sort the CSV correctly
4. Run `make generate` to regenerate all READMEs
5. Run `make test` to verify everything passes

### Adding a category

```bash
make add-category
# or with explicit args:
make add-category ARGS='--name "My Category" --prefix mycat --icon 🎯'
```

### Regenerating READMEs

```bash
make generate           # Sort CSV then regenerate all READMEs
make test-regenerate    # Regenerate from scratch, fail if diff (requires clean tree)
```

### Validating links

```bash
make validate                         # Validate all links in CSV
make validate-single URL=https://...  # Validate one URL
make validate MAX_LINKS=50            # Limit to N links
```

### Changing the README style

Edit `acc-config.yaml`:
- `readme.root_style` — which style becomes `README.md` (options: `extra`, `classic`, `awesome`, `flat`)
- `style_order` — left-to-right order in the style selector

Then run `make generate`.

## Make Commands Reference

| Command | Description |
|---------|-------------|
| `make test` | Run pytest test suite |
| `make coverage` | Run tests with coverage report |
| `make format` | Lint and format with ruff (fix mode) |
| `make format-check` | Check formatting without fixing |
| `make mypy` | Run mypy type checks |
| `make ci` | format-check + mypy + test + docs-tree-check |
| `make generate` | Sort CSV then regenerate all READMEs |
| `make sort` | Sort `THE_RESOURCES_TABLE.csv` |
| `make validate` | Validate all resource URLs |
| `make add-category` | Interactive category addition |
| `make generate-resource-id` | Generate a unique resource ID |
| `make download-resources` | Download hosted copies from GitHub |
| `make docs-tree` | Update the file tree in README-GENERATION |
| `make docs-tree-check` | Verify file tree is up to date (used in CI) |
| `make clean` | Remove caches and test artifacts |
| `make clean-all` | Clean + remove venv |

## Pre-commit Hooks

Hooks run automatically on `git commit` — never skip with `--no-verify`:

1. **Standard checks** — large files, case conflicts, merge conflicts, YAML/JSON validity, private keys, line endings
2. **ruff** — lint and format Python (auto-fix enabled)
3. **make test** — full pytest suite must pass
4. **check-readme-generated** — runs `make generate` and verifies `README.md` is unchanged

If a hook fails, fix the issue and create a **new** commit.

## Code Style & Conventions

- **Formatter/linter**: ruff (line length 100, Python 3.11 target)
- **Imports**: isort-compatible; `scripts` is treated as first-party
- **Type checking**: mypy (full annotations expected across `scripts/` and `tests/`)
- Comments only when the WHY is non-obvious — never explain what the code does
- `scripts/archive/` is excluded from both ruff and mypy
- `__init__.py` unused imports (F401) are allowed

## Testing

```bash
make test      # Run all tests
make coverage  # Run with coverage (HTML in htmlcov/, XML at coverage.xml)
```

Key test files:
- `test_generate_readme.py` — README generation logic
- `test_sort_resources.py` — CSV sorting behaviour
- `test_flat_list_generator.py` — flat-style README generation
- `test_validate_links.py` — link validation
- `test_category_utils.py` — category management

`tests/conftest.py` defines shared fixtures. `tests/fixtures/` holds shared test data.

The file `tests/temp-verify-override-autolock.temp.py` uses a `.temp.py` suffix and is excluded from normal test discovery.

## Environment Variables

| Variable | Purpose |
|----------|---------|
| `GITHUB_TOKEN` | GitHub API token — required to avoid rate limiting during validation and `download-resources` |
| `CI` | Set to `true` in CI; switches Python path from `venv/bin/python3` to `python3` |

## README Styles

Four styles, each with its own generator under `scripts/readme/generators/`:

| Style | Description |
|-------|-------------|
| `awesome` | Default — visual badges and structured category layout |
| `extra` | Extended version with additional metadata |
| `classic` | Traditional markdown list format |
| `flat` | Full A-Z listing of all resources |

Active root style is controlled by `readme.root_style` in `acc-config.yaml`.

## Custom Slash Command

`.claude/commands/evaluate-repository.md` provides `/evaluate-repository` — a structured security and quality review prompt for evaluating Claude Code repos submitted to this list. It covers code quality, security, documentation, functionality, and hygiene. Pass a repo name via `$ARGUMENTS`, or it defaults to the current repo.

## Data Files

- **`THE_RESOURCES_TABLE.csv`** — Authoritative resource registry. All columns are consumed by generation scripts. Do not reorder columns.
- **`data/repo-ticker.csv`** — Current GitHub star/fork counts for featured repos, used to generate the animated ticker SVG.
- **`data/repo-ticker-previous.csv`** — Previous snapshot for computing deltas in the ticker display.
