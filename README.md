# 3rd investor microsite

Static site for GitHub Pages. No build step.

## Publish

1. Create a repository and upload everything in this folder to its top level. Keep the `data` and `env` folders as folders.
2. Go to Settings > Pages. Under "Build and deployment", choose "Deploy from a branch", then `main` and `/ (root)`, and save.
3. After a minute or two the site is live at `https://USERNAME.github.io/REPOSITORY/`.

## Files

- `index.html`: the whole site (layout, 3D scenes, sound)
- `proposal.pdf`: shown in the reader and used by the Download button. To update it, replace it with a file of the same name.
- `env/`: background panoramas
- `data/`: galaxy and globe point data

File names are case-sensitive on GitHub Pages. Three.js, PDF.js and the fonts load from public CDNs, so visitors need an internet connection. To preview locally, run `python3 -m http.server` in this folder; opening `index.html` directly will not load the 3D data.

## Credits

- Galaxy: "Need some space?" by Loic Norgeot, CC BY 4.0 (Sketchfab)
- Globe and wind data: "A windy day" (Sketchfab)
- Environments: Teufelsberg HDRIs, Poly Haven (CC0)
