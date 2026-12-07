# Unity Source & Playable Build Deployment Guide
**Project:** `Mystery of the Forest: Hidden Village`  
**Target GitHub Repository:** `https://github.com/1n1nJirath/Mystery-of-the-Forest-Hidden-Village`

Replace the placeholders below with your local directories:
- `<UNITY_PROJECT_DIR>`: Root directory of your Unity project containing `Assets/`, `Packages/`, and `ProjectSettings/`
- `<BUILD_OUTPUT_DIR>`: Directory containing your compiled Windows playable build
- `<PORTFOLIO_DIR>`: Local directory of this portfolio repository

---

## Part 1: Push Clean Unity Source Code (`main` Branch)

Only `Assets/`, `Packages/`, `ProjectSettings/`, `.gitignore`, and `README.md` should be pushed to `main`. Heavy auto-generated folders (`Library/`, `Temp/`, `Obj/`, `Builds/`) are excluded via `.gitignore`.

```powershell
cd "<UNITY_PROJECT_DIR>"

Copy-Item "<PORTFOLIO_DIR>\unity-repo-templates\.gitignore" -Destination ".\.gitignore" -Force
Copy-Item "<PORTFOLIO_DIR>\unity-repo-templates\README.md" -Destination ".\README.md" -Force

git init
git branch -M main
git add .gitignore README.md Assets Packages ProjectSettings
git status

git commit -m "feat: add Mystery of the Forest Unity source and system design documentation"
git remote add origin https://github.com/1n1nJirath/Mystery-of-the-Forest-Hidden-Village.git
git push -u origin main
```

---

## Part 2: Package & Upload Playable Build (`v1.0.0 - Playable Build`)

```powershell
Compress-Archive -Path "<BUILD_OUTPUT_DIR>\*" -DestinationPath "$env:USERPROFILE\Desktop\Mystery-of-the-Forest-Hidden-Village-v1.0.0-Win64.zip" -Force

gh release create v1.0.0 "$env:USERPROFILE\Desktop\Mystery-of-the-Forest-Hidden-Village-v1.0.0-Win64.zip" `
  --repo 1n1nJirath/Mystery-of-the-Forest-Hidden-Village `
  --title "v1.0.0 - Playable Build" `
  --notes "Playable Windows build for Mystery of the Forest: Hidden Village (Senior CS Project)."
```
