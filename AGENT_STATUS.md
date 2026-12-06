# AGENT_STATUS — xDeepSeek Token Badge

**Stand:** 2026-12-06

## Gesamtziel
Userscript für den DeepSeek-Web-Chat: Kontext-Füllstand als schwebendes Badge; veröffentlicht auf
Greasy Fork (ID 595207) und GitHub (`immerzu/xDeepSeek_Token_Badge`).

## Aktueller Auftrag
DeepSeek zeigt seit 06.12.2026 ein Popup „Verbrauch dieser Runde" (`usage_breakdown` im
Antwort-Stream). Das Badge soll dessen offizielle Kontextnutzung und den Endstand korrekt
übernehmen. → **umgesetzt in v1.3.2.**

## Erledigt (2026-12-06)
- Stream analysiert: `usage_breakdown` (Kosten, Cache-Treffer/Miss, `footer.progress`) nur live im
  `/chat/completion`-SSE, nicht in `history_messages`.
- Nenner gemessen: `progress × 1.015.800 ≈ accumulated_token_usage` (4 Stützstellen).
- v1.3.2: `usageFromStream` / `applyUsageBreakdown` / `usageTipLines`; `renderValue` nutzt
  `progress`; XHR- und fetch-Pfad lesen den Stream-Endstand; Tooltip mit Rundenverbrauch und Kosten.
- Getestet in Tampermonkey 5.5.1 (Debug 1.3.1.2, Finale 1.3.2); Override-Nachweis 82 % → 2 %.
- Testchats gelöscht, Override entfernt.

## Offene Aufgaben
- Commit + Push, GitHub-Release `v1.3.2`, GF-Sync anstoßen und Version prüfen. → erledigt, **GF blockiert**:
  `https://greasyfork.org/de/scripts/595207-xdeepseek-token-badge` liefert **404**, das Skript fehlt
  auch in der eigenen GF-Skriptliste. Sync/Verifikation daher nicht möglich — Neuveröffentlichung klären.
- Version in `!Ausgabe/` ablegen, Hash-Gleichheit prüfen. → erledigt (Hash `F115F93F…`).
- `description.md` (GF-Zusatzinfos) und `README.md` um das neue Feature ergänzen. → erledigt.

## Bekannte Grenzen
- Prozentwert live nur nach einer Antwort; beim Öffnen/Reload rechnet das Badge gegen 962.000.
- DeepSeeks Nenner (~1.015.800) ist gemessen, nicht dokumentiert; an der Sendegrenze (962.000)
  zeigt DeepSeek ≈ 94,7 %.
- Kontingent-Popup wird nicht allen Accounts ausgeliefert (Testaccount i*****u ohne
  `__ds_remote_feature_store_web_upgrade`); die Stream-Daten waren trotzdem vorhanden.

## Nächster Schritt
Release-Workflow (Commit, Push, Release, GF-Sync, Ausgabe-Kopie, Verifikation der GF-Version).
