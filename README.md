# HAKO Kitchen — Shop-Aufbau

Dieses Repo hält den Fortschritt beim Aufbau des Shopify-Shops **HAKO Kitchen**, damit die Arbeit in einem neuen Chat nahtlos weitergehen kann.

- **Projektregeln, Markenkontext, Ordnerstruktur:** [`CLAUDE.md`](./CLAUDE.md)
- **Stand/Fahrplan:** [`shop-notiz.md`](./shop-notiz.md) — Wahrheit über das, was gemacht wurde. Was dort nicht steht, existiert für den nächsten Lauf nicht.
- **Verwendeter Skill:** `shop-aufbau` (liegt lokal unter `~/.claude/skills/shop-aufbau/` in der Claude-Code-Umgebung, nicht in diesem Repo). Fahrplan und Kapitel dort unter `kapitel/`.
- **Keine Geheimnisse in diesem Repo:** keine Tokens, Passwörter, SMTP-Keys, Steuernummern. Die liegen ausschließlich lokal in `~/.claude/<shop>.env` (0600) bzw. bei den jeweiligen Diensten (Brevo, Cloudflare, Shopify).

## Kontext, der im neuen Chat gilt

- Till = der Nutzer selbst. Wo im Skill ein Vorname als Entscheider/Klicker steht, ist er gemeint.
- Verweise im Skill auf andere Skills (`shop`, `geld`, `werbung`, `werkzeuge`, `gbrain-pflege`, `gruendung`, `{sk:vsl}`), auf GBrain, HQ oder `~/.claude/hq-sync/` existieren in dieser Umgebung nicht — ignorieren, normalen Weg nehmen oder nachfragen.
- Dies ist der **erste Shop** von Till (kein Multi-Product-Store-Fall), daher gilt der volle Fahrplan Station 0–8, nicht `produkt-hinzufuegen.md`.
- **Harte Regeln weiterhin gültig:** keine Tokens/Passwörter zeigen oder speichern außer in `~/.claude/<shop>.env` (0600); Zahlungsdaten/Ausweis/Steuernummer/Bankdaten/2FA/Passwörter/Captchas/AGB tippt nur Till; kein Kauf/keine Nachricht ohne Tills ausdrückliches Ja mit Betrag; schreibende Skripte erst als Probelauf; neue Themes unpublished; Passwortschutz bleibt an bis Go-Live (macht nur Till); unklare Shopify-Anforderungen notieren und Till fragen statt wegklicken.
- Diese Cloud-Session hat **keinen Browser-Zugriff** (weder Chrome-Erweiterung noch eingebauter Browser) — das ist eine strukturelle Einschränkung von Claude-Code-Cloud-Sessions, keine Fehlkonfiguration. Browser-Arbeit läuft komplett über Screenshots: Till klickt, Claude sagt wohin.
- Shopify-Zugriff läuft über den bereits verbundenen **Shopify-Connector** (MCP), nicht über einen separaten Custom-App-Token. Der Connector deckt Theme/Content/Navigation/Produkte ab, aber **nicht** `write_legal_policies` und keine Pixel-Schreibrechte (`write_pixels`).
