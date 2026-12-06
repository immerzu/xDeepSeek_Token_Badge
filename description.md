Zeigt den aktuellen Kontext-Füllstand des DeepSeek-Chats als schwebendes Badge an — kompakt, live und ohne Server.

DeepSeek schneidet die ältesten Teile der Konversation ab, sobald der Kontext voll ist: Der Chat „vergisst" frühere Details, ohne dass man es merkt. DeepSeek zeigt nirgends an, wie voll der Kontext gerade ist — das Skript rechnet gegen die **gemessene Grenze von 962.000 Token** (Kontextfenster 1 Mio. abzüglich der Reserve, die der Server für die Antwort freihält).

Es liest die ohnehin übertragene `accumulated_token_usage` aus den Chat-History-Antworten und zeigt sie als Badge unten rechts an:

```
📊 406K / 891K  (46 %)
```

So siehst du auf einen Blick, ob du bald einen neuen Chat starten solltest.

**Features**

- Live-Anzeige — dreistellig gerundete Token (`406K`, `891K`) plus Prozent, exakte Werte im Tooltip; **ab 90 % Füllstand wird die Prozentangabe rot**
- Verbrauch dieser Runde — der Tooltip zeigt nach jeder Antwort Cache-Treffer, Cache-Miss, Ausgabe und die geschätzten Kosten; die Prozentzahl folgt DeepSeeks eigener Kontextnutzung
- Passende Grenze — gerechnet wird gegen die gemessene Kontextgrenze (962.000 Token); das Datei-/History-Limit der App (890.880) steht zusätzlich im Tooltip
- Null Konfiguration — installieren und vergessen
- 100 % lokal — kein Server, keine externen Aufrufe, kein Tracking
- Verschiebbar — das Badge lässt sich mit der Maus an jede Stelle ziehen; die Position bleibt erhalten, Doppelklick setzt es zurück
- Detailanzeige — Tooltip mit exaktem Wert, Kontextgrenze und Nachlade-Status; er bleibt beim Drücken von Tasten stehen (screenshot-freundlich), verschwindet bei Mausbewegung und lässt sich per Klick fixieren
- Auch in geteilten Chats — bei `chat.deepseek.com/share/…` wird der Füllstand des geteilten Verlaufs angezeigt (Stand zum Zeitpunkt des Teilens)
- Lernfähige Grenze — erkennt eine Kontext-Überschreitung (`CONTEXT_LENGTH_EXCEEDED`) und passt den Nenner automatisch an; manuell überschreibbar über `localStorage.xdsTokenBadge.limitOverride`
- Blockierter Chat wird markiert — meldet DeepSeek „Nachrichtenlimit erreicht" oder „Längenbegrenzung erreicht" (Kontext + Prompt zu groß), zeigt das Badge ein ⚠ und der Tooltip den Hinweis samt geschätzter Promptgröße
- Reload-fest — merkt sich den letzten Wert je Chat (mit `~` markiert, bis der Serverwert kommt)

**Bedienung**

| Anzeige | Bedeutung |
| --- | --- |
| `📊 406K / 891K  (46 %)` | Aktueller Füllstand — alles in Ordnung |
| `📊 860K / 891K  (97 %)` | Kontext fast voll — neuen Chat starten empfohlen |
| `📊 ~406K / 891K  (46 %)` | Letzter bekannter Wert (Server lieferte nur ein Delta) |
| `📊 --` | Noch keine API-Antwort abgefangen — einmal `F5` drücken |

Das Badge aktualisiert sich beim Chat-Wechsel, nach dem Senden einer Nachricht und nach einem Reload. Es lässt sich mit der Maus verschieben (Position bleibt erhalten, Doppelklick setzt es zurück).

**Bekannte Einschränkungen**

- Zwischen zwei Antworten zeigt das Badge den zuletzt empfangenen Wert; nach jeder Antwort wird er automatisch nachgeladen (ohne Reload).
- Angezeigt werden die History-/Kontext-Tokens der Unterhaltung; Datei-Tokens zählen nicht mit.
- In verzweigten Chats (Alternativ-Antworten) kann das Maximum über alle Nachrichten höher liegen als der aktive Zweig.
- Bei DeepSeek-Versionen mit geändertem API-Endpunkt muss das Skript angepasst werden.

**Datenschutz**

Das Skript sendet keine Daten irgendwohin. Es liest ausschließlich die API-Antworten, die dein Browser ohnehin empfängt, und verarbeitet sie lokal. Kein Tracking, keine externen Requests. Der letzte Wert je Chat wird lokal im Browser (localStorage) gemerkt.

Показывает текущий уровень заполнения контекстного окна в веб-чате DeepSeek в виде плавающего значка — компактно, в реальном времени и без сервера.

DeepSeek отбрасывает самые старые части переписки, когда контекст заполнен: чат «забывает» прежние детали, и это происходит незаметно. При этом DeepSeek нигде не показывает, насколько контекст уже заполнен — скрипт считает от **измеренной границы 962 000 токенов** (окно контекста 1 млн минус резерв, который сервер оставляет для ответа).

Скрипт читает поле `accumulated_token_usage`, которое и так передаётся в ответах истории чата, и показывает его в виде значка в правом нижнем углу:

```
📊 406K / 891K  (46 %)
```

Так вы сразу видите, когда стоит начать новый чат.

**Возможности**

- Показ в реальном времени — токены, округлённые до трёх знаков (`406K`, `891K`), и проценты; точные значения в подсказке
- Расход этого хода — после каждого ответа подсказка показывает попадания кэша, промахи кэша, вывод и оценку стоимости; процент соответствует собственному счётчику контекста DeepSeek
- Подходящая граница — расчёт идёт от измеренной границы контекста (962 000 токенов); лимит файлов/истории приложения (890 880) дополнительно показан в подсказке
- Без настройки — установить и забыть
- 100 % локально — без сервера, без внешних запросов, без отслеживания
- Перетаскивание — значок можно перетащить мышью в любое место; положение сохраняется, двойной щелчок возвращает его назад
- Подробная информация — подсказка с точным значением, границей контекста и статусом обновления; не исчезает при нажатии клавиш (удобно для скриншотов), скрывается при движении мыши и фиксируется щелчком
- Также в общих чатах — для `chat.deepseek.com/share/…` показывается заполнение опубликованного диалога (на момент публикации)
- Обучаемая граница — распознаёт превышение контекста (`CONTEXT_LENGTH_EXCEEDED`) и автоматически подстраивает знаменатель; можно переопределить вручную через `localStorage.xdsTokenBadge.limitOverride`
- Полный чат помечается — если DeepSeek сообщает «достигнут предел сообщений», значок показывает ⚠, а подсказка — текст сообщения
- Устойчивость к перезагрузке — последнее значение по каждому чату запоминается (помечается `~`, пока не придёт значение с сервера)

**Управление**

| Показание | Значение |
| --- | --- |
| `📊 406K / 891K  (46 %)` | Текущее заполнение — всё в порядке |
| `📊 860K / 891K  (97 %)` | Контекст почти полон — рекомендуется начать новый чат |
| `📊 ~406K / 891K  (46 %)` | Последнее известное значение (сервер прислал только дельту) |
| `📊 --` | Ответ API ещё не перехвачен — нажмите `F5` |

Значок обновляется при переключении чата, после отправки сообщения и после перезагрузки.

**Известные ограничения**

- Между двумя ответами значок показывает последнее полученное значение; после каждого ответа оно обновляется автоматически (без перезагрузки).
- Показываются токены истории/контекста переписки; токены файлов не учитываются.
- В ветвящихся чатах (альтернативные ответы) максимум по всем сообщениям может быть выше активной ветви.
- В версиях DeepSeek с изменённой конечной точкой API скрипт требует правки.

**Конфиденциальность**

Скрипт никуда не отправляет данные. Он читает только те ответы API, которые ваш браузер и так получает, и обрабатывает их локально. Без отслеживания, без внешних запросов. Последнее значение по каждому чату сохраняется локально в браузере (localStorage).

Shows the current context window usage of the DeepSeek web chat as a floating badge — compact, live and serverless.

DeepSeek truncates the oldest parts of the conversation once the context is full: the chat "forgets" earlier details without you noticing. DeepSeek never shows how full the context currently is — the script measures against the **measured limit of 962,000 tokens** (1M context window minus the reserve the server keeps for the answer).

This script reads the `accumulated_token_usage` field that is transmitted anyway in the chat history responses and displays it as a badge in the bottom right corner:

```
📊 406K / 891K  (46 %)
```

That way you can see at a glance when it is time to start a new chat.

**Features**

- Live display — tokens rounded to three digits (`406K`, `891K`) plus percent, exact values in the tooltip; **from 90 % the percentage turns red**
- Usage of this turn — after each answer the tooltip shows cache hits, cache misses, output and the estimated cost; the percentage follows DeepSeek's own context meter
- Matching limit — it measures against the measured context limit (962,000 tokens); the app's file/history limit (890,880) is shown in the tooltip as well
- Zero configuration — install and forget
- 100 % local — no server, no external calls, no tracking
- Draggable — the badge can be dragged anywhere with the mouse; the position is remembered, a double-click moves it back
- Details on demand — tooltip with the exact value, context limit and refresh status; it stays visible while you press keys (screenshot-friendly), hides on mouse movement and can be pinned by clicking
- Shared chats too — on `chat.deepseek.com/share/…` it shows the fill level of the shared conversation (as of the time it was shared)
- Self-adjusting limit — detects a context overflow (`CONTEXT_LENGTH_EXCEEDED`) and adapts the denominator automatically; can be overridden manually via `localStorage.xdsTokenBadge.limitOverride`
- Full chat is flagged — when DeepSeek reports "message limit reached", the badge shows ⚠ and the tooltip shows the notice
- Reload-proof — remembers the last value per chat (marked `~` until the server value arrives)

**Usage**

| Display | Meaning |
| --- | --- |
| `📊 406K / 891K  (46 %)` | Current fill level — all good |
| `📊 860K / 891K  (97 %)` | Context nearly full — starting a new chat is recommended |
| `📊 ~406K / 891K  (46 %)` | Last known value (server sent only a delta) |
| `📊 --` | No API response intercepted yet — press `F5` once |

The badge updates when you switch chats, after sending a message and after a reload.

**Known limitations**

- Between two answers the badge keeps showing the last value it received; after every answer it is refreshed automatically (no reload needed).
- It shows the history/context tokens of the conversation; file tokens are not included.
- In branched chats (alternative answers) the maximum across all messages can be higher than the active branch.
- On DeepSeek versions with a changed API endpoint the script needs adjusting.

**Privacy**

The script does not send any data anywhere. It only reads the API responses your browser receives anyway and processes them locally. No tracking, no external requests. The last value per chat is kept locally in your browser (localStorage).
