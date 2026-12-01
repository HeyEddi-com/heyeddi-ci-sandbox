# Engineering docs

Living notes for **KISS, YAGNI, DRY, SOLID**: maintained by `@engineering-excellence`.

| File | Purpose |
|------|---------|
| `architecture.md` | How the system works: modules and data flow |
| `reuse-catalog.md` | What already exists: do not rebuild |
| `decisions.md` | Engineering ADRs |
| `budget.json` | Cost gate limits and usage assumptions (`estimate_change_cost.py`) |

Run `audit_engineering.py --check` before merge on non-trivial changes.
