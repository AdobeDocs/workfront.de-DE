---
product-area: Canvas Dashboards
navigation-topic: report-types
title: Erstellen eines KPI-Berichts in einem Arbeitsflächen-Dashboard
description: Ein KPI-Bericht, der einen einzelnen aggregierten KPI hervorgehoben darstellt, kann zu einem Arbeitsflächen-Dashboard hinzugefügt werden.
author: Courtney
feature: Reports and Dashboards
exl-id: e1c68ac3-112e-4f9e-b644-f44bb0778b92
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: https://experienceleague.adobe.com/5tFfjJfCZzD-xA4YgFpz9V3jIVG2etiYJ-KAwPLI-Sk
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
subfeature_v2:
  - id: b04e3dc0-3a59-45b1-aa02-b0b6d5f87eff
    internal-label: Approvals
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 94d3b68729b0fec6c53a30a478a9177f5f813a3e
workflow-type: tm+mt
source-wordcount: '1425'
ht-degree: 9%
---
# Erstellen eines KPI-Berichts in einem Arbeitsflächen-Dashboard

{{highlighted-preview}}

>[!IMPORTANT]
>
>Die Funktion Canvas-Dashboards ist derzeit nur für Benutzer verfügbar, die an der Beta-Phase teilnehmen. Teile der Funktion sind in dieser Phase möglicherweise nicht vollständig oder funktionieren nicht wie vorgesehen. Bitte senden Sie Feedback zu Ihrem Erlebnis, indem Sie die Anweisungen im Abschnitt [Feedback geben](/help/quicksilver/product-announcements/betas/canvas-dashboards-beta/canvas-dashboards-beta-information.md#provide-feedback) im Artikel Beta-Übersicht über die Canvas-Dashboards befolgen.<br>
>Wenn Sie Feedback zu einem möglichen Fehler oder einem technischen Problem haben, senden Sie bitte ein Ticket an den Workfront-Support. Weitere Informationen finden Sie unter [Kundensupport kontaktieren](/help/quicksilver/workfront-basics/tips-tricks-and-troubleshooting/contact-customer-support.md).<br>


Sie können einen KPI-Bericht erstellen und zu einem Arbeitsflächen-Dashboard hinzufügen, das Ihre wichtigsten Leistungsindikatordaten visuell als Zahl darstellt, mit der Sie dann sehen können, wie Ihre Projekte und Teams funktionieren.

Beispiel für ![KPI-Bericht](assets/kpi-example-main.png)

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

Sie müssen ein Dashboard erstellen, bevor Sie einen KPI-Bericht erstellen können. Weitere Informationen finden Sie unter [Erstellen eines Arbeitsflächen-Dashboards](/help/quicksilver/reports-and-dashboards/canvas-dashboards/create-dashboards/create-dashboards.md).

## Erstellen eines KPI-Berichts in einem Arbeitsflächen-Dashboard

Es stehen viele Konfigurationsoptionen zum Erstellen eines KPI-Berichts zur Verfügung. In diesem Abschnitt führen wir Sie durch den allgemeinen Prozess der Erstellung eines solchen.

{{step1-to-dashboards}}

1. Klicken Sie im linken Bedienfeld auf **Arbeitsflächen-Dashboards** und klicken Sie dann auf den Namen des Dashboards, dem Sie den Bericht hinzufügen möchten.

1. Klicken Sie oben rechts auf der Seite auf **Bericht hinzufügen**.

1. Wählen Sie im Feld **Bericht hinzufügen** die Option **Bericht erstellen**.

1. Wählen Sie auf der linken Seite **KPI**.

1. Klicken Sie oben rechts auf **Bericht erstellen**.

1. Gehen Sie wie folgt vor, um den Abschnitt **Details** zu konfigurieren:

   1. Bericht eingeben **Name**.
   1. Bericht eingeben **Beschreibung**.

      >[!NOTE]
      >
      >Die Beschreibung wird als Beschriftung unter dem KPI-Wert verwendet. Wenn Sie keine Beschreibung eingeben, wird eine Beschriftung für Sie basierend auf dem Aggregator und dem Aggregationstyp generiert, den Sie in den folgenden Schritten auswählen.

   1. (Optional) Geben Sie im Feld **Diesen Bericht ausführen mit Zugriffsrechten von** den Namen des Benutzers ein, dessen Berechtigungen Sie für den Bericht verwenden möchten, und wählen Sie dann den Benutzer aus, wenn er in der Liste erscheint. Wenn Sie einen Bericht so konfigurieren, dass er als ein anderer Benutzer ausgeführt wird, sehen alle Betrachter des Dashboards dieselben Daten, unabhängig von ihrer eigenen Zugriffsebene. Wenn Sie keinen Benutzer auswählen, sieht jeder Viewer Daten, die auf seinen eigenen Berechtigungen basieren.

      >[!IMPORTANT]
      >
      >Wenn der ausgewählte Benutzer deaktiviert ist oder den Zugriff auf die relevanten Arbeitsbereiche oder Datensatztypen verliert, kann der Bericht unvollständige Daten anzeigen oder nicht gerendert werden.

1. Gehen Sie wie folgt vor, um den Abschnitt **Build-KPI** zu konfigurieren:

   1. Klicken Sie im linken Bedienfeld auf das Symbol **KPI erstellen** ![KPI erstellen](assets/build-kpi-icon.png).

   1. Klicken Sie auf **Select-Feld** und geben Sie dann das Feld an, das Sie dem Bericht hinzufügen möchten.

   1. Wählen Sie in der Dropdown-Liste **Aggregationstyp** aus, wie die Daten aggregiert werden sollen, um die KPI-Ausgabe zu erzeugen. Die Optionen in diesem Feld variieren je nach dem Typ des Felds, das im vorherigen Schritt ausgewählt wurde.

1. Klicken Sie im linken Bedienfeld auf das Symbol **Filter** ![Filtersymbol](assets/filter-icon.png) und konfigurieren Sie dann die Bedingungen, die bestimmen, welche Daten angezeigt werden.

   Weitere Informationen finden Sie unter [Filtern eines Berichts in einem Arbeitsflächen-Dashboard](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-reports/filter-a-report.md).

1. Gehen Sie wie folgt vor, um den Abschnitt **Drilldown-Spalteneinstellungen** zu konfigurieren:

   1. Klicken Sie im linken Bedienfeld auf das Symbol **Drilldown-Spalten** ![Drilldown-Spalten](assets/drilldown-column.png). Die Felder aus dem Diagramm werden automatisch als Spalten im Vorschauabschnitt auf der rechten Seite angezeigt.

   1. (Optional) Um eine der vorhandenen Spaltenkonfigurationen zu aktualisieren, wählen Sie die Spalte, die Sie aktualisieren möchten, im Abschnitt **Aktuelle Spalten** aus und aktualisieren Sie dann die gewünschten Informationen (z. B. Beschriftung, verknüpfter Status und Formatierungsregeln).

   1. Klicken Sie auf **Spalte hinzufügen** und wählen Sie dann das Feld aus, das Sie als Spalte in der Tabelle anzeigen möchten. Wiederholen Sie diesen Vorgang für jede Spalte, die Sie hinzufügen möchten.

   1. <span class="preview">Standard-Sortieroptionen konfigurieren:</span>

      1. <span class="preview">Um die Sortierung für eine Spalte zu aktivieren, klicken Sie auf der Registerkarte **Spalten** auf das Symbol **Sortieren** ![Sortieren](assets/add-sort-icon.png).</span>
      1. <span class="preview">Um auf- oder absteigend als Standard festzulegen, klicken Sie oben auf der Seite auf die Registerkarte **Sortieren** und dann auf das Symbol **Aufsteigend** ![Aufsteigend](assets/ascending-icon.png) oder **Absteigend** ![Absteigend](assets/descending-icon.png) Sortieren Sie das Symbol neben der gewünschten Spalte. Die Tabellenvorschau wird entsprechend der neuen Sortierreihenfolge aktualisiert.</span>
      1. <span class="preview">Um die Möglichkeit zur Sortierung nach einer Spalte zu entfernen, klicken Sie oben auf der Seite auf die Registerkarte **Sortieren** und anschließend auf das Symbol **Löschen** ![Aufsteigend](assets/delete.png) neben der gewünschten Spalte. Die Tabellenvorschau wird entsprechend der neuen Sortierreihenfolge aktualisiert.</span>

1. Klicken Sie im linken Bedienfeld auf das Symbol **Drilldown-Gruppeneinstellungen** ![Drilldown-Gruppensymbol](assets/drilldown-group-icon.png) und fügen Sie dann Gruppierungen für die Drilldown-Tabelle hinzu.

   Weitere Informationen finden Sie unter [Konfigurieren von Drilldown-Gruppierungen in Diagramm- und KPI-Berichten](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-reports/group-report-data.md#configure-drilldown-groupings-in-chart-and-kpi-reports) in [Gruppieren von Berichtsdaten in einem Arbeitsflächen-Dashboard](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-reports/group-report-data.md).

1. Klicken Sie auf **Speichern**, um den Bericht zu erstellen und zum Dashboard hinzuzufügen.

## Beispiel für einen KPI-Bericht erstellen

In diesem Abschnitt werden die Schritte zum Erstellen eines KPI-Berichts erläutert, der ausstehende Dokumentgenehmigungen ausgibt.

Weitere Informationen zu KPI-Berichtsbeispielen finden Sie unter [Erstellen eines Berichts-Dashboards zur Überprüfung und Genehmigung](/help/quicksilver/review-and-approve-work/document-reviews-and-approvals/create-review-and-approval-dashboard.md).

{{step1-to-dashboards}}

1. Klicken Sie im linken Bedienfeld auf **Arbeitsflächen-Dashboards** und klicken Sie dann auf den Namen des Dashboards, dem Sie den Bericht hinzufügen möchten.

1. Klicken Sie oben rechts auf der Seite auf **Bericht hinzufügen**.

1. Wählen Sie im Feld **Bericht hinzufügen** die Option **Bericht erstellen**.

1. Wählen Sie auf der linken Seite **KPI**.

1. Klicken Sie oben rechts auf **Bericht erstellen**.

1. Gehen Sie wie folgt vor, um den Abschnitt **Details** zu konfigurieren:

   1. Geben Sie *Ausstehend* in das Feld **Name** ein.
   1. Typ *Ausstehende Genehmigungen* im Feld **Beschreibung**. Wird als Beschriftung unterhalb des KPI-Werts angezeigt.

1. Gehen Sie wie folgt vor, um den Abschnitt **Build-KPI** zu konfigurieren:

   1. Klicken Sie im linken Bedienfeld auf das Symbol **KPI erstellen** ![KPI erstellen](assets/build-kpi-icon.png).

   1. Klicken Sie auf das Feld **Select**.

   1. Suchen Sie den Ordner **Dokumentvalidierung** und wählen Sie ihn aus.

   1. Select **Status**.

   1. Wählen Sie in der Dropdown-Liste **Aggregationstyp** **Anzahl** aus.

1. Gehen Sie wie folgt vor, um den Abschnitt **Filter** zu konfigurieren:

   1. Klicken Sie im linken Bedienfeld auf das Symbol **Filter** ![Filtersymbol](assets/filter-icon.png).

   1. Select **Filter bearbeiten**.

   1. Klicken Sie auf **Bedingung hinzufügen**.

   1. Klicken Sie in den leeren Bedingungsfilter, klicken Sie auf **Feld auswählen** und wählen Sie dann **Status**.
   1. Belassen Sie den Operator als **Gleich** und geben Sie dann _Überprüfung ausstehend_ in das Textfeld ein.
      Beispiel für ![ausstehenden KPI-Filter](assets/pending-kpi-filter.png)
1. Klicken Sie oben rechts im Bildschirm auf **Speichern**.

## Überlegungen beim Erstellen eines KPI-Berichts

### Berichte mit Finanzdaten

Benutzer mit der Zugriffsebene Anzeigen oder Bearbeiten von Finanzdaten sehen weiterhin Finanzdaten in den Visualisierungen des Arbeitsflächen-Dashboards, auch wenn die Berechtigung zum Anzeigen von Finanzdaten auf der Aufgaben- oder Projektebene entfernt wurde.

* Benutzende ohne Rechte für Finanzdaten auf der Zugriffsebene sehen keine Finanzdaten in Berichten.
* Benutzende, die Finanzdaten sehen, sind auf Einträge beschränkt, für die sie bereits über Anzeigeberechtigungen verfügen (Projekte, Aufgaben, Probleme usw.). Sie sehen keine finanziellen Werte für Einträge, auf die sie nicht zugreifen können.
* Erstellende von Berichten sollten Vorsicht walten lassen, wenn sie Finanzdaten in Dashboards einbeziehen, und darauf achten, mit wem sie Dashboards teilen, um unbeabsichtigten Zugriff zu verhindern.

Dies ist eine bekannte Grenze, und wir planen, sie in Zukunft anzugehen.

### Verwenden der Feldauswahl

Die Dropdown-Liste **Abschnitte** im Abschnitt **KPI erstellen** dient zur Eingrenzung der Auswahl in einer Feldauswahl, damit ein Objekt beim Erstellen eines Tabellenberichts leichter zu finden ist. Wählen Sie zunächst ein Basiseinheitsobjekt aus.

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

Verfügbare Beziehungen für zusätzliche Spalten, Filteroptionen und Gruppierungsattribute sind im Allgemeinen auf Objekte beschränkt, die höher in der Workfront-Objekthierarchie stehen oder die ansonsten eine einzige Auswahl im Basisobjekt der Entität des Berichts aufweisen. Hiervon gibt es einige Ausnahmen, darunter die folgenden:

* Projekt > Aufgaben
* Dokumentengenehmigung > Dokumentengenehmigungsphasen
* Phasen der Dokumentgenehmigung > Teilnehmer an der Dokumentgenehmigungsphase

Bei Verwendung einer der oben aufgeführten hierarchischen Beziehungen wird in der Tabelle für jeden untergeordneten Datensatz eine Zeile angezeigt, die mit dem übergeordneten Objekt verbunden ist.


