# How to Manage Secrets

## The policy

_Never_ hardcode tokens, keys, URLs, or passwords in YAML. Use `secrets.yaml` with `!secret` everywhere possible.

## What goes in secrets

Examples of values referenced via `!secret` in [`configuration.yaml`](../../configuration.yaml):

| Secret | Used for |
| ------ | -------- |
| `bravia_videourl` | Sony Bravia web-service description URL |
| `bravia_psk` | Sony TV pre-shared key |
| `recorder_db_url` | PostgreSQL connection string |

The Home Assistant API token used by the `mise` tasks is not a `!secret`
key: it lives in `mise.local.toml` (gitignored) as `HASS_TOKEN`, per
[`mise.local.toml.example`](../../mise.local.toml.example).

## When onboarding a new integration or helper

1. Reference every sensitive value via `!secret some_key`.
2. Add the corresponding entry to `secrets.yaml`.
3. Instruct other users to update their `secrets.yaml`.

Sensitive shell/environment credentials must be kept in `/config/.ssh/` or similar secured paths.

## Related

- [Tooling reference](../reference/tooling.md)
- [Refactoring and safety](refactoring-and-safety.md)
