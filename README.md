# Aaradhya Nikam: portfolio site

A static website: no build step, no server. Open `index.html` to preview locally.

## Files
- `index.html`: the whole site (HTML, CSS and JavaScript)
- `assets/photos/photo-1.webp ... photo-8.webp`: photography section
- `assets/portrait.webp`: hero portrait (cut-out)
- `assets/track.mp3`: song in the Music section
- `assets/Aaradhya_Nikam_Resume.pdf`: resume for the Download button (phone number removed)
- `assets/og-image.png`: link preview image (1200 x 630)

## Deploy on GitHub Pages
1. Create a public repo named `aaradhya8nikam.github.io`
2. Upload `index.html` and the `assets` folder to the repo root
3. Settings > Pages > Deploy from a branch > `main` / root > Save
4. Live in 1 to 2 minutes at https://aaradhya8nikam.github.io/

If you use a different repo name or a custom domain, update the address in the
`<link rel="canonical">`, `og:url`, `og:image` and `twitter:image` lines near the top of `index.html`.
