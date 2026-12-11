# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project state

Freshly initialized Node.js package (`npm init` defaults). No source files, dependencies, or git repo yet.

- Module system: CommonJS (`"type": "commonjs"`), so use `require` / `module.exports`, not `import`.
- Entry point: `index.js` (declared in `package.json`, not yet created).

## Roles (source of truth)

- `docs/roles.md` defines all 11 roles and their permissions. Read it before writing any page spec, feature spec, API schema, Prisma schema or permission seed.
- Role keys in that file are the exact `Role` table keys used by the API and database. Never redefine roles elsewhere; link to it.

## Commands

- `node index.js`: run the entry point once it exists.
- `npm test`: placeholder only; it prints an error and exits 1. No test runner is configured.

Update this file once real scripts, dependencies, or structure are added.
