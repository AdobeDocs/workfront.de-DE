---
product-area: reporting
navigation-topic: create-and-manage-reports
title: Filtern von Berichten nach Zeitraum
description: Sie können einen Bericht nach dem Zeitraum eines Datums filtern, das in einem Objekt vorhanden ist. Sie können beispielsweise einen Stundenbericht nach einem bestimmten Zeitraum filtern, in dem die Stunden eingegeben wurden.
author: Courtney
feature: Reports and Dashboards
exl-id: 7dea484c-d38e-4786-85d0-f4c106cfa46f
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/6D9KNoW0cNsODeSbO-Oqi99xcggMKdnKnfJDCZAfLjg'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: c6dd2ac5-f5bd-4e59-9101-25b156918623
    internal-label: Reports and dashboards
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: ccfa144db57972aa6a43f169964ea3c792d782bc
workflow-type: tm+mt
source-wordcount: '956'
ht-degree: 10%
---
# Filtern von Berichten nach Zeitraum

<!-- Audited: 4/2025 -->

Sie können einen Bericht nach dem Zeitraum eines Datums filtern, das in einem Objekt vorhanden ist. Sie können beispielsweise einen Stundenbericht nach einem bestimmten Zeitraum filtern, in dem die Stunden eingegeben wurden.

## Zugriffsanforderungen

+++ Erweitern, um die Zugriffsanforderungen für die in diesem Artikel beschriebene Funktionalität anzuzeigen.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Adobe Workfront-Paket</td> 
   <td> <p>Beliebig</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Adobe Workfront-Lizenz</td> 
   <td> 
      <p>Standard</p>
      <p>Abo</p>
   </td>
  </tr> 
  <tr> 
   <td role="rowheader">Konfigurationen der Zugriffsebene</td> 
   <td> <p>Zugriff auf Berichte, Dashboards, Kalender bearbeiten</p> <p>Zugriff auf Filter, Ansichten, Gruppierungen bearbeiten</p></td> 
  </tr> 
  <tr> 
   <td role="rowheader">Objektberechtigungen</td> 
   <td> <p>Berechtigungen für einen Bericht verwalten</p></td> 
  </tr> 
 </tbody> 
</table>

Weitere Details zu den Informationen in dieser Tabelle finden Sie unter [Zugriffsanforderungen in der Dokumentation zu Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Voraussetzungen

Der Bericht muss erstellt werden, bevor Sie die Ergebnisse filtern können.

Weitere Informationen zum Erstellen von Berichten finden Sie unter [Erstellen eines Berichts](../../../reports-and-dashboards/reports/creating-and-managing-reports/create-report.md).

## Filtern eines Berichts nach dem Zeitrahmen eines Datums {#filter-a-report-by-the-timeframe-of-a-date}

{{step1-to-reports}}

1. Klicken Sie oben links auf **Neuer Bericht** und wählen Sie dann den Berichtstyp aus, den Sie erstellen möchten.

1. Wählen Sie auf der Seite **Neuer Bericht** die Registerkarte **Filter** aus.

1. Klicken Sie auf **Filterregel hinzufügen**, dann auf **Select ein Feld hinzufügen**.

1. Wählen Sie im Dialogfeld **Select a** die Option **Stunde** und dann **Eingabedatum** aus.
   ![Stundenbericht nach Zeitrahmen filtern](assets/qs-filtering-hour-report-by-timeframe-350x357.png)

1. Wählen Sie in der angezeigten Dropdown-Liste eine der folgenden Optionen aus:

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader">Gleich (Groß-/Kleinschreibung berücksichtigen)</td> 
      <td>Nachdem Sie diesen Modifikator ausgewählt haben, geben Sie das Datum an, an dem die Stunden eingegeben wurden.</td> 
     </tr>

   <tr> 
      <td role="rowheader">Ungleich (Groß-/Kleinschreibung berücksichtigen)</td> 
      <td>Nachdem Sie diesen Modifikator ausgewählt haben, geben Sie das Datum an, an dem die Stunden eingegeben wurden, um dieses Datum aus Ihrem Bericht auszuschließen. Der Bericht zeigt die in allen Datumsangaben protokollierten Stunden an. Erwarten Sie für das angegebene Datum.</td> 
     </tr>

   <tr> 
      <td role="rowheader">Less Than</td> 
      <td>Nachdem Sie diesen Modifikator ausgewählt haben, geben Sie ein Datum an, vor dem die Stunden eingegeben wurden. Der Bericht zeigt Stunden an, die vor dem angegebenen Datum eingegeben wurden, ohne das angegebene Datum einzubeziehen.</td> 
     </tr>

   <tr> 
      <td role="rowheader">Kleiner gleich</td> 
      <td>Nachdem Sie diesen Modifikator ausgewählt haben, geben Sie ein Datum an, vor dem die Stunden eingegeben wurden. Der Bericht zeigt Stunden an, die vor dem angegebenen Datum eingegeben wurden, einschließlich des angegebenen Datums.</td> 
     </tr>

   <tr> 
      <td role="rowheader">Greater Than</td> 
      <td>Geben Sie nach Auswahl dieses Modifikators ein Datum an, nach dem die Stunden eingegeben wurden. Der Bericht zeigt Stunden an, die nach dem angegebenen Datum eingegeben wurden, ohne das angegebene Datum einzubeziehen.</td> 
     </tr>

   <tr> 
      <td role="rowheader">Größer gleich</td> 
      <td> Geben Sie nach Auswahl dieses Modifikators ein Datum an, nach dem die Stunden eingegeben wurden. Der Bericht zeigt Stunden an, die nach dem angegebenen Datum eingegeben wurden, einschließlich des angegebenen Datums. </td> 
     </tr>

   <tr> 
      <td role="rowheader">Zwischen</td> 
      <td>Nachdem Sie diesen Modifikator ausgewählt haben, geben Sie einen Datumsbereich an, in dem die Stunden eingegeben wurden. Der Bericht zeigt die Stunden an, die zwischen den angegebenen Daten eingegeben wurden.</td> 
     </tr>

   <tr> 
      <td role="rowheader">Null</td> 
      <td>Mit diesem Modifikator zeigt Select nur Stunden an, in denen das Eingabedatum fehlt.</td> 
     </tr>

   <tr> 
      <td role="rowheader">Nicht null</td> 
      <td>Select verwendet diesen Modifikator, um nur Stunden anzuzeigen, in denen das Eingabedatum einen Wert aufweist.</td> 
     </tr>

   </tbody> 
   </table>

1. Klicken Sie auf **Speichern + schließen**.

## Integrierte Zeitrahmen-Modifikatoren {#built-in-timeframe-modifiers}

Adobe Workfront verfügt über integrierte Zeitrahmen-Modifikatoren, die Sie ohne Definition eines bestimmten Datums verwenden können. Diese Modifikatoren stehen für jedes Datumsfeld in einem Filter oder eine Eingabeaufforderung in jedem Bericht zur Verfügung.

Wenn Sie beispielsweise einen Stundenbericht erstellen und Stunden anzeigen möchten, die in einem bestimmten Zeitrahmen eingegeben wurden, können Sie aus den folgenden integrierten Zeitrahmen-Filteroptionen wählen:

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Heute</td> 
   <td>Zeigt Stunden an, in denen das Eingabedatum heute ist.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Diese Woche</td> 
   <td>Zeigt Stunden an, in denen das Eingabedatum ein Datum in der aktuellen Woche ist, in der die Woche an einem Sonntag beginnt und an einem Samstag endet.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Nächste Woche</td> 
   <td>Zeigt Stunden an, bei denen das Eingabedatum ein Datum in der Woche ist, die auf die aktuelle Woche folgt, wobei die Woche an einem Sonntag beginnt und an einem Samstag endet. </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Letzte Woche</td> 
   <td>Zeigt Stunden an, bei denen das Eingabedatum ein Datum in der Woche vor der aktuellen Woche ist, wobei die Woche an einem Sonntag beginnt und an einem Samstag endet. </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Diesen Monat</td> 
   <td>Zeigt Stunden an, bei denen das Eingabedatum ein Datum im aktuellen Monat ist.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Nächsten Monat</td> 
   <td>Zeigt Stunden an, bei denen das Eingabedatum ein Datum im Monat nach dem aktuellen Monat ist.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Letzter Monat</td> 
   <td>Zeigt Stunden an, bei denen das Eingabedatum ein Datum des Monats ist, der dem aktuellen Monat vorausgeht</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Dieses Quartal</td> 
   <td> <p>Zeigt Stunden an, bei denen das Eingabedatum ein Datum im aktuellen Quartal ist, wobei Quartale wie folgt definiert sind:</p> 
    <ul> 
     <li>Erstes Quartal: 1. Januar - 30. März</li> 
     <li>Zweites Quartal: 1. April - 30. Juni</li> 
     <li>Drittes Quartal: 1. Juli - 30. September</li> 
     <li>Viertes Quartal: 1. Oktober - 31. Dezember</li> 
    </ul> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Nächstes Quartal</td> 
   <td>Zeigt Stunden an, bei denen das Eingabedatum ein Datum in dem Quartal ist, das auf das aktuelle Quartal folgt, in dem oben Quartale definiert sind.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Letztes Quartal</td> 
   <td> <p>Zeigt Stunden an, bei denen das Eingabedatum ein Datum in dem Quartal ist, das dem aktuellen Quartal vorausgeht, in dem oben Quartale definiert sind.</p> <p><b>NOTIZ</b></p>  Wenn Ihr Workfront-Administrator benutzerdefinierte Quartale für Ihr System aktiviert und definiert hat, werden die integrierten Filter für Quartale durch Ihre benutzerdefinierten Quartalsinformationen ersetzt. Weitere Informationen zur Aktivierung benutzerdefinierter Quartale finden Sie unter <a href="../../../administration-and-setup/set-up-workfront/configure-system-defaults/enable-custom-quarters-projects.md" class="MCXref xref">Benutzerdefinierte Quartale und Wochen aktivieren</a>.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Dieses Jahr</td> 
   <td>Zeigt Stunden an, in denen das Eingabedatum ein Datum im aktuellen Jahr ist, in dem das aktuelle Jahr am 1. Januar beginnt und am 31. Dezember endet.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Vergangenes Jahr</td> 
   <td>Zeigt Stunden an, bei denen das Eingabedatum ein Datum im letzten Jahr ist, wobei das vergangene Jahr 12 Monate vor dem aktuellen Datum beginnt.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Letztes Jahr</td> 
   <td> <p>Zeigt Stunden an, bei denen das Eingabedatum ein Datum im letzten Jahr ist, wobei das letzte Jahr am 1. Januar beginnt und am 31. Dezember des Jahres endet, das dem aktuellen Jahr vorausgeht.</p> <p>Hinweis: Es gibt keinen integrierten Zeitraum für das Geschäftsjahr. Sie können einen Bericht erstellen und die Informationen mithilfe eines benutzerdefinierten Modifikators für den Datumsbereich des Geschäftsjahres filtern, wie er in Ihrer Organisation definiert ist. Wenn Sie einen Zeitrahmen für ein Geschäftsjahr vor Ort auswählen möchten, sollten Sie eine Eingabeaufforderung anstelle eines Filters verwenden. </p> </td> 
  </tr> 
 </tbody> 
</table>
