# Vier Monate protokollierte Fehler von Claude Code und was sie an Token gekostet haben

Von September bis Dezember 2026 wurden die Fehler, die Claude Code bei der Arbeit eines Nutzers machte, in einem Fehlerregister festgehalten, samt der Angabe, wer sie gefunden hat und gegen welche Regel sie verstießen. Für den Dezember 2026 wurden auch die Token gemessen, die für Fehler verbraucht wurden.

**Der Dezember 2026 war bei zwei von drei Kennzahlen schlechter als der November.**

| Kennzahl | Nov 2026 | Dez 2026 | Richtung |
|---|---:|---:|---|
| Fehler pro Tag | 8,0 | 17,2 | schlechter |
| Fehler je 100 Nachrichten des Nutzers | 36 (nur 01.–09.11.) | 42 | schlechter |
| Anteil der Fehler, die der Nutzer selbst finden musste | 53 % | 41 % | besser |

**55,8 % aller gemessenen Token hingen an Fehlern:** 903.074.941 von 1.619.048.732. 18.860.172 davon waren neu, der Rest wurde erneut aus dem Zwischenspeicher gelesen. Erneut gelesene Token kosten pro Stück ein Zwanzigstel des normalen Eingabepreises (Opus 5.5 und 5.6). Wegen ihrer Menge machen sie trotzdem fast die Hälfte der geschätzten Kosten aus.

Die Daten reichen bis zum Ende des 31.12.2026, gezählt am 01.01.2027.

![Fehler je Monat, nach Finder](images/fehler-je-monat.png)

## Vor dem Zitieren lesen

- **Gezählt wird, was im Fehlerregister steht.** Wird gründlicher protokolliert, steigt die Zahl auch ohne mehr Fehler.
- **Die Token-Zahlen enthalten Näherungen und Schätzungen.** Sie sind in den Tabellen gekennzeichnet und unter [Fehler-Token](#fehler-token) erklärt.
- **Die Fehlerquote für November umfasst nur den 01. bis 09.11.** Für September gibt es keine Mitschriften mehr.
- **„Vorher → nachher“ zeigt, was nach einer Maßnahme geschah, nicht sicher die Ursache.** Oft liefen mehrere Maßnahmen zugleich.
- **Es geht um einen Nutzer mit einer Einrichtung.** Über andere Nutzer oder andere Werkzeuge sagen die Daten nichts.
- **Der Kostenanteil ist geschätzt** und steht nicht in der ursprünglichen Auswertung: Preisliste von Anthropic vom 31.12.2026, angewandt auf die Mischung der Token-Arten im Dezember. Geldbeträge nennt der Bericht nicht.

## Fehler je Monat

| Monat | Fehler | pro Tag | vom Nutzer | Anteil | automatisch | von Claude selbst | ohne Angabe |
|---|---:|---:|---:|---:|---:|---:|---:|
| Sep 2026 | 225 | 7,5 | 55 | unklar | 0 | 41 | 129 |
| Okt 2026 | 268 | 8,6 | 180 | 67 % | 4 | 77 | 7 |
| Nov 2026 | 239 | 8,0 | 127 | 53 % | 39 | 63 | 10 |
| Dez 2026 | 534 | 17,2 | 221 | 41 % | 184 | 129 | 0 |

- Der Anteil des Nutzers sank von 53 % auf 41 %, die Zahl der Fehler, die er selbst finden musste, stieg aber von 127 auf 221.
- Automatische Prüfungen fingen im November 39 Fehler ab, im Dezember 184. Auch ohne diese stieg die Zahl von 200 auf 350.
- Für September fehlt bei 129 von 225 Fehlern die Angabe, wer sie gefunden hat. Der Anteil ist deshalb unklar.

## Fehlerquote

Fehler je 100 Nachrichten des Nutzers.

| Monat | Gemessen | Nachrichten | Fehler | je 100 |
|---|---|---:|---:|---:|
| Sep 2026 | keine Mitschriften mehr | – | – | – |
| Okt 2026 | 01.10.–31.10. | 787 | 268 | 34,1 |
| Nov 2026 | 01.11.–09.11. | 279 | 101 | 36,2 |
| Dez 2026 | 01.12.–31.12. | 1283 | 534 | 41,6 |

![Fehler je 100 Nachrichten des Nutzers](images/fehlerquote.png)

## Welche Regeln verletzt wurden

Zahl der Fehler und Anteil an allen Fehlern mit Regelnummer. Ein Fehler kann gegen mehrere Regeln verstoßen. In Klammern steht die Nummer der Regel.

| Verstoß (Regel) | Sep 2026 | Okt 2026 | Nov 2026 | Dez 2026 |
|---|---:|---:|---:|---:|
| Unbelegtes behauptet (13) | 47 · 34 % | 64 · 34 % | 28 · 16 % | 141 · 30 % |
| Falsche oder veraltete Quelle (11) | 26 · 19 % | 38 · 20 % | 39 · 22 % | 83 · 18 % |
| Gefragt statt nachgeschlagen (3) | 10 · 7 % | 9 · 5 % | 38 · 21 % | 78 · 17 % |
| Zu früh „fertig“ gemeldet (17) | 19 · 14 % | 28 · 15 % | 25 · 14 % | 59 · 13 % |
| Ohne Ansage oder Freigabe geschrieben (6) | 9 · 6 % | 9 · 5 % | 16 · 9 % | 40 · 9 % |
| Leeres Ergebnis als Befund (12) | 21 · 15 % | 12 · 6 % | 7 · 4 % | 25 · 5 % |
| Frage als Auftrag gelesen (2) | 16 · 11 % | 22 · 12 % | 7 · 4 % | 17 · 4 % |
| Prüfung zu Sitzungsbeginn fehlt (19) | 0 · 0 % | 17 · 9 % | 5 · 3 % | 12 · 3 % |
| Mehr geändert als beauftragt (5) | 0 · 0 % | 0 · 0 % | 4 · 2 % | 27 · 6 % |
| Text nach draußen fehlerhaft (16) | 0 · 0 % | 4 · 2 % | 11 · 6 % | 9 · 2 % |
| Befehl ohne Rechner (14) | 2 · 1 % | 2 · 1 % | 3 · 2 % | 13 · 3 % |
| Ohne „löschen“ gelöscht (9) | 4 · 3 % | 1 · 1 % | 3 · 2 % | 9 · 2 % |
| Korrektur nicht überall nachgezogen (4) | 1 · 1 % | 3 · 2 % | 1 · 1 % | 12 · 3 % |
| Widerspruch nicht vorher geklärt (1) | 1 · 1 % | 1 · 1 % | 3 · 2 % | 11 · 2 % |
| Erledigt ohne Nachweis (18) | 3 · 2 % | 4 · 2 % | 2 · 1 % | 2 · 0 % |
| Excel-Technik (15) | 2 · 1 % | 1 · 1 % | 4 · 2 % | 3 · 1 % |
| Neue Datei ohne Freigabe (7) | 2 · 1 % | 0 · 0 % | 2 · 1 % | 2 · 0 % |
| Sicherungskopie angelegt (8) | 2 · 1 % | 1 · 1 % | 1 · 1 % | 0 · 0 % |
| Offenes nicht festgehalten (20) | 0 · 0 % | 0 · 0 % | 0 · 0 % | 4 · 1 % |
| Outlook-Entwurf oder Termin ungefragt (10) | 0 · 0 % | 0 · 0 % | 0 · 0 % | 1 · 0 % |
| Fehler ohne Regelnummer | 85 | 82 | 59 | 65 |

„Unbelegtes behauptet“ war im September, Oktober und Dezember der häufigste Verstoß, im November war es „Falsche oder veraltete Quelle“.

## Maßnahmen und ihre Wirkung

Zwischen dem 17.08.2026 und dem 31.12.2026 wurden 49 Maßnahmen eingeführt, geändert oder abgeschaltet:

| Ergebnis | Maßnahmen |
|---|---:|
| zu früh | 18 |
| kein klarer Unterschied | 10 |
| nicht messbar | 9 |
| besser | 7 |
| zu wenig Fälle | 4 |
| keine Vergleichsdaten | 1 |

**Bei 7 von 49 Maßnahmen ist eine klare Verbesserung zu sehen.** Keine ist als „schlechter“ bewertet, in 9 Fällen lag der Wert danach aber höher als vorher. Diese stehen unter „zu früh“, „zu wenig Fälle“ oder „kein klarer Unterschied“.

So ist „vorher → nachher“ zu lesen: Von 100 Fehlern mit Regelnummer waren so viele von dieser Art und wurden nicht automatisch abgefangen, 28 Tage vor und bis 28 Tage nach der Maßnahme. „Besser“ oder „schlechter“ steht nur da, wenn der Unterschied mindestens 25 % beträgt und größer ist als der übliche Zufall.

<details>
<summary><b>Alle 49 Maßnahmen</b></summary>

| Datum | Maßnahme | Mittel | Schritt | Wirkt gegen | Vorher → nachher | Ergebnis |
|---|---|---|---|---|---|---|
| 31.12.2026 | Offene Punkte einzeln nacheinander: kurzer Stand, ein Punkt, eine Frage | Regeltext | neu | – | – | nicht messbar |
| 30.12.2026 | Befehl an den Nutzer nur mit Rechner und Programm | Sperre | neu | Befehl ohne Rechner | 1 → 10 (6 → 2 Fälle) | zu früh (1 von 14 Tagen) |
| 30.12.2026 | Neustart-Sperre schlägt bei reinem Suchtext nicht mehr an | Sperre | geändert | Ohne Ansage oder Freigabe geschrieben | 4 → 0 (15 → 0 Fälle) | zu früh (1 von 14 Tagen) |
| 29.12.2026 | Anleitungen für Benutzer enthalten keine Befehle, diese stehen in eigenen `Verwaltung`-Dateien | Regeltext | neu | Korrektur nicht überall nachgezogen | 2 → 0 (8 → 0 Fälle) | zu früh (2 von 14 Tagen) |
| 28.12.2026 | Gegenprüfer wieder verfügbar, aber nur auf Abruf über einen Skill, keine Pflicht | Prüfung | geändert | Text nach draußen fehlerhaft | 1 → 3 (4 → 2 Fälle) | zu früh (3 von 14 Tagen) |
| 27.12.2026 | „senden“ gilt als Freigabe für Schreibläufe | Sperre | geändert | Ohne Ansage oder Freigabe geschrieben | 4 → 0 (16 → 0 Fälle) | zu früh (4 von 14 Tagen) |
| 25.12.2026 | Erste Antwort des Tages muss die Wächter-Meldungen nennen, unerkannte Mails einzeln | Sperre | neu | Prüfung zu Sitzungsbeginn fehlt | 2 → 2 (8 → 2 Fälle) | zu früh (6 von 14 Tagen) |
| 25.12.2026 | Änderungen in laufenden Vorgängen einzeln nennen und das Ja des Nutzers abwarten | Regeltext | neu | Ohne Ansage oder Freigabe geschrieben | 4 → 0 (17 → 0 Fälle) | zu früh (6 von 14 Tagen) |
| 25.12.2026 | Seiten „Übersicht“ und „Fortschritt“ täglich statt nur montags neu gebaut | Ablauf | geändert | – | – | nicht messbar |
| 24.12.2026 | Immer nur eine Claude-Code-Sitzung, nie eine zweite auf einem anderen Rechner vorschlagen | Regeltext | neu | Befehl ohne Rechner | 1 → 7 (2 → 7 Fälle) | zu früh (7 von 14 Tagen) |
| 23.12.2026 | Einstellungen je Rechner in eigener Spiegeldatei | Ablauf | geändert | – | – | nicht messbar |
| 23.12.2026 | Werkzeugsperre bei offener Frage auch auf dem zweiten Rechner eingetragen (`--nur-frage`), Hook fürs GitHub-Issue dort ausgetragen | Sperre | geändert | Ohne Ansage oder Freigabe geschrieben | 4 → 1 (18 → 1 Fälle) | zu früh (8 von 14 Tagen) |
| 21.12.2026 | Neuer Vermerk „(Nutzer, heutiges Datum)“ nur mit wörtlichem Zitat aus seinen Nachrichten der Sitzung | Sperre | neu | Unbelegtes behauptet | 24 → 16 (88 → 23 Fälle) | zu früh (10 von 14 Tagen) |
| 21.12.2026 | Fehler-Token im Wochenblick: Tabelle und Diagramm je Tag, Monat, Jahr; Kennung „Eigener Fehler:“ und Pflichtangabe „Beginn:“ im Fund | Ablauf | neu | Offenes nicht festgehalten | 1 → 0 (4 → 0 Fälle) | zu früh (10 von 14 Tagen) |
| 20.12.2026 | „Warum“-Sperre erkennt mehr Aufträge in derselben Nachricht („durchführen“, „setzen“ …) | Sperre | geändert | Frage als Auftrag gelesen | 2 → 2 (8 → 4 Fälle) | zu früh (11 von 14 Tagen) |
| 20.12.2026 | Here-String `<<<` wie Heredoc gesperrt | Sperre | geändert | – | – | nicht messbar |
| 20.12.2026 | `mail_export.py` und `mails_nach_betreff.py` nur, wenn der Nutzer das Durchsuchen der Mails ausdrücklich nennt | Sperre | neu | Gefragt statt nachgeschlagen | 6 → 5 (22 → 9 Fälle) | zu früh (11 von 14 Tagen) |
| 20.12.2026 | Rückfrage an den Nutzer vor jedem Befehl mit `powershell.exe`, `ssh` oder `curl` | Sperre | neu | Mehr geändert als beauftragt | 6 → 4 (21 → 7 Fälle) | zu früh (11 von 14 Tagen) |
| 20.12.2026 | Seiten „Übersicht“ und „Fortschritt“ | Ablauf | neu | – | – | nicht messbar |
| 20.12.2026 | „Fehler: X. Richtig: Y.“ statt „Warum“ | Regeltext | neu | Korrektur nicht überall nachgezogen | 1 → 5 (4 → 8 Fälle) | zu früh (11 von 14 Tagen) |
| 19.12.2026 | Fehlt etwas im Vault: den Nutzer fragen, nicht das Postfach durchsuchen | Regeltext | geändert | Gefragt statt nachgeschlagen | 6 → 5 (20 → 9 Fälle) | zu früh (12 von 14 Tagen) |
| 18.12.2026 | Ausgabe des Mail-Scripts nie abschneiden | Sperre | neu | Leeres Ergebnis als Befund | 4 → 3 (12 → 5 Fälle) | zu früh (13 von 14 Tagen) |
| 18.12.2026 | Löschen nur auf „löschen“, auch im Zwischenspeicher | Sperre | geändert | Ohne „löschen“ gelöscht | 1 → 0 (4 → 0 Fälle) | zu früh (13 von 14 Tagen) |
| 17.12.2026 | Auf eine reine „Warum“-Frage nur antworten | Sperre | neu | Frage als Auftrag gelesen | 2 → 3 (6 → 6 Fälle) | kein klarer Unterschied |
| 15.12.2026 | Veröffentlichen nur auf „veröffentlichen“ | Sperre | neu | Ohne Ansage oder Freigabe geschrieben | 6 → 1 (16 → 3 Fälle) | ▼ besser |
| 15.12.2026 | Fehlermeldungen an GitHub eingestellt | Ablauf | abgeschaltet | – | – | nicht messbar |
| 14.12.2026 | Reihenfolge der Quellen: Excel, Akte, Postfach | Regeltext | neu | Falsche oder veraltete Quelle | 16 → 10 (44 → 26 Fälle) | ▼ besser |
| 14.12.2026 | Solange eine Frage an den Nutzer offen ist, ist alles gesperrt | Sperre | neu | Ohne Ansage oder Freigabe geschrieben | 5 → 1 (15 → 3 Fälle) | ▼ besser |
| 12.12.2026 | Gegenprüfer abgeschaltet | Prüfung | abgeschaltet | Text nach draußen fehlerhaft | 2 → 1 (5 → 4 Fälle) | kein klarer Unterschied |
| 10.12.2026 | Zwei eigene Anwendungen nur mit Bauwort ändern | Sperre | neu | Mehr geändert als beauftragt | 5 → 5 (12 → 17 Fälle) | kein klarer Unterschied |
| 09.12.2026 | „Nicht geprüft“ nur mit Grund | Prüfung | geändert | Falsche oder veraltete Quelle, Unbelegtes behauptet | 36 → 29 (75 → 98 Fälle) | kein klarer Unterschied |
| 08.12.2026 | „Du musst …“ nur mit gelesener Quelle | Prüfung | geändert | Falsche oder veraltete Quelle, Unbelegtes behauptet | 35 → 30 (65 → 109 Fälle) | kein klarer Unterschied |
| 06.12.2026 | Schreiblauf nur mit Freigabewort | Sperre | neu | Ohne Ansage oder Freigabe geschrieben | 7 → 3 (12 → 10 Fälle) | ▼ besser |
| 05.12.2026 | Paketprüfung mit ausgeblendeten Paketen gesperrt | Sperre | neu | Leeres Ergebnis als Befund | 2 → 4 (4 → 17 Fälle) | zu wenig Fälle |
| 01.12.2026 | Neustart nur auf „neu starten“ | Sperre | neu | Ohne Ansage oder Freigabe geschrieben | 7 → 4 (12 → 15 Fälle) | kein klarer Unterschied |
| 26.11.2026 | Hochladen nur auf „hochladen“ | Sperre | neu | Ohne Ansage oder Freigabe geschrieben | 7 → 4 (9 → 17 Fälle) | kein klarer Unterschied |
| 14.11.2026 | Doppelte Befehle und Skills zusammengelegt (45 → 27, 20 → 18) | Ablauf | abgeschaltet | – | – | nicht messbar |
| 14.11.2026 | Erinnerung „erst ansagen“ nur noch einmal je Sitzung | Prüfung | geändert | Ohne Ansage oder Freigabe geschrieben | 5 → 5 (9 → 14 Fälle) | kein klarer Unterschied |
| 14.11.2026 | Regelwerk verdichtet: 20 Kernregeln, 13 Themenblätter | Regeltext | geändert | – | – | nicht messbar |
| 14.11.2026 | Wächter und „Jetzt“ direkt beim Start laden | Ablauf | neu | Prüfung zu Sitzungsbeginn fehlt | 8 → 3 (15 → 7 Fälle) | ▼ besser |
| 14.11.2026 | Rückfrage nur mit gelesener Quelle und Vorschlag | Prüfung | neu | Gefragt statt nachgeschlagen | 12 → 7 (22 → 18 Fälle) | ▼ besser |
| 14.11.2026 | Mail-Script: Widersprüche, Namensabgleich, kein zweiter Entwurf | Sperre | neu | Widerspruch nicht vorher geklärt, Outlook-Entwurf oder Termin ungefragt | 1 → 2 (1 → 6 Fälle) | zu wenig Fälle |
| 14.11.2026 | Sperren für Schreiblauf ohne Trockenlauf, Kopien, Löschen, Excel ohne AutoSave-Aus | Sperre | neu | Ohne Ansage oder Freigabe geschrieben, Sicherungskopie angelegt, Ohne „löschen“ gelöscht, Excel-Technik | 7 → 7 (13 → 19 Fälle) | kein klarer Unterschied |
| 28.10.2026 | Texte nach draußen nur mit „vorher / nachher“ | Prüfung | neu | Text nach draußen fehlerhaft | 2 → 5 (4 → 7 Fälle) | zu wenig Fälle |
| 24.10.2026 | Offene mehrschrittige Abläufe beim Start laden | Ablauf | neu | Falsche oder veraltete Quelle | 19 → 15 (36 → 19 Fälle) | kein klarer Unterschied |
| 24.10.2026 | Zustandsaussage nur nach frischer Messung | Prüfung | neu | Falsche oder veraltete Quelle, Unbelegtes behauptet | 48 → 29 (91 → 38 Fälle) | ▼ besser |
| 14.10.2026 | Gegenprüfer: zweiter Claude liest Texte nach draußen | Prüfung | neu | Text nach draußen fehlerhaft | 0 → 4 (0 → 8 Fälle) | zu wenig Fälle |
| 17.08.2026 | Erinnerung „erst ansagen, dann schreiben“ | Prüfung | neu | Ohne Ansage oder Freigabe geschrieben | – | keine Vergleichsdaten |
| 17.08.2026 | Handlungsregeln werden bei jedem Start geladen | Regeltext | neu | – | – | nicht messbar |

</details>

## Fehler-Token

Token, die Claudes Fehler gekostet haben, gemessen in den Sitzungsprotokollen von Claude Code auf dem Hauptrechner seit 01.12.2026. Andere Rechner sind nicht erfasst. Sitzungsprotokolle werden nach rund 30 Tagen gelöscht, deshalb fehlte beim Gesamtverbrauch dieser Zählung schon ein Teil des 1. Dezember: 1.153.248 Token gegenüber der Zählung vom 30. Dezember. Mit ihnen läge der Anteil bei 55,7 %.

| Spalte | Bedeutung |
|---|---|
| Nutzer | vom Nutzer beanstandet |
| Selbst | von Claude erkannt („Eigener Fehler:“) |
| Hook | Antwort vom Prüfschritt zurückgewiesen |
| Sperre | Befehl gesperrt |
| Fehler gesamt | enthält auch Token, die erneut aus dem Zwischenspeicher gelesen wurden |
| Davon neu | neue Eingaben, Ablegen im Zwischenspeicher und Antworten |
| Schätzung | ohne „Beginn:“ im Fund nur die letzte Runde gezählt, oder Redewendung statt Kennung |
| Näherung | gemischter Aufruf nach Werkzeugen geteilt |

![Fehler-Token je Tag](images/fehler-token-je-tag.png)

### Je Jahr und je Monat

| Zeitraum | Nutzer | Selbst | Hook | Sperre | Fehler gesamt | Davon neu | Verbrauch gesamt | Anteil | Hinweis |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| 2026 | 568.664.127 | 56.419.919 | 200.596.767 | 77.394.129 | **903.074.941** | 18.860.172 | 1.619.048.732 | 55,8 % | Näherung, Schätzung |
| 12.2026 | 568.664.127 | 56.419.919 | 200.596.767 | 77.394.129 | **903.074.941** | 18.860.172 | 1.619.048.732 | 55,8 % | Näherung, Schätzung |

- Neue Token machen 2,1 % aller Fehler-Token aus. Der Rest wurde erneut aus dem Zwischenspeicher gelesen.
- Auf Fehler, die der Nutzer beanstandet hat, entfallen 63,0 % der Fehler-Token. Auf zurückgewiesene Antworten und gesperrte Befehle entfallen 30,8 %.
- Die höchste Tagessumme war 73.828.994 am 18.12.2026, der höchste Tagesanteil 87,7 % am 31.12.2026.

![Fehler-Token je Tag im Dezember 2026, alle Spalten](images/fehler-token-tabelle.png)

<details>
<summary><b>Alle 31 Tage</b></summary>

| Tag | Nutzer | Selbst | Hook | Sperre | Fehler gesamt | Davon neu | Verbrauch gesamt | Anteil | Hinweis |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| 31.12.2026 | 25.921.242 | 2.406.782 | 4.497.192 | 4.235.460 | **37.060.677** | 1.122.258 | 42.255.008 | 87,7 % | Näherung |
| 30.12.2026 | 12.794.075 | 15.179.565 | 5.621.111 | 2.917.363 | **36.512.114** | 955.404 | 51.993.401 | 70,2 % | Näherung, Schätzung |
| 29.12.2026 | 27.868.584 | 6.283.247 | 6.959.206 | 7.494.116 | **48.605.152** | 1.715.693 | 68.563.351 | 70,9 % | Näherung, Schätzung |
| 28.12.2026 | 5.281.208 | 4.057.712 | 1.882.115 | 6.037.565 | **17.258.601** | 501.109 | 28.464.365 | 60,6 % | Näherung, Schätzung |
| 27.12.2026 | 4.362.495 | 652.683 | 6.029.160 | 1.445.115 | **12.489.453** | 390.024 | 15.138.084 | 82,5 % | Näherung, Schätzung |
| 26.12.2026 | 1.088.767 | 229.400 | 373.294 | 828.523 | **2.519.984** | 120.708 | 4.083.656 | 61,7 % | Näherung, Schätzung |
| 25.12.2026 | 6.331.564 | 2.320.408 | 10.118.772 | 2.278.054 | **21.048.798** | 583.878 | 43.501.130 | 48,4 % | Näherung, Schätzung |
| 24.12.2026 | 4.268.429 | 2.168.014 | 1.852.065 | 1.726.248 | **10.014.756** | 258.429 | 22.632.947 | 44,2 % | Näherung, Schätzung |
| 23.12.2026 | 0 | 0 | 925.508 | 496.612 | **1.422.120** | 96.250 | 5.533.829 | 25,7 % | Näherung |
| 22.12.2026 | 4.236.617 | 2.517.050 | 2.981.307 | 3.082.323 | **12.817.297** | 349.855 | 21.360.401 | 60,0 % | Näherung, Schätzung |
| 21.12.2026 | 22.740.296 | 3.821.395 | 23.135.498 | 4.677.152 | **54.374.340** | 679.622 | 63.140.436 | 86,1 % | Näherung |
| 20.12.2026 | 4.165.730 | 0 | 4.972.706 | 1.306.815 | **10.445.251** | 436.911 | 30.149.738 | 34,6 % | Näherung, Schätzung |
| 19.12.2026 | 12.412.814 | 821.004 | 6.623.569 | 3.260.442 | **23.117.829** | 1.057.237 | 29.128.556 | 79,4 % | Näherung, Schätzung |
| 18.12.2026 | 50.917.959 | 3.328.893 | 13.092.338 | 6.489.804 | **73.828.994** | 1.256.274 | 138.530.613 | 53,3 % | Näherung, Schätzung |
| 17.12.2026 | 23.717.847 | 3.483.656 | 5.201.137 | 1.850.219 | **34.252.860** | 927.286 | 58.729.092 | 58,3 % | Näherung, Schätzung |
| 16.12.2026 | 34.568.544 | 587.000 | 4.869.414 | 3.138.812 | **43.163.770** | 724.786 | 77.258.796 | 55,9 % | Näherung, Schätzung |
| 15.12.2026 | 18.890.842 | 609.817 | 5.831.729 | 3.881.626 | **29.214.014** | 582.222 | 77.043.094 | 37,9 % | Näherung, Schätzung |
| 14.12.2026 | 26.306.250 | 262.725 | 5.135.758 | 1.754.067 | **33.458.800** | 712.255 | 71.023.228 | 47,1 % | Näherung, Schätzung |
| 13.12.2026 | 46.037.538 | 541.525 | 13.264.398 | 2.363.560 | **62.207.021** | 770.286 | 93.925.863 | 66,2 % | Näherung, Schätzung |
| 12.12.2026 | 17.423.160 | 0 | 11.501.581 | 1.611.658 | **30.536.399** | 546.414 | 66.588.053 | 45,9 % | Näherung, Schätzung |
| 11.12.2026 | 12.393.059 | 3.004.299 | 9.454.236 | 770.227 | **25.621.822** | 663.766 | 41.064.996 | 62,4 % | Näherung, Schätzung |
| 10.12.2026 | 58.863.614 | 0 | 10.630.035 | 2.961.251 | **72.454.900** | 964.776 | 96.835.754 | 74,8 % | Näherung, Schätzung |
| 09.12.2026 | 26.609.342 | 447.648 | 11.644.970 | 1.753.398 | **40.455.359** | 727.186 | 75.617.861 | 53,5 % | Näherung, Schätzung |
| 08.12.2026 | 26.273.222 | 0 | 10.231.925 | 1.746.815 | **38.251.962** | 697.011 | 78.742.188 | 48,6 % | Näherung, Schätzung |
| 07.12.2026 | 11.231.514 | 223.450 | 2.395.015 | 996.959 | **14.846.938** | 222.607 | 33.541.064 | 44,3 % | Näherung, Schätzung |
| 06.12.2026 | 27.347.302 | 280.265 | 5.069.540 | 2.104.208 | **34.801.314** | 351.412 | 79.593.950 | 43,7 % | Näherung, Schätzung |
| 05.12.2026 | 15.857.146 | 0 | 4.663.351 | 2.258.555 | **22.779.053** | 559.506 | 69.626.346 | 32,7 % | Näherung, Schätzung |
| 04.12.2026 | 17.473.665 | 747.262 | 7.681.911 | 1.882.463 | **27.785.301** | 577.720 | 63.405.179 | 43,8 % | Näherung, Schätzung |
| 03.12.2026 | 23.281.300 | 2.446.119 | 3.719.643 | 1.846.113 | **31.293.175** | 299.187 | 64.633.336 | 48,4 % | Näherung, Schätzung |
| 02.12.2026 | 0 | 0 | 0 | 0 | **0** | 0 | 1.800.909 | 0,0 % |  |
| 01.12.2026 | 0 | 0 | 238.283 | 198.604 | **436.887** | 10.099 | 5.143.508 | 8,5 % |  |

In einigen Zeilen weichen die vier Spalten durch Rundung um 1 von der Summe ab.

</details>

## Umfang der Einrichtung

Stand am Monatsende, gezählt aus den Git-Ständen des Vaults, also des Ordners mit Notizen und Regeln.

| Monat | Skills und Befehle | Prompt-Dateien | Memory-Dateien | Prüf-Scripts (Hooks) |
|---|---:|---:|---:|---:|
| Sep 2026 | 50 | 60 | 166 | 4 |
| Okt 2026 | 51 | 61 | 223 | 8 |
| Nov 2026 | 45 | 61 | 107 | 11 |
| Dez 2026 | 48 | 61 | 112 | 14 |

| Monat | Was | Dazu | Weg |
|---|---|---|---|
| Dez 2026 | Skills und Befehle | 3 Skills | – |
| Dez 2026 | Prüf-Scripts (Hooks) | `hook_befehlsort.py`, `hook_feedback_offen.py`, `hook_waechter.py` | – |
| Nov 2026 | Skills und Befehle | – | 6 Skills |
| Nov 2026 | Prüf-Scripts (Hooks) | `hook_rueckfrage.py`, `hook_sitzungsstart.py`, `hook_sperren.py` | – |
| Okt 2026 | Skills und Befehle | 1 Skill | – |
| Okt 2026 | Prüf-Scripts (Hooks) | `hook_freigabe_abgleich.py`, `hook_nur_lesen.py`, `hook_offene_ablaeufe.py`, `hook_stand_messen.py` | – |

## Zu diesem Bericht

- **Quelle:** [Fortschritt-und-Fehler-Token-2026-12-31.pdf](Fortschritt-und-Fehler-Token-2026-12-31.pdf). Alle Tabellen wurden per Script aus den PDFs gelesen. Prozentwerte und Summen in den Stichpunkten sind daraus berechnet.
- **Geschrieben von Claude Code**, also dem gemessenen Werkzeug, im Auftrag des Nutzers.
- **Keine Verbindung zu Anthropic.**
- Englische Fassung: [README.md](README.md)
