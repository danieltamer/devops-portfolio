# CLAUDE.md

Instructions for Claude Code when working in this repository.

## Purpose

Public portfolio of hands-on Cloud/DevOps projects (AWS, IaC, CI/CD, monitoring).
Each project should be small, reproducible, and explained so a reviewer or client can run it.

## Sanitization rule (most important)

This repo is PUBLIC. Everything here must be fictional or generic.

- NEVER add real company code, configs, architecture, account IDs, ARNs, hostnames, emails, ticket data, or customer data from any employer.
- Use fictional names (e.g. `acme-alerts`, `demo-service`), example account IDs (`123456789012`), and placeholder values.
- NEVER commit secrets: no `.env`, keys, tokens, or credentials. Use `.env.example` with placeholders instead.
- If something looks like it came from a real work system, stop and ask before adding it.

## Conventions

- One folder per project: `projects/<project-name>/`, each with its own `README.md`.
- Each project README has: Objective, Architecture (diagram or bullet list), Prerequisites, How to deploy, How to test, How to clean up, Cost notes.
- Infrastructure as code over console clicks. Prefer widely used, maintained tools.
- Keep AWS costs near zero: free tier where possible, and always include a cleanup step.
- Commit messages: short, imperative (e.g. `Add Lambda alert forwarder`).
- Work on a branch and open a pull request; do not push directly to `main`.

## Working style

- Explain what you change and why, in simple words. Small steps.
- Ask before pushing, creating repos, or merging.
