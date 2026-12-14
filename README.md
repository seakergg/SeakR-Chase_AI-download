# SeakR Downloads

A kétnyelvű (magyar/angol) letöltőoldal a SeakR, Seakk és CHASE AI projektekhez.

## GitHub Pages
A `.github/workflows/pages.yml` workflow minden `main` ágra történő push után közzéteszi a weboldalt GitHub Pages-en.

A várható webcím:
https://seakergg.github.io/SeakR-Chase_AI-download/

A GitHub Pages funkciót a repository Settings → Pages résznél szükség esetén engedélyezni kell, a source legyen GitHub Actions.

## Letöltési állapot
- SeakR: előzetes GitHub Release buildre mutató Android, Windows és macOS letöltések.
- Seakk: a GitHub Actions legutóbbi talált buildjére mutat; az artifact időkorlátos.
- CHASE AI: a GitHub Actions legutóbbi talált Android buildjére és a további build-ek oldalára mutat; az artifact időkorlátos.

A Seakk és CHASE AI tartós, közvetlen letöltéseihez GitHub Release kiadásokat kell közzétenni. Az Actions artifactok lejárnak, ezért nem tekinthetők állandó letöltési linknek.
