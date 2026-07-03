# ProofForge Docs

The Mintlify documentation site for **ProofForge** — a Lean-first multi-chain
smart contract platform.

## What's here

- **`docs.json`** — Mintlify configuration (bilingual navigation, branding).
- **English pages** (root + `concepts/`, `targets/`, `rfcs/`, `reference/`) —
  synced from the [ProofForge repo](https://github.com/DaviRain-Su/proof_forge)
  `docs/` directory.
- **`zh/`** — Chinese mirror: translations of the English docs plus native
  Chinese analysis documents.

## Source of truth

The English engineering docs in the ProofForge repo are authoritative. This
site is a Mintlify-rendered mirror. Update the source repo first, then sync
changes here.

## Develop locally

Install the [Mintlify CLI](https://www.npmjs.com/package/mint) (requires
Node.js 20 or 22 LTS):

```sh
npm i -g mint
```

Preview:

```sh
mint dev
```

Open `http://localhost:3000`.

Check for broken links:

```sh
mint broken-links
```

## Deploy

This repo is connected to Mintlify. Push to `main` and the site updates
automatically.