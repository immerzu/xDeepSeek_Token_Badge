# Analyse: usage_breakdown im Antwort-Stream (DeepSeek-Update 06.12.2026)

**Anlass:** DeepSeek zeigt im Web-Chat einen neuen Button unter jeder Antwort (gestapelte
Scheiben) mit dem Tooltip **„Verbrauch dieser Runde"**. Er öffnet ein Popup
**„Verbrauchtes Kontingent"** mit Kosten, Cache-Treffer/-Miss, Ausgabe und der Zeile
**„Kontextnutzung bis zu diesem Turn: X %"**. Ziel: dieses Popup analysieren und das Badge
darauf umstellen.

## Befund: Der Verbrauchsblock steht nur im Antwort-Stream

`POST /api/v0/chat/completion` endet mit einem BATCH-Frame:

```
data: {"p":"response","o":"BATCH","v":[
  {"p":"accumulated_token_usage","v":16186},
  {"p":"quasi_status","v":"FINISHED"},
  {"p":"usage_breakdown","v":{
     "title":"Verbrauchtes Kontingent",
     "description":"Geschätzt zu Nebenzeittarifen",
     "badges":[{"text":"Kostenlos","style":"secondary"}],
     "cost":[{"value":"$0.000810174","currency":"USD"}],
     "sections":[{"items":[
        {"title":"Eingabe","subtitle":"Cache-Treffer","unit_price":"$0.003 / 1 Mio. tokens","quantity":"11,008 tokens","cost":"$0.000033024"},
        {"title":"Eingabe","subtitle":"Cache-Miss","unit_price":"$0.15 / 1 Mio. tokens","quantity":"5,177 tokens","cost":"$0.00077655"},
        {"title":"Ausgabe","unit_price":"$0.6 / 1 Mio. tokens","quantity":"1 token","cost":"$0.0000006"}
     ]}],
     "footer":{"text":"Kontextnutzung bis zu diesem Turn: 2%","progress":0.01593411353326613}
  }}
]}
```

- `GET /api/v0/chat/history_messages` enthält **kein** `usage_breakdown` und keine Preise —
  das Popup ist nach einem Reload nicht mehr rekonstruierbar (Daten nur live).
- **Fallstrick:** Der Name steht als **Wert** von `p`, nicht als Objekt-Key
  (`{"p":"usage_breakdown","v":{…}}`). Ein Lookup auf den Key findet nichts (erster
  Fehlversuch, „ohne Verbrauchsblock").
- Der Stream läuft in der App über **XHR**; der `load`-Handler sieht den kompletten
  `responseText`. Zusätzlich ist der fetch-Pfad ausgewertet (Sicherheitsnetz).

## `footer.progress` — DeepSeeks eigener Kontextzähler

Messreihe im Testchat (06.12.2026), je ein Turn:

| accumulated_token_usage | progress | progress × 1.015.800 |
|---|---|---|
| 11.010 | 0.010838662424395162 | 11.010,0 |
| 11.043 | 0.010871148878528226 | 11.043,0 |
| 16.186 | 0.01593411353326613 | 16.186,0 |
| 16.222 | 0.01596955330141129 | 16.222,0 |

- **Nenner ≈ 1.015.800 Token** (nicht 1.000.000 und nicht 962.000). Der Wert ist konsistent
  über alle Stützstellen; unklar, woraus er sich genau ergibt (vermutlich andere
  Tokenzählung als `accumulated_token_usage`).
- Folge: An der Sendegrenze (962.000 laut Feinmessung v1.2.6) zeigt DeepSeek nur ≈ **94,7 %**.
  Das erklärt die frühere Nutzerbeobachtung „Meldung kommt schon bei 94 %".
- **Entscheidung (v1.3.2):** Das Badge zeigt live den DeepSeek-Prozentwert (Referenz der
  Web-App) und behält 962.000 als absolute Grenze. Ohne Live-Wert (Chat öffnen, Reload)
  rechnet es wie bisher `tokens / 962.000`.

## Weitere Neuerungen auf der Seite (Stand 06.12.2026)

Belegt über geladene Bundles und Netzwerkverkehr:

- **TTS/Vorlesen:** `/api/v0/chat/tts/voices`, `/api/v0/chat/tts/…`, `auth/ticket` mit
  `scope:"tts"`, `web-tts.*.js`, `opus-decoder-*.wasm`; Lautsprecher-Button unter Antworten.
- **Stream-Wiederaufnahme:** `/api/v0/chat/resume_stream` + `sse_auto_resume_timeout` (3000 ms).
- **Suchfeld mit Tags** in der Sidebar: `/api/v0/index/prepare`, `/api/v0/index/query`.
- **Geräte-/Risikoprüfung:** `POST /api/v0/users/auth_token/check_device`,
  `api-device-eur.fengkongcloud.com`, Cloudflare Turnstile.
- **Telemetrie:** `/api/v0/client/span`.
- **Nutzer-/Jugendschutz:** `/api/v0/users/settings`, `set_birthday`, `get_birthday`,
  `set_minor_mode_mobile`.
- **Startseite:** zusätzlicher Modus „DeepResearch" neben „Tiefes Denken"/„Intelligente Suche".
- Modelle unverändert (Schnell/Experte/Vision, `file_feature.token_limit` 890.880,
  `input_character_limit` 2.621.440 Zeichen). Remote-Store-Key
  `__ds_remote_feature_store_web_upgrade` fehlt im Testaccount — das Kontingent-Popup wird
  offenbar nur bestimmten Accounts ausgeliefert (der Nutzer sieht es im freenet-Account).

## Codeanker (v1.3.2)

- `usageFromStream(text)` — zerlegt SSE-Zeilen (`eachSseJson`), sucht `findPatchValue` und
  `findKeyDeep`, liefert `{usage, tokens}`.
- `applyUsageBreakdown(ub, sessionId)` — merkt `turnUsage` (progress, cost, items, note).
- `usageTipLines()` — Tooltip-Zeilen „Diese Runde" und „Kosten".
- `renderValue()` — `rawPct = turnUsage.progress * 100`, wenn vorhanden; sonst `tokens / contextSize`.
- `handleSession()` — setzt `turnUsage` beim Chatwechsel zurück.
- XHR-`load`-Handler und fetch-Hook werten den Stream aus und setzen Badge sofort;
  `refreshAfterAnswer` bleibt als Absicherung.
