---
title: Migration von Airtable zu Workfront Planning mit CX Enterprise Coworker
description: Sie können eine Airtable-Basis mithilfe von Adobe CX Enterprise Coworker in Adobe Workfront Planning verschieben. Ein Mitarbeiter liest Ihre Datenbank, schlägt vor, wie ihre Struktur der Planung zugeordnet wird, erstellt einen passenden Arbeitsbereich und lädt Ihre Daten in diese. Sie überprüfen den Plan und genehmigen jede Änderung, bevor sie vorgenommen wird.
author: Alina, Becky
feature: Workfront Planning
role: User, Admin
recommendations: noDisplay, noCatalog
autotag-review: '2026-12-14T20:15:30.359Z'
TQID: 'https://experienceleague.adobe.com/sbbvb1V9vuwmJI88eASryDKMy2m-e48IY34u8K5qFiI'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: 9e23143e-3f4f-5cbb-821d-095a63bee200
    internal-label: Strategic Planning
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 4957f3f7f5c299a052244809ed80d805a24c2a99
workflow-type: tm+mt
source-wordcount: '1043'
ht-degree: 0%
---

# Migration von Airtable zu Workfront Planning mit CX Enterprise Coworker

<!-- add to TOC and miniTOC-->
<!--below - from Claude, not edited yet, as of D ec 18, 2026-->

## Überblick

Sie können eine Airtable-Basis in Adobe Workfront Planning verschieben, indem Sie das Airtable Migration-Plug-in für Adobe CX Enterprise Coworker verwenden. Ein Mitarbeiter liest Ihre Datenbank, schlägt vor, wie ihre Struktur der Planung zugeordnet wird, erstellt einen passenden Arbeitsbereich und lädt Ihre Daten in diese. Sie überprüfen den Plan und genehmigen jede Änderung, bevor sie vorgenommen wird.

Coworker konvertiert Airtable-Inhalte wie folgt in Planning:

* **Basis:** wird zu einem Planungsarbeitsbereich.
* **Tabellen:** werden zu Datensatztypen.
* **Felder:** werden zu Feldern des entsprechenden Datensatztyps. Einzelauswahlfelder behalten ihre ursprünglichen Optionen bei. Daten werden zu Datumsfeldern, Budget wird zu einem Währungsfeld, Geschätzte Stunden zu einem Zahlenfeld und Langtextfelder wie Ziel bleiben langer Text.
* **Datensätze:** werden in die entsprechenden Datensatztypen geladen.
* **Verknüpfte Datensätze:** werden zu Planungsverbindungen. Airtable speichert jeden Link in beiden Tabellen, sodass ein Mitarbeiter jede Beziehung einmal erstellt und die doppelten Rückwärtsfelder überspringt.

Der Mitarbeiter lädt Daten in dieser Reihenfolge: Arbeitsbereich, Datensatztypen und -felder, Datensätze und dann Verbindungen. Nach Abschluss vergleicht sie die Anzahl der Datensätze für jede Tabelle und führt Stichproben durch.

Coworker hat schreibgeschützten Zugriff auf Ihre Airtable-Basis. Es ändert oder löscht nichts in Airtable.

Das Beispiel in diesem Artikel migriert eine Basis für die Produkteinführung im Frühjahr mit vier Tabellen (Team, Kanäle, Kampagnen und Ergebnisse) und 33 Datensätzen.

### Zugriffsanforderungen

* Ein Workfront-Administrator muss die einmalige Einrichtung in diesem Artikel abschließen.
* Sie benötigen ein Airtable-Konto, das auf die zu migrierende Basis zugreifen und ein persönliches Zugriffstoken erstellen kann.
* Sie benötigen die Berechtigung zum Erstellen von Arbeitsbereichen in Workfront Planning.

### Einschränkungen

* Airtable ist die einzige unterstützte Quelle. Die Migration von monday.com wird als in Kürze verfügbar aufgeführt.
* Der Mitarbeiter führt keinen separaten Vergleich von Datensätzen mit Airtable durch. Überprüfen Sie Ihre Daten nach Abschluss der Migration.
* In Währungsfeldern wird USD verwendet, wenn ein Mitarbeiter den Währungscode nicht in der Airtable-Einstellung ermitteln kann.

## Schließen Sie die einmalige Einrichtung ab

Führen Sie diese beiden Schritte vor der ersten Migration aus. Sie müssen sie für spätere Migrationen nicht wiederholen.

### Schreibwerkzeuge zulassen

Ein Administrator führt diesen Schritt für jede Workfront-Instanz einmal aus. Ohne Schreib-Tools kann ein Kollege Workfront lesen, aber nichts erstellen.

1. Wechseln Sie in Workfront zu **Einstellungen** > **System** > **Voreinstellungen**.
2. Aktivieren Sie im Abschnitt **Voreinstellungen für Mitarbeiter und MCP** **MCP-Tools schreiben**.
3. Wählen Sie **Speichern** aus.

### Installieren des Plug-ins „Airtable Migration“

Jeder Benutzer installiert das Plug-in einmal. Alternativ kann sie ein Administrator einmal für die gesamte Organisation installieren.

1. Öffnen Sie in Workfront den App Switcher und wählen Sie **Mitarbeiter** aus.
2. Zu **Anpassungen** > **Plug-ins** wechseln.
3. Nach **Airtable** suchen.
4. Installieren Sie das Plug-in **Airtable Migration**. Nach der Installation zeigt die Karte eine Schaltfläche **Entfernen** an.
5. (Optional) Um das Plug-in für Ihre gesamte Organisation zu installieren, wählt ein Administrator die Registerkarte **Organisation** oben auf der Seite aus und installiert es dort anstatt auf der Registerkarte **Benutzer**.

## Migrieren Ihrer Airtable-Basis

### Schritt 1: Migration starten

1. Navigieren Sie in Workfront Planning zur Seite **Arbeitsbereiche** und wählen Sie **Arbeitsbereich erstellen** aus.
2. Select **Daten migrieren**.
3. Wählen Sie im Dialogfeld **Daten aus einem anderen Tool migrieren** **Airtable** aus und wählen Sie dann **Starten** aus.

Ein Mitarbeiter wird in einem Bedienfeld neben der Seite geöffnet.

### Schritt 2: Airtable verbinden

Coworker benötigt ein persönliches Zugriffstoken, das ihm schreibgeschützten Zugriff auf Ihre Datenbank gewährt.

1. Wählen Sie im Dialogfeld **Airtable verbinden** die Option **Token in Airtable erstellen**. Airtable Builder Hub wird in einer neuen Registerkarte geöffnet.
2. Wählen Sie im Builder-Hub **Token erstellen**.
3. Geben Sie im Feld **Name** einen Namen für das Token ein, z. B. `Workfront Planning read access`.
4. Wählen Sie unter **Zugriff** die Option **Basis hinzufügen** und fügen Sie nur die Basis hinzu, die Sie migrieren möchten.
5. Wählen Sie unter **Bereiche** **Bereich hinzufügen** und fügen Sie beide Bereiche hinzu:
   * `data.records:read` zum Lesen der Datensätze
   * `schema.bases:read`, um die Struktur der Basis zu lesen
6. Select **Token erstellen** und Token kopieren.
7. Kehren Sie zu Workfront zurück, fügen Sie das Token in das Feld **Persönliches Zugriffstoken** ein und wählen Sie **Verbinden und starten**.

Coworker speichert das Token in Ihren Coworker-Geheimnissen und beginnt mit dem Lesen Ihrer Datenbank.

### Schritt 3: Plan überprüfen

Coworker listet Ihre Airtable-Basen auf, inventarisiert die Tabellen und die Anzahl der Einträge und schlägt dann einen Plan vor. Im Beispiel wurden alle vier Tabellen und 33 Datensätze gefunden.

Bevor Änderungen vorgenommen werden, fasst Coworker zusammen, wie Ihre Basis Planning zugeordnet wird und fragt, wo die Daten geladen werden sollen.

1. Überprüfen Sie die vorgeschlagene Zuordnung von Tabellen, Feldern und Links.
2. Wählen Sie in der Frage **Workspace** eine der folgenden Optionen aus:
   * **Neuer Arbeitsbereich:** Erstellt einen Arbeitsbereich mit dem Namen nach Ihrer Basis und verwendet die Zuordnung wie dargestellt.
   * **Vorhandener Arbeitsbereich:** lädt die Daten in einen von Ihnen benannten Arbeitsbereich.
   * **Zuordnung ändern:** ermöglicht es, Änderungen an der Zuordnung zuerst zu beschreiben.
3. Select **Senden**.

Sie können auch eine klärende Frage eingeben oder Ihren Kollegen anweisen, im Meldungsfeld etwas Anderes zu tun.

### Schritt 4: Änderungen genehmigen

Ein Mitarbeiter erstellt den Arbeitsbereich, nachdem Sie Ihre Antwort gesendet haben. Bei jeder neuen Art von Änderung, z. B. beim Erstellen von Datensatztypen und beim Erstellen von Datensätzen, wird nur einmal eine Berechtigung abgefragt.

1. Wenn eine Karte **Kollegen Ihre Erlaubnis benötigt, um den folgenden Vorgang auszuführen**, überprüfen Sie den Vorgang.
2. Select setzt das Häkchen, um es zu genehmigen, oder wählt das X, um es abzulehnen.
3. Wiederholen Sie den Vorgang für jede Karte, die angezeigt wird, bis der Kollege fertig ist.

Wenn ein Schritt fehlschlägt, versucht es der Mitarbeiter erneut. Im Beispiel sind Datumsfelder im Format fehlgeschlagen, und ein Kollege hat sie zusammen mit den Verbindungsfeldern erneut versucht.

## Überprüfen der Ergebnisse

Nach Abschluss der Migration meldet der Mitarbeiter, was verschoben wurde. Die Zusammenfassung enthält eine Tabelle, die die Datensatzanzahl für jede Airtable-Tabelle mit der Anzahl der in Planning erstellten Datensätze vergleicht, sowie Hinweise zur Zuordnung von Feldern und Links.

1. Wählen Sie in der Zusammenfassung **Arbeitsbereich öffnen**.
2. Öffnen Sie jeden Datensatztyp und überprüfen Sie, ob die Datensätze, Feldwerte und Verbindungen korrekt aussehen. Überprüfen Sie beispielsweise im Datensatztyp Kampagnen , ob Status, Budget, Ziel, Launch-Datum, Eigentümer, Kanäle und Ergebnisse erreicht wurden.
3. Vergleichen Sie die Zahlen mit Ihrer Airtable-Basis. Im Beispiel verfügte Team über 6 Datensätze, Kanal 7, Kampagnen 5 und Ergebnisse 15, und alle wurden erstellt.

Ihr Airtable-Stützpunkt ist jetzt in Workfront planbereit.
