---
name: slack-doc-request
description: Bearbeiten einer Dokumentationsanfrage, die als beliebiger Slack-Thread oder Nachricht eingeht - Fassen Sie den Thread zusammen und aktualisieren Sie dann (wenn der Benutzer dies wünscht) die relevanten Hilfeartikel in einer Writer-benannten Verzweigung und erstellen Sie ein Problem in dem Dokumentationsanfrage-Workfront-Projekt, das dem Writer zugewiesen wurde, der dies ausgeführt hat. Verwenden Sie , wenn der/die Benutzende einen Slack-Link oder eingefügten Thread freigibt und z. B. „diesbezüglich ein Problem erstellen“ oder „Dokumente aktualisieren und ein Problem erstellen“ sagt.
source-git-commit: 2de31b51c8f4221f6ddfb2df776c8517ddd3a786
workflow-type: tm+mt
source-wordcount: '1505'
ht-degree: 0%
---

# Slack-Dokumentationsanfrage

Dies ist ein Befehl (`.claude/commands/slack-doc-request.md`), keine Fertigkeit. Wenn der Benutzer darauf verweist, lesen Sie diese Datei und folgen Sie ihr direkt.

Verarbeitet eine Dokumentationsanfrage aus einem Slack-Thread oder einer Nachricht (nicht nur eine feste Anfragevorlage). Fassen Sie die Anfrage zusammen, aktualisieren Sie optional die Dokumente und erstellen Sie dann ein Tracking-Problem in Workfront.

Dieser Befehl erstellt keine Versionshinweise und auch keine Aufgabe in einem benutzerdefinierten Formular. Dadurch wird ein einfaches Problem mit einer Zusammenfassung und dem Slack-Link in der Beschreibung erstellt.

## Schritt 1: Ermitteln des Verfassers

Die Autoren sind **Courtney**, **Alina**, **Lisa** und **Becky**. Ermitteln Sie, wer diesen Befehl ausführt. Gehen Sie nicht davon aus.

1. Rufen Sie `insights_get_current_user` auf und gleichen Sie den zurückgegebenen Namen mit einem der vier Writer ab. Benutze von hier an den Vornamen des Verfassers.
2. Wenn dies mehrdeutig ist oder fehlschlägt, überprüfen Sie den Slack-Benutzer (das Profil des angemeldeten Slack-Benutzers) als Abgleich.
3. Wenn der Benutzer immer noch nicht mit einem der vier Benutzer abgeglichen werden kann, fragen Sie, wer dies ausführt. Raten Sie nicht.

Vornamen (`{Writer}`) und Workfront-Benutzer-ID des Verfassers beibehalten. Sie werden verwendet für:

* Name der Verzweigung (Schritt 4)
* den Text für die Kennzeichnung `CHECK ME` (Schritt 5)
* den zugewiesenen Anfragenempfänger (Schritt 6)

## Schritt 2: Anforderungsdetails abrufen

Wenn ein Slack-Link angegeben ist, analysieren Sie die `channel_id` und `message_ts` aus der URL und rufen Sie den Thread ab (`slack_read_thread`, oder `slack_get_thread_replies`, wenn dies das verbundene Tool ist - versuchen Sie beide, wenn einer fehlschlägt). Permalink des Threads beibehalten - er wird in der Problembeschreibung aufgeführt.

Slack-Verbindungen in dieser Umgebung sind unzuverlässig. Wenn ein Abruf fehlschlägt:

* Einmal versuchen.
* Wenn der Abruf immer noch fehlschlägt, teilen Sie dem Benutzer einfach mit, dass der Abruf fehlgeschlagen ist, und bitten Sie ihn, den Thread-Inhalt direkt einzufügen. Raten Sie nicht auf den Inhalt und geben Sie nicht leise auf.

Da der Thread keine feste Vorlage hat, lesen Sie den gesamten Thread (einschließlich der Antworten) und schreiben Sie eine kurze Zusammenfassung:

* **Anforderungsdatum**: Die Funktion, die Änderung oder das Problem in einem oder zwei Sätzen.
* **Wichtige Details** - Exakte Benutzeroberflächen-Kennzeichnungen, Feldnamen, Schritte, Verhalten und alle spezifischen Punkte, die der Antragsteller berücksichtigen möchte. Nur das einbeziehen, was der Thread tatsächlich sagt.
* **Zeitvorgabe** - alle genannten Veröffentlichungs- oder Fälligkeitsdaten. Wenn keine, sage, keiner wurde gegeben.
* **Offene Fragen** - alles, was im Thread unklar ist oder einen Konflikt verursacht.

Wenn der Thread eine Verknüpfung zu einer Confluence-Wiki-Spezifikation herstellt, rufen Sie sie (`get_wiki_content`) ab, bevor Sie etwas schreiben, und ziehen Sie sie technischen Details gegenüber dem Slack-Text vor. Wenn der Wiki-Connector nicht verfügbar ist (401), sagen Sie es so und fahren Sie mit dem Slack-Inhalt fort. Erfinde keine Details, um die Lücke zu füllen.

Zeigen Sie dem Benutzer vor dem Fortfahren die Zusammenfassung in ein paar Zeilen, damit er sie korrigieren kann.

## Schritt 3: Fragen Sie, was der Benutzer möchte

Fragen Sie den Benutzer, den er möchte. Verwenden Sie das Frage-Tool, falls verfügbar:

* **Dokumentationsänderungen plus Problem** - Aktualisieren Sie die Hilfeartikel auf einer neuen Verzweigung und erstellen Sie dann das Problem.
* **Nur das Problem** - Berühren Sie das Repository nicht. Fahren Sie mit Schritt 6 fort.

Gehen Sie nicht davon aus. Fragen Sie jedes Mal, auch wenn der Thread so klingt, als ob er Dokumentaktualisierungen benötigt.

Wenn sie sich für Dokumentationsänderungen entscheiden, stellen Sie eine zweite Frage darüber, wie sie die Änderungen überprüfen möchten:

* **Jede Änderung genehmigen** - Den vorgeschlagenen alten und neuen Text für jede Datei anzeigen und vor der Bearbeitung auf die Genehmigung warten.
* **Nehmen Sie die Änderungen vor und fügen Sie CHECK ME-Kommentare hinzu** - nehmen Sie die Änderungen direkt vor und fügen Sie einen `CHECK ME`-Kommentar hinzu (siehe Schritt 5), wenn etwas überprüft oder bestätigt werden muss.

Merken Sie sich die Antwort und verwenden Sie sie in Schritt 5.

## Schritt 4: Verzweigung erstellen (nur Dokumentationsänderungen)

Bevor Sie Dateien berühren, erstellen Sie eine neue Git-Verzweigung und checken Sie sie aus. Verzweigung von der aktuellen Standardverzweigung (`main`), nicht die Verzweigung, die ausgecheckt wird.

Wenn der/die Benutzende bereits eine Verzweigung erstellt und benannt hat, verwenden Sie sie stattdessen.

Benennen Sie die Verzweigung `{writer}-{short-kebab-case-description}`, wobei `{writer}` der Vorname in Kleinbuchstaben aus Schritt 1 ist und die Beschreibung aus der Anfrage abgeleitet wird (zum Beispiel `courtney-share-automations`, `alina-webhook-update`). Halten Sie es kurz - ein paar Worte.

Wenn die Arbeitsstruktur nicht sauber ist und nicht bestätigte Änderungen nicht verwandter Arbeit enthalten, stoppen Sie und informieren Sie den Benutzer, anstatt eine Verzweigung darüber vorzunehmen. Unter Windows können Zeilenendunterschiede dazu führen, dass fast jede Datei geändert aussieht. Erkundigen Sie sich daher bei `git diff --ignore-cr-at-eol --stat`, bevor Sie entscheiden, dass die Baumstruktur nicht sauber ist.

Dieser Befehl übergibt, pusht oder öffnet nie eine Pull-Anfrage. Der Benutzer prüft und tut all dies.

## Schritt 5: Dokumentation aktualisieren (nur Dokumentationsänderungen)

Befolgen Sie die ständigen Regeln dieses Repositorys (`CLAUDE.md` / `AGENTS.md`):

* **Vorher Kandidatenartikel suchen.** Nach `help/` vorhandenen Artikeln suchen, deren Inhalt möglicherweise passt und eine kurze, sortierte Liste mit jeweils einem einzeiligen Grund anzeigt. Fragen Sie den Benutzer, wohin er gehört, bevor Sie ihn entwerfen. Schlagen Sie nur dann einen neuen Artikel vor, wenn er nicht passt.
* **Überprüfungsmodus.** Verwenden Sie die Antwort aus Schritt 3:
  * **Jede Änderung genehmigen:** Zeigen Sie für jede `.md`-Hilfedatei den alten und den neuen Text und das, was Sie ändern möchten, und warten Sie vor der Bearbeitung auf die explizite Genehmigung.
  * **Nehmen Sie die Änderungen vor und fügen Sie CHECK ME-Kommentare hinzu:** Der Benutzer hat auf „offer-before-edit“ für diesen Durchgang verzichtet. Nehmen Sie die Änderungen direkt vor, einen Artikel nach dem anderen, und fügen Sie einen `CHECK ME` Kommentar (Format unten) zu allem hinzu, was die Überprüfung des Autors erfordert: unbestätigte Details, Urteilssprüche aufgrund von Formulierungen oder Platzierungen und alles, was Sie abgeleitet haben, anstatt es in der Quelle zu lesen. Fassen Sie dann jede Änderung in Ihrer Antwort zusammen, damit der Benutzer die Differenz überprüfen kann.
* Wenden Sie die Schreibqualitätsstandards des Repositorys auf alles an, was Sie schreiben, und stimmen Sie mit der Struktur, den Überschriftenebenen und der Terminologie des umgebenden Artikels überein.

Zusätzliche Regeln für diesen Befehl:

* Erfinden Sie keine technischen Details (exakte Feldnamen, Berechtigungsbereiche, Schritte), die nicht im Slack-Thread oder in der verknüpften Spezifikation enthalten sind. Wenn etwas nicht bestätigt ist, kennzeichnen Sie es mit einem HTML-Kommentar, der den Namen des **laufenden Verfassers in Großbuchstaben verwendet**: `<!-- COURTNEY CHECK ME: confirm the exact permission scope before publishing -->`, `<!-- ALINA CHECK ME: ... -->`, `<!-- LISA CHECK ME: ... -->`, `<!-- BECKY CHECK ME: ... -->`. Verwenden Sie nie den Namen eines anderen Autors und nie einen sichtbaren Hinweis. Er darf nicht auf der veröffentlichten Seite gerendert werden.
* **Flags und Tabellen:** HTML-Kommentare funktionieren in einer Tabelle nicht. Wenn ein Flag zu einer Tabellenzeile oder -zelle gehören würde, fügen Sie den Kommentar sofort **nach der Tabelle** in eine eigene Zeile ein und benennen Sie die Zeile oder Zelle, auf die er verweist, zum Beispiel `<!-- BECKY CHECK ME: "Scopes" row - confirm the default value -->`.
* Für eine brandneue Artikeldatei folgen Sie den Konventionen dieses Repositorys: keine fabrizierten `exl-id`/`TQID` in frontmatter und konvertieren Sie die Datei nach der Erstellung in CRLF/no-BOM (das Tool `Write` ist standardmäßig auf LF eingestellt).
* Verkabeln Sie jede neue Seite in jede gültige Navigationsdatei, nicht nur eine: die primäre `TOC.md` des Produktbereichs (diese steuert das veröffentlichte Navigationsfenster) und jeden Inhaltsindex oder jede Landingpage, der bzw. die auf Artikel dieser Art verweist. Bestätigen Sie, dass sich der Eintrag auf derselben Verschachtelungsebene befindet wie die am nächsten liegenden gleichrangigen Artikel in jedem.
* Bestehende Artikel verwenden CRLF-Zeilenenden. Das Tool `Edit` kann bei mehrzeiligen Übereinstimmungen in CRLF-Dateien fehlschlagen. Nehmen Sie daher mehrzeilige Änderungen mit einem Skript vor, das Bytes liest und schreibt und `\n` in `\r\n` konvertiert, und bestätigen Sie dann mit `git diff --ignore-cr-at-eol --stat`, dass nur die beabsichtigten Zeilen geändert wurden.
* Wenn der Benutzer einen Screenshot freigibt, verwenden Sie ihn, um genaue Kennzeichnungen zu bestätigen und `CHECK ME` geöffnete Flags aufzulösen. Es ist nur Referenzmaterial und wird nicht in den Artikel aufgenommen, es sei denn, der Benutzer sagt dies.
* Lassen Sie alle Änderungen unverändert. Führen Sie `git commit` oder `git add` nie aus, auch wenn Sie während der Aufgabe darum gebeten werden, „abzuschließen“.

## Schritt 6: Workfront-Anfrage erstellen

Projekt: `https://experience.adobe.com/#/@adobeinternalworkfront/so:hub-Hub/workfront/project/556dcacc004cf72bceea638467cdc2e0/tasks`, ID `556dcacc004cf72bceea638467cdc2e0`. Bestätigen Sie, dass das Problem aufgelöst wird (z. B. mit `insights_summarize_object` oder `insights_find_workfront_data`), bevor Sie das Problem erstellen. Wenn nicht, stoppen Sie und informieren Sie den Benutzer.

Erstellen Sie ein **Problem** (objectType `issue`), keine Aufgabe. Vor dem Erstellungsaufruf `read_workflow_docs` mit `workfront://tools/create-any-object` und `workfront://knowledge/issue/create` aufrufen.

| Feld | Wert |
|---|---|
| `name` | `{Writer} - {short request title}` |
| `projectID` | `556dcacc004cf72bceea638467cdc2e0` |
| `assignedToID` | die Benutzer-ID des Verfassers aus Schritt 1 (die Person, die diesen Befehl ausgeführt hat) |
| `description` | Siehe unten |

Es ist kein benutzerdefiniertes Formular für die Produktdokumentation vorhanden. Legen Sie daher keine `categoryID`-, Vorschaudaten, Einschränkungen, Versionshinweise oder `DE:`-Felder fest. Legen Sie kein übergeordnetes Element fest.

`description` enthält:

1. Die Zusammenfassung aus Schritt 2 (angeforderte Informationen, wichtige Details, Zeitpunkt, offene Fragen).
2. Ein Link zum Slack-Thread.
3. Nur wenn Dokumentänderungen vorgenommen wurden: Name der Verzweigung und repo-relativer Pfad jedes erstellten oder geänderten Artikels (einer pro Zeile, mit `(new)` nach neuen Artikeln und eingeschlossenen Inhaltsverzeichnisdateien oder Indexdateien). Sagen Sie einfach, dass die Änderungen nicht übernommen wurden.

Beschreibung unter 4.000 Zeichen speichern. Wenn die Zusammenfassung zu lang ist, kürzen Sie sie und geben Sie in der Beschreibung an, dass die vollständige Anfrage im Slack-Thread enthalten ist.

## Schritt 7: Zurück an den Benutzer bestätigen

Klarer Bericht:

* Wen Sie als Autor identifiziert haben und wie (Workfront-Benutzer, Slack-Abgleich oder der Benutzer hat es Ihnen gesagt).
* Name des Problems, URL und die von Ihnen festgelegten Felder, einschließlich des Verantwortlichen.
* Wenn Dokumentänderungen vorgenommen wurden: Der Name der Verzweigung, welche Dateien Sie geändert und was Sie hinzugefügt haben, und dass nichts als Pull-Anfrage übergeben, gepusht oder geöffnet wird.
* Wenn nur das Problem angefordert wurde, vergewissern Sie sich, dass keine Verzweigung oder Dokumentänderungen vorgenommen wurden.
* Alles, worüber Sie sich nicht vollkommen sicher waren - Slack oder das Wiki, unerreichbarer, mehrdeutiger Zielartikel, unklarer Writer Match oder jedes Detail, das markiert wurde, anstatt zu erraten.
