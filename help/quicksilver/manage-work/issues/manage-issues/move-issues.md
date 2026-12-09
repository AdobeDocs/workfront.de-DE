---
product-area: projects
navigation-topic: manage-issues
title: Probleme verschieben
description: Sie können Probleme zwischen Projekten und Aufgaben verschieben.
author: Alina
feature: Work Management
exl-id: 8ab9be3e-0412-43d9-ad1e-75c43613fa82
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: https://experienceleague.adobe.com/lGDC7Da-QD5o3ItkgZ96T2el-yLo-j1hzzzMz0cj5mw
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
subfeature_v2:
  - id: b04e3dc0-3a59-45b1-aa02-b0b6d5f87eff
    internal-label: Approvals
  - id: b91c0848-76c4-4da4-8b81-3aade0518dd0
    internal-label: Tasks
  - id: f0dd7b45-76b5-49d4-afe3-39f436b6fbd3
    internal-label: Projects
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: fed1ff5e6a3993384f8c2e72b5b84865af83f955
workflow-type: tm+mt
source-wordcount: '1054'
ht-degree: 4%
---
# Probleme verschieben

<!--Audited: 12/2024-->

<!--
<span class="preview">The highlighted information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>
-->

Sie können Probleme zwischen den folgenden Objekten verschieben:

* Von einem Projekt zu einem anderen Projekt
* Von einer Aufgabe zu einer anderen Aufgabe im selben Projekt oder in einem anderen Projekt
* Von einer Aufgabe zum Projekt oder zu einem anderen Projekt
* Von einem Projekt zu einer Aufgabe im selben Projekt oder einer Aufgabe in einem anderen Projekt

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
   <ul><li>Mitwirkende oder höher</li>
   <li>Leicht oder höher, um Probleme im Abschnitt Probleme eines Projekts zu verschieben</li></ul>
   Oder:
   <ul>   <li><p>Anfragende oder höher</p></li>
   <li><p>Überprüfen Sie die Lizenz oder eine höhere Lizenz zum Verschieben von Problemen im Abschnitt „Probleme“ eines Projekts.</p></li></ul>   
     </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Konfigurationen der Zugriffsebene</td> 
   <td> <p>Zugriff auf Anfragen bearbeiten</p> <p>Zugriff auf Projekte und Aufgaben anzeigen oder höher</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Objektberechtigungen</td> 
   <td> <p>Verwalten von Berechtigungen für das Problem</p> <p>Sie können Berechtigungen mit der Möglichkeit, Probleme hinzuzufügen, an das Element beitragen, in das Sie das Problem verschieben.</td> 
  </tr> 
 </tbody> 
</table>

*Weitere Informationen finden Sie unter [Zugriffsanforderungen in der Dokumentation zu Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

<!--
Old:

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Adobe Workfront plan</td> 
   <td> <p>Any</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Adobe Workfront license*</td> 
   <td> <p>New:</p> 
   <ul><li>Contributor or higher</li>
   <li>Light or higher to move issues in the Issues section of a project</li></ul>
   <p>Current:</p>
   <ul>
   <li><p>Request or higher</p></li>
   <li><p>Review or higher license to move issues in the Issues section of a project.</p></li></ul>   
     </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Access level configurations</td> 
   <td> <p>Edit access to Issues</p> <p>View or higher access to Projects and Tasks</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Object permissions</td> 
   <td> <p>Manage permissions to the issue</p> <p>Contribute permissions to the item where you are moving the issue with the ability to Add Issues.</td> 
  </tr> 
 </tbody> 
</table>
-->

## Überlegungen zum Verschieben von Problemen

Beachten Sie beim Verschieben von Problemen, die Dokumente enthalten oder mit einer Anfrage-Warteschlange verbunden sind, Folgendes:

* Ihr System- oder Gruppenadministrator kann verhindern, dass Probleme, die Stunden protokolliert haben, verschoben werden, je nachdem, wie er die Einstellung Benutzern erlauben, Aufgaben zu verschieben konfiguriert hat, und Probleme mit protokollierten Stunden im Bereich Setup . Weitere Informationen finden Sie unter [Konfigurieren von systemweiten Voreinstellungen für Aufgaben und Probleme](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/set-task-issue-preferences.md).

* **Wenn ein Problem mit einer Anfrage-Warteschlange verknüpft ist:** Wenn Sie ein Problem in ein anderes Objekt verschieben und das Problem mit einer Anfrage-Warteschlange verknüpft ist, ist das verschobene Problem nicht mehr mit der ursprünglichen Warteschlange verknüpft, aus der das erste Problem stammt.
* **Wenn ein Dokument an das Problem angehängt ist:** Wenn Sie ein Problem in ein anderes Objekt verschieben und dem Problem ein Dokument angehängt ist, werden das Dokument, seine Versionen und Korrekturabzüge ebenfalls an das neue Problem angehängt. Genehmigungen, die mit dem Dokument verknüpft sind, werden nicht verschoben.
* **Wenn ein Problem mit einem Dokument oder einem Ordner verknüpft ist:** Wenn Sie ein Problem verschieben, das Dokumente oder Ordner mit einem Drittanbieterdienst wie Google Drive verknüpft hat, werden die Links zu den Dokumenten mit dem Problem verschoben.
* **Wenn Sie Probleme zwischen Projekten mit unterschiedlichen Speichertypen verschieben**: Sie können ein Problem aus einem alten Workfront-Speicherprojekt in ein Adobe-Cloud-Speicherprojekt verschieben. Sie können ein Problem nicht aus einem Adobe Cloud-Speicherprojekt in ein Legacy-Workfront-Speicherprojekt verschieben. Ihre Workfront-Instanz verfügt möglicherweise nicht über beide Arten von Dokumentspeicher.

  Weitere Informationen finden Sie unter [Objektportabilität](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md#object-portability) in [Unterschiede im Adobe Cloud-Speicher](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md).

* **Wenn Sie ein Problem aus einem alten Workfront-Speicherprojekt in ein Adobe-Cloud-Speicherprojekt verschieben**:

  * Kommentare, benutzerdefinierte Felder und Arbeitsaufträge werden mit dem Problem verschoben.
  * Dokumente, Dateiordner, Korrekturabzüge und Genehmigungs-Workflows verbleiben im ursprünglichen Projekt.
  * Arbeitsgenehmigungen und Links für anfragelösende Objekte werden entfernt.
  * Dokumentanhänge zu Kommentaren werden entfernt.

  Workfront benennt das Problem automatisch um, wenn der Name nicht den Benennungsregeln für den Adobe-Cloud-Speicher entspricht.

  Weitere Informationen finden Sie unter [Regeln für die Objektbenennung](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md#object-naming-rules) in [Unterschiede im Adobe Cloud-Speicher](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md).

## Probleme in einer Liste verschieben

Sie können ein oder mehrere Probleme aus einer Problemliste oder einem Problembericht verschieben.

1. Wechseln Sie zu dem Projekt, das das Problem oder die Probleme enthält, das/die Sie verschieben möchten.

   ODER

   Zu einem Problembericht gehen.

1. Wenn Sie sich für ein Projekt entschieden haben, klicken Sie im linken Bedienfeld auf **Probleme**.
1. Select zeigt das oder die zu verschiebenden Probleme an und klickt oben in der Problemliste auf das Menü **Mehr** und dann auf **Verschieben nach**.

   ![Links kopieren und verschieben](assets/copy-and-move-to-links-for-issue-in-a-list-nwe-350x119.png)

1. Fahren Sie mit dem Verschieben der Probleme fort, wie im Abschnitt [Verschieben eines einzelnen Problems](#move-a-single-issue) beschrieben, beginnend mit Schritt 2.

## Einzelnes Problem verschieben {#move-a-single-issue}

Sie können ein Problem beim Anzeigen verschieben.

### Einzelnes Problem verschieben

1. Um zu einem Problem zu wechseln, das Sie verschieben möchten, klicken Sie auf das Menü **Mehr** ![Mehr Menü](assets/more-icon.png) rechts neben dem Problemnamen und dann auf **Verschieben nach**.

   ![Auf Anfrageebene verschieben](assets/nwe-move-at-issue-level-highlighted-350x579.png)

   Das Feld **Problem verschieben** wird angezeigt.

   ![Problemfeld verschieben](assets/move-issue-box-nwe-350x280.png)

1. Geben Sie im Abschnitt **Select-Zielprojekt** den Namen des Projekts an, in das Sie die Probleme verschieben möchten. Der Name des aktuellen Projekts wird standardmäßig angezeigt.

   >[!TIP]
   >
   >In der Liste werden nur 100 Projekte angezeigt.

1. (Bedingt) Klicken Sie auf **Zugriff anfordern**, wenn Sie keinen Zugriff haben, um Probleme in das Projekt zu verschieben.
1. (Bedingt) Das Problem wird weiterhin in das ausgewählte Zielprojekt verschoben, ohne Zugriff anzufordern, wenn Sie Zugriff zum Hinzufügen von Problemen zu einer der Aufgaben im Zielprojekt haben.

   ![Problem verschieben und Zugriff anfordern](assets/move-issue-request-access-from-project-nwe-350x118.png)

   >[!TIP]
   >
   >Ähnliche Meldungen werden angezeigt, wenn das ausgewählte Projekt ausstehend, genehmigt, abgeschlossen oder eingestellt ist und der Workfront-Administrator das Hinzufügen von Problemen zu diesen Projekten verhindert. Weitere Informationen finden Sie unter [Systemweite Projektvoreinstellungen konfigurieren](../../../administration-and-setup/set-up-workfront/configure-system-defaults/set-project-preferences.md).

1. (Optional) Heben Sie im Abschnitt **Optionen** die Auswahl eines der in der folgenden Tabelle aufgelisteten Elemente auf, um sie aus dem verschobenen Problem zu entfernen. Alle Optionen sind standardmäßig ausgewählt.

   >[!IMPORTANT]
   >
   >Wenn Sie Elemente in der Optionsliste deaktivieren, gehen Daten verloren. Informationen aus dem vorhandenen Problem werden entfernt und können nicht wiederhergestellt werden.

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader">Alle auswählen</td> 
      <td>Deaktivieren Sie diese Option, um alle Informationen aus dem Problem zu entfernen, wenn es an die neue Position verschoben wird. </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Arbeitsaufträge</td> 
      <td>Entfernt Benutzende, Aufgabengebiete oder Teams, die dem Problem zugewiesen sind.</td> 
     </tr> 
     <tr> 
      <td role="rowheader">Fortschritt</td> 
      <td>Entfernt den Prozentwert der Fertigstellung (falls vorhanden) des Problems. </td> 
     </tr> 
     <tr> 
      <td role="rowheader"><p>Dokumente</p></td> 
      <td> <p>Entfernt alle Elemente auf der Registerkarte „Dokumente“, einschließlich Dokumentversionen, verknüpfter Dokumente und Ordner.

   <b>HINWEIS</b>

   Wenn Sie sich dafür entscheiden, die Dokumente nicht mit dem Problem verschieben zu lassen, werden die Dokumente gelöscht und für 30 Tage in den Papierkorb gelegt. Ein Administrator kann sie wiederherstellen und sie werden bei dem verschobenen Problem wiederhergestellt.

   Wenn das Problem nach dem Verschieben gelöscht wird, werden die wiederhergestellten Dokumente im Bereich Dokumente der Benutzerseite des Administrators platziert, der sie wiederherstellt.
   <br> </p>
   <p>Wenn Sie ein Problem von einem alten Workfront-Speicherprojekt in ein Adobe-Cloud-Speicherprojekt verschieben, ist diese Option deaktiviert und nicht verfügbar. Die Dokumente verbleiben beim ursprünglichen Projekt.</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Berechtigungen</td> 
      <td>Entfernt die Entitäten, für die das Problem freigegeben ist. </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Updates</td> 
      <td>Entfernt Kommentare aus dem Abschnitt „Aktualisierungen“ des Problems.</td> 
     </tr> 
    </tbody> 
   </table>


1. (Optional) Wählen Sie im Abschnitt **Select-Aufgabe** die Aufgabe aus, in die Sie das Problem verschieben möchten.
1. Klicken Sie auf **Problem verschieben** oder **Probleme verschieben**, wenn Sie mehrere Probleme in einer Liste ausgewählt haben.

   Die verschobenen Probleme werden dem angegebenen Projekt hinzugefügt.




