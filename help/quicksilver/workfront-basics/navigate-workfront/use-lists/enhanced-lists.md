---
navigation-topic: get-started-with-workfront
title: Erweiterte Listen verwenden
description: Erweiterte Listen verwenden ein Tabellenformat für die Anzeige der Listenelemente und haben ein anderes Erscheinungsbild als die Standardlisten.
author: Lisa
feature: Get Started with Workfront
exl-id: 4c25ed54-b147-4fd3-8d00-6f1ba61bbd38
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/2h2QsF799S3w-QTA1sswerywOQvdO9uWZppf5Y-tZvk'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: c042179c-157b-516d-b27c-e3bf303e8567
    internal-label: Get Started with Workfront
subfeature_v2:
  - id: e147ce9d-7675-49bd-8a32-44f27d865560
    internal-label: Get started
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 0765c0f585fe3ac1f055d601ce2aa21fbe2da3d1
workflow-type: tm+mt
source-wordcount: '4295'
ht-degree: 1%
---
# Verwenden von erweiterten Listen

{{preview-fast-release-general}}

Erweiterte Listen sind in einigen Bereichen von Adobe Workfront verfügbar. Diese Listen verwenden ein Tabellenformat für die Anzeige der Listenelemente und haben ein anderes Erscheinungsbild als die Standardlisten. Die Verwaltung von Ansichten wurde ebenfalls verbessert, einschließlich Filtern, Gruppieren, Verwalten von Spalten und Suchen.

Informationen zu den Standardlisten finden Sie unter [Erste Schritte mit Listen in Adobe Workfront](/help/quicksilver/workfront-basics/navigate-workfront/use-lists/view-items-in-a-list.md).

>[!NOTE]
>
>Jede erweiterte Liste kann anders konfiguriert werden, damit Sie die benötigten Daten anzeigen können. Nicht alle in diesem Artikel beschriebenen Funktionen werden in jeder Liste verwendet, und einige Listen können spezielle Funktionen enthalten, die nur für diese Liste gelten.

## Zugriffsanforderungen

+++ Erweitern, um die Zugriffsanforderungen für die in diesem Artikel beschriebene Funktionalität anzuzeigen.

<table style="table-layout:auto">
 <col> 
 <col>
 <tbody> 
  <tr> 
   <td>Adobe Workfront-Paket</td> 
   <td><p>Beliebig</p></td> 
  </tr> 
  <tr> 
   <td>Adobe Workfront-Lizenz</td> 
   <td>
   <p>Mitwirkende oder höher</p>
   <p>Anfragende oder höher</p></td>
  </tr>
 </tbody> 
</table>

Weitere Informationen finden Sie unter [Zugriffsanforderungen in der Dokumentation zu Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Objekte, die erweiterte Listen verwenden

Im Folgenden finden Sie einige Typen von Workfront-Objektlisten, die das erweiterte Listenformat verwenden, sowie einige der Bereiche, in denen sie standardmäßig angezeigt werden, wenn Sie über die Berechtigung zum Anzeigen des Objekts verfügen.

>[!NOTE]
>
>Diese Liste ist nicht vollständig. Jede dieser Objektlisten kann auch in einem Bericht oder Dashboard angezeigt werden. Beispielsweise zeigt ein Anfragebericht oder ein Dashboard, das einen Anfragebericht enthält, auch eine Liste von Anfragen an.

| Workfront-Liste | Speicherort der Objektliste |
| --- | --- |
| Prioritäten | <ul><li>Startseite > Wählen Sie im linken Menü das Symbol Prioritäten aus.</li><li>Hauptmenü > Prioritäten</li></ul> |
| Liste der Anfragen | <ul><li>Hauptmenü > Anfragen (nur für neue Umgebung)</li><li>Widget „Meine Anfragen“ auf der Startseite</li></ul> |
| Listen mit Status, Prioritäten, Schweregraden, Bedingungen und Wechselkursen im Setup | <ul><li>Setup > Projektvoreinstellungen > Status</li><li>Setup > Projektvoreinstellungen > Prioritäten</li><li>Setup > Projektvoreinstellungen > Schweregrade</li><li>Setup > Projektvoreinstellungen > Bedingungen</li><li>Einrichten > Projektvoreinstellungen > Wechselkurse</li></ul> |
| Listen der Aktionen und verfolgten Felder in den Aktualisierungs-Feeds | <ul><li>Setup > Benutzeroberfläche > Aktualisierungs-Feeds > Registerkarte „Getrackte Felder“</li> <li>Setup > Benutzeroberfläche > Aktualisierungs-Feeds > Registerkarte „Aktionen“</li></ul> |
| Scorecard-Liste | Setup > Scorecards |
| Liste der Risikotypen | Setup > Risikotypen |
| Liste der Aufgabengebiete und Tarife auf einer Tarifkarte | Einrichten > Tarifkarten > Tarifkarte auswählen > Aufgabengebiete und Tarife |
| Liste der Standorte | Setup > Standorte |
| Liste der Übersetzungen | Setup > Lokalisierung |
| Integrationslisten | <ul><li>Setup > Dokumente > SharePoint-Integration</li><li>Setup > Dokumente > Benutzerdefinierte Integration</li><li>Setup > Dokumente > Experience Manager Assets</li></ul> |
| <span class="preview">Liste der Layout-Vorlagen</span> | <span class="preview">Einrichtung > Schnittstelle > Layoutvorlagen</span> |
| <span class="preview">Liste der Ereignisbenachrichtigungen</span> | <ul><li><span class="preview">Einrichtung > E-Mail > Benachrichtigungen > Ereignisbenachrichtigungen</span></li><li><span class="preview">Seite mit Gruppendetails > Ereignisbenachrichtigungen</span></li></ul> |
| Liste von Berichten | Hauptmenü > Berichte (**Freigebbare Ordner verwenden** muss aktiviert sein) |
| Listen mit Warteschlangenthemen, Themengruppen und Routing-Regeln | <ul><li>Projekt oder Vorlage > Warteschlangenthemen</li><li>Projekt oder Vorlage > Themengruppen</li><li>Projekt oder Vorlage > Routing-Regeln</li></ul> |
| Liste der Momentaufnahmen | Projekt > Momentaufnahmen |
| Liste der Ressourcen für die Abrechnung | Projekt > Ressource für Abrechnung |
| Liste der Vorgänger | Setup > Aufgabe oder Vorlagenaufgabe > Vorgänger |
| Neue erweiterte Zuweisungen für eine Aufgabe | Aufgabe > Arbeitsaufträge > Erweitert |
| Ansicht aller Versionen eines Dokuments | Projekt > Dokumente > Dokumentdetails > Alle Versionen |
| Pinnwand-Administratoransicht | Pinnwände > Admin-Ansicht |
| Dokumente zum Adobe Cloud-Speicher | Projekt, Aufgabe, Problem, Portfolio, Programm, Vorlage, Vorlagenaufgabe > Dokumente |
| Listen von Szenarioplänen <!--and initiatives--> | Hauptmenü > Szenarien |
| Listen mit Arbeitszeittabellen-Profilen und Stundentypen | <ul><li>Setup > Arbeitszeittabellen und Stunden > Arbeitszeittabellen-Profile</li><li>Setup > Arbeitszeittabellen und Stunden > Stundentypen</li></ul> |

<!--
| Lists of goals and progress indicators | <ul><li>Main Menu > Goals</li><li>Main Menu > Goals > Progress Indicators</li></ul> |
| <span class="preview">List of iterations</span> | <span class="preview">Team > Iterations</span> |
| <span class="preview">List of risks on a project</span> | <span class="preview">Project > Risks</span> |
| <span class="preview">List of schedules</span> | <span class="preview">Setup > Schedules</span> |
| <span class="preview">List of group schedules</span> | <span class="preview">Setup > Groups > Group > Schedules</span> |
| <span class="preview">List of access levels</span> | <span class="preview">Setup > Access Levels</span> |
| <span class="preview">List of Email Templates</span> | <span class="preview">Setup > Email > Notifications > Email Templates</span> |
| <span class="preview">List of Reminder Notifications</span> | <span class="preview">Setup > Email > Notifications > Reminder Notifications</span> |
| <span class="preview">List of Expense Types</span> | <span class="preview">Setup > Expense Types</span> |
| <span class="preview">List of Billing records for a project</span> | <span class="preview">Project > Billing records</span> |
| <span class="preview">List of Milestone Paths</span> | <span class="preview">Setup > Processes > Milestone Paths</span> |
-->
<!--
| List of expense types | Setup > Expense Types |
| List of rate cards | Setup > Rate Cards |
-->


<!--

| <span class="preview">List of layout templates</span> | <ul><li><span class="preview">Setup > Interface > Layout Templates</span></li><li><span class="preview">Group Detail page > Layout Templates</span></li></ul> |

Under Locations?
| <span class="preview">Lists of timesheet profiles and hour types</span> | <span class="preview"><ul><li>Setup > Timesheets and Hours > Timesheet Profiles</li><li>Setup > Timesheets and Hours > Hour Types</li></ul></span> |

Last, under Scenario Planner
| <span class="preview">Lists of goals and progress indicators</span> | <ul><li><span class="preview">Main Menu > Goals</span></li><li><span class="preview">Main Menu > Goals > Progress Indicators</span></li></ul> |

-->

## Hinzufügen von Elementen zu einer erweiterten Liste

>[!NOTE]
>
>Nicht alle erweiterten Listen enthalten alle in diesem Abschnitt beschriebenen Elemente.

Führen Sie je nach angezeigter erweiterter Liste eine der folgenden Aktionen aus:

1. Klicken Sie oben rechts in der Liste auf die Schaltfläche **Neu** oder **Hinzufügen** blau. Diese Option öffnet ein Dialogfeld, in dem Sie Informationen eingeben können. Die Daten werden als neue Zeile in der Tabelle gespeichert.

   ODER

1. Klicken Sie unten in der Liste auf **Neue Zeile**. Mit dieser Option wird der Tabelle eine neue Zeile hinzugefügt. Doppelklicken Sie in eine Zelle, um darin Informationen einzugeben. Jede Zelle stellt ein Feld für das Listenelement dar. Felder müssen vorhanden sein, bevor sie in der Liste angezeigt werden.

   Erweiterte Listen unterstützen diese Feldtypen:

   * Einzeiliger Text: Sie können begrenzte alphanumerische Informationen eingeben.
   * Zahl: Sie müssen Informationen in einem Zahlenformat eingeben.
   * Währung: Sie müssen Daten in einem Zahlenformat eingeben, dem ein Währungssymbol vorangestellt ist.
   * Datum: Wählen Sie im Kalender ein Datum aus.
   * Datum und Uhrzeit: Wählen Sie mithilfe des Kalenders ein Datum und eine Uhrzeit aus.
   * Dropdown-Liste mit Einfach- oder Mehrfachauswahl : Wählen Sie eine oder mehrere Optionen aus einem Dropdown-Menü aus. Wenn sie in einer Liste unterstützt werden, können Sie neue Optionen direkt aus der Dropdown-Liste erstellen, wenn keine Ergebnisse gefunden werden.
   * Typeahead: Geben Sie den Namen eines vorhandenen Objekts ein (z. B. den Namen einer Gruppe oder eines Projekts) und wählen Sie den Namen aus der Liste der Vorschläge aus.
   * Absatz: Sie können mehrere Zeilen mit alphanumerischen Informationen eingeben.
   * Bevollmächtigter (ein oder mehrere): Wählen Sie einen oder mehrere Benutzer als Bevollmächtigten für das Listenelement aus.
   * Farbauswahl: Wählen Sie eine Farbe aus der Auswahl aus oder geben Sie einen Code ein, z. B. Hex oder RGB.

   Die Dropdown-Felder „Verantwortlicher“, „Einzelauswahl“ und „Mehrfachauswahl“ unterstützen die folgenden Tastaturbefehle:

   * Verwenden Sie die Pfeile nach oben und unten auf der Tastatur, um durch die Liste der Elemente zu navigieren.
   * Drücken Sie die Leertaste, um ein Element auszuwählen.
   * Drücken Sie die Entf-Taste, um ein ausgewähltes Element zu entfernen.

   >[!NOTE]
   >
   >Jeder Feldtyp verfügt über seine eigenen Bearbeitungsoptionen. Einige Felder sind möglicherweise schreibgeschützt.
   >
   >Beachten Sie, dass nicht alle Listen alle Feldtypen unterstützen.

Beispiel für die ![erweiterte Liste](assets/glist-exchange-rates.png)

## Elemente inline bearbeiten

Einige erweiterte Listen ermöglichen die Inline-Bearbeitung von Objekten. Wenn Sie die Informationen zu Objekten bearbeiten, die in einer Liste angezeigt werden, wird das Objekt sofort aktualisiert.

In der Liste:

1. Suchen Sie das Element, das Sie bearbeiten möchten, und klicken Sie dann in ein beliebiges Feld in der Liste.
1. Bearbeiten Sie die Informationen in dieser Zelle und drücken Sie dann die Eingabetaste.
1. Drücken Sie die Tabulatortaste, um zur nächsten bearbeitbaren Zelle zu wechseln.
1. Nachdem Sie alle Zellen bearbeitet haben, drücken Sie die Eingabetaste , um die Änderungen zu speichern.

![Erweiterte Liste inline bearbeiten](assets/edit-enhanced-list-inline.png)

## Elemente über die Aktionsleiste bearbeiten

Sie können die Aktionsleiste in einer erweiterten Liste verwenden, um Elemente in der Liste zu bearbeiten. Nicht alle Aktionsleisten enthalten dieselben Optionen. Außerdem können Sie in einigen Listen möglicherweise keine Elemente auswählen, und die Aktionsleiste ist nicht verfügbar.

1. Select aktiviert das Kontrollkästchen neben einem Element in einer erweiterten Liste.

   Die Aktionsleiste wird am unteren Bildschirmrand angezeigt.

   >[!NOTE]
   >
   >Je nachdem, welche Liste Sie bearbeiten, können Sie ein oder mehrere Elemente auswählen, um die Aktionsleiste zu verwenden.

1. Klicken Sie auf eine Aktion in der Leiste, um Elemente zu bearbeiten. Beispiele für Aktionen, die Sie auswählen können:

   * Ansicht
   * Bearbeiten
   * Löschen
   * Kopieren
   * In Ordner verschieben
   * Freigeben

   Wenn für das ausgewählte Element keine Aktionen verfügbar sind, wird in der Aktionsleiste „Keine verfügbaren Aktionen“ angezeigt.

   Beispiel für ![Aktionsleiste](assets/glist-action-bar-statuses.png)

1. Bewegen Sie den Mauszeiger über das primäre Feld eines Listenelements und klicken Sie dann auf das **Mehr** Menü ![Mehr Menüsymbol](assets/more-icon.png), um zusätzliche Aktionen anzuzeigen. Einige Aktionen sind möglicherweise spezifisch für diese Liste.

   >[!TIP]
   >
   >Das primäre Feld wird in der ersten Spalte der Liste angezeigt.

   ![Weitere Menübeispiele](assets/glist-more-menu-priorities.png)

## Spalten anpassen

Je nachdem, welche Objekte Sie in einer erweiterten Liste anzeigen, können Sie Spalten in der Liste ausblenden, anzeigen oder neu anordnen.

1. Klicken Sie **Spalten** über der Liste.

   Beispiel für ![Spalten anzeigen](assets/display-columns-090126.png)

1. Verwenden Sie die Umschalter zum Anzeigen oder Ausblenden von Spalten in der Liste.

   Sie können im Suchfeld nach einer Spalte suchen.

1. Um die Spalten neu anzuordnen, klicken Sie auf das **Symbol zum Ziehen** ![Symbol zum Ziehen](assets/drag-icon.png) und verschieben Sie eine Spalte an die gewünschte Position. Durch das Verschieben von Spalten wird die Liste automatisch geändert.

   >[!NOTE]
   >
   >Das primäre Feld ist die erste Spalte in der Liste. Sie ist an der ersten Position fixiert und kann nicht geändert werden. Wenn die Anzahl der Spalten groß ist, wird das primäre Feld nach links eingefroren, und wenn Sie horizontal scrollen, wird es immer angezeigt.
   >
   >Das Symbol neben einem Feldnamen zeigt den Feldtyp an, z. B. Text oder Datumsfeld.

   Wenn Spalten ausgeblendet sind, wird ein Indikator auf der Schaltfläche **Spalten** angezeigt. Der Indikator wird bei der Neuanordnung der Spalten nicht angezeigt.

   ![Indikator für ausgeblendete Spalten](assets/glist-columns-hidden-indicator.png)

   Einige Listen ermöglichen es Ihnen auch, die Spalten selbst in die bevorzugte Reihenfolge zu ziehen.

### Spalten umbenennen

Einige Spalten ermöglichen es Ihnen, einen benutzerdefinierten Namen für den Spaltentitel zu speichern.

1. Bewegen Sie den Mauszeiger über die Spalte, klicken Sie dann auf den Abwärtspfeil und wählen Sie **Umbenennen**.

   ![Wählen Sie „Umbenennen“ für Spalte](assets/glist-rename-or-sort-column.png)

1. Geben Sie im Dialogfeld **Umbenennen** den Namen für die Spalte in das Feld **Benutzerdefinierte Beschriftung** ein und klicken Sie auf **Speichern**.

   Der neue Spaltenname wird in der Liste angezeigt.

### Hinzufügen und Entfernen von Spalten mit dem Spalten-Manager

Sie können den **Spalten-Manager** in einigen erweiterten Listen verwenden, um Spalten einfach zur Liste hinzuzufügen und daraus zu entfernen. Sie können sowohl System- als auch benutzerdefinierte Felder, die bereits in Workfront als Spalten vorhanden sind, zu einer erweiterten Liste hinzufügen oder entfernen.

So fügen Sie Spalten hinzu und entfernen sie:

1. Klicken Sie oben rechts in der Tabelle auf das Symbol &quot;+&quot;, um das Feld **Spalten-Manager** zu öffnen.
1. Suchen Sie in der Spalte **Verfügbar** nach einem vorhandenen Objektfeld und klicken Sie dann rechts neben dem Feldnamen auf + , um es zur Spalte **Ausgewählt** hinzuzufügen.
1. Klicken Sie rechts neben einem Feld in der Spalte **Ausgewählt**, um es aus der Liste zu entfernen.

   >[!NOTE]
   >
   >Einige Felder sind möglicherweise unveränderlich und können nicht entfernt werden.

   <!-- Add info about Properties and KPIs when something gets released with those options -->

1. (Optional) Um die Spalten neu anzuordnen, bewegen Sie den Mauszeiger über einen Spaltennamen im Abschnitt **Ausgewählt** und klicken Sie auf das Symbol **Ziehen** ![Symbol zum Ziehen](assets/drag-icon.png). Verschieben Sie die Spalten vertikal, um sie in der richtigen Reihenfolge zu platzieren.
1. Klicken Sie auf **Speichern**.

   ![Spalten-Manager](assets/glist-column-manager.png)

   Die Liste aktualisiert die Spalten entsprechend den von Ihnen getroffenen Entscheidungen.

## Zeilen anpassen

>[!NOTE]
>
>Nicht alle erweiterten Listen enthalten alle in diesem Abschnitt beschriebenen Elemente.

Führen Sie einen der folgenden Schritte aus, um die Gesamtzahl der Elemente in einer Liste anzuzeigen:

* In der Produktionsumgebung:

  1. Öffnen Sie eine erweiterte Liste.
  1. Scrollen Sie nach unten in der Liste.

     Die Gesamtzahl der Elemente unter Berücksichtigung aller angewendeten Filter wird in der rechten unteren Ecke der Liste angezeigt.

<div class="preview">

* In der Vorschau-Umgebung:

  1. Öffnen Sie eine erweiterte Liste.
  1. Wenn verfügbar, wird die Gesamtzahl der Elemente links neben dem Schnellsuchfeld in der oberen rechten Ecke der Liste angezeigt.
  1. (Bedingt) Wenn Elemente nicht standardmäßig auf dem Bildschirm angezeigt werden, scrollen Sie zur Seite, um weitere anzuzeigen.

</div>

So ändern Sie die Zeilenhöhe in einer Ansicht:

1. Klicken Sie in einer erweiterten Liste auf das Symbol **Zeilenhöhe** ![Zeilenhöhensymbol](assets/row-height-icon.png).

   Dadurch wird die vertikale Länge einer Zeile aktualisiert. Wählen Sie aus den folgenden Optionen:
   * Kurz
   * Standard. Dies ist die Standardauswahl.
   * Mittel
   * Groß

So ändern Sie die Reihenfolge der Zeilen:

1. Ziehen Sie die Zeilen per Drag-and-Drop in die gewünschte Reihenfolge.

   >[!NOTE]
   >
   >Wenn Sie eine Sortierung angewendet haben, können Sie die Zeilenreihenfolge nicht manuell ändern.

## Aktualisieren von erweiterten Listenelementen

Die folgenden Elemente sind Komponenten einer erweiterten Liste:

* **Ansicht**: Definiert die Spalten, Filter und Gruppierungen in der Liste mit Voreinstellungen.
* **Filter**: Begrenzt die in der Liste angezeigte Informationsmenge
* **Gruppierungen**: Organisieren der Listenelemente nach gemeinsamen Feldern
* **Sortieren**: Ordnet die Elemente in einer Liste entsprechend der Reihenfolge an, die Sie für ein bestimmtes Feld identifizieren
* **Suche**: Sucht mithilfe eines Suchbegriffs schnell nach einem Element

### Anwenden und Erstellen von Ansichten

>[!NOTE]
>
>Nicht alle erweiterten Listen enthalten alle in diesem Abschnitt beschriebenen Elemente.

So wenden Sie eine Ansicht an bzw. erstellen eine Ansicht:

1. Klicken Sie auf das Dropdown-Menü **Ansichten** und wählen Sie eine vorhandene Ansicht aus, um sie auf die Liste anzuwenden

   ODER

   Klicken Sie auf **Neue Ansicht**, um eine Ansicht zu erstellen.

1. (Bedingt) Geben Sie zum Hinzufügen einer neuen Ansicht einen Namen für die Ansicht ein und klicken Sie dann auf **Erstellen**.
1. (Optional) Ausblenden, Anzeigen oder Neuanordnen der Spalten. Weitere Informationen finden Sie unter [Spalten in einer erweiterten Liste anpassen](#customize-columns-in-an-enhanced-list).
1. (Optional) Filtern Sie die Liste. Weitere Informationen finden Sie unter [Elemente in einer erweiterten Liste filtern](#filter-items-in-an-enhanced-list).
1. (Optional) Gruppieren Sie die Elemente in der Liste. Weitere Informationen finden Sie im Abschnitt [Gruppieren von Elementen in einer erweiterten Liste](#group-items-in-an-enhanced-list) in diesem Artikel.

   Änderungen an Ansichten werden automatisch gespeichert. Wenn Sie diese Ansicht das nächste Mal anwenden, bleiben die Spalten- und Filtereinstellungen so, wie Sie sie festlegen.

### Ansicht freigeben

>[!NOTE]
>
>Nicht alle erweiterten Listen enthalten alle in diesem Abschnitt beschriebenen Elemente.

Im Dropdown-Menü **Ansichten** werden möglicherweise Ansichten in drei Abschnitten angezeigt:

* **Systemansichten**: Ansichten, die Ihnen vom Systemadministrator zugewiesen wurden. Systemansichten können nicht freigegeben werden.
* **Freigegebene Ansichten**: Ansichten, die von anderen Benutzern für Sie freigegeben wurden.
* **Meine Ansichten**: Ansichten, die Sie erstellt haben und für andere freigeben können. Sie können Ansichten für andere Benutzer, Teams oder Gruppen freigeben.

Wenn Sie eine Ansicht freigeben, sind alle Ansichtselemente (Spalten, Filter und Gruppierungen) enthalten.

<span class="preview">Sie können auch benutzerdefinierte Abschnitte erstellen. Weitere Informationen finden Sie im Abschnitt [Erstellen benutzerdefinierter Abschnitte für Ansichten](#create-custom-sections-for-views) in diesem Artikel.</span>

So geben Sie eine Ansicht frei:

1. Bewegen Sie in der Dropdown-Liste **Ansichten** den Mauszeiger über die Ansicht in **Meine Ansichten**, die Sie freigeben möchten, klicken Sie auf das Menü **Mehr** ![Mehr Menü](assets/more-icon.png) und klicken Sie auf **Freigeben**.
1. Geben Sie im Dialogfeld Freigeben die Namen der Benutzer, Teams, Gruppen, Unternehmen oder Aufgabengebiete ein, für die Sie die Ansicht freigeben möchten, und wählen Sie sie dann aus der Liste aus, wenn sie angezeigt werden.

   Sie können den Empfängerinnen und Empfängern die folgenden Berechtigungen erteilen:

   * **Anzeigen**: Benutzer können die Ansicht auf die Liste anwenden, sie jedoch nicht freigeben.

     Wenn Benutzer mit Ansichtszugriff die Ansicht aktualisieren, werden diese Änderungen in den persönlichen Voreinstellungen des Benutzers gespeichert. Ein blauer Punkt im Ansichtsnamen (in den **freigegebenen Ansichten** des Benutzers) zeigt an, dass persönliche Aktualisierungen auf die Ansicht angewendet werden.

   * **Verwalten**: Benutzer können die Ansicht umbenennen, freigeben oder löschen und die Elemente der Ansicht bearbeiten.

     Wenn Benutzer „Zugriff verwalten“ Änderungen an der Ansicht vornehmen, werden diese Aktualisierungen allen Benutzern angezeigt, für die die Ansicht freigegeben ist, wenn die Ansicht auf die Liste angewendet wird.

1. Klicken Sie auf **Speichern**.

   Wenn Sie eine Ansicht für einen Benutzer freigeben und diesen Zugriff dann entfernen, wird die Ansicht aus den **freigegebenen Ansichten** des Benutzers entfernt. Wenn die freigegebene Ansicht des Benutzers auf die Liste angewendet wurde, als sein Zugriff entfernt wurde, wird die Systemstandardansicht angewendet.

### Kopieren einer Ansicht

Führen Sie je nach der Umgebung, die Sie zum Kopieren einer Ansicht verwenden, eine der folgenden Aktionen aus, die in den nächsten beiden Abschnitten beschrieben werden.

#### Kopieren einer Ansicht in die Produktionsumgebung

>[!NOTE]
>
>Nicht alle erweiterten Listen enthalten alle in diesem Abschnitt beschriebenen Elemente.

Wenn eine Ansicht für Sie freigegeben wurde, für die Sie keine Bearbeitungsberechtigung haben, können Sie die Ansicht kopieren und unter einem neuen Namen speichern. Sie müssen zunächst Änderungen an der Ansicht vornehmen, bevor Sie sie kopieren können.

1. Bewegen Sie im Dropdown-Menü „Ansichten“ den Mauszeiger über die Ansicht in **Freigegebenen Ansichten**, deren Einstellungen Sie geändert haben und die Sie kopieren möchten, klicken Sie auf das Menü **Mehr** ![Mehr Menü](assets/more-icon.png) und klicken Sie auf **Mit Voreinstellungen kopieren**.

   Eine neue Ansicht wird automatisch erstellt. Der Name der kopierten Ansicht folgt dem Muster `Original view name (copy)`. Er wird im Abschnitt **Meine Ansichten** der Ansichten angezeigt.

   Sie sind der Eigentümer dieser Ansicht und können sie umbenennen, bearbeiten, freigeben oder löschen. Wenn der Eigentümer der Originalansicht Ihren freigegebenen Zugriff auf diese Ansicht entfernt, haben Sie immer noch Zugriff auf die Ansicht, die Sie durch Kopieren des freigegebenen Originals erstellt haben.

   >[!NOTE]
   >
   >Die Option **Mit Voreinstellungen kopieren** ist nur verfügbar, wenn Sie Änderungen an einer Ansicht vorgenommen haben, die für Sie freigegeben wurde.

<div class="preview">

#### Kopieren einer Ansicht in die Vorschauumgebung

>[!NOTE]
>
>Nicht alle erweiterten Listen enthalten alle in diesem Abschnitt beschriebenen Elemente.

Es gibt zwei Möglichkeiten, eine Ansicht zu kopieren:

* Kopieren einer Ansicht mit ihren ursprünglichen Einstellungen. Diese Kopieroption ist für von Ihnen verwaltete Ansichten im Abschnitt **Meine Ansichten** sowie für Ansichten verfügbar, für die Sie keine Bearbeitungsberechtigung haben, z. B. Systemansichten und Ansichten, die für Sie freigegeben wurden.

  Diese Option entfernt alle Einstellungen, die Sie in der Ansicht geändert haben, und kopiert die ursprünglichen Einstellungen.

* Kopieren Sie eine von Ihnen geänderte Ansicht. Diese Kopieroption ist für Ansichten verfügbar, für die Sie keine Bearbeitungsberechtigung haben, z. B. Systemansichten und Ansichten, die für Sie freigegeben wurden.

  Diese Option kopiert alle Änderungen, die Sie an den Anzeigeeinstellungen vorgenommen haben.

So kopieren Sie eine Ansicht mit den ursprünglichen Einstellungen:

1. Bewegen Sie in der Dropdown-Liste „Ansichten“ den Mauszeiger über die Ansicht in **Systemansichten**, **Freigegebene Ansichten** oder **Meine Ansichten**, die Sie kopieren möchten, klicken Sie auf das Menü **Mehr** ![Mehr](assets/more-icon.png) und klicken Sie auf **Kopieren**.

   Eine neue Ansicht wird automatisch erstellt. Der Name der kopierten Ansicht folgt dem Muster `Original view name (copy)`. Er wird im Abschnitt **Meine Ansichten** der Ansichten angezeigt.

   Sie sind der Eigentümer dieser Ansicht und können sie umbenennen, bearbeiten, freigeben oder löschen. Wenn die ursprüngliche Ansicht für Sie freigegeben wurde und der Eigentümer bzw. die Eigentümerin Ihren gemeinsamen Zugriff auf diese Ansicht entfernt, haben Sie weiterhin Zugriff auf die Ansicht, die Sie durch Kopieren des Originals erstellt haben.

   >[!NOTE]
   >
   >Die Option **Kopieren** ist in allen Ansichten verfügbar.

So kopieren Sie eine Ansicht mit Ihren Änderungen:

1. Bewegen Sie im Dropdown-Menü „Ansichten“ den Mauszeiger über die Ansicht in **Systemansichten** oder **Freigegebenen Ansichten**, für die Sie die Einstellungen geändert haben und die Sie kopieren möchten, klicken Sie auf das Menü **Mehr** ![Mehr Menü](assets/more-icon.png) und klicken Sie auf **Mit meinen Änderungen kopieren**.

   Eine neue Ansicht wird automatisch erstellt. Der Name der kopierten Ansicht folgt dem Muster `Original view name (copy)`. Er wird im Abschnitt **Meine Ansichten** der Ansichten angezeigt.

   Sie sind der Eigentümer dieser Ansicht und können sie umbenennen, bearbeiten, freigeben oder löschen. Wenn der Eigentümer der Originalansicht Ihren freigegebenen Zugriff auf diese Ansicht entfernt, haben Sie immer noch Zugriff auf die Ansicht, die Sie durch Kopieren des Originals erstellt haben.

   >[!NOTE]
   >
   >Die Option **Mit meinen Änderungen kopieren** ist nur verfügbar, wenn Sie Änderungen an einer Systemansicht oder einer Ansicht vorgenommen haben, die für Sie freigegeben wurde.

</div>

<!--
Old info - replaced - Dec 3, 2026: 
### Copy a view

>[!NOTE]
>
>Not all enhanced lists have all the elements described in this section.

When a view is shared with you to which you do not have permission to edit, you can copy the view and save it with a new name. You must first make changes to the view before you can copy it.

1. In the Views dropdown, hover over the view in **Shared Views** that you modified the settings of and which want to copy, click the **More** menu ![More menu](assets/more-icon.png), and click **Copy with preferences** .

   A new view is created automatically. The name of the copied view follows the following pattern: `Original view name (copy)`and it displays in the **My Views** section of views.
   
   You are the owner of this view, and you can rename, edit, share, or delete it. If the owner of the original view removes your shared access to that view, you still have access to the view that you created by copying the shared original.

   >[!NOTE]
   >
   >The **Copy with preferences**  option is only available when you have made changes to a view that was shared with you.
-->


### Ansicht zurücksetzen

>[!NOTE]
>
>Nicht alle erweiterten Listen enthalten alle in diesem Abschnitt beschriebenen Elemente.

Wenn eine Ansicht für Sie freigegeben wurde, für die Sie keine Bearbeitungsberechtigung haben, und Sie diese Ansicht aktualisieren, können Sie sie auf die ursprüngliche Ansicht zurücksetzen.

1. Bewegen Sie in der Dropdown-Liste **Ansichten** den Mauszeiger über die Ansicht in **Freigegebenen Ansichten**, die Sie zurücksetzen möchten, klicken Sie auf das Menü **Mehr** ![Mehr Menü](assets/more-icon.png) und klicken Sie auf **Auf Standard zurücksetzen**.

   Die Ansichtselemente (Spalten, Filter und Gruppierungen) werden auf die ursprünglichen Einstellungen zurückgesetzt, die für Sie freigegeben wurden.

   >[!NOTE]
   >
   >Die Option **Auf Standard zurücksetzen** ist nur verfügbar, wenn Sie Änderungen an einer Ansicht vorgenommen haben, die für Sie freigegeben wurde.

   ![Ansichtsoptionen kopieren und zurücksetzen](assets/glist-copy-view-shared-with-you.png)

### Anwenden einer bedingten Formatierung in einer Ansicht

>[!NOTE]
>
>Nicht alle erweiterten Listen enthalten alle in diesem Abschnitt beschriebenen Elemente.

Mit der bedingten Formatierung können Sie wichtige Informationen in der Ansicht auf der Grundlage gemeinsamer Kriterien hervorheben.

1. Klicken Sie auf das Symbol **Zellen formatieren** ![Symbol zum Formatieren von Zellen](assets/format-cells-icon.png). Das Feld **Format** wird geöffnet.

1. Klicken Sie auf **Bedingung hinzufügen**.
1. Wählen Sie in der Zeile **If** ein Feld aus, wählen Sie einen Feldwert aus und fügen Sie einen Modifikator hinzu. Die Modifikatoren ändern sich je nach ausgewähltem Feldtyp.

   >[!TIP]
   >
   >Nur in der erweiterten Liste sichtbare Felder sind für die bedingte Formatierung verfügbar.

1. (Optional) Anstatt einen Feldwert hinzuzufügen, klicken Sie auf das Symbol **Mit einem anderen Feld vergleichen**![Mit einem anderen Feld vergleichen](assets/compare-to-another-field-icon.png) und wählen Sie ein Feld aus, dessen Wert Sie mit dem Wert des ausgewählten Felds vergleichen möchten. Beispielsweise können Sie die Felder „Betreff“ und „Beschreibung“ in Anfrageelementen vergleichen.

   >[!TIP]
   >
   >Für bedingte Formatierung sind nur in der Listenansicht sichtbare Felder verfügbar. Die verglichenen Felder müssen vom gleichen Typ sein.

1. (Optional) Klicken Sie in der Zeile **If** auf **Bedingung hinzufügen**, um derselben Regel weitere Bedingungen hinzuzufügen.

   >[!TIP]
   >
   >Sie können einer Bedingungsregel bis zu 10 Bedingungen hinzufügen und Sie können bis zu 20 Regeln für ein Feld hinzufügen.

1. Klicken Sie auf den **Or**-Connector zwischen den Bedingungen, um zu **And** zu wechseln und anzugeben, dass mehrere Bedingungen gleichzeitig erfüllt sein müssen. **Or** ist der Standard-Connector.
1. Wählen Sie in der Zeile **Format** ein Feld aus, um anzugeben, welche Spalte formatiert werden soll.
1. (Optional) Klicken Sie auf das Symbol **Farbkreis** ![Farbformatsymbol](assets/color-format-icon.png) neben dem ausgewählten Feld, um es zu erweitern und eine andere Farbe im Bereich **Zellfüllung** auszuwählen, um die Farbe des Hintergrunds in einer Zelle zu ändern, oder wählen Sie eine Farbe aus dem Bereich **Textfarbe** aus, um die Farbe des Textes in einer Zelle zu ändern.
1. Klicken Sie auf das Symbol **Textformat** ![Textformatsymbol](assets/text-format-icon.png) und wählen Sie eine der folgenden Optionen aus, um den Text in einer Zelle zu formatieren:
   * Fett
   * Kursiv

1. Aktivieren Sie die Einstellung **Auf Zeile anwenden**, um die Formatierung auf die gesamte Zeile des Felds anzuwenden, das die Bedingungen erfüllt.

1. (Optional) Klicken Sie im Feld **Format** auf **Bedingung hinzufügen**, um eine weitere Regel für ein anderes Feld hinzuzufügen, und wiederholen Sie dann die obigen Schritte.
1. (Optional) Klicken Sie auf **Alle löschen**, um alle Formatierungen zu entfernen.
1. Klicken Sie außerhalb des Felds **Format**, um es zu schließen.

   Dadurch gelangen Sie zurück zur Listenansicht.
   Die Formatierung wird sofort auf die Listenansicht angewendet.
   Neben dem Symbol **Zellen formatieren** befindet sich ein blauer Punkt, um anzugeben, dass auf die Ansicht eine besondere Formatierung angewendet wurde.

### Elemente in einer erweiterten Liste filtern

>[!NOTE]
>
>Nicht alle erweiterten Listen enthalten alle in diesem Abschnitt beschriebenen Elemente.

Filter helfen Ihnen, die Menge an Informationen zu reduzieren, die Sie in der Liste anzeigen.

1. Klicken Sie über der Liste auf **Filter**.
1. Klicken Sie im Feld Filter auf **Bedingung hinzufügen**.
1. Wählen Sie ein Feld aus, nach dem gefiltert werden soll.
1. Wählen Sie einen Filtermodifikator aus, z. B. „Ist beliebig von“, „Ist keiner von“, „Ist vor“ oder „Ist nach“. Die Modifikatoroptionen unterscheiden sich je nach dem Typ des Felds, nach dem Sie filtern.

   <!--

   >[!TIP]
   >
   >   <span class="preview">When you filter by date, you can apply relative dates to make the filter more flexible. The results update every time the view loads without having to modify the filter. Choose from the following relative dates: </span>
   >
   >    <div class="preview">
   >
   >   * **Is today**
   >   * **Is yesterday**
   >   * **Is tomorrow**
   >   * **Is this month**
   >   * **Is last month**
   >   * **Is next month**
   >
   >  </div>

   -->

1. Select : Der oder die Feldwerte. Je nach Feldtyp, nach dem Sie filtern, werden Sie möglicherweise aufgefordert, das Element aus einer Liste auszuwählen, danach zu suchen oder einen Kalender zu verwenden, um einen Datumsbereich auszuwählen.

   ![In erweiterten Listen filtern](assets/glist-filter-with-options.png)

   Der Filter wird automatisch auf die Liste angewendet.

   >[!TIP]
   >
   >Um einen personalisierten Filter anzuwenden, wählen Sie eine der folgenden Optionen für einen Feldwert aus:
   >
   >* **Ich (angemeldeter Benutzer)**, um auf den angemeldeten Benutzer in Feldern zu verweisen, die auf Benutzer verweisen.
   >
   >* **Meine Teams** oder **Mein Haupt-Team**, um auf Ihre Teams in Feldern zu verweisen, die auf Teams verweisen.
   >
   >* **Meine Gruppen** oder **Meine Hauptgruppe**, um auf Ihre Gruppen in Feldern zu verweisen, die auf Gruppen verweisen.
   >
   >* **Mein Unternehmen**, um auf Ihr Unternehmen in Feldern zu verweisen, die auf Unternehmen verweisen.
   > 
   >* **Meine Rollen** oder **Meine primäre Rolle**, um auf Ihre Aufgabengebiete in Feldern zu verweisen, die auf Rollen verweisen.

1. Klicken Sie auf **Bedingung hinzufügen**, um dem Filter eine weitere Bedingung hinzuzufügen.

   Sie können mehrere Filter über einen AND- oder EINEN OR-Connector verbinden.

1. Wenn der Filter angewendet wird, können Sie die **Filter**-Optionen erneut öffnen, um die Filteroptionen zu ändern oder alle Filter zu löschen.

   Auf der Schaltfläche **Filter** wird ein Indikator angezeigt, wenn ein Filter auf die Liste angewendet wird.

   ![Angewendeter Filter-Indikator](assets/glist-filter-applied-indicator.png)

### Elemente in einer erweiterten Liste gruppieren

>[!NOTE]
>
>Nicht alle erweiterten Listen enthalten alle in diesem Abschnitt beschriebenen Elemente.

Durch Gruppierungen werden die Objekte auf der Liste anhand bestimmter Kriterien in Bereiche unterteilt.

Workfront bietet eine begrenzte Anzahl vordefinierter Gruppierungen, die Sie nicht ändern können.

1. Klicken Sie über der Liste auf **Gruppierung**.
1. Gruppierung in Select zum Organisieren der Liste.

   ![Gruppierung in Select A](assets/glist-grouping-choose-a-group-by.png)

1. Klicken Sie auf **Alle reduzieren**, um die Liste mit allen reduzierten Gruppierungen anzuzeigen. Die Standardoption besteht darin, die Liste mit allen erweiterten Gruppierungen anzuzeigen.<!--Delete this line at January release-->
1. Wenn die Gruppierung angewendet wird, können Sie die Gruppierungsoptionen erneut öffnen, um alle Gruppierungen gleichzeitig ein- oder auszublenden, die Gruppierung in ein anderes Feld zu ändern oder alle Gruppierungen zu löschen.

   ![Gruppierung in erweiterten Listen](assets/glist-group-by-due-date-priorities.png)<!--Swap this out at January release to not show the collapse all button-->

   Auf der Schaltfläche **Gruppierung** wird ein Indikator angezeigt, wenn eine Gruppierung auf die Liste angewendet wird.

   ![Angewendeter Gruppierungsanzeiger](assets/glist-grouping-applied-indicator.png)

   <span class="preview">Um alle Gruppierungen in der Liste zu reduzieren oder zu erweitern, klicken Sie auf den Pfeil neben der ersten Spaltenüberschrift.</span>

   <span class="preview">![Alle Gruppierungen reduzieren](assets/collapse-expand-all-groupings.png)</span>

### Sortieren in eine erweiterte Liste

>[!NOTE]
>
>Nicht alle erweiterten Listen enthalten alle in diesem Abschnitt beschriebenen Elemente.

So sortieren Sie einzelne Spalten:

1. Bewegen Sie den Mauszeiger über die Spalte, klicken Sie dann auf den Abwärtspfeil und wählen Sie **Sortieren** aus.

   Ein Symbol neben einem Spaltennamen gibt an, dass die Liste nach den Werten in dieser Spalte und der Sortierrichtung sortiert wird.

   >[!NOTE]
   >
   >Einige Spalten sind je nach Liste möglicherweise nicht sortierbar.

   ![Nach Spalte sortieren](assets/glist-sort-by-column.png)

1. (Optional) Um Ihre Arbeit innerhalb einer Gruppierung zu sortieren, klicken Sie auf **Gruppierung**, gehen Sie zur Zeile der angewendeten Gruppierung, klicken Sie auf das Sortier-Dropdown-Menü und wählen Sie eine aufsteigende oder absteigende Reihenfolge.

   ![In eine Gruppierung sortieren](assets/sort-in-groups.png)

   >[!TIP]
   >
   >Die Sortierreihenfolge unterscheidet sich je nach Feldtyp, nach dem Sie sortieren.

## Suche in einer erweiterten Liste

>[!NOTE]
>
>Nicht alle erweiterten Listen enthalten alle in diesem Abschnitt beschriebenen Elemente.

1. Geben Sie in das Feld **Suchen** in der oberen rechten Ecke der Liste einen Suchbegriff ein, nach dem Sie suchen möchten.

   In der Produktionsumgebung werden die Ergebnisse bei der Eingabe in der Liste hervorgehoben.

   <span class="preview">In der Vorschau-Umgebung wird die Liste so gefiltert, dass nur die Elemente angezeigt werden, die den Suchkriterien entsprechen. Die Gesamtzahl der Datensätze links neben dem Feld „Schnellsuche“ wird durch die Anzahl der gefundenen Elemente ersetzt.</span>

   ![Suchbegriff hervorgehoben](assets/glist-search-highlighted.png)

   >[!NOTE]
   >
   >Die Suche untersucht alle Spalten in allen Listenelementen. Wenn die Liste lang ist, enthält die Suche Elemente, die Sie möglicherweise scrollen müssen, um sie zu sehen. Wenn die Liste gefiltert wird, bezieht sich die Suche nur auf das, was gerade angezeigt wird.

## Exportieren einer erweiterten Liste

>[!NOTE]
>
>Nicht alle erweiterten Listen enthalten alle in diesem Abschnitt beschriebenen Elemente.

Sie können einige der Informationen in einer erweiterten Liste in eine CSV- oder eine Excel-Datei exportieren.

1. Klicken Sie in einer erweiterten Liste oben rechts auf der Seite auf **Exportieren**.
1. Wählen Sie eine der folgenden Optionen aus:

   * CSV
   * XLSX
1. Suchen Sie nach einem Speicherort für die Datei und speichern Sie sie dann.

<div class="preview">

## Erstellen benutzerdefinierter Abschnitte für Ansichten

>[!NOTE]
>
>Nicht alle erweiterten Listen enthalten alle in diesem Abschnitt beschriebenen Elemente.

Zusätzlich zu den Standardabschnitten, nach denen Listenansichten gruppiert sind, können Sie benutzerdefinierte Abschnitte hinzufügen.

1. (Optional) Bewegen Sie in einer Ansicht, die Sie erstellt haben oder die für Sie freigegeben ist, den Mauszeiger über den Namen der Ansicht und klicken Sie dann auf das Menü **Mehr** ![Weitere Menüs](assets/more-icon.png) > **Zum Abschnitt wechseln** > Wählen Sie einen Abschnitt aus, um die Ansicht in einen anderen Abschnitt zu verschieben

   ODER

   Klicken Sie auf **Neuer Abschnitt**, um einen Abschnitt zu erstellen.

   Das Feld **Neuer Abschnitt** wird geöffnet.
1. (Bedingt) Fügen Sie im Feld **Neuer Abschnitt** einen Namen für den Abschnitt hinzu und klicken Sie dann auf **Erstellen**.


   Die ausgewählte Ansicht wird unter dem neuen Abschnitt platziert. Sie können jederzeit zwischen Abschnitten wechseln.
   Von Ihnen erstellte Abschnitte sind nur für Sie sichtbar. Andere Benutzer können ihre eigenen Abschnitte erstellen.

1. (Optional) Bewegen Sie den Mauszeiger über den Namen eines Abschnitts, klicken Sie auf das Menü **Mehr** ![Mehr Menü](assets/more-icon.png) und dann auf **Umbenennen**, um einen Abschnitt umzubenennen.

</div>



