# RentEase

[![CI](https://github.com/nafishiqbal12/RentEase/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/nafishiqbal12/RentEase/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

RentEase is a rental management web app with three roles:

- **Tenants** search properties, apply, view lease agreements, pay rent and raise maintenance requests and complaints.
- **Owners** list properties, review applications, track rent and handle maintenance.
- **Admins** verify properties, manage users and see transactions and reports.

Data, login and file storage run on Supabase (Postgres with row-level security).

This repository shows the app moving from a prototype to production the way a real team would do it: small Issues, reviewed pull requests and a CI pipeline that every change has to pass.

## Project history

- **Nov 2026, prototype.** The UI was prototyped with [Figma Make](https://www.figma.com/make/) and connected to Supabase. That work is the first commit and the import of the latest prototype version (PR #13).
- **From Dec 2026, production engineering.** The production engineering (tests, CI/CD, containers, IaC, AWS) is my work, added one milestone at a time. See the [Roadmap](#roadmap).

## Goals

- Take a working prototype to a production setup on AWS with a secure, automated pipeline.
- Show every step as its own Issue and pull request, with green CI before merge.
- Keep it secure by default: no stored cloud keys, secret scanning and vulnerability scanning on every change.

## Tech stack

| Area | Tools |
| --- | --- |
| Frontend | React 19, TypeScript, Vite 8, Tailwind CSS 4, `@figma/astraui` components, lucide-react icons |
| Backend | Supabase: Postgres, row-level security policies, Auth, Storage, Realtime |
| Database as code | SQL migrations in `supabase/migrations/`, local config in `supabase/config.toml` |
| Quality gates | TypeScript (`tsc --noEmit`), ESLint, oxfmt |
| CI | GitHub Actions (`.github/workflows/ci.yml`) |
| Security | gitleaks (secret scan of full history), Trivy (dependency vulnerabilities), Dependabot |

## Run locally

Requirements: Node.js 22 and pnpm 10 (versions are pinned in `.mise.toml` and `package.json`).

```bash
pnpm install --frozen-lockfile
cp .env.example .env.local   # then fill in your Supabase URL and anon key
pnpm dev                     # http://localhost:3000
```

The app needs a Supabase project with the migrations from `supabase/migrations/` applied. [`DEMO_RUNBOOK.md`](DEMO_RUNBOOK.md) explains how to apply them and seed demo data. Demo passwords are never stored in this repository; the seed script reads them from the `DEMO_PASSWORD` environment variable.

### Quality checks (the same ones CI runs)

```bash
pnpm typecheck
pnpm lint
pnpm format:check
pnpm build
```

## CI pipeline

Every pull request and every push to `master` runs three jobs:

| Job | What it checks |
| --- | --- |
| Typecheck, lint, format, build | Frozen-lockfile install, `tsc`, ESLint, oxfmt, production build |
| Secret scan (gitleaks) | The full git history for keys, tokens and passwords |
| Dependency scan (Trivy) | `pnpm-lock.yaml` for HIGH and CRITICAL vulnerabilities |

The workflow has read-only permissions, actions are pinned to commit SHAs and scanner downloads are checksum-verified.

## Roadmap

- [x] Import the latest prototype version into `master` (#3)
- [x] M1: Foundation and quality gates (#4)
- [ ] M2: Unit and component tests with coverage (#5)
- [ ] M3: Database as code, RLS tests and end-to-end smoke test (#6)
- [ ] M4: Production container with Docker and Nginx (#7)
- [ ] M5: Terraform foundation and network (#8)
- [ ] M6: Terraform app infrastructure on AWS (#9)
- [ ] M7: Continuous delivery to AWS with OIDC and SSM (#10)
- [ ] M8: Observability and operations (#11)
- [ ] M9: Docs, decision records and v1.0.0 release (#12)

## Next steps

- Tests with Vitest and React Testing Library (M2).
- Data loading on 14 screens calls `setState` inside `useEffect`. ESLint reports it as a warning; it will be refactored once tests are in place.

## Credits

- UI prototyped with Figma Make, using Figma's `@figma/astraui` component library.
- Property photos in the demo data are from [Unsplash](https://unsplash.com/).
- Icons by [Lucide](https://lucide.dev/).

## Author

Nafish Iqbal, [github.com/nafishiqbal12](https://github.com/nafishiqbal12)

## License

[MIT](LICENSE)
