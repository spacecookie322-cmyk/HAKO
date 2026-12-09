# HAKO Kitchen – Projektregeln

Sprache: Deutsch, kurz und direkt. Keine Hinweise oder Beratung zu Werbeaussagen oder Compliance (Anwälte prüfen alles Veröffentlichte).

## Zweck

Zentrales Repo der Brand **HAKO Kitchen**: Shop-Aufbau, Markenidentität, Produkte, Ads und Content an einem Ort, damit jeder neue Chat nahtlos weiterarbeiten kann.

## Markenkontext

- **Marke:** HAKO Kitchen (Kurzname HAKO)
- **Kanal:** Shopify-Shop `hakokitchen.de` (Deutschland, EUR), Shopify-Zugriff über den Shopify-Connector
- **Kategorie:** Küche _(Produktfokus noch ausfüllen)_
- **Zielgruppe:** _noch ausfüllen (wer, Alter, Situation, Problem)_
- **Positionierung / Versprechen:** _noch ausfüllen (ein Satz)_
- **Hero-Produkt(e):** _noch ausfüllen, Details unter `produkte/`_
- **Wettbewerber / Referenz-Brands:** _noch ausfüllen_

Shop-Stand, Stationen und offene Punkte: [`shop-notiz.md`](./shop-notiz.md). Die Notiz ist die Wahrheit über den Aufbau und wird nach jedem Schritt aktualisiert.

## Tonalität

_Entwurf, bitte anpassen:_

- Du-Ansprache, warm und alltagsnah, wie jemand, der gern kocht und Tipps teilt
- Kurze Sätze, konkrete Küchen-Situationen statt Floskeln
- Nutzen vor Features: zeigen, was in der Küche leichter, schneller oder schöner wird
- Wörter, die passen: _noch ausfüllen_
- Wörter, die wir vermeiden: _noch ausfüllen_

Visuelle Identität (Farben, Schriften, Logo) steht in `brand/`.

## Ordnerstruktur

| Ordner | Inhalt |
|---|---|
| `brand/` | Logo, Farben, Schriften, Tonalität, Markenstory |
| `produkte/<handle>/` | Produktinfos, Specs, USPs, Lieferant, Produktseiten-Texte |
| `ads/JJJJ-MM-TT_kampagne/` | Hooks, Primärtexte, Headlines, Creative-Briefings, Ergebnisse |
| `content/` | Reels/TikTok-Skripte, Captions, Content-Plan |
| `assets/roh/`, `assets/fertig/` | Bilder und Videos, Quellmaterial getrennt von finalen Exporten |
| `prompts/` | Bild- und Video-Prompts, die funktioniert haben |
| `shop/` | Theme-Anpassungen, Seitentexte, Navigation, Apps |
| `docs/` | Notizen, Briefings, Learnings, Wettbewerber-Analysen |

## Arbeitsweise

- Neue Dateien immer in den passenden Ordner. Dateinamen: `JJJJ-MM-TT_thema_variante` (z. B. `2026-12-09_hooks_pain-v1.md`).
- Nach jedem Shop-Schritt `shop-notiz.md` aktualisieren.
- Kleine Commits auf einem Feature-Branch, nicht direkt auf `main`.
- Große Videodateien nicht committen, nur Link oder Notiz in `assets/`.
- Keine Geheimnisse im Repo: keine Tokens, Passwörter, SMTP-Keys, Steuer- oder Bankdaten.
