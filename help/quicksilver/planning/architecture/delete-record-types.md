---
title: Datensatztypen löschen
description: Sie können Datensatztypen löschen, wenn sie nicht mehr relevant sind. Durch das Löschen von Datensatztypen werden auch alle mit den Datensatztypen verknüpften Informationen gelöscht, z. B. ihre Datensätze, Felder und Ansichten.
feature: Workfront Planning
role: User, Admin
author: Alina
recommendations: noDisplay, noCatalog
exl-id: 70fd3887-3871-45b5-9c21-f57da63662aa
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/v1IRcsFil5-ba26LoUX6IgD5gG-9h2344Tfs-qRvvPU'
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
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 2dc0cd1ea81b1a71afd5c065bfe7007188e68375
workflow-type: tm+mt
source-wordcount: '1124'
ht-degree: 2%
---
<!--keep the global record type reference in yellow till January 2026-->

# Löschen von Eintragstypen

<!--
<span class="preview">The highlighted information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>
-->

{{planning-important-intro}}

Sie können Datensatztypen löschen, wenn sie nicht mehr relevant sind.

Beim Löschen von Datensatztypen werden jedoch auch alle mit den Datensatztypen verknüpften Informationen gelöscht. Weitere Informationen finden Sie im Abschnitt [Überlegungen beim Löschen von Datensatztypen](#considerations-when-deleting-record-types) in diesem Artikel.

Informationen zu Datensatztypen finden Sie in der Übersicht über [Datensatztypen](/help/quicksilver/planning/architecture/overview-of-record-types.md).

<!-- last sentence might need to be deleted when we can recover or replace deleted record types-->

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
<li><p>Jedes Workfront- oder Workflow-Paket mit einem Planungspaket</p></li>
ODER
<li><p>Jedes Planungspaket, wenn es als eigenständiges Produkt gekauft wird</p></li></ul>

<p>So löschen Sie globale Datensatztypen:</p>
<ul><li><p>Beliebiges Workfront-Paket und Planning Plus-Paket</p></li>
ODER
<li><p>Beliebiger Workflow und ein Planning Prime- oder Ultimate-Paket</p></li>
ODER
<li>Jedes Planungspaket, wenn es als eigenständiges Produkt gekauft wird</li>
</ul>
   </td> 
  <tr> 
   <td role="rowheader"><p>Adobe Workfront-Lizenz</p></td> 
   <td><p>Workflow-Standard</p>
   </td> 
  </tr> 
</tr> 
   <td role="rowheader"><p>Adobe Planning-Lizenz</p></td> 
   <td><p>Planungsstandard</p>
   </td> 
  </tr>
<tr> 
   <td role="rowheader"><p>Konfiguration der Zugriffsebene</p></td> 
   <td> <p>Sie müssen der Zugriffsebene sowohl einen Workflow- als auch einen Planning-Lizenztyp hinzufügen, wenn Sie sowohl einen Workflow als auch ein Planning-Paket haben</p>   
</td> 
  </tr>
  <tr> 
   <td role="rowheader"><p>Objektberechtigungen</p></td> 
   <td>   <p>Verwalten von Berechtigungen für einen Arbeitsbereich</p>  
   <p>Systemadministratoren haben Berechtigungen für alle Arbeitsbereiche, einschließlich der nicht erstellten</p>  </td> 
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
  <tr> 
   <td role="rowheader"><p>Adobe Workfront license*</p></td> 
   <td><p> Standard</p>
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
   <td>   <p>Manage permissions to a workspace and record type</p>  
   <p>System Administrators have permissions to all workspaces, including the ones they did not create</p></td> 
  </tr> 
</tbody> 
</table> 
-->


## Überlegungen beim Löschen von Datensatztypen

<!--check this and ensure these are still true - some things might change with / after closed beta-->

* Sie können nur Datensatztypen aus Arbeitsbereichen löschen, für die Sie über Verwaltungsberechtigungen verfügen.
* Durch das Löschen von Datensatztypen werden die folgenden mit ihnen verknüpften Informationen entfernt:

  * Alle Datensätze dieses Typs.
  * Alle mit dem Datensatztyp verknüpften Felder.
  * Alle Ansichten (einschließlich Filtern, Gruppierungen und Sortierkriterien) des Datensatztyps.
* Der Datensatztyp wird aus allen Benutzern entfernt, die auf den Arbeitsbereich zugreifen.
* Gelöschte Datensatztypen oder deren Informationen können nicht wiederhergestellt werden.
* Es wird empfohlen, die Felder und die mit dem Datensatztyp verknüpften Datensätze, die Sie löschen möchten, in einem anderen Datensatztyp neu zu erstellen, bevor Sie sie löschen.

* Ein globaler Datensatztyp, der anderen Arbeitsbereichen hinzugefügt wurde, kann nicht gelöscht werden.

  Weitere Informationen finden Sie im Abschnitt [Löschen globaler Datensatztypen](#delete-global-record-types) in diesem Artikel.

## Löschen von Eintragstypen

{{step1-to-planning}}

1. Klicken Sie auf den Arbeitsbereich, dessen Datensatztypen Sie löschen möchten.

   ODER

   Erweitern Sie in einem Arbeitsbereich den nach unten zeigenden Pfeil rechts neben einem vorhandenen Arbeitsbereichsnamen, suchen Sie nach einem Arbeitsbereich und wählen Sie ihn aus, wenn er in der Liste angezeigt wird.

   >[!TIP]
   >
   >Sie können die folgende Tastaturkombination verwenden, um das globale Suchfeld von einer beliebigen Workfront-Planungsseite aus zu öffnen und nach Arbeitsbereichen zu suchen:
   >
   >* STRG+K für Windows
   >* ⌘+K für Mac

   Der Arbeitsbereich wird geöffnet und die Datensatztypen werden angezeigt.
1. Führen Sie einen der folgenden Schritte aus:

   * Zeigen Sie mit der Maus auf die Karte für den Datensatztyp und klicken Sie auf das Menü **Mehr** und dann auf **Löschen**.
   * Klicken Sie auf die Karte für den Datensatztyp, den Sie löschen möchten, und klicken Sie auf der Seite „Datensatztyp“ auf das Menü **Mehr** ![Weitere Menüs](assets/more-menu.png) rechts neben dem Namen des Datensatztyps. Klicken Sie dann auf **Löschen**.

     >[!TIP]
     >
     >Sie können einen globalen Datensatztyp nicht aus dem sekundären Arbeitsbereich löschen, in dem er von der Seite „Datensatztyp“ hinzugefügt wurde. Sie können sie nur aus der Karte „Datensatztyp“ im Arbeitsbereich löschen.

     ![Bestätigung für Datensatztyp dauerhaft löschen](assets/permanently-delete-record-type-confirmation.png)


1. Geben Sie **delete** in das Bestätigungsfeld ein und klicken Sie dann auf **Dauerhaft löschen**. Hierbei wird nicht zwischen Groß- und Kleinschreibung unterschieden.

   Der ausgewählte Datensatztyp wird zusammen mit den zugehörigen Feldern, zugehörigen Datensätzen und Ansichten gelöscht und kann nicht wiederhergestellt werden.

## Globale Datensatztypen löschen

Beim Löschen globaler Datensatztypen gibt es die folgenden Szenarien:

* Wenn ein als „global“ konfigurierter Datensatztyp noch nicht zu einem anderen Arbeitsbereich hinzugefügt wurde, können Sie ihn aus dem ursprünglichen Arbeitsbereich löschen.

* Wenn ein als globaler Datensatztyp konfigurierter Datensatztyp zu mindestens einem anderen Arbeitsbereich hinzugefügt wurde, können Sie ihn nicht aus dem ursprünglichen Arbeitsbereich löschen. Sie müssen zunächst den Typ des globalen Datensatzes aus den sekundären Arbeitsbereichen, in denen er hinzugefügt wurde, entfernen (indem Sie ihn löschen), und dann können Sie den Typ des globalen Datensatzes dauerhaft aus dem ursprünglichen Arbeitsbereich löschen.

### Löschen eines globalen Datensatztyps aus dem ursprünglichen Arbeitsbereich

Sie können einen Datensatztyp aus seinem ursprünglichen Arbeitsbereich löschen, wenn er nicht mehr relevant ist.

Alle Datensätze und Felder werden ebenfalls gelöscht und können nicht wiederhergestellt werden.

1. Zum globalen Datensatztyp in seinem ursprünglichen Arbeitsbereich gehen.

1. (Bedingt) Führen Sie einen der folgenden Schritte aus, je nachdem, ob der globale Datensatztyp zu sekundären Arbeitsbereichen hinzugefügt wurde:

   * Wenn der Datensatztyp nicht zu einem sekundären Arbeitsbereich hinzugefügt wurde, klicken Sie auf das Menü **Mehr** ![Mehr](assets/more-menu.png) auf der Karte des Datensatztyps oder rechts neben dem Namen des Datensatztyps auf seiner Seite. Klicken Sie dann auf **Löschen**.
   * Wenn der Datensatztyp mindestens einem anderen sekundären Arbeitsbereich hinzugefügt wurde, wechseln Sie zunächst zum sekundären Arbeitsbereich und löschen Sie den globalen Datensatz aus diesem Bereich.

     Weitere Informationen finden Sie im Abschnitt [Löschen eines globalen Datensatztyps aus einem sekundären Arbeitsbereich](#delete-a-global-record-type-from-a-secondary-workspace) in diesem Artikel.

1. (Bedingt) Löschen Sie den Datensatztyp weiter, wie im Abschnitt [Löschen von Datensatztypen](#delete-record-types-1) in diesem Artikel beschrieben.

   Folgendes geschieht:

   * Der globale Datensatztyp wird aus dem ursprünglichen Arbeitsbereich entfernt, und der Datensatztyp, seine Datensätze und Felder können nicht wiederhergestellt werden.
   * Alle globalen Datensätze aus den sekundären Arbeitsbereichen und ihre Datensätze werden ebenfalls aus diesem Arbeitsbereich entfernt.

### Löschen eines globalen Datensatztyps aus einem sekundären Arbeitsbereich

Sie können einen Datensatztyp löschen, den Sie aus einem anderen Arbeitsbereich hinzugefügt haben, falls er nicht mehr benötigt wird.

Beachten Sie Folgendes:

* Wenn Sie einen globalen Datensatztyp aus einem sekundären Arbeitsbereich löschen, bleibt der Datensatztyp im ursprünglichen Arbeitsbereich erhalten.

* Wenn Sie einen globalen Datensatztyp aus einem sekundären Arbeitsbereich löschen, werden auch die folgenden gelöscht:

  * Die aus dem sekundären Arbeitsbereich hinzugefügten Datensätze werden aus dem sekundären Arbeitsbereich und aus dem ursprünglichen Arbeitsbereich gelöscht und können nicht wiederhergestellt werden.

  <!--Coming later: * The fields added from the secondary workspace.-->

* Globale Datensatztypen, die aus ihren sekundären Arbeitsbereichen gelöscht wurden, können nicht wiederhergestellt werden.

* Der ursprüngliche Datensatztyp verbleibt sowohl im ursprünglichen Arbeitsbereich als auch in anderen Arbeitsbereichen, in denen er hinzugefügt wurde.

* Ansichten, die dem Datensatztyp im sekundären Arbeitsbereich hinzugefügt wurden, bleiben erhalten und sind in anderen Arbeitsbereichen sichtbar, wenn sie für Sie freigegeben sind.

So löschen Sie einen globalen Datensatztyp aus einem sekundären Arbeitsbereich:

1. Wechseln Sie zum Typ Globaler Datensatz im sekundären Arbeitsbereich.

1. (Optional) Klicken Sie auf das Menü **Mehr** ![Mehr](assets/more-menu.png) auf der Karte des Datensatztyps und dann auf **Löschen**.
1. (Bedingt) Geben Sie **delete** in das bereitgestellte Feld ein und klicken Sie dann auf **Dauerhaft löschen**.

   ![Bestätigungsfeld für sekundären globalen Datensatztyp löschen](assets/delete-secondary-global-record-type.png)

   Folgendes geschieht:

   * Der von einem globalen Datensatztyp erstellte Datensatztyp wird aus dem ausgewählten sekundären Arbeitsbereich entfernt.
   * Der ursprüngliche Datensatztyp mit den Feldern verbleibt im ursprünglichen Arbeitsbereich.
   * Der Datensatztyp verbleibt in allen anderen Arbeitsbereichen, in denen er hinzugefügt wurde.
   * Die Datensätze <!--and fields-->, die dem Datensatztyp aus dem sekundären Arbeitsbereich hinzugefügt wurden, werden gelöscht. Alle anderen Datensätze, die von zusätzlichen Arbeitsbereichen hinzugefügt wurden, in denen der globale Datensatztyp hinzugefügt wurde, bleiben in ihren jeweiligen Arbeitsbereichen und im ursprünglichen Arbeitsbereich erhalten.

     <!--Fields are preserved in the workspaces where they were added.-->


