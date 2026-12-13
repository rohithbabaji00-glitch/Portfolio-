# BIT INFO – GitHub Pages site

All files live in ONE flat folder (no sub-folders), so nothing needs path changes.

    index.html        the website (all content is in the DATA object near the bottom)
    bit-logo.jpg      BIT logo
    bit-entrance.jpg  BIT entrance photo
    404.html  .nojekyll  README.md

## Deploy
1. Create a new GitHub repository (Public).
2. Upload ALL files with Add file -> Upload files (drag the files in; keep them at the root).
3. Settings -> Pages -> Source: "Deploy from a branch" -> Branch: main, folder: / (root) -> Save.
4. After 1-2 minutes open https://YOUR-USERNAME.github.io/REPO-NAME/

## Replace or add images
- To swap a picture, upload a new file with the SAME name (e.g. bit-logo.jpg); it overwrites the old one.
- Names are case-sensitive on GitHub: use lowercase exactly as above.
- To add another image, upload it next to index.html and use src="my-photo.jpg" (name only, no folders).

## Run locally
Double-click index.html, or run `python3 -m http.server` in this folder and open http://localhost:8000
