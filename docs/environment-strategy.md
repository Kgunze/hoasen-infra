# Environment Strategy

## Environments

| Environment | Purpose        | Approval      |
|------------|----------------|---------------|
| dev        | Local / dev    | Optional      |
| staging    | Pre-production | CI / automated |
| production | Live           | Manual approval |

## Rules

- **dev**: Use `docker-compose.dev.yml`; placeholder credentials only. Not for production.
- **staging**: Use `docker-compose.staging.yml`; credentials from env/secrets. No production data.
- **production**: No compose in this repo; use your orchestration platform and secret management.

## Governance

- No secrets in repository.
- All production changes require manual approval.
- All deployments must pass CI checks.
