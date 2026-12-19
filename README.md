# PersonalOS

I built a Python command-line tool that turns Markdown notes into a project dashboard, a relationship graph and JSON files an AI assistant can read. Change a task once and regenerate all three views. Git keeps the history of what changed.

[Browse the sample dashboard](views/dashboard.md) · [See a project export](exports/context/per-project/local-habit-tracker.json) · [Explore the CLI](cli/personalos/main.py)

## Follow one task through the system

The fictional [Local Habit Tracker](entities/projects/local-habit-tracker.md) has a task called [Design Habit Tracker Schema](entities/tasks/design-habit-tracker-schema.md). Its YAML header stores the project ID and status. The rest of the file is free-form design notes.

1. The [validator](cli/personalos/validator.py) checks the structured fields against [JSON schemas](schema/).
2. The [generators](cli/personalos/generators.py) group the task under its project on the dashboard, draw the link in [Mermaid](views/graph.mmd) and include the task in the project's JSON.
3. [Golden tests](tests/test_golden.py) compare generated results with saved examples. [CI](.github/workflows/) also rebuilds the checked-in views and flags stale files.

## Try it locally

Use Python 3.10 or later in a virtual environment. The starter includes fictional records.

```bash
git clone https://github.com/VJDiPaola/PersonalOS.git
cd PersonalOS
python -m pip install -e .
personalos validate
personalos generate all
personalos check
```

Change `status: todo` to `status: in_progress` in the [sample task](entities/tasks/design-habit-tracker-schema.md). Run `personalos diff` to preview the change, then `personalos generate all` to write it. Edit the source records in `entities/`. PersonalOS rebuilds `views/` and `exports/`.

To start a project of your own, run `personalos new project "My Project"`. Keep real personal records and their exports in a private copy.

## Record types

| Type | Prefix | Lifecycle states |
|------|--------|------------------|
| Project | `prj_` | idea → active → building → deploy_ready → shipped → reviewed → archived |
| Task | `tsk_` | todo → in_progress → blocked → done → archived |
| Tool | `tool_` | active → evaluating → retired |
| Contact | `contact_` | active → inactive |
| Application | `app_` | draft → applied → interviewing → offer → accepted → rejected → withdrawn |
| Decision | `dec_` | open → decided → revisited → archived |
| Review | `rev_` | draft → published → archived |

## CLI commands

```text
personalos init              Scaffold directory structure
personalos new <type> "…"    Create entity from schema template
personalos validate          Check entities against schemas
personalos check             Validate + structural checks
personalos generate all      Generate dashboard, graph, exports
personalos generate dashboard
personalos generate contexts
personalos generate graph
personalos review            Create a weekly review
personalos archive --dry-run List archivable entities
personalos doctor            Diagnose setup issues
personalos diff              Preview generator changes
```

## Configuration

Customize via `personalos.toml`:

```toml
[id_prefixes]
project = "prj_"
task = "tsk_"

[directories]
entities = "entities"
views = "views"
exports = "exports"
```

## Development

PersonalOS runs locally. [GitHub Actions](.github/workflows/ci.yml) tests the CLI on Linux, macOS and Windows. The [Vercel configuration](vercel.json) disables automatic web deployments because the starter has no HTTP entry point.

```bash
python -m pip install pytest
python -m pytest tests -q
```

[Architecture](docs/architecture.md) · [Schema reference](docs/schema.md) · [Quickstart](docs/quickstart.md) · [Design goals](docs/blueprint.md) · [Contributing](CONTRIBUTING.md)

## License

MIT
