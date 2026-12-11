# voltstudio.fr

Portfolio VOLT Studio (graphiste PowerPoint freelance).

- Le site est dans `www/` (HTML statique, rien à compiler).
- Hébergé sur GitHub Pages : chaque modification envoyée sur `main` est mise en ligne automatiquement (`.github/workflows/pages.yml`, environ 1 minute).
- Domaine et zone DNS chez OVH : `@` en A vers les 4 adresses de GitHub Pages, `www` en CNAME vers `volt-maker.github.io`.
- Le mail (`@voltstudio.fr`) est chez Google Workspace : ne jamais toucher aux lignes MX/TXT de la zone DNS.
