---
product-area: Canvas Dashboards
navigation-topic: report-types
title: Erstellen eines Diagrammberichts in einem Arbeitsflächen-Dashboard
description: Ein Diagrammbericht, der Ihre Daten als Balken-, Spalten-, Linien- oder Tortendiagramm darstellt, kann zu einem Arbeitsflächen-Dashboard hinzugefügt werden.
author: Courtney
feature: Reports and Dashboards
exl-id: 4262cae8-602f-416d-94b9-409eb9d6241c
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: https://experienceleague.adobe.com/9ZMHrzOvdpkdnbBapJ65HFLutu0lfYmSOCamto-AU0c
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 67b9e51f20f9f585ff259c68977b45d4bb1e1305
workflow-type: tm+mt
source-wordcount: '1957'
ht-degree: 7%
---
# Erstellen eines Diagrammberichts in einem Arbeitsflächen-Dashboard

{{highlighted-preview}}

>[!IMPORTANT]
>
>Die Funktion Canvas-Dashboards ist derzeit nur für Benutzer verfügbar, die an der Beta-Phase teilnehmen. Teile der Funktion sind in dieser Phase möglicherweise nicht vollständig oder funktionieren nicht wie vorgesehen. Bitte senden Sie Feedback zu Ihrem Erlebnis, indem Sie die Anweisungen im Abschnitt [Feedback geben](/help/quicksilver/product-announcements/betas/canvas-dashboards-beta/canvas-dashboards-beta-information.md#provide-feedback) im Artikel Beta-Übersicht über die Canvas-Dashboards befolgen.<br>
>Wenn Sie Feedback zu einem möglichen Fehler oder einem technischen Problem haben, senden Sie bitte ein Ticket an den Workfront-Support. Weitere Informationen finden Sie unter [Kundensupport kontaktieren](/help/quicksilver/workfront-basics/tips-tricks-and-troubleshooting/contact-customer-support.md).<br>


Sie können einen Diagrammbericht erstellen und zu einem Arbeitsflächen-Dashboard hinzufügen, um Ihre Daten als Balken-, Spalten-, Linien- oder Tortendiagramm zu visualisieren.

![Diagrammbericht](assets/chart-report-main.png)

## Zugriffsanforderungen

+++ Erweitern, um die Zugriffsanforderungen für die in diesem Artikel beschriebene Funktionalität anzuzeigen. 

<table style="table-layout:auto"> 
<col> 
</col> 
<col> 
</col> 
<tbody> 
<tr> 
   <td role="rowheader"><p>Adobe Workfront-Paket</p></td> 
   <td> 
<p>Beliebig </p> 
   </td> 
<tr> 
 <tr> 
   <td role="rowheader"><p>Adobe Workfront-Lizenz</p></td> 
   <td> 
<p>Standard</p> 
<p>Abo</p> 
   </td> 
   </tr> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Konfigurationen der Zugriffsebene</p></td> 
   <td><p>Zugriff auf Berichte, Dashboards und Kalender bearbeiten</p>
  </td> 
  </tr>  
</tbody> 
</table>

Weitere Details zu den Informationen in dieser Tabelle finden Sie unter [Zugriffsanforderungen in der Dokumentation zu Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).
+++

## Voraussetzungen

Bevor Sie einen Diagrammbericht erstellen können, müssen Sie ein Dashboard erstellen. Weitere Informationen finden Sie unter [Erstellen eines Arbeitsflächen-Dashboards](/help/quicksilver/reports-and-dashboards/canvas-dashboards/create-dashboards/create-dashboards.md).

## Erstellen eines Diagrammberichts in einem Arbeitsflächen-Dashboard

Es stehen viele Konfigurationsoptionen zum Erstellen eines Diagrammberichts zur Verfügung. In diesem Abschnitt führen wir Sie durch den allgemeinen Prozess der Erstellung eines solchen.

{{step1-to-dashboards}}

1. Klicken Sie im linken Bedienfeld auf **Arbeitsflächen-Dashboards** und klicken Sie dann auf den Namen des Dashboards, dem Sie den Bericht hinzufügen möchten.

1. Klicken Sie oben rechts auf der Seite auf **Bericht hinzufügen**.

1. Wählen Sie im Feld **Bericht hinzufügen** die Option **Bericht erstellen**.

1. Wählen Sie auf der linken Seite **Diagramm**.

1. Klicken Sie oben rechts auf **Bericht erstellen**.

1. (Optional) Gehen Sie wie folgt vor, um den Abschnitt **Details** zu konfigurieren:

   1. Bericht eingeben **Name**.

   1. Bericht eingeben **Beschreibung**.

   1. Deaktivieren Sie bei Bedarf das Kontrollkästchen **Zusätzliche Serie als „Andere“** anzeigen.

      >[!NOTE]
      >
      >Es gibt eine maximale Anzahl von 60 Serien, die in einem Diagramm angezeigt werden können. Wenn dieses Kontrollkästchen aktiviert ist, werden alle Datenreihen, die über dem Limit liegen, in einer **other** -Gruppierung im Diagramm zusammengefasst.

   1. (Optional) Geben Sie im Feld **Diesen Bericht ausführen mit Zugriffsrechten von** den Namen des Benutzers ein, dessen Berechtigungen Sie für den Bericht verwenden möchten, und wählen Sie dann den Benutzer aus, wenn er in der Liste erscheint. Wenn Sie einen Bericht so konfigurieren, dass er als ein anderer Benutzer ausgeführt wird, sehen alle Betrachter des Dashboards dieselben Daten, unabhängig von ihrer eigenen Zugriffsebene. Wenn Sie keinen Benutzer auswählen, sieht jeder Viewer Daten, die auf seinen eigenen Berechtigungen basieren.

      >[!IMPORTANT]
      >
      >Wenn der ausgewählte Benutzer deaktiviert ist oder den Zugriff auf die relevanten Arbeitsbereiche oder Datensatztypen verliert, kann der Bericht unvollständige Daten anzeigen oder nicht gerendert werden.


1. Wählen Sie den Diagrammtyp aus, den Sie erstellen möchten:
   * [Balken-, Spalten- oder Liniendiagramm](#bar-column-or-line-chart)
   * [Tortendiagramm](#pie-chart)

### Balken-, Spalten- oder Liniendiagramm

>[!NOTE]
>
>Je nach ausgewähltem Feldtyp können zusätzliche Felder vorhanden sein. Die unten beschriebenen Optionen sind für alle Feldtypen standardmäßig.


1. Klicken Sie im linken Bedienfeld auf das Symbol **Diagramm erstellen** ![Diagramm erstellen](assets/build-chart-icon.png).

1. Wählen Sie in der Dropdown-Liste **Diagrammtyp** **Balken**, **Spalte** oder **Linie** aus.
1. Wählen Sie im zweiten Dropdown-Menü den Balken-, Spalten- oder Zeilentyp aus:
   * **Einfach**
   * **Multiserie**
   * **Gestapelt**

1. Wählen Sie im Abschnitt **Untere (X) Achse** das **Aktualisierungsfeld** aus, suchen Sie dann das Feld, das die Daten enthält, die in dem Diagramm zusammengefasst werden sollen, und wählen Sie es aus.
1. Wählen Sie in der Dropdown-Liste **Aggregationstyp** aus, wie die Daten aggregiert werden sollen, um die Diagrammausgabe zu erzeugen.
1. (Optional) Fügen Sie eine Achsenbeschriftung in den vorgesehenen Bereich ein.
1. (Optional) Schalten Sie **Achse ausblenden** ein.
1. (Optional) Geben Sie einen **Referenzzeilenwert** ein, um ein Ziel oder einen Schwellenwert im Diagramm festzulegen.
1. Wählen Sie im Dropdown-Menü einen **Zeilentyp** aus.
1. Klicken Sie auf die Schaltfläche **Feld aktualisieren** unter dem zweiten Abschnitt und suchen Sie dann nach dem zweiten Feld, das Sie im Diagramm anzeigen möchten, und wählen Sie es aus.


### Tortendiagramm

>[!NOTE]
>
>Je nach ausgewähltem Feldtyp können zusätzliche Felder vorhanden sein. Die unten beschriebenen Optionen sind für alle Feldtypen standardmäßig.


1. Klicken Sie im linken Bedienfeld auf das Symbol **Diagramm erstellen** ![Diagramm erstellen](assets/build-chart-icon.png).

1. Wählen Sie in der Dropdownliste **Diagrammtyp** **Balken** aus.
1. Wählen Sie im Abschnitt **Metrik** das Feld **Aktualisieren** aus, suchen Sie dann das Feld, das die Daten enthält, die in dem Diagramm zusammengefasst werden sollen, und wählen Sie es aus.
1. Wählen Sie in der Dropdown-Liste **Aggregationstyp** aus, wie die Daten aggregiert werden sollen, um die Diagrammausgabe zu erzeugen.
1. Wählen Sie im Abschnitt **Segment** das Feld **Aktualisieren** aus, suchen Sie dann das Feld, das die Segmente enthält, die Sie im Tortendiagramm anzeigen möchten, und wählen Sie es aus.
1. (Optional) Aktivieren Sie im Abschnitt **Kreis** den Umschalter **Segmentbeschriftungen anzeigen**, um Segmentbeschriftungen anzuzeigen.
1. (Optional) Schalten Sie **Summe anzeigen** ein, um den Gesamtbetrag in der Mitte des Diagramms anzuzeigen. Wenn diese Option aktiviert ist, gibt es zusätzliche Optionen, um eine mittlere Beschriftung anzuzeigen und das Werteformat auszuwählen.

>[!NOTE]
>
>Die Aggregationstypen werden wie folgt angezeigt:
>
>* Aggregationstypen zählen: Der angezeigte Mittelwert ist eine Anzahl aller Segmente des Diagramms.
>* Summenaggregationstypen: Der angezeigte Mittelwert ist die aggregierte Summe des numerischen oder Währungswerts.
>* Aggregationstypen „Durchschnitt“, „Maximum“ und „Minimum“: Der mittlere Wert zeigt den Durchschnitt, den Höchstwert oder den Mindestwert entsprechend an.

1. (Optional) Aktivieren Sie im Abschnitt Legende den Umschalter **Legende anzeigen**, um die Diagrammlegende anzuzeigen.

1. (Optional) Wählen Sie im Dropdown-Menü eine **Legendenposition** aus.

## Konfigurieren zusätzlicher Diagrammberichtseinstellungen

### Filter

Klicken Sie im linken Bedienfeld auf das Symbol **Filter** ![Filtersymbol](assets/filter-icon.png) und konfigurieren Sie dann die Bedingungen, die bestimmen, welche Daten angezeigt werden.

Weitere Informationen finden Sie unter [Filtern eines Berichts in einem Arbeitsflächen-Dashboard](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-reports/filter-a-report.md).

### Drilldown-Einstellungen

Gehen Sie wie folgt vor, um den Abschnitt **Drilldown-Spalteneinstellungen** zu konfigurieren:

1. Klicken Sie im linken Bedienfeld auf das Symbol **Drilldown-Spalten** ![Drilldown-Spalten](assets/drilldown-column.png). Die Felder aus dem Diagramm werden automatisch als Spalten im Vorschauabschnitt auf der rechten Seite angezeigt.

1. (Optional) Um eine der vorhandenen Spaltenkonfigurationen zu aktualisieren, wählen Sie die Spalte, die Sie aktualisieren möchten, im Abschnitt **Aktuelle Spalten** aus und aktualisieren Sie dann die gewünschten Informationen (z. B. Beschriftung, verknüpfter Status und Bedingungen).

1. Klicken Sie auf **Spalte hinzufügen** und wählen Sie dann das Feld aus, das Sie als Spalte in der Tabelle anzeigen möchten. Wiederholen Sie diesen Vorgang für jede Spalte, die Sie hinzufügen möchten.

1. <span class="preview">Standard-Sortieroptionen konfigurieren:</span>

   1. <span class="preview">Um die Sortierung für eine Spalte zu aktivieren, klicken Sie auf der Registerkarte **Spalten** auf das Symbol **Sortieren** ![Sortieren](assets/add-sort-icon.png).</span>
   1. <span class="preview">Um auf- oder absteigend als Standard festzulegen, klicken Sie oben auf der Seite auf die Registerkarte **Sortieren** und dann auf das Symbol **Aufsteigend** ![Aufsteigend](assets/ascending-icon.png) oder **Absteigend** ![Absteigend](assets/descending-icon.png) Sortieren Sie das Symbol neben der gewünschten Spalte. Die Tabellenvorschau wird entsprechend der neuen Sortierreihenfolge aktualisiert.</span>
   1. <span class="preview">Um die Möglichkeit zur Sortierung nach einer Spalte zu entfernen, klicken Sie oben auf der Seite auf die Registerkarte **Sortieren** und anschließend auf das Symbol **Löschen** ![Aufsteigend](assets/delete.png) neben der gewünschten Spalte. Die Tabellenvorschau wird entsprechend der neuen Sortierreihenfolge aktualisiert.</span>

### Drilldown-Gruppeneinstellungen

1. Klicken Sie im linken Bedienfeld auf das Symbol **Drilldown-Gruppeneinstellungen** ![Gruppeneinstellungen](assets/drilldown-group-icon.png) und fügen Sie dann Gruppierungen für die Drilldown-Tabelle hinzu.

1. <span class="preview">(Optional) Um ein Datumsfeld nach einem bestimmten Zeitraum zu gruppieren, klicken Sie auf **Gruppieren nach** und wählen Sie die gewünschte Option aus.</span>

   Weitere Informationen finden Sie unter [Konfigurieren von Drilldown-Gruppierungen in Diagramm- und KPI-Berichten](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-reports/group-report-data.md#configure-drilldown-groupings-in-chart-and-kpi-reports) in [Gruppieren von Berichtsdaten in einem Arbeitsflächen-Dashboard](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-reports/group-report-data.md).

1. Klicken Sie auf **Speichern**, um den Bericht zu erstellen und zum Dashboard hinzuzufügen.

## Beispiel für das Erstellen eines Diagrammberichts

In diesem Abschnitt werden die Schritte zum Erstellen eines Säulendiagramms erläutert, in dem überfällige Aufgaben nach Projektbesitzer angezeigt werden.

{{step1-to-dashboards}}

1. Klicken Sie im linken Bedienfeld auf **Arbeitsflächen-Dashboards** und klicken Sie dann auf den Namen des Dashboards, dem Sie den Bericht hinzufügen möchten.

1. Klicken Sie oben rechts auf der Seite auf **Bericht hinzufügen**.

1. Wählen Sie im Feld **Bericht hinzufügen** die Option **Bericht erstellen**.

1. Wählen Sie auf der linken Seite **Diagramm**.

1. Klicken Sie oben rechts auf **Bericht erstellen**.

1. Gehen Sie wie folgt vor, um den Abschnitt **Details** zu konfigurieren:

   1. Geben Sie einen Bericht **Name** ein (z. B. *Überfällige Aufgaben nach Projektbesitzer*).

   1. Bericht eingeben **Beschreibung**.

1. Gehen Sie wie folgt vor, um den Abschnitt **Diagramm erstellen** zu konfigurieren:

   1. Klicken Sie im linken Bedienfeld auf das Symbol **Diagramm erstellen**.

   1. Wählen Sie in der Dropdownliste **Diagrammtyp** **Spalte** aus.

   1. Wählen Sie in der Dropdown-Liste **Spaltentyp** **Einfach** aus.

   1. Klicken Sie auf die Schaltfläche **Feld aktualisieren** unter dem Abschnitt **Untere (X) Achse**, suchen Sie dann nach dem Feld **Aufgabe** > **Projekt** > **Verantwortlicher** > **Name** und wählen Sie es aus.

      ![Feld aktualisieren](assets/bottom-x-axis.png)

   1. Klicken Sie auf die Schaltfläche **Select-Feld** unter dem Abschnitt **Linke Achse (Y)**, suchen Sie dann das Feld **Task** > **Name** und wählen Sie es aus.

   1. Wählen Sie in der Dropdown-Liste **Aggregationstyp** **Anzahl** aus.

      Feld vom Typ ![Aggregation](assets/left-y-axis.png)

1. Gehen Sie wie folgt vor, um den Abschnitt **Filter** zu konfigurieren:

   1. Klicken Sie im linken Bedienfeld auf das Symbol **Filter**.

   1. Select **Filter bearbeiten**.

   1. Klicken Sie auf **Bedingung hinzufügen**.

   1. Klicken Sie in den leeren Bedingungsbereich und wählen Sie dann **Feld auswählen**.

   1. Select: das Feld **Prozent abgeschlossen**.

   1. Wählen Sie in der Dropdown-Liste **Benutzer** **Weniger als** aus und geben Sie dann *100* in das Feld „Evaluator“ ein.

   1. Klicken Sie auf **Bedingung hinzufügen** und dann auf **Feld auswählen**.

   1. Select hat das Feld **Geplantes Abschlussdatum** ausgefüllt.

   1. Wählen Sie in der Dropdown-Liste **Benutzer** **Weniger als** aus.

   1. **Relatives Datum festlegen** auf **EIN**.

   1. Geben Sie *$$TODAY* in das Feld „Evaluator“ ein.

      Weitere Informationen finden Sie unter [Datumsbasierte Platzhalterfiltervariablen](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-reports/filter-reference.md#date-based-wildcard-filter-variables) in der [Berichtsfilterreferenz für Arbeitsflächen-Dashboards](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-reports/filter-reference.md).

      ![Auswertungsfeld](assets/add-condition.png)

1. Gehen Sie wie folgt vor, um den Abschnitt **Drilldown-Spalteneinstellungen** zu konfigurieren:

   1. Klicken Sie im linken Bedienfeld auf das Symbol **Drilldown-Spalten** ![Drilldown-Spalten](assets/drilldown-column.png). Die Felder aus dem Diagramm werden automatisch als Spalten im Vorschauabschnitt auf der rechten Seite angezeigt.

   1. Klicken Sie auf **Spalte hinzufügen** und wählen Sie dann das Feld **Zugewiesen an** > **Name** aus.

   1. Klicken Sie auf **Spalte hinzufügen** und wählen Sie dann das Feld **Geplantes Startdatum** aus.

   1. Klicken Sie auf **Spalte hinzufügen** und wählen Sie dann das Feld **Geplantes Abschlussdatum** aus.

   1. Klicken Sie auf **Spalte hinzufügen** und wählen Sie dann das Feld **Datum der letzten Aktualisierung** aus.

   1. (Optional) Um die Aktualisierungszeit anzuzeigen, wählen Sie die Option **Datum der letzten Aktualisierung** im Feld **Aktuelle Spalten** und wählen Sie dann eine Zeitwert-Option in der Dropdown-Liste **Datumsformat**.

1. Gehen Sie wie folgt vor, um den Abschnitt **Drilldown-Gruppeneinstellungen** zu konfigurieren:

   1. Klicken Sie im linken Bedienfeld auf das Symbol **Gruppeneinstellungen** ![Gruppeneinstellungen](assets/drilldown-group-icon.png).

   1. Klicken Sie auf die Schaltfläche **Gruppierung hinzufügen** und wählen Sie dann das Feld **Projekt** > **Name** aus.

1. Klicken Sie auf **Speichern**, um den Bericht zu erstellen und zum Dashboard hinzuzufügen.

## Überlegungen beim Erstellen eines Diagrammberichts

### Berichte mit Finanzdaten

Benutzer mit der Zugriffsebene Anzeigen oder Bearbeiten von Finanzdaten sehen weiterhin Finanzdaten in den Visualisierungen des Arbeitsflächen-Dashboards, auch wenn die Berechtigung zum Anzeigen von Finanzdaten auf der Aufgaben- oder Projektebene entfernt wurde.

* Benutzende ohne Rechte für Finanzdaten auf der Zugriffsebene sehen keine Finanzdaten in Berichten.
* Benutzende, die Finanzdaten sehen, sind auf Einträge beschränkt, für die sie bereits über Anzeigeberechtigungen verfügen (Projekte, Aufgaben, Probleme usw.). Sie sehen keine finanziellen Werte für Einträge, auf die sie nicht zugreifen können.
* Erstellende von Berichten sollten Vorsicht walten lassen, wenn sie Finanzdaten in Dashboards einbeziehen, und darauf achten, mit wem sie Dashboards teilen, um unbeabsichtigten Zugriff zu verhindern.

Dies ist eine bekannte Grenze, und wir planen, sie in Zukunft anzugehen.

### Verwenden der Feldauswahl

Die Dropdown-Liste **Abschnitte** im Abschnitt **Diagramm erstellen** dient zur Eingrenzung der Auswahl in einer Feldauswahl, damit ein Objekt beim Erstellen eines Tabellenberichts leichter zu finden ist. Wählen Sie zunächst ein Basiseinheitsobjekt aus.

* **Alle Abschnitte**: Alle Objekttypen in Workfront und Workfront Planning.
* **Workfront-Objekte**: Native Workfront-Objekte.
* **Planungs-Datensatztypen**: Benutzerdefinierte Datensatztypen wurden in Workfront Planning definiert.

![Dropdown-Liste „Abschnitte“](assets/sections-dropdown.png)

Nachdem das Basisobjekt für die Entität ausgewählt wurde, wird die Dropdown-Liste **Abschnitte** mit den entsprechenden Optionen für den Feldtyp aktualisiert, aus denen Sie auswählen können.

* **Alle Abschnitte**: Native Felder, benutzerdefinierte Felder und verwandte Objekte.
* **Alle Felder**: Sowohl native als auch benutzerdefinierte Felder (ohne Beziehungen).
* **Benutzerdefinierte Felder**: Kundendefinierte Felder in einem benutzerdefinierten Formular oder einem Planungsdatensatz.
* **Workfront-Felder**: Nur native Felder.
* **Beziehungen**: Verbundene Datensätze.

![Auswahl der berichtbaren Objekte](assets/reportable-objects-selection.png)

### Verweisen auf untergeordnete Objekte

Einige hierarchische Beziehungen sind für Spalten, Filter und Gruppierungen verfügbar. Weitere Informationen finden Sie unter [Verweisen auf untergeordnete Objekte](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-reports/filter-reference.md#referencing-children-objects) in [Berichtsfilterreferenz für Arbeitsflächen-Dashboards](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-reports/filter-reference.md).
