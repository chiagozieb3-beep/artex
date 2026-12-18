# ARTEX zero-cost validation plan

This branch is for validating the existing full ARTEX build without changing application features or runtime behaviour.

## Preservation rule

- Keep all application source, agent prompts, skills, tools, browser automation, recon integrations, API routes, UI, and runtime configuration unchanged.
- Do not remove or disable ARTEX capabilities to make tests pass.
- Keep validation infrastructure separate from application code.
- Do not add paid API keys, cloud resources, or deployment credentials.

## Validation

The existing `.github/workflows/build.yml` already defines the project's Go tests, web console build and end-to-end check, integration tests, safe Docker image build, implant-indicator verification, api-recon smoke test, and internal-network runtime smoke test.

A push to this branch should cause that existing workflow to run if GitHub Actions is enabled for this fork. GitHub-hosted runners are temporary; a passing run is a build/test result, not a continuously hosted ARTEX service.

## Safety boundary

Use only isolated test fixtures and systems owned by the operator or covered by explicit written authorization. Do not scan public targets as part of CI. Keep test services on the internal CI network; do not publish the console or recording proxy to the internet.

## Cost boundary

Use only the standard GitHub Actions allowance available to a public repository. Do not provision Railway, paid hosting, paid model APIs, or other billable infrastructure.
