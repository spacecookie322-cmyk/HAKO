# Shop-Notiz: HAKO Kitchen

Stand: 04.12.2026 (letzter Chat-Durchlauf). Keine Tokens, Passwörter, Steuernummern, Geburtsdaten, Kontonummern — stehen hier bewusst nicht.

## Shop

- Shopify `bpy9av-cg.myshopify.com` (Name „HAKO"), Plan **Basic**, Währung **EUR**, Land **Deutschland**, Zeitzone **CET**.
- **Primärdomain: `hakokitchen.de`** (seit Station 6, SSL aktiv). `bpy9av-cg.myshopify.com` und `www.hakokitchen.de` sind korrekt als Weiterleitungs-Domains gesetzt.
- Zugang: läuft über den verbundenen **Shopify-Connector** (MCP), kein separater Custom-App-Token nötig für Theme/Content/Navigation/Produkte. Lücken: `write_legal_policies` (nur lesen), keine Pixel-Schreibrechte.
- Eine Custom App „Claude" wurde im Dev Dashboard angelegt und released (Version `claude-1`), der OAuth-Token-Tausch wurde **nicht** zu Ende geführt (nicht nötig, s.o.). Falls später doch gebraucht (z. B. für `write_legal_policies` oder Pixel per Skript): App ist schon da, nur noch Redirect `http://127.0.0.1:8765/callback` + Scopes + Token-Tausch (lokal bei Till, nicht im Cloud-Container).
- Themes: Stand vor Chat-Beginn `Horizon` (unpublished) und `Platzhalter` (Rolle MAIN). Till sagt, das Theme sei inzwischen eingerichtet und live — **nicht unabhängig per API nachgeprüft**, im nächsten Chat verifizieren (`themes(first: 20) { nodes { id name role } }`).
- Produkte: 2 vorhanden bei Chat-Start (unklar ob Test- oder echte Produkte — mit Till klären).
- Passwortschutz: war zwischenzeitlich **aus** (Till hat es selbst so gemacht, um Theme/Produkte live zu testen), Till hat es danach wieder **an**geschaltet. **Vor dem nächsten Schritt im Admin bestätigen, dass `password_enabled = true` ist** (nicht per API verlässlich auslesbar gewesen in diesem Chat).
- Shopify Payments: `setupRequired: false`, Shop Pay/Apple Pay/Google Pay als Wallets vorhanden — deutet auf aktive Payments hin, aber **nicht abschließend bestätigt** (Admin-Scope `read_shopify_payments` fehlt dem Connector). Mit Till im Admin gegenprüfen.

## Domain & DNS

- Domain `hakokitchen.de` gekauft bei **INWX** (Registrar), DNS-Verwaltung liegt jetzt bei **Cloudflare** (Nameserver `brianna.ns.cloudflare.com` / `buck.ns.cloudflare.com`, Umstellung bei INWX unter „Externe Nameserver").
- DNS-Records bei Cloudflare, alle **DNS only** (grau, nicht proxied):
  - `A @` → `23.227.38.65` (Shopify)
  - `AAAA @` → `2620:127:f00f:5::` (Shopify)
  - `CNAME www` → `shops.myshopify.com`
  - `CNAME account` → `shops.myshopify.com`
  - `CNAME brevo1._domainkey` / `brevo2._domainkey` → Brevo-DKIM
  - `TXT @` → Brevo-Code
  - `TXT _dmarc` → Brevo-DMARC
  - `TXT shopify_verification` → Shopify-Verifizierung
  - `CNAME img.` / `CNAME r.` → Brevo-Link-Tracking (automatisch von Brevo angelegt, unkritisch)
- MX: `route1/2/3.mx.cloudflare.net` (Cloudflare Email Routing) — **bei jeder weiteren DNS-Änderung unangetastet lassen.**

## Support-Postfach

- Adresse: **`support@hakokitchen.de`**
- Empfang: Cloudflare Email Routing → `spacecookie322@gmail.com` (Routing-Regel aktiv, getestet).
- Versand: Gmail „Senden als" in `spacecookie322@gmail.com`, SMTP-Relay **Brevo** (`smtp-relay.brevo.com:587`, TLS). SMTP-Key liegt nur bei Till/Brevo, nicht hier.
- Brevo-Domain `hakokitchen.de`: **authentifiziert** (DKIM/DMARC grün).
- Test (Empfang + Senden von/an externe Adresse): **erfolgreich**, von Till bestätigt.

## Aufbau (Station → Stand)

| # | Station | Stand | Beleg |
|---|---|---|---|
| 0 | Domain gekauft (Till) + Cloudflare-Umzug | **ok** | NS live geprüft (`brianna`/`buck.ns.cloudflare.com`) |
| 1 | Support-Postfach | **ok, getestet** | MX live, Brevo authentifiziert, Sende-/Empfangstest ok |
| 2 | Shop angelegt + Grunddaten | **ok** (bestand schon) | — |
| 3 | Token + Profil + Probe | **übersprungen** | Connector reicht für aktuelle Aufgaben; Custom App „Claude" angelegt, Token-Tausch nicht fertig |
| 4 | Backend geklont / Theme | **ok laut Till** | nicht unabhängig per API verifiziert — im nächsten Chat prüfen |
| 5 | Payments (Till) | **wahrscheinlich aktiv** | `setupRequired:false`, Wallets vorhanden; mit Till im Admin bestätigen |
| 6 | Domain verbunden + primär | **ok** | `primaryDomain.host = hakokitchen.de`, `sslEnabled:true`, Redirects korrekt |
| 7 | Meta-Pixel | **offen, gerade gestartet** | Sicherheits-Check (Browserprofil/IP) und Business-Portfolio-Name noch nicht von Till bestätigt |
| 8 | Kaching + erstes Produkt | **offen** | gehört zu Skill `shop`, noch nicht begonnen |
| – | Go-Live (Till) | **offen** | Passwortschutz bleibt an bis dahin |

## Pixel-Register

| Pixel-Name | Pixel-ID | Shop (Handle + Domain) | BM | Datum | Status |
|---|---|---|---|---|---|
| — | — | — | — | — | noch nicht angelegt |

## Offene Punkte / Entscheidungen von Till

- Welches **Business Portfolio (Business Manager)** soll für den Meta-Pixel verwendet werden?
- Vor Facebook-Kontakt: Browserprofil/IP-Bestätigung nach Kapitel `meta-pixel.md`, Abschnitt 0 (noch ausstehend).
- Theme-Stand (Station 4) und Payments-Status (Station 5) im Admin gegenprüfen, da nicht unabhängig per API verifiziert.
- Die 2 vorhandenen Produkte: Test- oder Echtprodukte?
- Passwortschutz-Status vor dem nächsten Schritt im Admin bestätigen.

## Nächster Schritt

Station 7 (Meta-Pixel) fortsetzen: Kapitel `~/.claude/skills/shop-aufbau/kapitel/meta-pixel.md`, Teil 1 „Modus neu", ab Abschnitt 0 (Sicherheitscheck).
