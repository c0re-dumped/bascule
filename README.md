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

Nobody pushes to `main`: every change is one branch, one pull request, one task (one issue).

1. Start from an up-to-date `main`:

   ```sh
   git switch main && git pull --ff-only && git switch -c <type>/<slug>
   ```

   Types: `feat`, `fix`, `chore`, `docs`, `test`, `ci`, `refactor`. The slug is short English kebab-case,
   for example `feat/sign-csr` or `fix/report-idempotency`.
2. Commit with your own git identity. Messages follow conventional commits on one short line:
   `<type>(<scope>): <description>`, with scopes `firmware`, `agent`, `server`, `web`, `android`,
   `contracts`, `tools`, `ci`, `docs`. Example: `feat(server): add device check-in route`.
3. Keep the branch current by merging `main` into it (`git fetch && git merge origin/main`). Never rebase a
   pushed branch, never force-push.
4. Push and open a pull request to `main`. Its title is the commit that lands on `main` (pull requests are
   squashed). The description says what changed and why, how it was tested, and `Closes #<issue>`. Keep it
   small and about one concern.
5. A teammate reviews. Changes to the SQL schema, the OpenAPI contract or the device message formats need the
   review of their owner.
6. The reviewer squash-merges once the pull request is approved and CI is green. Nobody merges their own
   pull request. The branch is deleted after the merge.

`main` is protected: one approving review, resolved conversations, no force-push, admins included.

This repository is public: never commit a secret, a private key, a server address or real data, not even
temporarily. Demo data is fictitious.
