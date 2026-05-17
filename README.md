# Upstash Redis Docs — Capstone Site

A 6-page documentation site built with Mintlify for the Documentation Assessment Course, Days 13-14.

## Pages

| File | Page | Diataxis type |
|---|---|---|
| `index.mdx` | Overview | Orientation |
| `getting-started.mdx` | Connect in 5 minutes | Getting Started |
| `tutorial-rate-limiter.mdx` | Build a rate limiter | Tutorial |
| `howto-cache-api.mdx` | Cache API responses | How-To |
| `api-reference.mdx` | REST API Reference | Reference |
| `troubleshooting.mdx` | Troubleshooting | Reference |

## Local preview

```bash
npm install -g mint
mint dev
```

The site runs at `http://localhost:3000`.

## Deploy

1. Push this repository to GitHub (public repo).
2. Go to [dashboard.mintlify.com](https://dashboard.mintlify.com).
3. Connect your GitHub account and select this repository.
4. Mintlify detects `docs.json` and deploys automatically.

## Mintlify components used

| Component | Where |
|---|---|
| `<CardGroup>` + `<Card>` | Overview page — navigation entry points |
| `<Steps>` + `<Step>` | Getting Started, Tutorial, How-To |
| `<Warning>` | Credential security warnings |
| `<Info>` | API reference context note |
| `<Tabs>` + `<Tab>` | API reference — curl vs SDK examples, Troubleshooting deployment platforms |

## Vale linting

```bash
vale *.mdx
```
