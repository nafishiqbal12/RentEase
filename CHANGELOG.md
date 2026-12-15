# Changelog

All notable changes to this project are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
and the project uses [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added

- M1: CI pipeline on every pull request and push to `master`: frozen install,
  typecheck, ESLint, oxfmt format check, build, gitleaks secret scan of the
  full history and Trivy dependency scan (fails on HIGH/CRITICAL).
- M1: `typecheck`, `lint` and `format:check` scripts, ESLint flat config.
- M1: README, MIT license, pull request and issue templates, Dependabot for
  npm and GitHub Actions.
- Latest prototype version imported into `master` (#13): property search
  filters, payment methods, lease activation, maintenance, complaint and
  review workflows, realtime messaging, 17 more migrations, local Supabase
  config and demo seed scripts.

### Changed

- M1: package renamed to `rentease`; pnpm pinned to 10.34.3.
- M1: plain Vite config and static `index.html` replace the Figma Make
  plugins.
- M1: source formatted with oxfmt 0.83.0.

### Removed

- M1: Figma Make tool files (`.figma/`, `CLAUDE.md`, `AGENTS.md`,
  `guidelines/`) and the unused `@figma/astraui-kit` package.

### Security

- M1: vite upgraded to 8.4.4 and source-map-js to 1.3.0; removing
  `@figma/astraui-kit` drops a vulnerable react-router. `pnpm audit` reports
  no known vulnerabilities.
- The imported demo runbook no longer contains a demo password; demo
  passwords come only from the `DEMO_PASSWORD` environment variable.
