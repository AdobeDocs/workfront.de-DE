---
title: Erstellen von Workspace-Hierarchien
description: Als Workspace-Manager können Sie in Adobe Workfront Planning mehrere Workspace-Hierarchien zwischen den Datensatztypen erstellen. Nachdem Sie Datensatztypen in einem Arbeitsbereich verbunden und eine Hierarchie erstellt haben, werden Datensatztypen miteinander verbunden, wobei ein Datensatztyp als übergeordneter Datensatz und bis zu drei andere Datensatztypen als untergeordnete Datensätze konfiguriert sind.
feature: Workfront Planning
role: User, Admin
author: Alina
recommendations: noDisplay, noCatalog
exl-id: 2f83c427-4439-499d-a0b2-fc8630552cae
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/SrMrI5ZjxxF1E40TcOgwNjTwWUMpQ3EeXREFjDmr45E'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
subfeature_v2:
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
source-git-commit: aaad328c8406796392e77f8434f3b85f55bfbe2c
workflow-type: tm+mt
source-wordcount: '973'
ht-degree: 2%
---
# Erstellen von Arbeitsbereichshierarchien

<!--
<span class="preview">The information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>    

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>
-->

{{planning-important-intro}}

Als Workspace-Manager können Sie in Adobe Workfront Planning mehrere Workspace-Hierarchien zwischen Datensatztypen erstellen.

Nachdem Datensatztypen in einem Arbeitsbereich verbunden sind, können Sie eine Hierarchie erstellen, die diese Verbindungen organisiert.

In Hierarchien werden Datensatz- und Objekttypen in hierarchisch untergeordneten Beziehungen organisiert. Sie können jeweils bis zu 4 Objekttypen enthalten. Sie können bis zu 5 Hierarchien in einem Arbeitsbereich erstellen.

Wenn noch keine Verbindung zwischen zwei Datensatztypen besteht, kann sie beim Einrichten der Hierarchie erstellt werden. Nach der Definition richtet die Hierarchie einen strukturierten Pfad über verwandte Datensatztypen hinweg im Arbeitsbereich ein.

Hierarchien generieren Breadcrumbs <!--<span class="preview"> and hierarchy maps </span>--> für die jeweiligen Datensätze, die in ihren Kopfzeilen angezeigt werden. Auf diese Weise wissen die Benutzer in jeder Phase ihres Workflows, wo sie sich in der Hierarchie befinden.

Allgemeine Informationen zu Hierarchien und Breadcrumbs finden Sie unter Übersicht über [Hierarchie und Breadcrumb](/help/quicksilver/planning/architecture/hierarchy-and-breadcrumb-overview.md).

<!--
<div class="preview">

For information about record hierarchies, see [Manage the record page layout](/help/quicksilver/planning/records/manage-the-record-page.md). 

</div>
-->

## Zugriffsanforderungen

+++ Erweitern Sie , um die Zugriffsanforderungen anzuzeigen, um die Schritte in diesem Artikel auszuführen:  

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

## Workspace-Hierarchie erstellen

{#step1-to-planning}

1. Klicken Sie auf eine Workspace-Karte.
1. Klicken Sie auf das Menü **Mehr** ![Mehr Menü](assets/more-menu.png) rechts neben dem Arbeitsbereichsnamen und dann auf **Einstellungen**.
Der Abschnitt **Hierarchien** wird standardmäßig geöffnet.
1. Klicken Sie oben rechts auf der Seite **Hierarchien** auf **Neue Hierarchie**.
1. Klicken Sie auf **Objekt hinzufügen** und wählen Sie im Dropdown-Menü einen Objekttyp aus. Dies wird der erste Objekttyp in Ihrer Hierarchie sein. <!--logged bug to correct to "Add object type"-->

   Der erste Objekttyp kann nur ein Planungs-Datensatztyp sein.

   Workfront-Projekte können nicht als übergeordnete Elemente anderer Objekttypen in einer Hierarchie ausgewählt werden.

1. Klicken Sie auf **Objekt hinzufügen**, um einen zweiten Objekttyp hinzuzufügen, der das erste untergeordnete Element in Ihrer Hierarchie ist, und wählen Sie dann im Dropdown-Menü einen anderen Objekttyp aus.
Alle zusätzlichen Objekttypen werden zu untergeordneten Objekten der vorherigen Objekttypen.

   ![Neues Hierarchiefeld ohne ausgewähltes Feld](assets/new-hierarchy-modal-without-connecte-fielf-selected.png)

1. Klicken Sie auf **Verbundenes Feld für Select**, um anzugeben, welches Feld die beiden Objekte verbindet.
1. (Bedingt) Wenn mehrere Verbindungsfelder vorhanden sind, wählen Sie eines aus der Liste aus.

   ODER

   Klicken Sie auf **Neue Verbindung hinzufügen**, um ein neues Verbindungsfeld hinzuzufügen.

   Dadurch wird ein Verbindungsfeld aus dem Datensatztyp erstellt, den Sie als übergeordnetes Element verwenden, und ein entsprechendes Verbindungsfeld zu ihm aus dem Datensatztyp, den Sie als untergeordnetes Element verwenden.

   Wenn Sie eine Verbindung zu Workfront-Projekten herstellen, wird kein Feld im Projekt erstellt.

1. (Bedingt) Wenn keine verbundenen Felder verfügbar sind, klicken Sie auf **Verbindung erstellen** und fügen Sie eine neue Verbindung hinzu. Klicken Sie dann auf **Speichern**.

1. (Bedingt) Wenn Sie eine neue Verbindung hinzufügen, gehen Sie wie folgt vor:

   1. Fügen Sie im Feld **Name** einen Namen für Ihr verbundenes Feld hinzu.
   1. Select von den folgenden Verbindungstypen:

      * **Viele zu viele**
      * **Eins zu viele**
      * **Viele zu Eins**
      * **Eins zu eins**

   1. Select: Eine der folgenden Arten von Datensatzdarstellungen:

      * **Name und Bild**
      * **Name**
      * **Bild**

      Weitere Informationen finden Sie unter [Verbinden von Datensatztypen](/help/quicksilver/planning/architecture/connect-record-types.md).

   1. Klicken Sie auf **Speichern**.

1. (Bedingt) Wenn das Feld **Entsprechendes Feld für verknüpften Datensatztyp erstellen** beim Erstellen des verbundenen Felds nicht ausgewählt wurde, wird ein Fehler angezeigt und Sie müssen zuerst Folgendes tun: <!--check back on these steps; this is supposed to be seamless, but now you have to abandon creating a hierarchy to do this-->

   1. Klicken Sie in das Feld **Neue Hierarchie** auf **Abbrechen**.
   1. Klicken Sie links neben dem Arbeitsbereichsnamen auf den Rückwärtspfeil und dann auf die Karte des Datensatztyps, den Sie als übergeordneten Datensatz auswählen möchten.
   1. Öffnen Sie die Tabellenansicht des Datensatztyps, den Sie im obigen Schritt ausgewählt haben, wechseln Sie dann zum Verbindungsfeld mit dem Objekttyp, den Sie als untergeordnetes Element verwenden möchten, bewegen Sie den Mauszeiger über die Spaltenüberschrift und klicken Sie dann auf das Feld **Bearbeiten**.
   1. Aktivieren Sie die Einstellung **Entsprechendes Feld für verknüpften Datensatztyp erstellen** und klicken Sie dann auf **Speichern**.
   1. Kehren Sie zum Bereich **Einstellungen** des Arbeitsbereichs zurück und klicken Sie erneut auf **Neue Hierarchie**. Befolgen Sie dann die Schritte, um eine Hierarchie zu erstellen.

1. (Optional) Fügen Sie Ihren Hierarchien wie oben beschrieben bis zu 4 Objekttypen hinzu. Sie können zuerst alle Objekttypen hinzufügen und dann die Verbindungsfelder zwischen ihnen hinzufügen.
1. (Optional) Klicken Sie auf das Symbol **Entfernen** ![Symbol entfernen](assets/minus-icon.png), um eine Verbindung zu entfernen.
1. Klicken Sie auf **Speichern**, um Ihre Hierarchie zu speichern.

   >[!TIP]
   >
   >Die Schaltfläche **Speichern** ist abgeblendet, wenn nicht alle verbundenen Felder vorhanden sind.

   Folgendes geschieht:

   * Die Hierarchie wird zum Abschnitt **Hierarchien** des Arbeitsbereichs hinzugefügt.
   * Die Datensätze, die die Verbindungsfelder ausfüllen, zeigen alle Verbindungen in ihren Breadcrumbs an, wenn Sie zur Seite eines Datensatzes gehen.

   <!--
   <div class="preview">

   * The hierarchy map is created for the record's Connections page. For information, see [Manage the record page layout](/help/quicksilver/planning/records/manage-the-record-page.md).
   
   </div>
   -->

   >[!NOTE]
   >
   >Sie können einen Datensatz eines untergeordneten Datensatztyps mit bis zu 10 Datensätzen eines übergeordneten Datensatztyps verbinden.
   >
   >Weitere Informationen finden Sie unter [Hierarchie und Breadcrumb - Übersicht](/help/quicksilver/planning/architecture/hierarchy-and-breadcrumb-overview.md).

1. (Optional) Bewegen Sie den Mauszeiger über eine Hierarchie und klicken Sie dann auf das Menü **Mehr**.

   ![Menü „Hierarchie erweitert“](assets/hierarchy-more-menu-expanded.png)

1. Klicken Sie auf eine der folgenden Optionen:

   * **Bearbeiten**: Dadurch wird das Feld **Hierarchie bearbeiten** geöffnet, in dem Sie Änderungen vornehmen können.
   * **Löschen**: Dadurch wird die Hierarchie dauerhaft gelöscht. Gelöschte Hierarchien können nicht wiederhergestellt werden. Verbindungsfelder werden nicht gelöscht.

1. (Optional) Klicken Sie auf den Namen des letzten Datensatztyps in Ihrer Hierarchie und dann auf den Namen eines Datensatzes aus der Ansicht dieses Datensatztyps. Dadurch wird die Detailseite des Datensatzes geöffnet. Suchen Sie die von Ihnen erstellte Hierarchie im Breadcrumb eines Datensatzes oben auf der Datensatzseite.

   Weitere Informationen finden Sie unter [Seiten-Layout für Datensätze verwalten](/help/quicksilver/planning/records/manage-the-record-page.md).





