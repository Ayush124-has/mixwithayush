# Mix With Ayush — GitHub Pages

## Uploading images, audio and videos
1. Open your GitHub repository.
2. Open the `assets` folder.
3. Upload your files there (you can also create subfolders).
4. Commit the upload.
5. GitHub Actions automatically scans `assets/`, creates `assets/manifest.json`, and deploys the site.

You do **not** need to edit `index.html`, write asset paths, or maintain a manual asset list.

Supported automatic media display:
- Images: PNG, JPG/JPEG, GIF, WebP, AVIF, SVG
- Video: MP4, WebM, MOV
- Audio: MP3, WAV, OGG, M4A, FLAC
- Other files (including PDF): shown as an open/download link

## Repository layout
```text
repository-root/
├── index.html
├── assets/
│   ├── featured-track.mp3
│   └── (upload any additional media here)
└── .github/
    └── workflows/
        └── pages.yml
```

## Enable GitHub Pages
In repository Settings → Pages, select **GitHub Actions** as the build and deployment source.
The workflow deploys on pushes to the `main` branch. If your default branch has a different name, change `main` in `.github/workflows/pages.yml` to that branch name.

## Notes
- Keep `index.html` at the repository root.
- Use simple filenames (letters, numbers, hyphens); avoid duplicate names in the same folder.
- Large files take longer to upload and load. Compress images and use web-friendly audio/video formats.
- The site's existing YouTube portfolio remains embedded separately and does not need to be copied into `assets/`.
