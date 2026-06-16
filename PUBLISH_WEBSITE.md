# Publish The Moodboard Website

This folder is now a static website. The homepage is `index.html`, which opens `moodboard.html` and uses the MP4 files in the same folder.

## Recommended: GitHub Pages

1. Log in to GitHub CLI:

```powershell
gh auth login -h github.com
```

2. Create a public repository from this folder:

```powershell
git init
git add index.html moodboard.html "Concept Video Moodboard Brief.md" *.mp4
git commit -m "Add festival concept moodboard website"
gh repo create festival-concept-moodboard --public --source . --remote origin --push
```

3. Enable GitHub Pages:

```powershell
gh api repos/:owner/festival-concept-moodboard/pages -X POST -f source.branch=main -f source.path=/
```

4. Send Norbert the GitHub Pages link shown by GitHub. It will look like:

```text
https://YOUR-GITHUB-USERNAME.github.io/festival-concept-moodboard/
```

## Alternative

Upload this full folder to Netlify Drop, Vercel, or any static hosting service. Keep all MP4 files in the same folder as `index.html` and `moodboard.html`.
