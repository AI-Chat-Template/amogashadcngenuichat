# Changes Made for Windows Compatibility

## 1. `package.json` — Fix `&&` operator and workspace deps

**Problem:** The original `dev` script used `pnpm generate:prompt && next dev`.
- `&&` is a bash/Unix operator — breaks in Windows CMD and PowerShell
- `workspace:*` deps reference the monorepo — don't work as a standalone install

**Fix:**
- Replaced `workspace:*` with real npm version numbers for all 3 `@openuidev` packages
- Added `npm-run-all` as a devDependency
- Replaced `&&` chaining with `run-s` (sequential runner that works on all OS)
- Split `dev` into `dev` → `generate:prompt` + `next:dev`
- Split `build` into `build` → `generate:prompt` + `next:build`

## 2. `.gitattributes` — Force LF line endings

**Problem:** Windows Git defaults to CRLF line endings.
The OpenUI Lang parser is newline-sensitive — CRLF in `system-prompt.txt`
causes silent parsing failures and broken UI rendering.

**Fix:** Added `.gitattributes` enforcing LF for all text files.

## 3. `.env.example` — Safe env file template

**Problem:** No template existed. Developers using Windows Notepad
to create `.env.local` add a BOM (byte order mark) that breaks Next.js env parsing.

**Fix:** Added `.env.example` with instructions to use VS Code for editing.

## 4. `.gitignore` — Proper ignore rules

**Problem:** No `.gitignore` was present in the example subfolder.

**Fix:** Added standard Next.js + Windows `.gitignore` including
`Thumbs.db`, `desktop.ini`, and IDE folders.

## 5. `README-WINDOWS.md` — Step-by-step Windows guide

**Problem:** Original README assumed Linux/Mac environment.

**Fix:** Added dedicated Windows setup guide with troubleshooting section.

---

## Files NOT Changed

All application code is unchanged:
- `src/app/` — all pages and API routes
- `src/components/` — all UI components
- `src/lib/` — all OpenUI component library files
- `src/generated/system-prompt.txt` — included as-is (no regeneration needed)
- `next.config.ts`, `tsconfig.json`, `postcss.config.mjs` — unchanged
