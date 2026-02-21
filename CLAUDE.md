# Ralph Project Memory

Autonomous AI development loop using Claude Code.

## Commands

```bash
./ralph.sh           # Run loop (default: 10 iterations)
./ralph.sh 20        # Run with custom max iterations
```

## Key Files

- `prd.json` - Current task list (stories with `passes: true/false`)
- `progress.txt` - Append-only learnings across iterations
- `prompt.md` - Instructions for each iteration

## Workflow

1. `/prd` skill creates PRD markdown in `tasks/`
2. `/ralph` skill converts PRD to `prd.json`
3. `./ralph.sh` runs autonomous loop until all stories pass

## Conventions

- One story per iteration
- Stories must fit in one context window
- Order: schema → backend → UI
- All commits must pass quality checks
- Append learnings to `progress.txt`
- Add reusable patterns to "Codebase Patterns" section in `progress.txt`

## Stop Signal

When all stories have `passes: true`, output:
```
<promise>COMPLETE</promise>
```
