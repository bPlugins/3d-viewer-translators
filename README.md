# 3D Viewer – Translators wanted

Landing page that invites volunteer translators for the free WordPress plugin **3D Viewer** by bPlugins.

Pages (GitHub Pages):
- Translators wanted: https://bplugins.github.io/3d-viewer-translators/
- How to translate: https://bplugins.github.io/3d-viewer-translators/how-to-translate.html

## Files
- `languages/3d-viewer.pot` – template with every English string of the free 3D Viewer plugin (2.1.2).
- `languages/<locale>/` – `.po`, `.mo` and the nine `.json` files for each ready language.
- `downloads/3d-viewer-<locale>.zip` – the same files zipped per language; `downloads/3d-viewer.pot` – the template.
- `languages/index.json` – list of ready languages.

To add a language: put its files in `languages/<locale>/`, add `downloads/3d-viewer-<locale>.zip`, a row in `languages/index.json` and a card in `how-to-translate.html`.

The pages carry `noindex, nofollow`, so search engines are asked not to list it. The apply form is not connected to a backend yet.
