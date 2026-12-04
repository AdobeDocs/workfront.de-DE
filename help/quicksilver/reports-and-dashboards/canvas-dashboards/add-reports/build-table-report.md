---
product-area: Canvas Dashboards
navigation-topic: report-types
title: Erstellen eines Tabellenberichts in einem Arbeitsflächen-Dashboard
description: Sie können einen Tabellenbericht zu einem Arbeitsflächen-Dashboard hinzufügen, um Ihre Daten in einem Tabellenformat zu visualisieren.
author: Courtney
feature: Reports and Dashboards
exl-id: a7aa8614-6e80-4fc1-88ff-d952d87ddcbc
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: https://experienceleague.adobe.com/Xcq8aeqqH-JPYtfmbcf1gld93O6N93O9j0wqohss7oQ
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
source-wordcount: '1290'
ht-degree: 11%
---
# Erstellen eines Tabellenberichts in einem Arbeitsflächen-Dashboard

{{highlighted-preview}}

>[!IMPORTANT]
>
>Die Funktion Canvas-Dashboards ist derzeit nur für Benutzer verfügbar, die an der Beta-Phase teilnehmen. Teile der Funktion sind in dieser Phase möglicherweise nicht vollständig oder funktionieren nicht wie vorgesehen. Bitte senden Sie Feedback zu Ihrem Erlebnis, indem Sie die Anweisungen im Abschnitt [Feedback geben](/help/quicksilver/product-announcements/betas/canvas-dashboards-beta/canvas-dashboards-beta-information.md#provide-feedback) im Artikel Beta-Übersicht über die Canvas-Dashboards befolgen.<br>
>Wenn Sie Feedback zu einem möglichen Fehler oder einem technischen Problem haben, senden Sie bitte ein Ticket an den Workfront-Support. Weitere Informationen finden Sie unter [Kundensupport kontaktieren](/help/quicksilver/workfront-basics/tips-tricks-and-troubleshooting/contact-customer-support.md).<br>


Sie können einen Tabellenbericht zu einem Arbeitsflächen-Dashboard hinzufügen, um Ihre Daten in einem Tabellenformat zu visualisieren.

Beispiel für einen ![Tabellenbericht](assets/table-example-main.png)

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
<p>Standard </p> 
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

Sie müssen ein Dashboard erstellen, bevor Sie einen Tabellenbericht erstellen können. Weitere Informationen finden Sie unter [Erstellen eines Arbeitsflächen-Dashboards](/help/quicksilver/reports-and-dashboards/canvas-dashboards/create-dashboards/create-dashboards.md).


## Erstellen eines Tabellenberichts in einem Arbeitsflächen-Dashboard

Es stehen viele Konfigurationsoptionen zum Erstellen eines Tabellenberichts zur Verfügung. In diesem Abschnitt führen wir Sie durch den allgemeinen Prozess der Erstellung eines solchen.

{{step1-to-dashboards}}

1. Klicken Sie im linken Bedienfeld auf **Arbeitsflächen-Dashboards** und klicken Sie dann auf den Namen des Dashboards, dem Sie den Bericht hinzufügen möchten.

1. Klicken Sie oben rechts auf der Seite auf **Bericht hinzufügen**.

1. Wählen Sie im Feld **Bericht hinzufügen** die Option **Bericht erstellen**.

1. Wählen Sie auf der linken Seite **Tabelle**.

1. Klicken Sie oben rechts auf **Bericht erstellen**.

1. (Optional) Gehen Sie wie folgt vor, um den Abschnitt **Details** zu konfigurieren:

   1. Bericht eingeben **Name**.

   1. Bericht eingeben **Beschreibung**.

   1. (Optional) Geben Sie im Feld **Diesen Bericht ausführen mit Zugriffsrechten von** den Namen des Benutzers ein, dessen Berechtigungen Sie für den Bericht verwenden möchten, und wählen Sie dann den Benutzer aus, wenn er in der Liste erscheint. Wenn Sie einen Bericht so konfigurieren, dass er als ein anderer Benutzer ausgeführt wird, sehen alle Betrachter des Dashboards dieselben Daten, unabhängig von ihrer eigenen Zugriffsebene. Wenn Sie keinen Benutzer auswählen, sieht jeder Viewer Daten, die auf seinen eigenen Berechtigungen basieren.

      >[!IMPORTANT]
      >
      >Wenn der ausgewählte Benutzer deaktiviert ist oder den Zugriff auf die relevanten Arbeitsbereiche oder Datensatztypen verliert, kann der Bericht unvollständige Daten anzeigen oder nicht gerendert werden.

1. Gehen Sie wie folgt vor, um den Abschnitt **Tabelle erstellen** zu konfigurieren:

1. Klicken Sie im linken Bedienfeld auf das Symbol **Tabellenspalten** ![Tabelle erstellen](assets/drilldown-column.png).

   1. Spalten hinzufügen oder entfernen:

      1. Klicken Sie auf **Spalte hinzufügen** und wählen Sie dann das Feld aus, das Sie als Spalte in der Tabelle anzeigen möchten. Die Spalte wird im Vorschaubereich auf der rechten Seite angezeigt.
      1. Wiederholen Sie die obigen Schritte für jede Spalte, die Sie hinzufügen möchten.

   1. <span class="preview">Standard-Sortieroptionen konfigurieren:</span>

      1. <span class="preview">Um die Sortierung für eine Spalte zu aktivieren, klicken Sie auf der Registerkarte **Spalten** auf das Symbol **Sortieren** ![Sortieren](assets/add-sort-icon.png).</span>
      1. <span class="preview">Um auf- oder absteigend als Standard festzulegen, klicken Sie oben auf der Seite auf die Registerkarte **Sortieren** und dann auf das Symbol **Aufsteigend** ![Aufsteigend](assets/ascending-icon.png) oder **Absteigend** ![Absteigend](assets/descending-icon.png) Sortieren Sie das Symbol neben der gewünschten Spalte. Die Tabellenvorschau wird entsprechend der neuen Sortierreihenfolge aktualisiert.</span>
      1. <span class="preview">Um die Möglichkeit zur Sortierung nach einer Spalte zu entfernen, klicken Sie oben auf der Seite auf die Registerkarte **Sortieren** und anschließend auf das Symbol **Löschen** ![Aufsteigend](assets/delete.png) neben der gewünschten Spalte. Die Tabellenvorschau wird entsprechend der neuen Sortierreihenfolge aktualisiert.</span>

1. Klicken Sie im linken Bedienfeld auf das Symbol **Filter** ![Filtersymbol](assets/filter-icon.png) und konfigurieren Sie dann die Bedingungen, die bestimmen, welche Daten angezeigt werden.

   Weitere Informationen finden Sie unter [Filtern eines Berichts in einem Arbeitsflächen-Dashboard](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-reports/filter-a-report.md).

1. Klicken Sie im linken Bedienfeld auf das Symbol **Gruppeneinstellungen** ![Gruppeneinstellungen](assets/drilldown-group-icon.png) und fügen Sie dann Gruppierungen hinzu, um die Berichtszeilen zu organisieren.

   Weitere Informationen finden Sie unter [Berichtsdaten in einem Arbeitsflächen-Dashboard gruppieren](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-reports/group-report-data.md).

1. Klicken Sie auf **Speichern**, um den Bericht zu erstellen und zum Dashboard hinzuzufügen.

## Beispiel für einen Tabellenbericht erstellen

In diesem Abschnitt werden die Schritte zum Erstellen eines Tabellenberichts erläutert, der ausstehende Dokumentgenehmigungen ausgibt.

Weitere Informationen zu Beispielen für Tabellenberichte finden Sie unter [Erstellen eines Berichts-Dashboards zur Überprüfung und Genehmigung](/help/quicksilver/review-and-approve-work/document-reviews-and-approvals/create-review-and-approval-dashboard.md).

{{step1-to-dashboards}}

1. Klicken Sie im linken Bedienfeld auf **Arbeitsflächen-Dashboards** und klicken Sie dann auf den Namen des Dashboards, dem Sie den Bericht hinzufügen möchten.

1. Klicken Sie oben rechts auf der Seite auf **Bericht hinzufügen**.

1. Wählen Sie im Feld **Bericht hinzufügen** die Option **Bericht erstellen**.

1. Wählen Sie auf der linken Seite **Tabelle**.

1. Klicken Sie oben rechts auf **Bericht erstellen**.

1. Gehen Sie wie folgt vor, um den Abschnitt **Details** zu konfigurieren:

   1. Geben Sie _Ausstehende Genehmigungen_ in das Feld **Name** ein.
   1. Geben Sie eine Beschreibung in das Feld **Beschreibung** ein. Dieser Text wird als QuickInfo neben dem Diagrammnamen angezeigt.

1. Gehen Sie wie folgt vor, um den Abschnitt **Tabelle erstellen** zu konfigurieren:

   1. Klicken Sie im linken Bedienfeld auf das Symbol **Tabellenspalten** ![Tabellenspalten](assets/drilldown-column.png).
   1. Klicken Sie auf **Spalte hinzufügen**.
   1. Scrollen Sie nach unten und wählen Sie **Dokumentgenehmigungen** > **Status** aus.
   1. Die folgenden Spalten hinzufügen:

   <table>
    <tr>
    <td><strong>Projektname</strong></td>
    <td>Dokumentversion &gt; Dokument &gt; Projekt &gt; Name</td>
    </tr>
    <tr>
    <td><strong>Dokumentname</strong></td>
    <td>Dokumentversion &gt; Dokument &gt; Typ <em>Name</em> im Suchfeld.</td>
    </tr>
    <tr>
    <td><strong>Dokumentversion</strong></td>
    <td>Dokumentversion &gt; Dokument &gt; Version</td>
    </tr>
    <tr>
    <td><strong>Frist</strong></td>
    <td>Dokumentengenehmigung &gt; Genehmigungsphase &gt; Frist</td>
    </tr>
    <tr>
    <td><strong>Anfrage von</strong></td>
    <td>Dokumentgenehmigung &gt; Genehmigungsphase &gt; Teilnehmer der Genehmigungsphase* &gt; Anforderer &gt; Typ <em>Name</em> im Suchfeld.</td>
    </tr>
    <tr>
    <td><strong>Angefordertes Datum</strong></td>
    <td>Dokumentengenehmigung &gt; Genehmigungsphase &gt; Genehmigungsphase &gt; Teilnehmer der Genehmigungsphase* &gt; Erstellt in</td>
    </tr>
    <tr>
    <td><strong>Genehmigende Person</strong></td>
    <td>Dokumentengenehmigung &gt; Genehmigungsphase &gt; Teilnehmer der Genehmigungsphase* &gt; Teilnehmer &gt; Typ <em>Name</em> im Suchfeld.</td>
    </tr>
    </table>


   *Teilnehmer der Genehmigungsphase werden auf _Genehmigungsphase PA.._ gekürzt


1. Gehen Sie wie folgt vor, um den Abschnitt **Filter** zu konfigurieren:
   1. Klicken Sie im linken Bedienfeld auf das Symbol **Filter** ![Registerkarte „Filter“](assets/filter-tab.png).
   1. Klicken Sie auf **Filter bearbeiten**, dann auf **Bedingung hinzufügen**.
   1. Klicken Sie in den leeren Bedingungsfilter und dann auf **Feld auswählen**.
   1. Select **Status**.
   1. Ändern Sie den Operator in **Gleich** und geben Sie dann _Ausstehende Genehmigung_ in das Textfeld ein.
      ![Filterbeispiel für ausstehende Validierungstabelle](assets/pending-approval-table-filter.png)
   1. (Optional) Fügen Sie zusätzliche Filter hinzu, wie im Abschnitt **Optionale Filter** unten beschrieben.
1. Klicken Sie oben rechts im Bildschirm auf **Speichern**.

## Überlegungen beim Erstellen eines Tabellenberichts

### Berichte mit Finanzdaten

Benutzer mit der Zugriffsebene Anzeigen oder Bearbeiten von Finanzdaten sehen weiterhin Finanzdaten in den Visualisierungen des Arbeitsflächen-Dashboards, auch wenn die Berechtigung zum Anzeigen von Finanzdaten auf der Aufgaben- oder Projektebene entfernt wurde.

* Benutzende ohne Rechte für Finanzdaten auf der Zugriffsebene sehen keine Finanzdaten in Berichten.
* Benutzende, die Finanzdaten sehen, sind auf Einträge beschränkt, für die sie bereits über Anzeigeberechtigungen verfügen (Projekte, Aufgaben, Probleme usw.). Sie sehen keine finanziellen Werte für Einträge, auf die sie nicht zugreifen können.
* Erstellende von Berichten sollten Vorsicht walten lassen, wenn sie Finanzdaten in Dashboards einbeziehen, und darauf achten, mit wem sie Dashboards teilen, um unbeabsichtigten Zugriff zu verhindern.

Dies ist eine bekannte Grenze, und wir planen, sie in Zukunft anzugehen.

### Verwenden der Feldauswahl

Die Dropdown-Liste **Abschnitte** im Abschnitt **Tabelle erstellen** wurde konzipiert, um die Auswahl in einer Feldauswahl einzugrenzen, damit ein Objekt beim Erstellen eines Tabellenberichts leichter zu finden ist. Wählen Sie zunächst ein Basiseinheitsobjekt aus.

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

