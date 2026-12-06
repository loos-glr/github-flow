# GitHub Flow in groepsprojecten

Interactieve instructiepagina voor studenten Creative Software Developer (MBO 4) aan het Grafisch Lyceum Rotterdam. De pagina leert de GitHub Flow stap voor stap: Issue, branch, commit, push, Pull Request, code review, merge, switch en pull. Dit kan in PhpStorm, VS Code of de terminal.

**Live:** https://melvinloos.github.io/github-flow/

## Wat zit erin

- Overzicht van de cyclus, met het verschil tussen lokale `main` en `main` op GitHub
- Stap 0 t/m 9 met een simulator per stap, in drie modi: stap voor stap, auto-afspelen en oefenen
- Instelbaar per ontwikkelomgeving, besturingssysteem (macOS/Windows) en computer (school-iMac/eigen laptop)
- Teamafspraken en een ruleset-checklist voor `main`
- Eerste hulp bij veelvoorkomende foutmeldingen

## Lokaal bekijken

Het is één statisch bestand, zonder buildstap:

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Deployen

Elke push naar `main` publiceert `index.html` via GitHub Pages (`.github/workflows/pages.yml`). Zet eenmalig bij *Settings ▸ Pages ▸ Source* de optie **GitHub Actions** aan.

## Bekende beperkingen

- Tailwind komt via de Play CDN. Genereer voor definitief gebruik de CSS met de Tailwind CLI.
- Knopnamen in PhpStorm en VS Code zijn niet op elke versie gecontroleerd. Controleer ze op de school-iMac.
