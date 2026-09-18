# Project Page

A minimal, static academic project page (no build step — just HTML/CSS) for the paper submission. Built to be hosted on GitHub Pages.

## Editing checklist

Everything that needs to be filled in is marked `PLACEHOLDER` in `index.html`:

- [ ] `<title>` and meta description
- [ ] Venue / conference name
- [ ] Paper title
- [ ] Author names + affiliations, and the corresponding-author mark
- [ ] **Paper** link (`href="#"`) — point at arXiv / OpenReview / the camera-ready PDF
- [ ] **Code** link — replace `https://github.com/USERNAME/REPO`
- [ ] **Dataset** link — replace `https://huggingface.co/datasets/USERNAME/DATASET`
- [ ] **Video** embed — replace `VIDEO_ID` in the YouTube iframe `src` with your video's ID (the part after `v=` in a YouTube URL). If you'd rather self-host the video instead of YouTube, swap the `<iframe>` in the Video section for:
  ```html
  <video controls src="assets/video.mp4"></video>
  ```
- [ ] Abstract, Method, and Results section text
- [ ] BibTeX entry
- [ ] Teaser image at `assets/teaser.png` (the `<img>` tag hides itself automatically if the file is missing)

## Preview locally

```bash
cd website
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Deploy to GitHub Pages

1. Push this repo (or this `website/` directory as its own repo) to GitHub.
2. In the repo's **Settings → Pages**, set the source to the branch/folder containing `index.html` (e.g. `main` branch, `/` root, or `/website` if kept as a subfolder of a larger repo).
3. The site will be published at `https://<username>.github.io/<repo>/`.

If you want the site at the root of `https://<username>.github.io/` directly, create a repo literally named `<username>.github.io` and put these files at its root.
