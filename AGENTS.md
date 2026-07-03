# Documentation project instructions

## About this project

- This is the **ProofForge** documentation site, built on
  [Mintlify](https://mintlify.com).
- ProofForge is a Lean-first multi-chain smart contract platform. The source
  repository is
  [DaviRain-Su/proof_forge](https://github.com/DaviRain-Su/proof_forge).
- Pages are MDX files with YAML frontmatter.
- Configuration lives in `docs.json`.
- Run `mint dev` to preview locally.
- Run `mint broken-links` to check links.

## Site structure

The site is bilingual (English + Chinese) using Mintlify's `navigation.languages`
array in `docs.json`:

- English (default): root-level pages + `concepts/`, `targets/`, `rfcs/`,
  `reference/`.
- Chinese: mirrors the English structure under `zh/`, plus a "中文分析" group
  for native Chinese analysis docs.

The English engineering docs are the authoritative source (synced from the
ProofForge repo's `docs/` directory). Chinese pages are either translations of
the English docs or native Chinese analysis documents.

## Terminology

- "target" — a blockchain target family (EVM, Solana, NEAR, …). Use the
  canonical target id (e.g. `solana-sbpf-asm`, not "Solana sBPF").
- "portable IR" — the chain-neutral intermediate representation.
- "capability" — a feature id routed per target (e.g. `events.emit`).
- "Gate" — a phase-boundary completion check (Gate G0, Gate P0).
- Keep CLI flags, target ids, capability ids, and file paths in code formatting
  and untranslated in Chinese pages.

## Style preferences

- Use active voice and second person ("you") in English.
- Keep sentences concise — one idea per sentence.
- Use sentence case for English headings.
- Bold for UI elements: Click **Settings**.
- Code formatting for file names, commands, paths, and code references.
- For Chinese pages, follow the source repo's
  `scripts/i18n/glossary.json` for term consistency.

## Content boundaries

- The English engineering docs are authoritative. Do not introduce independent
  engineering policy in Chinese pages.
- Pages labeled "Planned" or "Research" describe work not yet implemented in
  the source repo — keep those labels.
- The source of truth for each topic lives in the ProofForge repo's `docs/`
  directory; this site is a mirror. Update the source repo first, then sync.

## MDX caveat

Markdown content inside MDX is parsed as JSX-like syntax. Stray `<word>`
placeholders (e.g. `--target <id>`) outside code blocks get parsed as JSX tags
and break the build. Keep such placeholders inside backtick inline code or
fenced code blocks.