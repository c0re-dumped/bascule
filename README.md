# Bascule

Over-the-air firmware updates for connected devices.

## Layout

| Folder | Content |
| --- | --- |
| `contracts/` | Message formats, OpenAPI, SQL schema (the shared part) |
| `firmware/` | agent-core (portable), ESP-IDF app, HAL |
| `server/` | Go backend |
| `web/` | SvelteKit |
| `android/` | Kotlin app |
| `tools/` | fo-sign, check-in simulator |
| `docs/adr/` | Architecture decisions |

## Workflow

- One branch per task (`feat/...`, `fix/...`), one PR per task with `Closes #n` in the description.
- A teammate reviews every PR; nobody merges their own.
