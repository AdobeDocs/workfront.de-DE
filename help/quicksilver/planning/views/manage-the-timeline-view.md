---
title: Verwalten der Timeline-Ansicht
description: Aufrufen und Bearbeiten von Datensätzen in einer Zeitleisten -Ansicht auf der Datensatztypseite für Adobe Workfront Planning. In diesem Artikel wird beschrieben, wie Sie eine Zeitleiste erstellen und eine vorhandene anzeigen und bearbeiten oder löschen können. Anpassen der Zeitleiste mit Filtern, Gruppierungen und Einstellungen. Verwenden Sie die Aufschlüsselungsfunktion, um verbundene Datensätze anzuzeigen.
feature: Workfront Planning
role: User
author: Alina
recommendations: noDisplay, noCatalog
exl-id: f348af7f-5bb9-4d88-9bcb-3bef7e8892dd
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/LLfVzbK4pCfwB24Hbf9hx0m-xKMVwuDGBP1l-Kxy6Oo'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
subfeature_v2:
  - id: e147ce9d-7675-49bd-8a32-44f27d865560
    internal-label: Get started
  - id: eb361af2-3e4f-4a79-b5f3-7a344ac5794c
    internal-label: Workfront Planning
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 57c4c4bfe458a186975bed0ef048e4001ee54f83
workflow-type: tm+mt
source-wordcount: '5209'
ht-degree: 2%
---
# Verwalten der Timeline-Ansicht

<!--remove Production and Preview references at release-->

<span class="preview">Die hervorgehobenen Informationen auf dieser Seite beziehen sich auf Funktionen, die noch nicht allgemein verfügbar sind. Sie ist nur in der Vorschau -Umgebung für alle Kunden verfügbar. Nach der Veröffentlichung in der Vorschau sind dieselben Funktionen auch monatlich in der Produktionsumgebung für Kunden verfügbar, die schnelle Versionen aktiviert haben. </span>

<span class="preview">Informationen zu Schnellversionen finden Sie unter [Aktivieren oder Deaktivieren von Schnellversionen für Ihre Organisation](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>

{{planning-important-intro}}

In Adobe Workfront Planning können Sie beim Zugriff auf die Seite „Datensatztyp“ Datensätze in einer Zeitleisten-Ansicht anzeigen.

Weitere Informationen zu Datensatzansichten finden Sie unter [Verwalten von Datensatzansichten](/help/quicksilver/planning/views/manage-record-views.md).

## Zugriffsanforderungen

+++ Erweitern Sie , um die Zugriffsanforderungen für die Funktion in diesem Artikel anzuzeigen. 

<table style="table-layout:auto"> 
<col> 
</col> 
<col> 
</col> 
<tbody> 
    <tr> 
<tr> 
</tr>   
<tr> 
   <td role="rowheader"><p>Adobe Workfront-Paket</p></td> 
   <td> 
<ul> 
<li><p>Beliebige Workfront oder Workflows mit einem Planungspaket</p></li>
ODER
<li><p>Jedes Planungspaket, wenn es als eigenständiges Produkt gekauft wird</p></li></ul>
   </td> </tr>

<tr> 
   <td role="rowheader"><p>Adobe Workfront-Lizenz</p></td> 
   <td><p>Workflow Light oder höher</p>
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Adobe Planning-Lizenz</p></td> 
   <td><p> Planning Standard zum Erstellen und Löschen von Ansichten</p>
   <p>Planender oder höher zum Aktualisieren von Ansichtselementen</p>
   <p><b>NOTIZ</b><p>
   <p>Nicht alle Kunden verfügen über Lizenzen für Planning Contributor</p>
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Konfiguration der Zugriffsebene</p></td> 
   <td> <p>Sie müssen der Zugriffsebene sowohl einen Workflow- als auch einen Planning-Lizenztyp hinzufügen, wenn Sie sowohl einen Workflow als auch ein Planning-Paket haben</p>   
</td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Objektberechtigungen</p></td> 
   <td>   <p>Verwalten der Berechtigungen für eine Ansicht</p>  
   <p>Anzeigeberechtigungen für eine Ansicht, um die Anzeigeeinstellungen vorübergehend zu ändern oder zu duplizieren</p> </td> 
  </tr>

</tbody> 
</table>

Weitere Informationen zu Zugriffsanforderungen für Workfront finden Sie unter [Zugriffsanforderungen in der Dokumentation zu Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++ 

<!--
Old:
<table style="table-layout:auto"> 
<col> 
</col> 
<col> 
</col> 
<tbody> 
    <tr> 
<tr> 
<td> 
   <p> Products</p> </td> 
   <td> 
   <ul><li><p> Adobe Workfront</p></li> 
   <li><p> Adobe Workfront Planning<p></li></ul></td> 
  </tr>   
<tr> 
   <td role="rowheader"><p>Adobe Workfront plan*</p></td> 
   <td> 
<p>Any of the following Workfront plans:</p> 
<ul><li>Select</li> 
<li>Prime</li> 
<li>Ultimate</li></ul> 
<p>Workfront Planning is not available for legacy Workfront plans</p> 
   </td> 
<tr> 
   <td role="rowheader"><p>Adobe Workfront Planning package*</p></td> 
   <td> 
<p>Any </p> 
<p>For more information about what is included in each Workfront Planning plan, contact your Workfront account manager. </p> 
   </td> 
 <tr> 
   <td role="rowheader"><p>Adobe Workfront platform</p></td> 
   <td> 
<p>Your organization's instance of Workfront must be onboarded to the Adobe Unified Experience to be able to access Workfront Planning.</p> 
<p>For more information, see <a href="/help/quicksilver/workfront-basics/navigate-workfront/workfront-navigation/adobe-unified-experience.md">Adobe Unified Experience for Workfront</a>. </p> 
   </td> 
   </tr> 
  </tr> 
    <td role="rowheader"><p>Adobe Workfront license*</p></td> 
   <td><p> Standard to create and delete views</p>
   <p>Contributor or higher to update view elements</p>
   <p>Workfront Planning is not available for legacy Workfront licenses</p> 
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Access level configuration</p></td> 
   <td> <p>You must add both a Workflow and a Planning license type to the access level when you have both a Workflow and a Planning package</p>   
</td> 
  </tr> 
<tr> 
   <td role="rowheader"><p>Object permissions</p></td> 
   <td>   <p>Manage permissions to a view</p>  
   <p>View permissions to a view to temporarily change the view settings or to duplicate it</p> </td> 
  </tr> 
<tr>
   <td role="rowheader"><p>Layout template</p></td>
   <td> Users with a Light or Contributor license must be assigned a layout template that includes Planning.
   <p>Standard users and System Administrators have the Planning areas enabled by default.</p></div></li></ul>
</td>
  </tr>
</tbody> 
</table>
-->

## Verwalten einer Zeitleisten-Ansicht {#manage-a-timeline-view}

Beim Erstellen einer Zeitleisten -Ansicht werden alle Datensätze des ausgewählten Datensatztyps in einer chronologischen Zeitleiste angezeigt.

Beachten Sie Folgendes:

* Sie können eine Zeitleisten -Ansicht nur erstellen, wenn Sie mindestens zwei Datumsfelder mit einem Datensatztyp verknüpft haben. Wenn Sie ein oder kein Datumsfeld mit einem Datensatztyp verknüpft haben, ist die Option Zeitleisten-Ansicht abgeblendet.

  Beim Erstellen einer Zeitleisten-Ansicht können Sie aus den folgenden Datumsfeldern auswählen:

  * Datensatzdaten
  * Systemgenerierte Felder aufzeichnen: Erstellungsdatum, Datum der letzten Änderung
  * Daten aus verbundenen Datensatz- oder Objekttypen nachschlagen (nur wenn Sie beim Verbinden der Datensatz- oder Objekttypen einen Aggregator für sie hinzugefügt haben)
* Je nach den mit den Datensätzen verknüpften Daten werden in den folgenden Szenarien einige Datensätze möglicherweise nicht in der Zeitleisten -Ansicht angezeigt:

  * Wenn das Start- und Enddatum keine Werte aufweisen
  * Wenn das Start- oder Enddatum keinen Wert hat
  * Wenn das Startdatum nach dem Enddatum liegt

So verwalten Sie eine Zeitleisten -Ansicht:

1. Navigieren Sie zur Seite für den Datensatztyp, für den Sie die Zeitleiste anzeigen möchten.
1. Erstellen Sie eine Zeitleisten -Ansicht, wie im Artikel [Verwalten von Datensatzansichten](/help/quicksilver/planning/views/manage-record-views.md) beschrieben.

   Beispiel für eine ![Zeitleisten-Ansicht](assets/timeline-view-example.png)

   Die Datensätze, die mit dem ausgewählten Datensatztyp verknüpft sind, werden als Balken in einer Zeitleiste angezeigt und standardmäßig in chronologischer Reihenfolge ihres Startdatums sortiert.

   <span class="preview">Die ersten 1.000 Datensätze werden standardmäßig angezeigt. Beim Scrollen durch die Seite werden weiterhin zusätzliche Datensätze in 1.000-Batches angezeigt.</span>

   <span class="preview">Die Gesamtzahl der Datensätze wird links neben dem Feld „Schnellsuche“ in der oberen rechten Ecke der Tabelle angezeigt.</span>

   <!-- must check here to see if the timeline is not getting the same button at the bottom of the page that says "Load more" like the calendar view-->

   >[!TIP]
   >
   >    Die automatische Sortierung der Datensätze in der Zeitleiste ist in der kompakten Ansicht nicht sichtbar.

1. (Bedingt) Wenn Ihr Administrator benutzerdefinierte Quartale aktiviert hat und Workfront Probleme bei der Konfiguration der benutzerdefinierten Quartale erkennt, erhalten Sie möglicherweise eine Warnung, wenn Sie die Zeitleisten -Ansicht öffnen.

   Die folgenden Szenarien sind vorhanden:

   * Wenn zwischen den Daten der Quartale Lücken oder Überschneidungen festgestellt wurden, erhalten Sie möglicherweise eine Benachrichtigung, dass benutzerdefinierte Quartale jetzt eingerichtet werden können und möglicherweise bearbeitet werden müssen.

     ![Benachrichtigung über benutzerdefinierte Quartale fehlt oder Lücken zwischen Quartalen](assets/custom-quarter-notification-missing-or-gaps.png)

     >[!TIP]
     >
     >Diese Nachricht sollte sofort angezeigt werden, nachdem die Planung und die benutzerdefinierten Quartale Ihrer Organisation bereits vor dem Kauf aktiviert wurden. Überschneidungen und Lücken zwischen den Quartalen sind nach der Aktivierung von Workfront Planning für Ihr Unternehmen nicht zulässig.

   * Wenn Quartale nur teilweise eingerichtet wurden und im selben Jahr einige Monate fehlen, erhalten Sie möglicherweise eine Benachrichtigung, wenn Sie scrollen, um die fehlenden Quartale anzuzeigen, die für den Rest des Jahres mit den fehlenden Quartalen eingerichtet werden müssen.

   ![Fehlende ursprüngliche Nachricht für benutzerdefinierte Quartale in der Zeitleisten-Ansicht](assets/missing-custom-quarters-original-message-on-timeline-view.png)

   Die Warnmeldungen zu den benutzerdefinierten Quartalen werden einmal pro Benutzer angezeigt.

   >[!NOTE]
   >
   >Ohne das benutzerdefinierte Quartal ordnungsgemäß gespeichert zu haben, zeigt die Zeitleisten -Ansicht die klassischen Quartale an.
   >Nach der Einrichtung von benutzerdefinierten Quartalen im Bereich „Setup“ werden in der Ansicht „Timeline“ die benutzerdefinierten Quartale anstelle der klassischen Quartale angezeigt.
   >Weitere Informationen finden Sie unter [Benutzerdefinierte Quartale und Wochen aktivieren](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-custom-quarters-projects.md).

1. (Bedingt) Wenn Sie Workfront-Administrator sind, klicken Sie auf **Gehen Sie zum Setup**, um Ihre Quartale einzurichten. Wenn nicht, klicken Sie auf **OK** und bitten Sie Ihren Workfront-Administrator, die benutzerdefinierten Quartale einzurichten.

   >[!TIP]
   >
   >Die Schaltfläche Zum Setup gehen wird nur für Workfront-Admins angezeigt.

1. (Optional und bedingt) Wenn der Datensatzname abgeschnitten ist, bewegen Sie den Mauszeiger über eine Datensatzleiste, um den vollständigen Namen des Datensatzes und zusätzliche Informationen anzuzeigen. Informationen zum Einrichten des Abschneidens der Datensatzleiste in der Zeitleiste finden Sie im Abschnitt [Bearbeiten der Zeitleisten-Anzeigeeinstellungen](#edit-the-timeline-view-settings) in diesem Artikel.

1. Führen Sie einen der folgenden Schritte aus, um durch die Zeitleiste zu navigieren:

   * Klicken Sie auf das linke und rechte Symbol in der oberen linken Ecke oder verwenden Sie den horizontalen Bildlauf, um sich in der Zeitleiste vor- und rückwärts zu bewegen. Beim Aktualisieren der Seite wird der ausgewählte Zeitrahmen beibehalten.
   * Klicken Sie oben rechts auf **Heute**, um die Zeitleiste auf das heutige Datum zu zentrieren.
   * Select bietet eine der folgenden Optionen aus dem Dropdown-Menü „Zeitrahmen“, um die Zeitinkremente zu aktualisieren und die Ansicht zu aktualisieren:

     * **Jahr**: Zeigt Quartale und Monate mit Jahresangabe an.
     * **Quartal**: Zeigt Monate und Wochen mit Quartalsangabe an.
     * **Monat**: Zeigt Wochen und Tage an.

     In der Zeitleisten -Ansicht werden standardmäßig benutzerdefinierte Wochen entsprechend den klassischen Quartalen angezeigt. Wenn Ihr Workfront-Administrator benutzerdefinierte Quartale und Wochen im Bereich „Setup“ aktiviert, werden in der Zeitleisten-Ansicht die benutzerdefinierten Quartale und Wochen im Quartals- und Monatsmodus angezeigt.

     Weitere Informationen finden Sie unter [Benutzerdefinierte Quartale und Wochen aktivieren](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-custom-quarters-projects.md).



1. (Optional) Klicken Sie auf **Zur kompakten Ansicht wechseln**, um die Datensätze anzuzeigen, deren Daten sich nicht in derselben Zeile schneiden. <!--check to see if they updated the name of the setting here-->
1. (Bedingt) Wenn Sie den Modus in **Kompakt** geändert haben, klicken Sie auf **Zur Standard**-Ansicht wechseln, um Datensätze in separaten Zeilen anzuzeigen. Die Option **Standard** ist die Standardoption.  <!--check to see if they updated the name of the setting here-->

1. Gehen Sie folgendermaßen vor, um schnell Datensätze zu finden, die einem Keyword entsprechen:

   1. Klicken Sie auf das Symbol **Suchen** ![Suchsymbol](assets/search-icon.png) und geben Sie einen Suchbegriff ein, der mit einem beliebigen Feld eines Datensatzes verknüpft ist, der auf dem Bildschirm angezeigt wird.

      Die Anzahl der richtigen Übereinstimmungen wird neben dem Suchelement angezeigt, und der Datensatz mit der richtigen Übereinstimmung wird hervorgehoben.

      <span class="preview">Die Gesamtzahl der links neben dem Suchfeld angezeigten Datensätze wird durch die Anzahl der bei der Suche gefundenen Datensätze ersetzt. </span>

      ![Suchfeld- und Ergebnis-Zeitleisten-Ansicht](assets/search-box-and-results-timeline-view.png)

      Sie können jedes Wort oder jedes Sonderzeichen verwenden, das auf dem Bildschirm sichtbar ist.

      Sie können keine Keywords verwenden, die mit Feldern verknüpft sind, die in der Zeitleisten -Ansicht nicht angezeigt werden.

      >[!TIP]
      >
      ><span class="preview">Die Schnellsuche funktioniert für alle Datensätze, nicht nur für die, die derzeit auf der Seite angezeigt werden. Standardmäßig werden 1.000 Datensätze angezeigt. Klicken Sie auf **Mehr laden**, um weitere bei der Schnellsuche gefundene Datensätze anzuzeigen. </span>

   1. Drücken Sie die Eingabetaste auf der Tastatur, um zum nächsten gefundenen Feld zu wechseln.
   1. (Optional) Wenn mehr als eine Übereinstimmung vorliegt, klicken Sie auf die Pfeile nach oben und unten rechts neben dem Suchbegriff, um alle Übereinstimmungen in der Tabelle zu finden.
   1. Klicken Sie im Suchfeld auf das Symbol **x**, um den Suchbegriff zu löschen.

1. (Optional) Klicken Sie auf das Symbol **Vollbild** ![Vollbildsymbol öffnen](assets/open-full-screen-icon.png), um die Ansicht im Vollbildmodus zu öffnen, und dann auf das Symbol **Vollbildmodus beenden** ![Vollbildsymbol beenden](assets/exit-full-screen-icon.png) oder auf der Tastatur auf „Esc“, um den Vollbildmodus zu verlassen.

1. (Optional) Klicken Sie auf **Aufschlüsselung**, um verbundene Datensätze in der Zeitleiste anzuzeigen.

   Weitere Informationen finden Sie im Abschnitt [Verwenden der Aufschlüsselungsfunktion zum Anzeigen verbundener Datensätze in der Zeitleisten-Ansicht](#break-down-connected-records-in-the-timeline-view) in diesem Artikel.
1. Führen Sie einen der folgenden Schritte aus, um Datensätze in der Zeitleisten-Ansicht zu erstellen oder ihre Daten zu bearbeiten:

   * Doppelklicken Sie auf eine beliebige Stelle in der Zeitleiste, um einen Datensatz zu erstellen.

     Weitere Informationen finden Sie unter [Einträge erstellen](/help/quicksilver/planning/records/create-records.md).

   >[!TIP]
   >
   >Doppelklicken zum Erstellen von Datensätzen in der Zeitleiste ist innerhalb einer Gruppierung nicht möglich.

   * Klicken Sie auf den linken oder rechten Rand einer Datensatzleiste und ziehen Sie sie dann per Drag-and-Drop an eine neue Position. Wenn Sie die Größe der Balken der Datensätze ändern, werden das Start- oder Enddatum sofort aktualisiert.

   * Ziehen Sie Datensätze per Drag-and-Drop, um ihre Position und ihr Datum in der Zeitleiste zu aktualisieren. Durch Verschieben der Datensatzbalken wird das Start- und Enddatum sofort aktualisiert.

     Weitere Informationen finden Sie unter [Datensätze bearbeiten](/help/quicksilver/planning/records/edit-records.md).

   >[!TIP]
   >
   >Das Ändern der Größe und das Ziehen und Ablegen von Datensätzen ist in der Zeitleiste für die in Aufschlüsselungen angezeigten Workfront- und Adobe Experience Manager-Objekttypen nicht möglich.

1. Aktualisieren Sie die folgenden Ansichtselemente wie in den folgenden Unterabschnitten beschrieben:
   * [Filter](#add-filters)
   * [Gruppierung](#add-grouping)
   * [Einstellungen](#edit-the-timeline-view-settings)
     <!--* [Sort](#add-sort) not yet in timeline; also check the anchor and make sure it's correct-->

### Filter hinzufügen

Mithilfe von Filtern können Sie die Informationsmenge reduzieren, die auf dem Bildschirm angezeigt wird.

Beachten Sie beim Arbeiten mit Filtern in der Zeitleisten -Ansicht Folgendes:

<!-- this list is almost identical to the one for the table view - update both-->

* Die Filter, die Sie für eine Zeitleisten -Ansicht erstellen, funktionieren unabhängig von den Filtern in jeder anderen Ansicht, die auf denselben Datensatztyp angewendet wird.

* Die Filter sind für die ausgewählte Ansicht eindeutig. Auf zwei Zeitleisten-Ansichten desselben Datensatztyps können unterschiedliche Filter angewendet werden.

* Zwei Benutzer, die dieselbe Zeitleisten -Ansicht betrachten, sehen denselben Filter, der derzeit angewendet wird.

* Die Filter, die Sie für eine Zeitleisten -Ansicht erstellen, können nicht benannt werden.

* Das Entfernen von Filtern entfernt sie von allen, die auf denselben Datensatztyp zugreifen wie Sie und die dieselbe Ansicht anzeigen wie Sie.

* Sie können nach verbundenen Datensatzfeldern oder Suchfeldern filtern.
* Sie können nach Suchfeldern filtern, die mehrere Werte anzeigen.
* <span class>Sie können nach den Datensatztypen in der Zeitleisten-Ansicht oder nach allen verbundenen Datensatztypen filtern, die Teil der Aufschlüsselungsstruktur in der Ansicht sind. </span>

So fügen Sie einen Filter zu einer Zeitleisten -Ansicht hinzu:

1. Erstellen Sie eine Zeitleisten-Ansicht für eine Seite vom Typ Datensatz, wie im Artikel [Verwalten von Datensatzansichten](/help/quicksilver/planning/views/manage-record-views.md) beschrieben.
1. Zeigen Sie eine Zeitleisten -Ansicht an und klicken Sie dann links oben in der Tabelle auf **Filter**.
1. <span class>(Bedingt)Wenn Sie der Zeitleisten-Ansicht eine Aufschlüsselungsstruktur hinzugefügt haben, erweitern Sie den Datensatztyp in der ersten Dropdown-Liste im Filterfeld. Dies ist der Datensatztyp, dessen Zeitleisten-Ansicht Sie anzeigen. </span>
1. Klicken Sie auf **Bedingung hinzufügen** und fügen Sie die folgenden Informationen hinzu:

   * **Select ein Feld**, um nach einem Feld zu suchen und es aus der Liste auszuwählen.

   * **Select hat eine Option** (oder einen Filtermodifikator), um zu definieren, welche Art von Bedingung das Feld erfüllen muss.

     In der folgenden Tabelle werden die verfügbaren Modifikatoren für jeden Feldtyp angezeigt.

     <table>
        <thead>
        <tr>
            <th><b>Feldtyp</b></th>
            <th><b>Modifikatoren</b></th>
        </tr>
        </thead>
        <tbody>
        <tr>
            <td>Einzeilig, Absatz, Formel </td>
            <td><p>Enthält</p>
            <p>Enthält nicht</p>
            <p>Ist</p>
            <p>Ist nicht</p>
            <p>Ist leer</p>
            <p>Ist nicht leer</p></td>
        </tr>
        <tr><td>Einzelauswahl</td>
            <td><p>Ist</p>
            <p>Ist nicht</p>
            <p>Ist ein beliebiges von</p>
            <p>Ist keines von</p>
            <p>Ist leer</p>
            <p>Ist nicht leer</p></td>
        </tr>
        <tr>
            <td>Mehrfachauswahl, Personen</td>
            <td><p>Ist ein beliebiges von</p>
            <p>Hat alle von</p>
            <p>Ist genau</p>
            <p><p>Ist keines von</p>
            <p>Ist leer</p>
            <p>Ist nicht leer</p></td>
        </tr>
        <tr>
            <td>Zahl, Prozentsatz, Währung</td>
            <td><p>=</p>
            <p>≠</p>
            <p> &lt; </p>
            <p>&gt;</p>
            <p>≤</p>
            <p>≥</p>
            <p>Ist leer</p>
            <p>Ist nicht leer</p></td>
        </tr>
        <tr>
            <td>Datum</td>
            <td><p>Ist</p>
            <p>Ist nicht</p>
            <p>Ist nach</p>
            <p>Ist vor</p>
            <p>Ist zwischen</p><p>Ist nicht zwischen</p>
            <p>Ist leer</p><p>Ist nicht leer</p></td>
        </tr>

     <tr>
            <td>Kontrollkästchen</td>
            <td><p>Ist</p>
        </tr>
        </tbody>
        </table>

   * Select : Ein Wert für das ausgewählte Feld.

   ![Tabellenansicht der Filter-Benutzeroberfläche](assets/filter-ui-table-view.png)

   Es gibt keine Begrenzung dafür, wie viele Filterbedingungen Sie hinzufügen können.

1. (Optional) Klicken Sie auf **Bedingung hinzufügen**, um eine weitere Filteroption hinzuzufügen, und wiederholen Sie die obigen Schritte. Die Anzahl der angewendeten Filter wird links neben dem Symbol **Filter** angezeigt.
1. Klicken Sie links auf die folgenden Operatoren, um anzugeben, wie die Filterbedingungen verbunden werden und angewendet werden sollen:

   * **AND**: Alle angegebenen Bedingungen müssen erfüllt sein.
   * **ODER**: Eine der angegebenen Bedingungen muss erfüllt sein.
     Dies ist die Standardoption.

1. (Optional) Fügen Sie zusätzliche Filtergruppierungen hinzu und verbinden Sie sie mit den Operatoren **AND** oder **OR**.

   Die Liste der Datensätze wird automatisch anhand Ihrer Filterkriterien gefiltert.  <!--at this time, you can't name and save the filter - but will this change?!-->
   <!-- asked on the task for the simple filters whether there is a limitation for how many statements a filter can have?!-->

1. (Optional) Klicken Sie auf das Symbol **x**, um eine Filterbedingung zu entfernen.
1. (Optional und bedingt) Wenn Sie eine Aufschlüsselungsstruktur zu Ihrer Zeitleisten -Ansicht hinzugefügt haben, erweitern Sie den Datensatztyp im folgenden Dropdown-Menü und wiederholen Sie die obigen Schritte, um einen Filter für einen in der Aufschlüsselung enthaltenen Datensatztyp hinzuzufügen.

   Wiederholen Sie dies für jeden Datensatztyp in der Aufschlüsselung.

   ![Mehrstufiger Filter mit Aufschlüsselung für die Zeitleisten-Ansicht](assets/multi-tiered-filters-with-breakdown-for-timeline-view.png)

   Sie können nur in der Zeitleisten -Ansicht nach Aufschlüsselungs-Datensatztypen filtern.
1. (Optional) Klicken Sie auf **Filter** oder eine andere Stelle auf der Seite, um das Feld „Filter“ zu schließen. <!--right now you cannot "clear all" for filters, but this might come later-->


### Gruppierung hinzufügen

<!-- groupings are almost identical between this view and table  but they display a little differently, so I kept the steps for both; update in both places if they make changes to groupings-->

Beim Anwenden einer Gruppierung auf eine Ansicht können Sie Datensätze anhand ähnlicher Informationen gruppieren.

Beachten Sie beim Arbeiten mit Gruppierungen in der Zeitleisten -Ansicht Folgendes:

* Sie können Gruppierungen sowohl in der Tabellen- als auch in der Zeitleisten-Ansicht anwenden. Die Gruppierungen der Tabellenansicht sind unabhängig von denen in der Zeitleisten -Ansicht desselben Datensatztyps.
* Sie können in einer Ansicht drei Gruppierungsebenen anwenden. Die Datensätze werden in der Reihenfolge der ausgewählten Gruppierungen gruppiert.
&lt;!—!—* Bei Verwendung der API können Sie bis zu 4 Gruppierungsebenen anwenden. —Diese wird vorerst überprüft—>
* Die Gruppierungen sind für die ausgewählte Ansicht eindeutig. Auf zwei Tabellenansichten desselben Datensatztyps können unterschiedliche Gruppierungen angewendet werden. Zwei Benutzende, die dieselbe Tabellenansicht betrachten, sehen dieselbe Gruppierung, die derzeit angewendet wird.
* Die von Ihnen erstellten Gruppierungen können nicht für eine Tabellenansicht benannt werden.
* Das Entfernen von Gruppierungen entfernt sie von allen Benutzern, die auf denselben Datensatztyp zugreifen wie Sie und die dieselbe Ansicht anzeigen wie Sie.
* Sie können die unter einer Gruppierung aufgelisteten Datensätze bearbeiten.
* Sie können nach verbundenen Datensatzfeldern oder Suchfeldern gruppieren.
* Wenn Sie nach Suchfeldern mit mehreren Werten (die nicht von einem Aggregator zusammengefasst wurden) gruppieren, werden die Datensätze nach jeder eindeutigen Kombination von Feldwerten gruppiert.
* Sie können auf ein Feld verweisen, das bis zu vier Ebenen vom aktuellen Datensatztyp entfernt ist. Wenn Sie z. B. eine Gruppierung für einen Aktivitätsdatensatztyp erstellen und die Aktivität mit dem Produktdatensatztyp verbunden ist, der mit dem Kampagnendatensatztyp verbunden ist, der mit einem Workfront-Projekt verbunden ist, können Sie den Projektstatus in der Gruppierung referenzieren, die Sie für den Aktivitätsdatensatztyp erstellen.
* Gruppierungen werden in der alphabetischen Reihenfolge ihrer Werte aufgeführt.
<!--checking into this: * You can apply up to 4 levels of grouping when using the API. -->
<!-- checking also into this: * You cannot group by a Paragraph-type field.-->

So fügen Sie eine Gruppierung in der Zeitleisten -Ansicht hinzu:

1. Erstellen Sie eine Zeitleisten-Ansicht für einen Datensatztyp, wie im Artikel [Verwalten von Datensatzansichten](/help/quicksilver/planning/views/manage-record-views.md) beschrieben.
1. Klicken Sie oben rechts in der Zeitleisten-Ansicht auf **Gruppierung**.

   ![Zeitleisten-Ansicht der Gruppierungsbenutzeroberfläche mit verknüpften Feldern](assets/grouping-ui-timeline-view-with-linked-fields.png)

1. Klicken Sie auf eines der vorgeschlagenen Felder, oder klicken Sie auf **Anderes Feld auswählen**, suchen Sie nach einem anderen Feld und klicken Sie dann auf das Feld, wenn es in der Liste angezeigt wird.

   Die Gruppierung wird automatisch auf die Zeitleiste angewendet und die Datensätze werden im Gruppierungsfeld angezeigt.
1. (Optional) Klicken Sie auf **Bedingung hinzufügen**, um bis zu drei Felder zur Gruppierung hinzuzufügen.
1. (Optional und bedingt) Wählen Sie je nach Feldtyp, nach dem Sie gruppieren möchten, eine der folgenden Sortieroptionen, um die Gruppierungen entweder in auf- oder absteigender Reihenfolge zu sortieren:

   * **A -> Z** oder **Z -> A** für Select-Felder, Textfelder, Absatzfelder, verbundene Datensätze oder Objekte, Personenfelder
   * **0 -> 9** oder **9 -> 0** für Zahlen-, Währungs- oder Prozentfelder.
   * **früheste -> neueste** oder **neueste -> früheste** für Datumsfelder

   Die Gruppierungen in der Zeitleisten -Ansicht werden entsprechend sortiert. Die Datensätze innerhalb der Gruppierungen werden in der Reihenfolge ihres **Startdatums** sortiert, was die Standardsortierung ist.

1. (Optional) Wiederholen Sie die obigen Schritte, um bis zu 3 Gruppierungen hinzuzufügen.

   Die Anzahl der für die Gruppierung ausgewählten Felder wird neben dem Gruppierungssymbol angezeigt.

   ![Angewendete Gruppierung in der Timeline-Ansicht](assets/grouping-applied-in-timeline-view.png)

1. Ziehen Sie die Gruppierungen im Feld **Datensätze gruppieren nach** in die richtige Reihenfolge.

1. Wählen Sie im Bereich **Layout** des Felds **Datensätze gruppieren nach** eine der folgenden Optionen aus:

   * **Gestapelt**: Gruppierungen werden ohne eingefrorene linke Spalte angezeigt und entsprechen der Breite der Timelines ihrer Elemente.

     ![Gestapelte Gruppierung in der Zeitleisten-Ansicht](assets/stacked-grouping-in-timeline-view.png)
   * **Swimlane**: Gruppierungen werden mit einem eingefrorenen linken Bereich angezeigt, der die gruppierten Elemente auflistet und die Gruppierungen entsprechen der Breite der Zeitleisten-Ansicht.

     ![Gruppierung „Verantwortlicher“ in der Zeitleisten-Ansicht](assets/swimlane-grouping-in-timeline-view.png)

   Gruppierungen werden sofort angewendet.

   <!--
    <div class="preview">
    *** Not sure which one will be released: 
    500 records display by default. There might be more records that belong to the groupings visible on the screen that are not uploaded. Continue to scroll to upload all records. 

    OR

    500 records display by default. There might be more records that belong to the groupings visible on the screen that are not uploaded. Click **Load more** to load all records. 
    </div>
    -->
1. (Optional) Klicken Sie auf das Symbol **Gruppierung** ![Gruppierungssymbol](assets/grouping-icon.png) in der Symbolleiste, um das Feld **Datensätze gruppieren nach** zu öffnen. Klicken Sie dann auf **Alle erweitern**, um alle Gruppierungen zu erweitern, oder auf **Alle reduzieren**, um alle Gruppierungen zu reduzieren und nur die benötigten Gruppierungen manuell auszublenden.
1. (Optional und bedingt) Ziehen Sie die Trennlinie für das linke Bedienfeld per Drag-and-Drop in die Anzeige des Navigationsbereichs, um ihre Breite anzupassen. Die Breite des Bedienfelds jedes Benutzers wird sitzungsübergreifend gespeichert, mit einer Standardbreite für Erstbenutzer.
1. (Optional) Bewegen Sie bei langen Gruppierungsnamen den Mauszeiger über die Zeile einer Gruppierung, um den vollständigen Namen der Gruppierung in einer QuickInfo anzuzeigen.

1. (Optional) Klicken Sie innerhalb des Felds **Datensätze gruppieren nach** auf das Symbol **x** rechts neben einem Feld, das für die Gruppierung ausgewählt wurde, um die Gruppierung zu entfernen

   ODER

   Klicken Sie auf **Alle löschen**, um alle Felder zu entfernen.

1. Klicken Sie auf eine Stelle außerhalb des Felds **Datensätze gruppieren nach**, um es zu schließen.
1. (Optional) Ziehen Sie Elemente per Drag-and-Drop in die Zeitleisten -Ansicht, um ihre Daten anzupassen.

   >[!TIP]
   >
   >Wenn Sie Datensätze von einer Gruppierung in eine andere ziehen, aktualisieren die in der Gruppierung ausgewählten Felder automatisch die Werte der verschobenen Datensätze.
1. (Optional) Klicken Sie auf **Einstellungen** und dann auf **Farbe**, um die Gruppierungen zu farbcodieren. Weitere Informationen finden Sie im Abschnitt [Einstellungen für die Zeitleisten-Ansicht bearbeiten](#edit-the-timeline-view-settings) in diesem Artikel.

1. <span class="preview">(Optional) Nehmen Sie eine Gruppierung in der Zeitleisten-Ansicht und legen Sie sie an einer anderen Position ab, entweder aus der **Bahn** oder aus der **Gestapelten** Anordnung.</span>

   <span class="preview">Hiermit wird die Gruppierungsreihenfolge geändert und die Sortierung der Gruppierung in **Benutzerdefiniert** geändert. Weitere Informationen finden Sie im Abschnitt [Sortierung hinzufügen](#add-sort) in diesem Artikel.</span>

### Sortierung hinzufügen

In der Zeitleisten -Ansicht können Sie Datensätze und Gruppierungen sortieren.

Beachten Sie beim Arbeiten mit der Datensatzsortierung in der Zeitleisten -Ansicht Folgendes:

* Sie können die Sortierung sowohl in der Tabellen- als auch in der Zeitleisten-Ansicht anwenden. Die Sortierung der Tabellenansicht ist unabhängig von der in der Zeitleisten-Ansicht desselben Datensatztyps.
* Sie können 10 Sortierbedingungen für Datensätze und so viele Sortierbedingungen anwenden, wie Sie Gruppierungen in der Zeitleisten -Ansicht haben (Sie können bis zu 3 Gruppierungsbedingungen in der Zeitleisten -Ansicht haben).

* Die Sortierungen sind für die ausgewählte Ansicht eindeutig. Auf zwei Zeitleisten-Ansichten desselben Datensatztyps können unterschiedliche Sortierungen angewendet werden. Zwei Benutzer, die dieselbe Zeitleisten -Ansicht betrachten, sehen dieselbe Sortierung, die derzeit angewendet wird.
* Die von Ihnen für eine Zeitleisten-Ansicht erstellte Sortierung kann nicht benannt werden.
* Durch das Entfernen der Sortierung wird die Sortierung für alle entfernt, die auf denselben Datensatztyp zugreifen wie Sie und die dieselbe Ansicht anzeigen wie Sie.

* Sie können nach verbundenen Datensatzfeldern oder Suchfeldern sortieren.

So fügen Sie eine Sortierung in der Zeitleisten -Ansicht hinzu:

1. Erstellen Sie eine Zeitleisten-Ansicht für einen Datensatztyp, wie im Artikel [Verwalten von Datensatzansichten](/help/quicksilver/planning/views/manage-record-views.md) beschrieben.
1. Klicken Sie in der Symbolleiste der Ansicht auf **Sortieren**.

   Der Sortierkasten wird geöffnet.

   ![In Zeitleiste nach Gruppierungssortierung sortieren](assets/sort-in-timeline.png)
1. Wählen Sie aus dem Dropdown-Menü **Datensätze sortieren**, klicken Sie dann entweder auf ein Feld, das in der Liste **Mit einem vorgeschlagenen Feld beginnen** aufgeführt ist, oder klicken Sie auf **Anderes Feld auswählen**, suchen Sie dann nach dem Feld und klicken Sie darauf, wenn es in der Liste angezeigt wird.
1. Select : Die Richtung, in der die Datensatzsortierung angewendet werden soll (alphabetisch, untergeordnet rückwärts usw.).

   Die Sortierung eines Textfelds kann beispielsweise A -> Z oder Z -> A lauten.

   >[!TIP]
   >
   ><span class="preview">Wenn die Zeitleisten-Ansicht Gruppierungen enthält und Sie die Gruppierungsreihenfolge manuell neu angeordnet haben, wird die Sortierrichtung als **Benutzerdefiniert** angezeigt. </span>

   Die Richtung, in der eine Sortierung angewendet wird, hängt vom Format des ausgewählten Felds ab.
1. (Optional) Klicken Sie auf **Bedingung hinzufügen**, um bis zu 10 Bedingungen hinzuzufügen.
1. (Optional) Klicken Sie auf **Alle löschen**, um alle Bedingungen zu entfernen.
1. Wählen Sie aus dem Dropdown-Menü in der oberen linken Ecke des Sortierfeldes **Gruppierungen sortieren**.

   >[!TIP]
   >
   >Wenn auf die Zeitleisten-Ansicht keine Gruppierungen angewendet werden, ist die Option **Gruppierungen sortieren** nicht verfügbar.
1. (Optional) Select gibt die Richtung an, in der die Gruppierungssortierung angewendet werden soll (alphabetisch, untergeordnet rückwärts usw.). Die Richtung, in der eine Sortierung angewendet wird, hängt vom Format des ausgewählten Felds ab.
1. (Bedingt) Klicken Sie auf **Alle zurücksetzen**, um die Sortierrichtung zurückzusetzen, wenn Sie sie von der Standardeinstellung aus geändert haben.
1. Um die Sortierreihenfolge der Felder neu anzuordnen, klicken Sie in der Symbolleiste auf **Gruppierung** und ordnen Sie die Gruppierungen neu an. Die Sortierfeldreihenfolge ändert sich ebenfalls.
1. (Optional) Um die Gruppierungssortierung zu entfernen, entfernen Sie die Gruppierungen aus der Zeitleisten -Ansicht.

   Die Sortierung wird sofort angewendet.
1. Klicken Sie auf eine beliebige Stelle auf der Seite, um den Sortierkasten zu schließen.

### Einstellungen für die Zeitleisten-Ansicht bearbeiten {#edit-the-timeline-view-settings}

Aktualisieren Sie die Einstellungen für die Zeitleisten-Ansicht, um anzugeben, welche Informationen wie im Abschnitt „Zeitleiste“ der Ansicht angezeigt werden sollen.

1. Erstellen Sie eine Zeitleisten-Ansicht für einen Datensatztyp, wie im Artikel [Verwalten von Datensatzansichten](/help/quicksilver/planning/views/manage-record-views.md) beschrieben.
1. Klicken Sie auf **Einstellungen**.
1. Klicken Sie im linken Bedienfeld auf **Datum und Uhrzeit** und wählen Sie dann ein **Startdatum** und ein **Enddatum** aus, die auf der Zeitleiste angezeigt werden sollen. Sie können das standardmäßige Start- und Enddatum oder ein beliebiges verfügbares Datumsfeld auswählen.

   Die Balken, die die Datensätze darstellen, beginnen an dem Datum, das Sie als Startdatum angeben, und enden an dem Datum, das dem Enddatum entspricht.

   >[!NOTE]
   >
   >* Datensätze, die keine Werte für das Start- oder Enddatum haben oder deren Startdatum nach dem Enddatum liegt, werden nicht in der Zeitleisten -Ansicht angezeigt.
   >
   >* Wenn Sie zusätzliche Datensätze mithilfe der Option Aufschlüsselung anzeigen, sind das Start- und Enddatum die Daten des Hauptdatensatzes. Start- und Enddatum für die verbundenen Datensätze in diesem Bereich können nicht ausgewählt werden.

1. (Bedingt und optional) Wenn Sie Workfront-Administrator sind, klicken Sie im Feld **Benutzerdefinierte Quartale verwenden** auf **Wechseln Sie zu Setup**, um den Bereich „Setup“ aufzurufen und benutzerdefinierte Quartale einzurichten. Nach der Einrichtung benutzerdefinierter Quartale können Sie diese in der Ansicht „Zeitleiste“ anstelle der klassischen Quartale anzeigen. Wenn Sie kein Workfront-Administrator sind, können Sie von einem Administrator anfordern, dass die benutzerdefinierten Quartale für Ihr Unternehmen aktiviert werden.

   Weitere Informationen finden Sie unter [Benutzerdefinierte Quartale und Wochen aktivieren](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-custom-quarters-projects.md).

   ![Warnungen für benutzerdefinierte Quartale in den Zeitleisten-Anzeigeeinstellungen verwenden](assets/use-custom-quarters-warning-inside-timelive-view-settings.png)

   >[!TIP]
   >
   >Die Schaltfläche Zum Setup gehen wird nur für Workfront-Admins angezeigt.

1. Klicken Sie im linken Bedienfeld auf **Balkenstil**, um anzugeben, welche Informationen in den Datensatzbalken angezeigt werden sollen.

   Mit der Option Aufschlüsselung in der Standardansicht können Sie den Balkenstil des Hauptdatensatzes sowie der verbundenen Datensätze definieren.

   Das primäre Feld (oder der Titel) des Datensatzes, wie in der Tabellenansicht des Datensatzes definiert, ist standardmäßig ausgewählt.
   <!--adjust this when the primary field is released??-->

1. (Optional und bedingt) Wenn Sie Datensätzen Miniaturen hinzugefügt haben, wählen Sie die Option **Miniatur**, um das Bild anzuzeigen, das den Datensätzen in der Datensatzleiste zugeordnet ist.

   >[!NOTE]
   >
   >    Sie müssen zunächst Miniaturen in der Tabellenansicht hinzufügen, bevor Sie sie in der Zeitleisten -Ansicht anzeigen können. Weitere Informationen finden Sie unter [Hinzufügen einer Miniaturansicht zu einem Datensatz](/help/quicksilver/planning/records/add-thumbnails-to-records.md).

1. Klicken Sie auf **Feld hinzufügen**, klicken Sie dann in das Feld **Suchfelder** und klicken Sie auf das Feld, das Sie hinzufügen möchten.

   >[!TIP]
   >
   >   * Sie müssen die Felder erstellen, bevor Sie sie den Datensatzleisten hinzufügen können.
   > 
   >   * Es muss mindestens ein Feld ausgewählt sein. **Name** ist standardmäßig ausgewählt.
   >
   >   * Sie können bis zu 5 Felder hinzufügen.

   Eine Vorschau davon, wie die Balken in der Zeitleiste aussehen werden, wird auf der rechten Seite angezeigt.

   ![Zeitleisteneinstellungen des Bedienfelds „Datensatzdetails“ mit Vorschau](assets/record-details-panel-timeline-settings-with-preview.png)

1. (Optional und bedingt) Wenn die Zeitleiste im Standardmodus angezeigt wird, wählen Sie die Einstellung **Balkendetails abschneiden**. Wenn diese Option aktiviert ist, werden die Informationen in den Datensatzleisten abgeschnitten und nur dann vollständig angezeigt, wenn Sie den Mauszeiger über die Balken bewegen. Diese Einstellung ist standardmäßig deaktiviert und die Datensatzinformationen werden vollständig auf den Balken angezeigt.

   ![Einstellung für „Abschneiden“ aktiviert im hervorgehobenen Feld „Zeitleisten-Einstellungen“](assets/truncate-setting-enabled-on-timeline-settings-highlighted.png)

   >[!TIP]
   >
   >Die Einstellung Balkendetails abschneiden ist nicht verfügbar, wenn die Zeitleisten -Ansicht im kompakten Modus angezeigt wird.
   >

1. Klicken Sie im linken Bereich auf **Farbe**, um die Farben der Datensätze und Gruppierungen in der Zeitleiste anzupassen.

   ![Zeitleisten-Ansicht der Farbregisterkarte](assets/color-tab-timeline-view.png)

   Sie können die Farbe des Hauptdatensatzes sowie der verbundenen Datensätze definieren, wenn Sie die Option Aufschlüsselung in der Standardansicht verwenden.

1. (Bedingt und optional) Wenn Sie der Zeitleisten -Ansicht eine Gruppierung hinzugefügt haben, wählen Sie im Abschnitt **Gruppierungsfarbe festlegen** eine der folgenden Optionen, um eine Farbe für die Gruppierung festzulegen:

   * **Standard (grau)**: Für die Gruppierungen ist „grau“ festgelegt. Dies ist der Standardwert.
   * **Feldwerte**: Die Farbe der Gruppierungen entspricht der Farbe des Felds, nach dem Sie gruppieren.

   >[!NOTE]
   >
   >* Sie können die Farbe nur Feldern mit farbcodierten Optionen zuordnen. Sie können beispielsweise die Farbe mit Statusfeldern oder Feldern mit Optionen abgleichen, die mit Farben verknüpft sind.
   >    
   >* Sie können die Farbe mit verbundenen Datensätzen abgleichen, jedoch nicht mit ihren Suchfeldern.


   Wenn Sie nach Feldern ohne farbcodierte Optionen gruppieren, bleibt die Gruppierungsfarbe grau.

   >[!TIP]
   >
   >Wenn Sie in der Zeitleisten -Ansicht keine Gruppierungen hinzugefügt haben, wird dieser Abschnitt nicht angezeigt.

1. Wählen Sie im Abschnitt **Datensatzfarbe festlegen** eine der folgenden Optionen, um eine Farbe für die Datensätze festzulegen:

   * **Datensatztyp**: Die Farbe der Datensätze entspricht der Farbe des ausgewählten Datensatztyps. Dies ist die Standardoption.
   * **Feldwerte**: Die Farbe der Datensätze entspricht der Farbe eines von Ihnen angegebenen Felds. Fahren Sie mit Schritt 10 fort. <!--ensure this stays accurate-->
   * **Datensatz**: Die Farbe entspricht den Farben der Datensätze.
   * **Gruppierung**: Die Farbe der Datensätze entspricht der Farbe, die Sie für die Gruppierungen angegeben haben. Diese Option ist abgeblendet, wenn auf die Zeitleisten -Ansicht keine Gruppierungen angewendet wurden.

1. (Bedingt) Wenn Sie **Feldwerte** für die Datensatzfarben ausgewählt haben, wählen Sie ein Feld aus dem Dropdown-Menü **Datensatzfarbe an** anpassen .

   ![Dropdown-Menü für die Feldauswahl in der Zeitleisten-Ansicht](assets/field-selector-drop-down-menu-timeline-view.png)

   Nur Felder mit farbcodierten Optionen werden im Dropdown-Menü angezeigt.

   Beispielsweise können Felder mit Mehrfachauswahl oder Einzelauswahl farbcodierte Optionen haben.

   Wenn Sie kein Feld mit farbcodierten Optionen für den ausgewählten Datensatztyp haben, ist diese Option abgeblendet.

1. (Optional) Wenn Sie die Option **Aufschlüsselung** verwenden, wiederholen Sie die Schritte ab Schritt 4 für jeden in der Zeitleiste angezeigten verbundenen Datensatz.

1. <span class="preview">Klicken Sie auf **Feiertage und Ereignisse**. Wenn Ihr Workfront-Administrator Ihrem System Feiertags- und Ereigniskalender hinzugefügt hat, wählen Sie aus, welche Kalender Sie in Ihrer Zeitleiste sehen möchten.</span>

1. <span class="preview">Wählen Sie aus den folgenden Optionen:</span>

   * <span class="preview">Benutzerdefinierte Select-Ereignisse **&#x200B;**&#x200B;zur Anzeige von Ereignissen</span>
   * <span class="preview">Select einen Kalender unter **Feiertage**, um die Feiertage dieses Landes anzuzeigen</span>

   <span class="preview">Standardmäßig sind beide Optionen ausgewählt, falls verfügbar.</span>

1. <span class="preview">(Bedingt und optional) Wenn Sie Systemadministrator sind, klicken Sie auf eine der folgenden Optionen, um den Bereich „Setup“ aufzurufen und Ereignisse oder Ferienkalender einzurichten:</span>

   * <span class="preview">**Ereigniskalender bearbeiten**</span>
   * <span class="preview">**Ferienkalender bearbeiten**</span>

   Weitere Informationen finden Sie unter [Benutzerdefinierte Quartale für Adobe Workfront Planning konfigurieren](/help/quicksilver/planning/architecture/configure-dates-and-events-for-planning.md).

1. Klicken Sie auf **Speichern**.

   Die Datensätze werden in der Zeitleisten -Ansicht mit den von Ihnen ausgewählten Spezifikationen angezeigt.

### Aufschlüsseln verbundener Datensätze in der Zeitleisten-Ansicht

Mithilfe der Aufschlüsselungsfunktion können Sie verbundene Datensätze in der Zeitleisten -Ansicht eines Datensatzes anzeigen. Wenn Sie Einträge nach ihren Verbindungen aufschlüsseln, können Sie die Timelines anderer verbundener Einträge anzeigen und verstehen, wie sich diese auf die Leistung und die Fristen Ihrer Einträge auswirken können.

#### Überlegungen zur Verwendung der Aufschlüsselungsfunktion

Beachten Sie Folgendes, wenn Sie die Timeline der Datensätze nach ihren verbundenen Datensatztypen aufschlüsseln:

* Sie können verbundene Datensätze oder Objekte unter den Datensätzen des ausgewählten Datensatztyps in der Zeitleisten -Ansicht anzeigen.
* Verbundene Datensätze können nur in der Zeitleisten -Ansicht angezeigt werden, wenn die Datensätze im Standardmodus angezeigt werden. Die Aufschlüsselungsoption kann im Komprimierungsmodus der Zeitleisten -Ansicht nicht verwendet werden.
* Mithilfe der Aufschlüsselungsfunktion können Sie Folgendes in der Zeitleisten -Ansicht anzeigen:
  * Mit dem ausgewählten Datensatztyp verknüpfte Workfront-Planungsdatensätze
  * Workfront- oder Experience Manager-Objekttypen, die mit dem ausgewählten Datensatztyp verbunden sind.
  * Workfront Planning-Datensätze oder -Objekte aus anderen Programmen, die mit Datensätzen verbunden sind, die mit dem ausgewählten Datensatztyp verbunden sind.

    Sie können beispielsweise Kampagnen mit Portfolios verbinden. Darüber hinaus können Sie einen anderen Datensatztyp, nämlich Produkte, mit Projekten sowie mit Kampagnen verbinden. Wenn Sie die Ansicht Kampagnen-Zeitleiste erstellen, können Sie die Kampagnen nach Portfolios, Produkten und Projekten aufschlüsseln.

* Sie können keine Objekttypen anzeigen, die nur mit Workfront-Objekten in Workfront verbunden sind, aber nicht mit einem Workfront Planning-Datensatztyp. Sie können nur Objekt- oder Datensatztypen anzeigen, die in Workfront Planning verbunden sind.

  Beispielsweise sind Aufgaben mit Projekten in Workfront verbunden. Mit der Aufschlüsselungsfunktion können Sie Projekte anzeigen, die mit Kampagnen in Planning verbunden sind, aber keine Aufgaben, die mit Projekten in Workfront verbunden sind.

  Wenn Sie sowohl Portfolios als auch Projekte in der Zeitleistenansicht eines Workfront Planning-Datensatztyps anzeigen möchten, müssen sowohl die Portfolios als auch die Projekte mit dem Planning-Datensatz oder mit einem Datensatz verbunden sein, der mit dem Planning-Datensatz verknüpft ist, dessen Zeitleistenansicht Sie verwalten.
* Es können keine Adobe GenStudio-Marken angezeigt werden, die mit Planning-Datensatztypen verbunden sind.
Weitere Informationen finden Sie unter [Verbinden von Datensatztypen](/help/quicksilver/planning/architecture/connect-record-types.md).
* Sie können nur Datensatztypen anzeigen, die mit mindestens zwei Datumsfeldern verknüpft sind.
* Die Datumsfelder für die Datensatztypen, die in der Zeitleisten -Ansicht angezeigt werden sollen, müssen in der Tabellenansicht des ausgewählten Datensatztyps als Nachschlagefelder sichtbar sein.
* Das Start- und Enddatum der Datensatztypen, die in der Zeitleisten -Ansicht angezeigt werden sollen, müssen in chronologischer Reihenfolge angegeben werden. Wenn beispielsweise ein Datensatz das Startdatum 31. Januar und das Enddatum 1. Januar hat, wird er nicht in der Zeitleisten -Ansicht angezeigt. Weitere Informationen finden Sie im Abschnitt [Verwalten einer Zeitleisten-Ansicht](#manage-a-timeline-view) in diesem Artikel.
* Es gibt eine Begrenzung von fünf Datensatztypen, die Sie in die Aufschlüsselung eines Datensatzes einbeziehen können.

#### Aufschlüsseln verbundener Datensätze

1. Erstellen Sie eine Zeitleisten-Ansicht für einen Datensatztyp, wie im Artikel [Verwalten von Datensatzansichten](/help/quicksilver/planning/views/manage-record-views.md) beschrieben.
1. Klicken Sie in den Modi **Standard** oder **Kompakt** oben rechts in der Zeitleisten-Ansicht auf **Aufschlüsselung**.
1. Erweitern Sie das Feld **Select a linked record type** und wählen Sie einen verbundenen Datensatztyp aus. <!--add a new screen shot - submitted a bug to remove the "the"-->

   ![Aufschlüsselungsauswahl und Schaltfläche in der Zeitleisten-Ansicht](assets/breakdown-picker-and-button-on-timeline.png)

   >[!TIP]
   >
   >    Wenn Sie keine verbundenen Datensätze haben oder die verbundenen Datensätze nicht über mindestens zwei Datumsfelder verfügen, ist das Feld **Select a Verknüpfter Datensatztyp** nicht verfügbar.

1. Wählen Sie ein **Startdatum** und ein **Enddatumsfeld** aus.

   >[!TIP]
   >
   >    Das Start- und Enddatum müssen sequenziell sein. Wenn das Enddatum vor dem Startdatum liegt, werden in der Zeitleiste keine Datensätze angezeigt.

   Ein nach rechts zeigender Pfeil wird auf der Leiste des ausgewählten Datensatzes in der Zeitleiste angezeigt, wenn sie mit anderen Datensätzen verbunden sind.
1. Klicken Sie auf den nach rechts zeigenden Pfeil, um einen Datensatztyp zu erweitern und seine Verbindungen anzuzeigen. <!--update screen shot at production-->

   ![Kampagnen, aufgeschlüsselt nach Programmen in der Ansicht „Zeitleiste“](assets/campaigns-broken-down-by-programs-in-timeline-highlighted.png)

   >[!IMPORTANT]
   >
   >    Wenn Sie mehrere verbundene Datensätze in der Aufschlüsselung anzeigen, sind sie nicht in hierarchischer Reihenfolge.
   >
   >Wenn Sie beispielsweise die Zeitleiste der Kampagnen anzeigen und der Aufschlüsselung Produkte und dann Programme hinzufügen, sind Programme nicht unbedingt zuerst mit den Produkten verbunden.
   >
   >Sowohl Produkte als auch Programme müssen mit den Kampagnen verbunden sein, damit sie als Optionen für die Aufschlüsselungsoption angezeigt werden. Sie können sie der Aufschlüsselung in beliebiger Reihenfolge hinzufügen.

1. (Bedingt) Wenn Sie die Zeitleiste im kompakten Modus anzeigen, klicken Sie auf **Ansicht wechseln**. Die Aufschlüsselung ist im Modus **Kompakt** nicht sichtbar.

   >[!TIP]
   >
   >Select **Nicht mehr anzeigen** in der **Zur Standardansicht wechseln?** vor dem Wechseln der Ansicht.
   >
   >Diese Einstellung wird nur für den aktuellen Browser gespeichert. Wenn Sie Browser oder Computer wechseln, müssen Sie diese Einstellung erneut auswählen.
   >
   >Sie können nicht in den Komprimierungsmodus zurückkehren, nachdem Sie die Ansicht auf „Standard“ umgeschaltet und verbundene Datensätze in der Ansicht angezeigt haben.
1. (Optional) Wiederholen Sie die obigen Schritte, um weitere verbundene Datensätze hinzuzufügen.



