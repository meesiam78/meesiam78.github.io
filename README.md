# Portfolio Site (GitHub Pages)

Live site (after Pages is enabled): **https://meesiam78.github.io/**

This repository hosts a single‑page, static portfolio (`index.html`) with a dark, responsive design. Edit locally, commit, and push to publish.

---

## Prerequisites
- Git installed
- Optional: VS Code

---

## Quick Start
1. Open the repo folder locally (e.g., `C:\Users\meili\OneDrive\Desktop\git_portfolio`).
2. Ensure `index.html` exists (already provided).
3. Enable GitHub Pages (one‑time):
   - GitHub repo → **Settings → Pages** → Branch: `main`, Folder: `/ (root)` → **Save**.
4. Push changes to publish:
   ```bat
   git add -A
   git commit -m "Update site"
   git push
   ```

> Tip: If you only edited already‑tracked files, you can use `git commit -am "Message"` (skips new files).

---

## Folder Structure
```
.
├─ index.html
├─ assets/
│  ├─ profile.jpg        # Optional headshot used by the page
│  ├─ resume.pdf         # Your resume file (link wired from the page)
│  ├─ favicon.ico        # Browser tab icon (optional)
│  └─ og-image.jpg       # Social/preview image (optional)
└─ README.md
```

---

## Updating Your Resume (Recommended Flow)
1. Export/prepare your latest resume as **PDF**.
2. Replace the existing file at `assets/resume.pdf` (keep the same name).
3. Commit and push:
   ```bat
   git add assets/resume.pdf
   git commit -m "Update resume"
   git push
   ```

The HTML already links to `/assets/resume.pdf`, so no HTML edits are needed.

---

## Editing Content
- **Text & sections**: Open `index.html` and edit the About/Experience/Projects blocks.
- **Add a new project card**: Duplicate an `<article class="card">…</article>` block inside the **Selected Projects** section and change the text.
- **Email/Links**: Update the `mailto:` and social links inside the **CTA** area in the hero section if needed.

---

## Publish Workflow (CLI)
```bat
:: See changes
git status

:: Stage and commit
git add -A
git commit -m "Meaningful message"

:: Push (main is already tracking origin/main)
git push
```

---

## Publish Workflow (VS Code GUI)
1. Open the folder in VS Code.
2. Use the **Source Control** panel:
   - **+** to stage changes
   - Enter a message → **✓ Commit**
   - **… → Push**

---

## Troubleshooting
**Remote has commits you don’t have**
```bat
git pull --rebase origin main
:: resolve conflicts if any, then
git push
```

**HTTPS or proxy issues (timeouts/SSL)** → switch to SSH:
```bat
:: One-time setup (PowerShell)
ssh-keygen -t ed25519 -C "your_email@example.com"
Start-Service ssh-agent
ssh-add %USERPROFILE%\.ssh\id_ed25519

:: Add the public key to GitHub → Settings → SSH and GPG keys
:: Then point the remote to SSH:
git remote set-url origin git@github.com:meesiam78/meesiam78.github.io.git

git push -u origin main
```

**Changes don’t show on the site**
- Wait ~1–2 minutes; then hard refresh (Ctrl+F5).
- Confirm Pages is enabled (Settings → Pages) and points to `main` / root.
- Check the repo shows your latest commit on GitHub.

**Command works in PowerShell but not in cmd**
- `Get-Content`/`Set-Clipboard` are PowerShell cmdlets; use `type` in cmd.

---

## Notes
- The page uses a minimal, framework‑free HTML/CSS design for speed and simplicity.
- Keep filenames lowercase and avoid spaces for clean URLs.

---

## License
Personal portfolio content © you. Code template can be reused freely.
