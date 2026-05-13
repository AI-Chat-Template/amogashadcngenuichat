# shadcn-chat — Windows Setup Guide

## Prerequisites

Install these once on your Windows machine:

1. **Node.js 20 LTS** — https://nodejs.org (choose LTS version)
2. **Git for Windows** — https://git-scm.com
3. **VS Code** — https://code.visualstudio.com (recommended editor)

After installing Node.js, open **PowerShell** and run this once:
```powershell
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
```

---

## Setup Steps

### 1. Install dependencies
Open PowerShell in the project folder and run:
```powershell
npm install
```

### 2. Create your environment file
In VS Code, create a new file called `.env.local` in the project root and add:
```
OPENAI_API_KEY=sk-your-openai-key-here
```
> ⚠️ Do NOT use Windows Notepad — it adds invisible characters that break the app.
> Use VS Code to create and edit this file.

### 3. Run the dev server
```powershell
npm run dev
```

Open your browser at: **http://localhost:3000**

---

## Running Two Projects Simultaneously

If you have another OpenUI project running on port 3000, run this one on a different port.

Edit `package.json` and change the `next:dev` script:
```json
"next:dev": "next dev -p 3001"
```

Then open: **http://localhost:3001**

---

## Build for Production (Vercel)

```powershell
npm run build
npm run start
```

---

## Troubleshooting

**`npm` not recognised** → Reinstall Node.js and restart PowerShell

**`'next' is not recognised`** → Run `npm install` again

**Port already in use** → Change port in package.json as shown above

**Blank page / no response from AI** → Check `.env.local` exists and has your API key

**`generate:prompt` fails** → Safe to ignore on first run — `system-prompt.txt` is already included.
To skip it: change `"dev": "next dev"` in package.json temporarily.

---

## What Was Changed From Original (Linux) Repo

See `CHANGES.md` for full list of modifications made for Windows compatibility.
