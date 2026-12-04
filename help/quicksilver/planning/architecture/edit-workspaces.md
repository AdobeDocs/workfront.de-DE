---
title: Arbeitsbereiche bearbeiten
description: Sie können die Informationen eines vorhandenen Arbeitsbereichs bearbeiten, z. B. umbenennen.
feature: Workfront Planning
role: User, Admin
author: Alina
recommendations: noDisplay, noCatalog
exl-id: 374b6d9c-69a9-4a73-8708-51c14a78c7c9
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/krlFOQ-FeaEJt6oJgGp6FuE-6OaOxeW7sz48WmmuRbE'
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
source-git-commit: 578d30796b90bde9123847cc231e1a7948de4d52
workflow-type: tm+mt
source-wordcount: '952'
ht-degree: 3%
---
# Bearbeiten von Arbeitsbereichen


<span class="preview">Die Informationen auf dieser Seite beziehen sich auf Funktionen, die noch nicht allgemein verfügbar sind. Sie ist nur in der Vorschau -Umgebung für alle Kunden verfügbar. Nach der Veröffentlichung in der Vorschau sind dieselben Funktionen auch monatlich in der Produktionsumgebung für Kunden verfügbar, die schnelle Versionen aktiviert haben. </span>

<span class="preview">Informationen zu Schnellversionen finden Sie unter [Aktivieren oder Deaktivieren von Schnellversionen für Ihre Organisation](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>



{{planning-important-intro}}

In Adobe Workfront Planning sind Arbeitsbereiche zentrale Orte, an denen Teams ihre Arbeit planen.

Ein Arbeitsbereich ist eine Sammlung von Datensatztypen, die von einem Team verwendet werden und den Arbeitszyklus des Teams darstellen. Sie können Arbeitsbereiche in Adobe Workfront Planning vollständig anpassen.

Informationen zum Erstellen von Arbeitsbereichen finden Sie unter [Erstellen von Arbeitsbereichen](/help/quicksilver/planning/architecture/create-workspaces.md).

Alle Änderungen, die Sie an einem Arbeitsbereich vornehmen, sind für alle sichtbar, die zumindest über Anzeigeberechtigungen für den Arbeitsbereich verfügen.

Sie können einen Arbeitsbereich wie folgt bearbeiten:

* Manuell.

  In diesem Artikel wird beschrieben, wie Sie einen Arbeitsbereich manuell bearbeiten können.

* Verwenden der KI-gestützten Planungs-Designer. Diese Funktion ist derzeit nur in einem eingeschränkten Beta-Programm verfügbar.

  Weitere Informationen finden Sie unter [Erste Schritte mit der Adobe Workfront Planning Designer](/help/quicksilver/planning/general/planning-ai-designer.md).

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
   </td> 
  <tr> 
   <td role="rowheader"><p>Adobe Workfront-Lizenz</p></td> 
   <td><p>Workflow-Standard</p>
   </td> 
  </tr> 
<tr> 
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
   <td>  <p>Manage permissions to the workspace </p>   </td> 
  </tr> 
</tbody> 
</table>
-->

## Bearbeiten eines Arbeitsbereichs

{{step1-to-planning}}

1. (Bedingt) Wenn Sie Workfront-Administrator sind, klicken Sie auf eine der folgenden Optionen:

   * **Arbeitsbereiche, an denen ich mitarbeite**, um auf von Ihnen erstellte Arbeitsbereiche zuzugreifen
   * **Alle Arbeitsbereiche**, um auf für Sie freigegebene Arbeitsbereiche oder von Ihnen erstellte Arbeitsbereiche zuzugreifen

   >[!NOTE]
   >
   >Die Arbeitsbereiche auf der Registerkarte **Beispiel-Arbeitsbereiche** können nicht bearbeitet werden. Es wird empfohlen, das Vorlagenpaket für mehrere Arbeitsbereiche zu verwenden, um Arbeitsbereiche zu erstellen, die denen auf der Registerkarte Beispielarbeitsbereich ähneln, und Ihre eigenen zu bearbeiten. Weitere Informationen finden Sie unter [Erstellen von Arbeitsbereichen](/help/quicksilver/planning/architecture/create-workspaces.md).
1. (Optional) Klicken Sie auf **Alle anzeigen**, um zusätzliche Arbeitsbereiche anzuzeigen. Der Link **Alle anzeigen** wird nur angezeigt, wenn mehr als zwei Zeilen Arbeitsbereichskarten vorhanden sind.
1. (Optional) Klicken Sie auf K **Weniger anzeigen**, um die Anzahl der Arbeitsbereiche zu begrenzen, die auf dem Bildschirm angezeigt werden.
1. <span class="preview">(Optional und bedingt) Bewegen Sie auf der Registerkarte **Arbeitsbereiche, die ich verwende**, den Mauszeiger über eine Arbeitsbereichskarte, klicken Sie auf das Menü **Mehr** und dann auf **Pin**.</span>

   <span class="preview">Der Arbeitsbereich ist oben auf der Registerkarte angeheftet. Alle anderen Arbeitsbereiche werden nach den fixierten Arbeitsbereichen in alphabetischer Reihenfolge angezeigt.</span>

1. <span class="preview">(Optional und bedingt) Klicken Sie auf das Symbol **Anheften** ![](assets/pin-icon.png) in einem angehefteten Arbeitsbereich oder auf das Menü **Mehr** und dann auf **Loslösen**, um einen Arbeitsbereich aus dem Bereich Angeheftete Arbeitsbereiche oben auf der Registerkarte zu entfernen.</span>

1. Führen Sie einen der folgenden Schritte aus, um einen Arbeitsbereich zu bearbeiten:

   * Bewegen Sie den Mauszeiger über die Arbeitsbereichskarte und klicken Sie dann auf das Menü **Mehr** ![Mehr Menü](assets/more-menu.png) in der oberen rechten Ecke der Karte
     ODER
   * Klicken Sie auf das **Suchsymbol** ![Suchsymbol](assets/search-icon.png) in der oberen rechten Ecke der Seite „Arbeitsbereiche“, um nach einem Arbeitsbereich anhand des Namens zu suchen, und klicken Sie auf eine Arbeitsbereichskarte, um den Arbeitsbereich zu öffnen. Klicken Sie dann auf das Menü **Mehr** ![Weitere Menüs](assets/more-menu.png) rechts neben dem Arbeitsbereichsnamen.

   >[!TIP]
   >
   >Sie können die folgende Tastaturkombination verwenden, um das globale Suchfeld von einer beliebigen Workfront-Planungsseite aus zu öffnen und nach Arbeitsbereichen zu suchen:
   >
   >* STRG+K für Windows
   >* ⌘+K für Mac
   >
   >![Globales Suchfeld](assets/global-search-box.png)

1. Klicken Sie auf **Bearbeiten**.

   Das Feld **Arbeitsbereich bearbeiten** wird angezeigt.

   ![Feld „Arbeitsbereich bearbeiten“](assets/edit-workspace-box.png)

1. Aktualisieren Sie die folgenden Informationen im Feld **Arbeitsbereich bearbeiten**:

   * Fügen Sie einen Namen für den Arbeitsbereich hinzu. <!--did they add a label for this field?-->
   * **Beschreibung**: Fügen Sie Informationen über den Arbeitsbereich hinzu.
   * Select : Ein Symbol, das mit dem Arbeitsbereich verknüpft werden soll.

1. Klicken Sie auf **Speichern**, um das Feld „Arbeitsbereich bearbeiten“ zu schließen und Ihre Änderungen anzuwenden.

1. (Optional) Führen Sie einen der folgenden Schritte aus, um einen neuen Arbeitsbereich hinzuzufügen:

   * Klicken Sie unten im Arbeitsbereich auf **Abschnitt hinzufügen**.
   * Bewegen Sie den Mauszeiger über den Namen eines Abschnitts und klicken Sie auf das Menü **Mehr** ![Mehr Menü](assets/more-menu.png) und klicken Sie dann auf **Abschnitt hinzufügen über** oder **Abschnitt hinzufügen unter**.

1. (Optional) Führen Sie einen der folgenden Schritte aus, um die Position eines Abschnitts zu ändern:

   * Bewegen Sie den Mauszeiger über den Namen eines Abschnitts und klicken Sie auf das **grab**-Symbol ![grab-Symbol](assets/grab-icon.png). Ziehen Sie ihn dann per Drag-and-Drop an die rechte Stelle.
   * Bewegen Sie den Mauszeiger über den Namen eines Abschnitts und klicken Sie auf das Menü **Mehr** ![Mehr Menü](assets/more-menu.png) und dann auf **Nach oben** oder **Nach unten**. Der Abschnitt wird innerhalb des Arbeitsbereichs nach oben oder unten verschoben.

1. (Optional) Gehen Sie wie folgt vor, um einen Workspace-Abschnitt zu löschen:

   1. Bewegen Sie den Mauszeiger über den Namen eines Abschnitts und klicken Sie dann auf das Menü **Mehr** ![Mehr Menü](assets/more-menu.png) und dann auf **Löschen**. <!--add screen shot when UI is final?-->
   1. Select erstellt einen neuen Abschnitt, in den alle Datensatztypen verschoben werden sollen, und klickt dann auf **Löschen**. <!--check the button name; logged a bug to change it to "Delete" from "Delete section".-->

      Alle Datensatztypen werden in den Auswahlabschnitt verschoben, und der Abschnitt wird gelöscht.

1. (Optional) Klicken Sie auf **Datensatztyp hinzufügen**, um Datensatztypen zum Arbeitsbereich hinzuzufügen.

   Weitere Informationen finden Sie unter [Erstellen von Eintragstypen](/help/quicksilver/planning/architecture/create-record-types.md).

1. (Optional) Bewegen Sie den Mauszeiger über eine Karte vom Typ Datensatz, klicken Sie auf das Menü **Mehr** ![Mehr Menü](assets/more-menu.png) in der oberen rechten Ecke und dann auf **Bearbeiten**, um das Erscheinungsbild eines Datensatztyps zu ändern.

   Weitere Informationen finden Sie unter [Datensatztypen bearbeiten](/help/quicksilver/planning/architecture/edit-record-types.md).

1. (Optional) Bewegen Sie den Mauszeiger über eine Karte vom Typ Datensatz, klicken Sie auf das Menü **Mehr** ![Mehr Menü](assets/more-menu.png) in der oberen rechten Ecke und klicken Sie dann auf **Löschen**, um einen Datensatztyp zu löschen.

   Weitere Informationen finden Sie unter [Datensatztypen löschen](/help/quicksilver/planning/architecture/delete-record-types.md).

1. (Optional) Klicken Sie auf eine Karte vom Typ Datensatz, um sie per Drag-and-Drop an eine neue Position zu ziehen. Sie können Datensatztypen per Drag-and-Drop von einem Workspace-Abschnitt in einen anderen ziehen.

   ![Datensatztypen per Drag-and-Drop in einen Arbeitsbereich ziehen](assets/drag-and-drop-record-types-in-a-workspace.png)

1. (Optional) Klicken Sie oben rechts im Arbeitsbereich auf **Freigeben**, um den Arbeitsbereich für andere freizugeben.

   Weitere Informationen finden Sie unter [Freigeben von Arbeitsbereichen](/help/quicksilver/planning/access/share-workspaces.md).
