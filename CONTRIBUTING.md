# Contributing

## Branch and pull-request flow

Use `main` for stable deliveries, `dev` for integration, and short-lived feature branches:

```bash
git switch main
git pull --ff-only
git switch -c dev
git push -u origin dev
git switch -c feature/<short-description>
```

Commit with a clear verb and scope, for example `fix(risk): apply S4 night score`. Push the feature branch and open a pull request into `dev`. Run the unit suite and confirm the GitHub Actions check is green before merging. When the integrated work is ready, open a second PR from `dev` into `main`.

Do not commit `.env`, API keys, local virtual environments, or test databases. Configure `CORE_API_KEY` through repository/environment secrets for deployed environments; the Compose fallback is development-only.

## Local checks

```bash
python -m unittest discover -s tests -v
docker compose config
docker compose up --build
```
