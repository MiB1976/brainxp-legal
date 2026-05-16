# BrainXP Privacy Policy — Hosting Bundle

4 statische HTML-Dateien, ready to deploy auf GitHub Pages.

## Inhalt

- `index.html` — Sprach-Auswahl-Landing (DE/FR/IT)
- `de.html` — deutsche Version (Standard, massgeblich)
- `fr.html` — französische Version (Suisse romande)
- `it.html` — italienische Version (Svizzera italiana)

## Schnell-Deploy zu GitHub Pages

```bash
# 1. Neues Repo (privat oder public — Pages funktioniert für beides) erstellen
# Im Browser: github.com/new → Name: brainxp-legal → Create

# 2. Lokal klonen + Files reinkopieren
cd /tmp
gh repo clone <github-user>/brainxp-legal
cp ~/.claude/brain/projects/mathmentor/release/hosting-bundle/*.{html,md} brainxp-legal/
cd brainxp-legal
git add .
git commit -m "Initial privacy policy"
git push

# 3. Pages aktivieren
# Browser: Settings → Pages → Source: Deploy from branch → main / (root) → Save

# 4. URL ist dann nach ~2 Min verfuegbar:
# https://<github-user>.github.io/brainxp-legal/
```

## Was als URL in App Store Connect eintragen

`https://<github-user>.github.io/brainxp-legal/`

(Apple folgt automatisch dem Default `index.html`. Die Sprach-Auswahl erscheint dann.)

## Aktualisieren

Jede Aenderung am Markdown-Master (`../privacy_policy_*.md`) erfordert ein Update der entsprechenden HTML-Datei. Workflow:

1. Markdown aendern
2. HTML aendern (gleiche Strukturen, gleiche Sektion-Nummern)
3. `git commit + git push` → GitHub Pages re-deployed in ~30 Sek

## Browser-Lokal-Testen (vor Deploy)

```bash
cd ~/.claude/brain/projects/mathmentor/release/hosting-bundle
python3 -m http.server 8000
# Im Browser: http://localhost:8000
```

## Wartung — was bei welcher Aenderung tun?

| Aenderung | Markdown updaten? | HTML updaten? | Re-Deploy? |
|---|---|---|---|
| Neue Datenkategorie in App | ✅ alle 4 (de/fr/it/master) | ✅ alle 3 | ✅ |
| Neue Permission (z.B. Kamera) | ✅ alle 4 | ✅ alle 3 | ✅ |
| Kontakt-E-Mail aendert sich | ✅ alle 4 | ✅ alle 3 | ✅ |
| Rein redaktioneller Typo | optional | ja, dort wo | ja |

## Was im App Store Connect zu hinterlegen ist

1. **App Privacy** Section:
   - "Data Not Collected" auswaehlen
   - Verifizierung: passt zu unserem `NSPrivacyCollectedDataTypes=[]` im Manifest

2. **Privacy Policy URL:** die gehostete URL eintragen (eine URL fuer alle Regionen).

3. **Age Rating:** Made for Kids 6-8 oder 9-11 — daraus folgt automatisch Apple Kids Category mit zusaetzlichen Compliance-Pruefungen.
