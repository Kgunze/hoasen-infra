# Secret Rotation Policy

## Principles

- No secrets are stored in this repository.
- All production secrets are managed via a secrets manager or CI/CD secrets.

## Rotation Cadence

- Database and service credentials: per environment policy (e.g. quarterly or on personnel change).
- API keys and webhook secrets: rotate when compromised or per provider recommendation.
- JWT/encryption keys: follow application security guidelines; coordinate with deployments.

## Process

1. Generate new secret in secure store.
2. Update application/config to use new secret (via env or secrets backend).
3. Deploy or restart with new secret.
4. Revoke or expire old secret after verification.
