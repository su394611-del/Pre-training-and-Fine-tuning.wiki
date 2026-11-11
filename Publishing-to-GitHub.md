# Publishing to GitHub

The project source code and the GitHub Wiki are **two separate Git repositories**. Uploading a ZIP to GitHub does not extract it. The ZIPs are packaging artifacts to extract on your own machine.

## 1. Publish code

Create or use your normal repository (example `https://github.com/OWNER/Pre-training-and-Fine-tuning`). Clone it into a fresh folder, copy the extracted `Pre-Training-and-Fine-Tuning/` project **contents** into that checkout (excluding `original_sources/data.zip` if third-party dataset rights are unresolved), review `.gitignore`, then `git add`, `git commit`, and `git push`. Do not overwrite existing remote branches or force-push.

## 2. Initialize the Wiki

On GitHub, enable **Settings → General → Features → Wikis**, open the Wiki tab, and save a first `Home` page. The Wiki remote is `https://github.com/OWNER/REPO.wiki.git`.

## 3. Publish Wiki documentation (Windows)

From the extracted **project root** (the directory containing `wiki/` and `scripts/`):

```powershell
.\scripts\publish-wiki.cmd -Owner "OWNER" -Repository "REPO" -DryRun
.\scripts\publish-wiki.cmd -Owner "OWNER" -Repository "REPO"
```

The script clones the existing Wiki into a unique OS temporary folder, copies only `.md` pages, shows the diff, and asks for the exact confirmation text `PUBLISH`. It does **not** modify the ordinary code repository or remove remote pages not in the package.

## 4. Check links

- Code: `https://github.com/OWNER/REPO`
- Wiki: `https://github.com/OWNER/REPO/wiki`
- High-Level Design: `https://github.com/OWNER/REPO/wiki/High-Level-Design`
- Low-Level Design: `https://github.com/OWNER/REPO/wiki/Low-Level-Design`

If you prefer Git directly, clone `https://github.com/OWNER/REPO.wiki.git` into its own directory, copy `wiki/*.md` to its root, then commit and push after reviewing `git status` and `git remote -v`.
