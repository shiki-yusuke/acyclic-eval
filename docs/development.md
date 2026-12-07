# Development

## Requirements

Use the latest patch of Node.js 22, 24, or 26 and its bundled npm. CI runs
the development checks on these three lines. The CLI and library require
Node.js 22.12.0 or later. CI installs and exercises the tarball on exactly
22.12.0 in a separate runtime smoke test.

`npm run typecheck` uses the Node.js 22 type definitions to match the
minimum supported major version.

## Setup and checks

Put test suites under `test/`. Both `npm test` and `npm run test:watch`
discover tests there, so local backups elsewhere in the checkout stay
outside the test run.

```bash
npm ci
npm run typecheck
npm test
npm run build
npm run check:docs
npm run verify:package
```

`npm run demo` runs the built toy pipeline in a temporary directory. It needs
no network after dependencies are installed. `npm run verify:package` builds,
packs to a temporary directory, rejects unwanted package content, creates a
fresh npm consumer, and executes the published-package quickstart against the
tarball.

The npm package includes the compiled core and the toy, rule-based judge,
and LLM adapter examples. A new example is available from a source checkout
until its compiled files are explicitly added to the package and verified.

Use `npm pack --dry-run` for a quick file-list inspection. Do not publish from
this command path; release preparation and npm Trusted Publishing setup are
documented in [releasing.md](./releasing.md).

## Documentation changes

Run `npm run check:docs`. It verifies local Markdown targets and requires the
English and Japanese READMEs to share the same quickstart command block and
`docs-sync` marker. Update both READMEs, their marker, and the PR checklist
when a first-use command changes.

## Sensitive reproductions

Never attach unredacted prompts, transcripts, local paths, `.env` files,
tokens, or `observations.jsonl` to an issue or pull request. Describe how to
create a minimal sanitized fixture instead.
