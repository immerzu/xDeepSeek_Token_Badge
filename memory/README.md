# Projektgedächtnis — xDeepSeek Token Badge

Dieser Ordner ist das dauerhafte Gedächtnis des Projekts. **Vor** Arbeiten am Skript lesen,
**nach** Arbeiten ergänzen (neue Erkenntnisse, Fallstricke, offene Punkte).

## Dokumente

| Dokument | Inhalt | Stand |
|---|---|---|
| [`HANDOVER_20260910.md`](HANDOVER_20260910.md) | Ursprüngliches Projektgedächtnis: Auftrag, Skript-Fakten, GF-Veröffentlichung (ID 595207), Sync-Einrichtung, Blocker — plus Nachtrag der zweiten Session. | 2026-09-10 |
| [`ANALYSE-20260910-deepseek-history-cache-und-anzeige.md`](ANALYSE-20260910-deepseek-history-cache-und-anzeige.md) | **Zentrale Analyse:** warum das Badge leer blieb (History-Cache `MERGE`/`REPLACE`, XHR statt fetch), Fix v1.0.3, Realitätsprüfung der Zahl, Kontextgrenze 890.880 + Fix v1.0.4, Codeanker, offene Punkte. | 2026-09-10 |
| [`ANALYSE-20261206-usage-breakdown.md`](ANALYSE-20261206-usage-breakdown.md) | **DeepSeek-Update 06.12.2026:** neuer Verbrauchsblock im Antwort-Stream (`usage_breakdown`: Kosten, Cache-Treffer/-Miss, `footer.progress` = DeepSeeks Kontextnutzung, Nenner ≈ 1.015.800). Umbau in v1.3.2, Codeanker, weitere Seiten-Neuerungen (TTS, resume_stream, Suche). | 2026-12-06 |
| [`TESTEN-userscript-deepseek.md`](TESTEN-userscript-deepseek.md) | Rezept, wie eine Änderung am echten DeepSeek-Chat verifiziert wird (Werkzeuge, Befehle, erwartete Checks, Fallstricke). | 2026-09-10 |

## Kurzfassung des aktuellen Stands

- **Greasy-Fork-Stand: v1.2.7 live** (`version 1.2.7`, `code_updated 19.09.2026 08:24`). Die Störung vom 16.09.2026 (HTTP 502/503) war temporär; der nachgeholte Sync verifizierte den Code (`CONTEXT_WINDOW = 962000`, `PCT_WARN = 90`, `#ff5252`, `xds-tokenbadge-pct`, `chars / 3.6`, `LENGTH_LIMIT_RE` — kein `960000`/`900000`) und die Zusatzinfos in DE/RU/EN (962.000 · 962 000 · 962,000, „90 %").`n- Skript **v1.2.7** (Kontextgrenze 962.000, Prozentangabe ab 90 % rot) — Stand der Veröffentlichung siehe unten; v1.2.5 war am
  16.09.2026 auf Greasy Fork live (`version 1.2.5`, `code_updated 16.09.2026 10:47`, Commit `ba0175d`
  + `gf-admin-sync.mjs`), wurde aber durch die Feinmessung der Kante überholt.
  Quelle ist `main/xdeepseek-token-badge.user.js`, Auto-Sync (periodisch, **kein Webhook**).
- Badge zeigt dreistellig gerundet: `📊 967K / 962K  (101 %)`; **ab 90 % Füllstand ist die Prozentangabe rot** (`PCT_WARN`, `#ff5252`); Details im **eigenen Tooltip**
  (exakter Wert, Grenze + Quelle + Datei-Limit, Nachlade-Status).
- **Blockierter Chat (⚠)** — DeepSeek lehnt aus **zwei** Gründen ab:
  1. **Nachrichtenlimit** (Anzahl): `MAX_MESSAGE_COUNT_REACHED` / „Nachrichtenlimit erreicht…"
  2. **Längenbegrenzung** (Kontextstand + Prompt > Fenster): `finish_reason: context_length_exceeded`,
     DE „Längenbegrenzung erreicht. Bitte neuen Chat starten." — seit **v1.2.5** erkannt, inklusive
     geschätzter Promptgröße im Tooltip (seit **v1.2.6** mit dem gemessenen Faktor **3,6 Zeichen/Token**
     statt 3,0).
  Merker je Chat in `xdsTokenBadge.fullSessions` mit `kind: "messages" | "length"`.
  Die Kontextgrenze bleibt in beiden Fällen unverändert.
- **Kontextgrenze ist lernfähig (v1.2.0):** Priorität Override (`xdsTokenBadge.limitOverride`) →
  gelernt aus Status `CONTEXT_LENGTH_EXCEEDED` (`xdsTokenBadge.limit`) → Settings (nur wenn > 962K) →
  Standard **962.000**. `xdsTokenBadge.observedMax` merkt den Höchstwert nur noch **informativ** —
  seit v1.2.5 hebt er die Grenze **nicht mehr** an (ein Stand über der Grenze entsteht, weil die letzte
  erlaubte Antwort darüber hinaus wächst). Alte „aus Beobachtung"-Lerngrenzen werden verworfen.
- **Kontextgrenze = 962.000 Token — GEMESSEN (v1.2.6).** Senden wird abgelehnt, sobald
  **Kontextstand + Promptlänge** 962.000 übersteigt; das Fenster ist 1.000.000 (Doku für V4 „1M"),
  die Differenz ist die 38.000-Token-Reserve für die Antwort.
  **Feinmessung der Kante** (Chat `b934bbb2…`): 961.233 + 450 Tok. ✅ (961.683) ·
  961.703 + 230 Tok. ✅ (**961.933** = oberste bestätigte Annahme) ·
  961.233 + 916 Tok. ❌ (**962.149** = unterste bestätigte Ablehnung).
  Ältere Stützstellen: 945.022 ✅ · 958.918 ✅ · 959.813 ✅ · 958.963 + ~13.350 ❌ ·
  964.693 ❌ · 966.769 ❌ · 984.775 ❌.
  **Deshalb kann die Meldung „schon bei 94 %" erscheinen:** Das Badge zeigt nur den Kontextstand,
  der Prompt zählt aber mit (945.022 + 20.000 ≈ 965.000 > 962.000). Bei 94,5 % mit **kurzem** Prompt
  wird anstandslos gesendet. Die Settings-Werte 890.880 sind **Datei-/History-Limits** und dürfen
  nicht als Kontextgrenze dienen.
- **Formatierungsregel:** Die „M"-Schwelle in `formatTokens` ist **fest 1.000.000** — nie an die
  Kontextgrenze koppeln, sonst entsteht „1,1M / 1M" (Fehler aus v1.2.2/v1.2.3).
- Tooltip: Tastendruck lässt ihn stehen (screenshot-fähig), **Mausbewegung blendet ihn aus**,
  Klick fixiert ihn (zweiter Klick/`Escape` löst).
- **Auch geteilte Chats** (`/share/<id>`) werden ausgelesen (`/api/v0/share/content`) — dort gilt der
  Stand zum Zeitpunkt des Teilens.
- **Bedienung:** Badge mit der Maus **verschiebbar** (Position in `localStorage`, Doppelklick setzt
  zurück in die Standardecke). Der Tooltip erscheint bei Hover, **bleibt bei Tastendruck stehen**
  (screenshot-fähig) und wird per Klick fixiert (`Escape`/Klick löst ihn).
- Bekannte Grenzen: Maximum über alle Nachrichten (nicht aktiver Zweig), Datei-Tokens nicht enthalten,
  Wert wird nach jeder Antwort nachgeladen (bis zu 35 s Backoff) — Details in der Analyse.
- **Verlässlichkeit:** Der Badge-Wert ist der Serverwert (`accumulated_token_usage`). Im Chat
  auftauchende Zeilen wie `[ 76 % von 100 % gefüllt]` sind **Modell-Selbstauskünfte** im Denkblock
  (Feld `fragments`) und messen nichts — sie lagen im geprüften Fall um Faktor ~3,7 zu hoch.
- Nachrichtentexte liegen in `fragments`; die API kennt kein `content`/`reasoning_content`.
- Versionskopien liegen in `!Ausgabe/` (gitignored), Namensschema
  `xdeepseek-token-badge-v<version>.user.js`.

## Nachtrag v1.2.8 (2026-11-16)

- **v1.2.8 live** (Commit `4703d3c`, GF 1.2.8, Release `v1.2.8`): Die Tooltip-Zeile „Nachladen"
  blieb nach einer Antwort auf „läuft …" stehen, obwohl der Wert im Badge stand — im Erfolgszweig
  von `refreshAfterAnswer` fehlte `renderValue()`; der bereits sichtbare Tooltip behielt den alten
  Text. Belegt im echten Chat: `Nachladen: ok (Versuch 1): 137 Token`.
- **Webseiten-Stand 16.11.2026 geprüft:** `/chat/history_messages`, `/chat/completion`,
  `/share/content`, `/client/settings` unverändert; `accumulated_token_usage`/`biz_data`/
  `cache_control` weiter vorhanden. Neu in den Daten: `chat_session.agent`/`current_message_id`/
  `is_empty`/`seq_id`/`version`/`title_type`, Nachricht `conversation_mode`/`extra_search_providers`
  (für das Skript ohne Belang). `/client/settings` liefert **ohne** `x-settings-token`-Header nur
  `{}` — das Skript liest die App-Requests mit, deshalb steht 890.880 weiter im Tooltip.
- **Testinfrastruktur hat sich geändert:** `C:\Users\lolo\.dsh\browser-tools\` (die `deepseek-*.mjs`
  und `gf-admin-sync.mjs`) existiert **nicht mehr**. Test und Release laufen über den MCP-Browser
  (Profil `Chrome for Testing\User Data`, Tampermonkey 5.5.1 + Better DeepSeek + AdGuard geladen):
  TM-Update per Datei-Import (`options.html#nav=utils` → ask.html → „Update"), GF-Sync per
  Admin-Button `update-and-sync`, GF-Version per DOM-Text (JSON-Endpunkt liefert 403).
  Upload-Dateien für `browser_file_upload` müssen unter
  `F:\001_Coding_Projekte\!Wichtiges\DSH_Update_Start_Dateien\.playwright-mcp\` liegen.
- **Offener Nebenbefund (nicht geändert):** Bei „Neuer Chat" (URL `/`, noch ohne Session) bleibt der
  Wert des vorherigen Chats stehen, statt `--` zu zeigen.

## Nachtrag v1.3.2 (2026-12-06)

- **DeepSeek-Update:** Neuer Button „Verbrauch dieser Runde" unter Antworten mit Popup
  „Verbrauchtes Kontingent" (Kosten, Cache-Treffer/-Miss, Ausgabe, „Kontextnutzung bis zu diesem
  Turn: X %"). Die Daten stehen nur im SSE-Stream (`usage_breakdown`), **nicht** in
  `history_messages`; der Name ist der Wert von `p` (`{"p":"usage_breakdown","v":{…}}`), kein
  Objekt-Key. Details: [`ANALYSE-20261206-usage-breakdown.md`](ANALYSE-20261206-usage-breakdown.md).
- **Badge v1.3.2:** übernimmt live `footer.progress` als Prozentwert (Referenz der Web-App) und
  liest den Stream-Endstand direkt (`accumulated_token_usage`); absoluter Nenner bleibt 962.000.
  Tooltip zeigt zusätzlich Rundenverbrauch und Kosten.
- **Nenner-Messung:** `progress × 1.015.800 ≈ accumulated_token_usage` (vier Stützstellen) — an der
  Sendegrenze 962.000 zeigt DeepSeek daher ≈ 94,7 %.
- **Testweg geändert:** Datei-Import über `browser_file_upload` reagierte zuletzt nicht mehr
  (kein ask.html); funktioniert hat der Import per lokalem HTTP-Server
  (`node`-Server auf 127.0.0.1 → TM „Hilfsmittel → Von URL importieren"). Bei kurzen
  Testnachrichten lohnt ein Blick auf `usage_breakdown` — sonst bleibt es bei der 962K-Rechnung.
- **⚠ Greasy Fork: altes Skript 595207 ist weg (06.12.2026).** `…/scripts/595207-xdeepseek-token-badge`
  und die JSON-URL liefern **404**; es fehlt in der eigenen Skriptliste. **Ersatz:** neu angelegt als
  **609357** (`https://greasyfork.org/de/scripts/609357-xdeepseek-token-badge`), Version 1.3.2,
  Sprache Deutsch, Sync `automatic` auf `main/xdeepseek-token-badge.user.js` + `main/description.md`
  (Markdown); Zusatzinfos wurden beim Einrichten gezogen.
