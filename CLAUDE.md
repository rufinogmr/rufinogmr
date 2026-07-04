# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

`rufinogmr/rufinogmr` is a **GitHub profile repository** — a special repo whose name matches the
owner's username. GitHub renders its `README.md` directly on the user's public profile page
(https://github.com/rufinogmr). It is not an application, library, or service.

## Repository structure

```
.
└── README.md   # The entire content of the repo; rendered on the GitHub profile page
```

There is no source code, no package manifest, no build tooling, no tests, and no CI configured.
Everything of substance lives in the single `README.md` file.

## `README.md` contents

The README is written in Portuguese and follows a standard "profile README" layout:

- **Header** — name, title/tagline, and badge links (LinkedIn, email, location).
- **Sobre mim** — a short bio/summary of the author's background (10+ years in
  Management/Operations/Finance, transition into automation and AI).
- **Minhas Habilidades (Tech Stack)** — skill badges grouped into three categories:
  - *Automação & RPA*: Python, VBA, Google Apps Script
  - *Inteligência Artificial*: OpenAI API, Google Gemini
  - *Dados & Desenvolvimento*: SQL, Power BI, Node.js, React
- **Projetos em Destaque** — highlighted projects, each with a problem/solution/impact writeup and
  a link to the project's own repository (e.g. `Files-on`, `FinanceFlow`). Those projects live in
  separate repos, not here.
- **O que estou buscando** — a closing call-to-action describing the roles being sought and contact
  info.

Badges use `img.shields.io` badge URLs (`style=for-the-badge` / `style=flat-square`, with `logo=`
and `logoColor=` params) — keep this style consistent if adding new badges.

## Working conventions

- **Treat `README.md` as the only deliverable.** Changes to this repo are almost always edits to
  that file's content, formatting, or badges.
- **Preserve the Portuguese language** and the existing tone (first-person, professional but warm)
  unless the user explicitly asks for a translation or rewrite.
- **Preserve the `<div align="center">` header block and badge-based styling** — this is a visual
  profile page, so Markdown rendering/appearance matters more than in a typical codebase.
- **Project links point to other repositories** owned by the same user (e.g.
  `github.com/rufinogmr/Files-on`, `github.com/rufinogmr/FinanceFlow`). Do not assume those
  projects' code is present here.
- There is no build, lint, or test step to run — verification is visual (does the Markdown render
  correctly on GitHub / in a Markdown previewer).

## Git workflow

- Default branch: `main`.
- No CI/CD, no required checks, no PR template in this repository.
- Commit messages in the existing history follow a `type: summary` style (e.g.
  `docs: add professional profile README showcasing automation and AI expertise`); follow that
  convention (`docs:`, `fix:`, etc.) for new commits.
