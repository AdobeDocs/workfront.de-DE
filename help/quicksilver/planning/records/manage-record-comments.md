---
title: Verwalten von Datensatzkommentaren
description: Sie können an Adobe Workfront Planning-Datensätzen zusammenarbeiten, indem Sie Kommentare oder Antworten im rechten Bedienfeld eines Datensatzes hinzufügen. Sie können auch andere Änderungen am Datensatz anzeigen, die vom System in diesem Bereich aufgezeichnet wurden.
feature: Workfront Planning
role: User
author: Alina
recommendations: noDisplay, noCatalog
exl-id: 215883a4-e882-438e-9c21-954c0b1d741b
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/uUnIDCZ1-906MSz5B8La-9cu0k4pabUarBuUE9t8zhw'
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
source-git-commit: 273457594a82375d699e8cfccf5e2db8b788b66e
workflow-type: tm+mt
source-wordcount: '1080'
ht-degree: 1%
---
# Verwalten von Kommentaren zu Einträgen


<span class="preview">Die hervorgehobenen Informationen auf dieser Seite beziehen sich auf Funktionen, die noch nicht allgemein verfügbar sind. Sie ist nur in der Vorschau -Umgebung für alle Kunden verfügbar. Nach der Veröffentlichung in der Vorschau sind dieselben Funktionen auch monatlich in der Produktionsumgebung für Kunden verfügbar, die schnelle Versionen aktiviert haben. </span>

<span class="preview">Informationen zu Schnellversionen finden Sie unter [Aktivieren oder Deaktivieren von Schnellversionen für Ihre Organisation](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>


{{planning-important-intro}}

Sie können an Adobe Workfront Planning-Datensätzen zusammenarbeiten, indem Sie Kommentare oder Antworten im rechten Bedienfeld eines Datensatzes hinzufügen. Sie können auch andere Änderungen am Datensatz anzeigen, die vom System in diesem Bereich aufgezeichnet wurden.

Im rechten Bereich eines Datensatzes werden die folgenden Abschnitte angezeigt:

* **Kommentare**: Zeigt Kommentare und Antworten an, die Benutzende zu Datensätzen hinzufügen.
* **Verlauf**: Zeigt vom System aufgezeichnete Änderungen an, die Benutzer an den Datensatzfeldern vornehmen. Weitere Informationen finden Sie im Abschnitt [Versionsgeschichte - Übersicht](/help/quicksilver/planning/records/history-section-overview.md).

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
<p>Beliebige Workfront oder Workflows mit einem Planungspaket</p> 
ODER
<p>Jedes Planungspaket, wenn es als eigenständiges Produkt gekauft wird</p>

</td> 
  <tr> 
   <td role="rowheader"><p>Adobe Workfront-Lizenz</p></td> 
   <td><p>Workflow Light oder höher</p>
   </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Planungsgenehmigung</p></td> 
   <td><p>Planender oder höher</p>

<p><b>NOTIZ</b></p>
   <p> Nicht alle Kunden verfügen über die Lizenz für Planning Contributor</p>
   </td> 
  </tr>
  <tr> 
   <td role="rowheader"><p>Konfiguration der Zugriffsebene</p></td> 
   <td> <p>Sie müssen der Zugriffsebene sowohl einen Workflow- als auch einen Planning-Lizenztyp hinzufügen, wenn Sie sowohl einen Workflow als auch ein Planning-Paket haben</p>   
</td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Objektberechtigungen</p></td> 
   <td>   <p>Anzeigen oder Erweitern von Berechtigungen für einen Arbeitsbereich, einen Datensatztyp und einen Datensatz</p>  
   <p>Systemadministratoren haben Berechtigungen für alle Arbeitsbereiche, einschließlich der nicht erstellten</p> </td> 
  </tr> 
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
   <td><p> Contributor or higher license</p>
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
   <td>   <p>View or higher permissions to a workspace and record type</a> </p>  
   <p>System Administrators have permissions to all workspaces, including the ones they did not create</p> </td> 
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

## Überlegungen zum Kommentieren eines Datensatzes

* In Workfront Planning können Sie im Abschnitt „Kommentare“ eines Datensatzes Kommentare und Antworten zu Datensätzen hinzufügen.

* Kommentare, die verknüpften Datensätzen hinzugefügt wurden, werden nicht in den Datensätzen angezeigt, mit denen Sie verknüpfen. Wenn Sie beispielsweise einen Workfront Planning-Produktdatensatz kommentieren, der mit einem Kampagnendatensatz verknüpft ist, wird der Kommentar nur für den Produktdatensatz in Workfront Planning angezeigt und nicht für den Kampagnendatensatz, von dem aus Sie ihn verknüpfen.

* Sie können Workfront Planning-Datensätzen, die als Ergebnis einer Verbindung zwischen einem Datensatz und einem Objekt aus einer anderen Anwendung erstellt wurden, Kommentare hinzufügen.

  Sie können beispielsweise den Projekt-Workfront-Planungsdatensatz kommentieren, nachdem Sie Workfront-Projekte mit Workfront-Planungsdatensätzen verbunden haben. Weitere Informationen finden Sie unter [Datensätze verbinden](/help/quicksilver/planning/records/connect-records.md).

* Kommentare, die in anderen Programmen zu verknüpften Objekten hinzugefügt wurden, werden in Workfront Planning nicht angezeigt und Kommentare, die in Workfront Planning zu verknüpften Objekten hinzugefügt wurden, werden in anderen Programmen nicht angezeigt.

  So werden beispielsweise Kommentare, die Projekten in Workfront hinzugefügt wurden, nicht im selben Projekt angezeigt, das mit einer Kampagne in Workfront Planning verknüpft ist, und Kommentare, die zum Projekt-Workfront Planning-Datensatz hinzugefügt wurden, werden in Workfront nicht angezeigt.

* Sie können Benutzer oder Teams taggen, um ihre Aufmerksamkeit auf ein Update zu lenken. Sowohl einzeln getaggte Benutzer als auch Benutzer der getaggten Teams erhalten eine In-App-Benachrichtigung und eine E-Mail zu Ihrem Update.

* Sie können eine Aktualisierung zu Datensätzen hinzufügen und den Änderungsverlauf aus den folgenden Bereichen von Workfront Planning überprüfen:

  * Auf der Seite mit den Datensatzdetails .
  * Aus einer Ansicht im Feld Datensatzdetails .

### Verwalten von Kommentaren zu Datensätzen

{{step1-to-planning}}

1. Klicken Sie auf die Karte eines Arbeitsbereichs.

   Der Arbeitsbereich wird geöffnet, und die Datensatztypen werden auf Karten angezeigt.

1. Klicken Sie auf eine Karte vom Typ Datensatz.
Die Seite „Datensatztyp“ wird geöffnet und alle Datensätze dieses Typs werden angezeigt.

1. Wählen Sie eine Tabellenansicht aus dem Dropdown-Menü **Ansicht** aus.
1. Klicken Sie auf den Namen eines Datensatzes in der Tabellenansicht.

   Die Seite **Details** des Datensatzes wird geöffnet. Der Bereich Kommentare wird standardmäßig im rechten Bedienfeld geöffnet.

1. (Bedingt) Wenn der rechte Bereich nicht standardmäßig geöffnet wird, klicken Sie auf das Symbol **Kommentare anzeigen** ![Kommentare anzeigen](assets/show-comments-icon.png) in der oberen rechten Ecke, um den Abschnitt Kommentare zu öffnen.

1. Beginnen Sie mit der Eingabe eines Kommentars in das Feld **Neuer Kommentar**.

   ![Leeres Kommentarfeld für Eintrag](assets/empty-comment-box-on-record.png)

   >[!TIP]
   >
   >Wenn Sie den Abschnitt Kommentare verlassen, bevor Sie mit dem Eingeben und Senden eines Kommentars fertig sind, befindet sich der Kommentar auf der Seite im Entwurfsmodus, auch wenn Sie sich ab- und wieder anmelden. <!--this is no longer possible for records: Any images that are added to the comment are also saved in the draft. Drafts are saved for 7 days after which they are discarded and cannot be recovered. Drafted comments are only visible to the user entering them.-->

1. (Optional) Um eine Änderung rückgängig zu machen oder wiederherzustellen, verwenden Sie die folgenden Tastenkombinationen:
   * STRG + Z (⌘+z für Mac), um eine Änderung rückgängig zu machen
   * STRG + Y (⌘+Y für Mac), um eine Änderung wiederherzustellen
1. Fügen Sie **@** hinzu, gefolgt vom Namen eines Benutzers oder Teams, um sie in der Aktualisierung zu taggen. Weitere Informationen finden Sie im Abschnitt [Überlegungen zum Kommentieren eines Datensatzes](#considerations-about-commenting-on-a-record) in diesem Artikel.

1. (Optional) Verwenden Sie die Optionen in der Rich-Text-Symbolleiste, um Ihren Text zu formatieren, Emojis oder Links zu Ihrer Aktualisierung hinzuzufügen, um Ihren Inhalt zu verbessern.

   >[!TIP]
   >
   >Sie können keine Bilder zu einem Datensatzkommentar hinzufügen.

1. Fügen Sie dem Datensatz weitere Kommentare hinzu.

   Weitere Informationen zum Aktualisieren von Objekten, einschließlich Workfront-Planungsdatensätzen, finden Sie unter [Arbeit aktualisieren](/help/quicksilver/workfront-basics/updating-work-items-and-viewing-updates/update-work.md).

1. Klicken Sie auf **Senden**, um den Kommentar aufzuzeichnen.

   Die Benutzer, die Sie in Ihrer Nachricht getaggt haben, erhalten Benachrichtigungen, dass eine neue Nachricht vorhanden ist.

   Jeder, der über Anzeigeberechtigungen für den Datensatztyp verfügt, kann einen **neuen Kommentar** in der Tabellenansicht für den Datensatz sehen, dem Sie den Kommentar hinzugefügt haben.

   ![Symbol für neuen Kommentar in Tabellenansicht](assets/new-comment-icon-in-table-view-highlighted.png)


1. <span class="preview">(Optional) Um Kommentare zu organisieren, klicken Sie auf das Symbol **Mehr** ![Mehr Menüsymbol](assets/more-menu.png) rechts neben dem Kommentar und dann auf eine der folgenden Aktionen:</span>

   * <span class="preview">**Anheften**: Angeheftete Threads werden oben im Kommentarbereich angezeigt. Nur der ursprüngliche Kommentar in einem Thread kann angeheftet werden.</span>
   * <span class="preview">**Auflösen**: Aufgelöste Kommentare werden im Bereich „Kommentare“ ausgeblendet. Kommentare, die als „Aufgelöst“ gekennzeichnet sind, können nicht bearbeitet, gelöscht, geliked oder angeheftet werden.</span>
   * <span class="preview">**Auflösung aufheben**: Dies ist nur verfügbar, wenn Sie zuvor einen Kommentar aufgelöst haben.</span>
   * <span class="preview">**Thread entfernen**: Dies ist nur verfügbar, wenn zuvor ein Thread angeheftet wurde.</span>

1. <span class="preview">(Optional und bedingt) Wenn Sie Kommentare als aufgelöst markiert haben, aber der Meinung sind, dass mehr Interaktion damit verbunden sein muss, klicken Sie auf das Symbol **Filter** in der oberen rechten Ecke des Bereichs **Kommentare** und heben Sie die Auswahl der Einstellung **Aufgelöste Kommentare ausblenden** auf.</span>

   <span class="preview">Weitere Informationen finden Sie unter [Arbeit aktualisieren](/help/quicksilver/workfront-basics/updating-work-items-and-viewing-updates/update-work.md).</span>


1. (Optional) Klicken Sie oben rechts im Kommentar auf das Symbol **Mehr** ![Menü hinzufügen](assets/more-menu.png) und dann auf **Löschen**, um den Kommentar zu löschen.
1. (Optional) Klicken Sie auf das Symbol **Kommentare ausblenden** ![Symbol zum Ausblenden von Kommentaren](assets/hide-comments-icon.png), um das rechte Bedienfeld zu schließen.

<!--
      >[!TIP]
      >
      >If another user submits a comment to the same item you are updating, there is a red line with a "New" indicator to inform you of the newer comments. 
      >
      >The indicator displays only after the comment was submitted on the item, and not when the comment is still composed. 
      >
      >![New line indicator in comments](assets/new-line-indicator-comments.png)
1. Click **Submit** to add the update to the record. 
1. (Optional) To edit a comment, click the **More** menu ![More menu](assets/more-menu.png) in the upper-right corner of the comment, then click **Edit**.
   >[!IMPORTANT]
   >
   >You can edit your comment only within 15 minutes from submitting it.  
1. Edit the information in the comment, add or remove images or remove any of the tagged users. An "edited" indicator is added to the left of the comment.
      >[!TIP]
      >
      >Comments from the current year do not display the year in the date stamp. Hovering over a timestamp displays the full date, including the year.
1. (Optional and conditional) To search for an existing comment, start typing a keyword in the search box in the upper-right corner of the **Comments** area.     
   ![Search box for comments](assets/search-box-for-comments-area.png)
1. (Optional) Click **Reply** or start typing a comment in the **Add reply ..** area, to reply to an existing comment, then follow steps 4-8 above. (**************accurate??***********)
1. (Conditional and optional) If other users have added comments that display outside of the visible area in the Comments section while you were adding your comments, click **View** inside the **new comments banner** at the bottom of the screen  to display these comments.
   ![New comments banner on record](assets/new-comments-banner-on-record.png)

    Additional comments display at the bottom of the screen.
1. (Optional) Click the **Like** icon to like an update or acknowledge that you read it. The icon updates with the number of likes.
1. (Conditional and optional) If you included additional people in your comment, click the avatars of the users included in the update to display a list of users that the comment is shared with. 
1. (Optional) Click the **More** icon ![More menu](assets/more-menu.png) in the upper-right corner of the comment and click one of the following options, to copy a information from a comment: 
    * **Copy link**: This copies a link to the comment to your clipboard.
    * **Copy body text**: This copies the text of the comment to your clipboard.
    * **Quote reply**: This copies the content of your comment into a new reply. Images are not included in the copied reply. 

    For more information, see [Update work](/help/quicksilver/workfront-basics/updating-work-items-and-viewing-updates/update-work.md).
    -->

## Überblick über den Abschnitt „Verlauf“

Sie können die am Datensatz vorgenommenen Änderungen im Abschnitt Verlauf des rechten Bedienfelds eines Datensatzes überprüfen.

Weitere Informationen finden Sie im Abschnitt [Versionsgeschichte - Übersicht](/help/quicksilver/planning/records/history-section-overview.md).
