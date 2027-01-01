# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**CIS Benchmark CLI** (`cis-bench`) - Command-line tool for downloading and managing CIS security benchmarks from CIS WorkBench.

- Download CIS benchmarks with browser cookie authentication
- Store as JSON (Pydantic-validated, 19 fields per recommendation)
- Export to YAML, CSV, Markdown, JSON, XCCDF (DISA STIG or CIS native)
- Search and discover 1,300+ benchmarks with platform filtering
- SQLite catalog with FTS5 full-text search

## Essential Commands

### Development
```bash
# Install with dev dependencies
pip install -e ".[dev]"

# Run full test suite (600+ tests)
pytest tests/

# Run specific test file
pytest tests/unit/test_catalog_database.py

# Run single test
pytest tests/unit/test_catalog_database.py::test_function_name -v

# Linting (auto-fix)
ruff check --fix .
ruff format .

# Security scanning
bandit -c pyproject.toml -r src/

# Pre-commit hooks (run manually)
pre-commit run --all-files
```

### CLI Usage (Testing Changes)
```bash
# Run via installed package
cis-bench --help

# Run via module (always works)
python -m cis_bench --help

# Key commands
cis-bench auth login --browser chrome
cis-bench catalog refresh
cis-bench search "ubuntu 22"
cis-bench download 23598
cis-bench export 23598 --format xccdf --style cis
cis-bench get "ubuntu 22" --format xccdf
```

### Test Markers
```bash
pytest -m unit           # Fast, isolated tests
pytest -m integration    # Component integration
pytest -m e2e            # Full CLI workflows
pytest -m architecture   # Architecture compliance
```

## Architecture

### Package Structure (src/ layout)
```
src/cis_bench/
├── cli/               # Click commands (app.py, commands/)
├── catalog/           # SQLite catalog (database, parser, search, scraper)
├── exporters/         # Format exporters + MappingEngine
│   └── configs/       # YAML mapping configs for XCCDF
├── fetcher/           # WorkBench scraper with strategy pattern
│   └── strategies/    # HTML version adapters (v1_current.py)
├── models/            # Pydantic models + xsdata XCCDF models
├── utils/             # Shared utilities (xml, parsers, transformers)
└── validators/        # XCCDF/DISA compliance validators
```

### Key Design Patterns

**Config-Driven XCCDF Export**: XCCDF field mappings defined in YAML configs (`src/cis_bench/exporters/configs/styles/`), not hard-coded. MappingEngine reads config and drives all transformations.

**Strategy Pattern (Fetcher)**: HTML parsing strategies adapt to CIS WorkBench HTML changes. Auto-detection chooses correct strategy. Add new strategy class when HTML structure changes.

**Factory Pattern (Exporters)**: Pluggable exporters implement BaseExporter interface. Register with ExporterFactory to add new formats.

### Data Flow
```
CIS WorkBench HTML
    ↓ (WorkbenchScraper + Strategy)
Pydantic Benchmark Model (19 fields per recommendation)
    ↓ (MappingEngine + YAML Config)
xsdata XCCDF Models
    ↓ (XML Serialization)
XCCDF 1.2/1.1.4 Output
```

### XCCDF Styles
- **DISA**: XCCDF 1.1.4, CCI mappings, VulnDiscussion, DoD/STIG compatible
- **CIS**: XCCDF 1.2, full CIS Controls v8, MITRE ATT&CK, enhanced namespace

## Testing

### Test Isolation
Tests automatically use isolated environment (`CIS_BENCH_ENV=test`):
- Test database: `/tmp/cis-bench-test/catalog.db`
- Production: `~/.cis-bench/catalog.db`
- Development: `~/.cis-bench-dev/catalog.db` (set `CIS_BENCH_ENV=dev`)

### Test Fixtures
All test data via fixtures in `tests/conftest.py`. NO hardcoded paths.
- `project_root`, `src_dir`, `package_dir` - Path fixtures
- `fixtures_dir`, `benchmark_fixtures`, `xccdf_fixtures` - Test data paths
- `sample_recommendation_minimal/complete` - Test data objects
- `cli_runner` - Click test runner

## Configuration

### Environment Variables
- `CIS_BENCH_ENV` - Environment (test/dev/production)
- `CIS_BENCH_BROWSER` - Default browser for auth

### Config Paths
- Session storage: `~/.cis-bench/session.json`
- Catalog database: `~/.cis-bench/catalog.db`
- Downloaded benchmarks: `~/.cis-bench/benchmarks/`

## Key Files

### Must-Read Before Modifying
- `src/cis_bench/exporters/mapping_engine.py` - Core XCCDF mapping logic
- `src/cis_bench/exporters/configs/styles/*.yaml` - Style-specific mappings
- `src/cis_bench/models/benchmark.py` - Pydantic data models
- `docs/developer-guide/mapping-engine-guide.md` - MappingEngine documentation

### Architecture Docs
- `docs/developer-guide/architecture.md` - System design
- `docs/developer-guide/data-flow-pipeline.md` - Complete data transformation
- `docs/developer-guide/how-to-add-xccdf-style.md` - Adding new XCCDF styles

## Code Standards

### Architecture Compliance
- Types and mappings MUST be in YAML config, not hard-coded
- Use `MappingEngine.get_xccdf_class()` instead of direct model imports
- No version-specific imports (xccdf_1_2, xccdf_v1_1) in exporters
- If design doc exists, follow it exactly; update design first if wrong

### Red Flags (Stop and Reconsider)
- Hard-coded type names in Python code
- Direct imports of version-specific models in exporters
- Choosing types based on if/else instead of config
- Skipping config layer to "make it work faster"

## CI/CD Workflow

### Release Process
- Semantic-release auto-triggers when CI passes on main
- `feat:` commits → minor version bump (0.4.0 → 0.5.0)
- `fix:` commits → patch version bump (0.4.0 → 0.4.1)
- Manual trigger available: `gh workflow run release.yml --ref main`

### Avoiding Race Conditions
**Rule: Batch related changes into a single PR**

Do NOT push multiple separate commits to main in quick succession. This causes race conditions where:
1. CI starts on commit A
2. Commit B pushed while CI running
3. Release triggers on old commit A, fails due to branch drift

**Correct workflow:**
- Bundle all related changes (code, docs, config) into one PR
- Wait for full CI → Release cycle before pushing more changes
- If release fails, use manual trigger after fixing

## Dependencies

### Core
- **xsdata** - XCCDF model generation from NIST XSD schemas
- **Click** - CLI framework
- **Rich** - Terminal styling and progress
- **Pydantic** - Data validation
- **browser-cookie3** - Browser cookie extraction
- **lxml** - XML processing
- **SQLModel** - SQLite database (catalog)

### Development
- **pytest** - Testing
- **ruff** - Linting/formatting
- **bandit** - Security scanning
- **pre-commit** - Git hooks

<!-- BEGIN BEADS INTEGRATION v:1 profile:minimal hash:cdcea925 -->
## Beads Issue Tracker

This project uses **bd (beads)** for issue tracking. Run `bd prime` to see full workflow context and commands.

### Quick Reference

```bash
bd ready              # Find available work
bd show <id>          # View issue details
bd update <id> --claim  # Claim work
bd close <id>         # Complete work
```

### Rules

- Use `bd` for ALL task tracking — do NOT use TodoWrite, TaskCreate, or markdown TODO lists
- Run `bd prime` for detailed command reference and session close protocol
- Use `bd remember` for durable project facts — not per-tool memory files, which fragment across accounts; keep per-operator preferences in your harness's own memory

**Architecture in one line:** issues live in a local Dolt DB; sync uses `refs/dolt/data` on your git remote; `.beads/issues.jsonl` is a passive export. See https://github.com/gastownhall/beads/blob/main/docs/core-concepts/sync-concepts.md for details and anti-patterns.

## Agent Context Profiles

The managed Beads block is task-tracking guidance, not permission to override repository, user, or orchestrator instructions.

- **Conservative (default)**: Use `bd` for task tracking. Do not run git commits, git pushes, or Dolt remote sync unless explicitly asked. At handoff, report changed files, validation, and suggested next commands.
- **Minimal**: Keep tool instruction files as pointers to `bd prime`; use the same conservative git policy unless active instructions say otherwise.
- **Team-maintainer**: Only when the repository explicitly opts in, agents may close beads, run quality gates, commit, and push as part of session close. A current "do not commit" or "do not push" instruction still wins.

## Session Completion

This protocol applies when ending a Beads implementation workflow. It is subordinate to explicit user, repository, and orchestrator instructions.

1. **File issues for remaining work** - Create beads for anything that needs follow-up
2. **Run quality gates** (if code changed) - Tests, linters, builds
3. **Update issue status** - Close finished work, update in-progress items
4. **Handle git/sync by active profile**:
   ```bash
   # Conservative/minimal/default: report status and proposed commands; wait for approval.
   git status

   # Team-maintainer opt-in only, unless current instructions forbid it:
   git pull --rebase
   git push
   git status
   ```
5. **Hand off** - Summarize changes, validation, issue status, and any blocked sync/commit/push step

**Critical rules:**
- Explicit user or orchestrator instructions override this Beads block.
- Do not commit or push without clear authority from the active profile or the current user request.
- If a required sync or push is blocked, stop and report the exact command and error.
<!-- END BEADS INTEGRATION -->
