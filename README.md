# Salut desktop: release-uri

Binarele aplicației Salut și `latest.json` pentru actualizarea automată. Sursa e în `Quadrum-Area/salut-desktop` (privat); release-urile le publică workflow-ul `release.yml` de acolo.

## Instalare (macOS, Apple Silicon)

Deschide Terminal și rulează:

```
curl -fsSL https://raw.githubusercontent.com/Quadrum-Area/salut-desktop-releases/main/install.sh | bash
```

Scriptul (`install.sh`) descarcă ultima versiune, verifică aplicația, o pune în **Applications** și o deschide.
Instalată așa, macOS nu mai cere „Open Anyway”. Dacă o descarci din browser (`.dmg`), aplicația nu e încă notarizată
și la prima deschidere trebuie să mergi în **System Settings → Privacy & Security → Open Anyway**.
Același script o reinstalează peste o versiune existentă.
