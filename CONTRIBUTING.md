> **Customize this file**: Tailor this template to your project by noting specific contribution types you're looking for, adding a Code of Conduct, or adjusting the writing guidelines to match your style.

# Contribute to the documentation

Thank you for your interest in contributing to our documentation! This guide will help you get started.

## How to contribute

### Option 1: Edit directly on GitHub

1. Navigate to the page you want to edit
2. Click the "Edit this file" button (the pencil icon)
3. Make your changes and submit a pull request

### Option 2: Local development

1. Fork and clone this repository
2. Install the Mintlify CLI: `npm i -g mint`
3. Create a branch for your changes
4. Make changes
5. Navigate to the docs directory and run `mint dev`
6. Preview your changes at `http://localhost:3000`
7. Commit your changes and submit a pull request

For more details, see the [ProofForge repo](https://github.com/DaviRain-Su/proof_forge)
and its [development standards](https://github.com/DaviRain-Su/proof_forge/blob/main/docs/development-standards.md).

## ProofForge-specific notes

- The **English engineering docs** in the
  [ProofForge repo](https://github.com/DaviRain-Su/proof_forge) `docs/`
  directory are the authoritative source. This Mintlify site is a mirror.
  Update the source repo first, then sync changes here.
- Chinese pages are either translations (`.zh.md` files synced from the source
  repo's `docs/zh/`) or native Chinese analysis documents. Do not introduce
  independent engineering policy in Chinese pages.
- Keep CLI flags, target ids, capability ids, and file paths in code
  formatting and untranslated in Chinese pages.
- When writing MDX, keep `<placeholder>` tokens (like `--target <id>`) inside
  backtick inline code or fenced code blocks — stray `<word>` outside code is
  parsed as JSX and breaks the build.

## Writing guidelines

- **Use active voice**: "Run the command" not "The command should be run"
- **Address the reader directly**: Use "you" instead of "the user"
- **Keep sentences concise**: Aim for one idea per sentence
- **Lead with the goal**: Start instructions with what the user wants to accomplish
- **Use consistent terminology**: Don't alternate between synonyms for the same concept
- **Include examples**: Show, don't just tell
