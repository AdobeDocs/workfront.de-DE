---
product-area: projects
navigation-topic: approvals
title: Zurückrufen gesendeter Genehmigungen
description: Sie können die folgenden Objekte, die zur Genehmigung eingereicht wurden, zurückrufen.
author: Courtney and Alina
feature: Work Management, Digital Content and Documents
exl-id: 33df75f0-47d0-4848-8d9a-203f40d8831c
TQID: 'https://experienceleague.adobe.com/ItAwwM5EdjZeV5LRwfkSnEYB6GCfpuLzOCfANanm-hE'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: e14a7f57-c82c-4874-a495-5d036cbbdc3d
    internal-label: Resource management
subfeature_v2:
  - id: b04e3dc0-3a59-45b1-aa02-b0b6d5f87eff
    internal-label: Approvals
  - id: ce22a157-dd2c-405f-b740-c2f204bb4c1a
    internal-label: Timesheets
  - id: f0dd7b45-76b5-49d4-afe3-39f436b6fbd3
    internal-label: Projects
  - id: b70a979b-965d-47a9-a360-e7ec2a19b8c1
    internal-label: Digital content and documents
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 2a09adb1557b0bf92603358516dc4d4143974cfb
workflow-type: tm+mt
source-wordcount: '1202'
ht-degree: 4%
---
# Zurückrufen gesendeter Genehmigungen

Sie können die folgenden Objekte, die zur Genehmigung eingereicht wurden, zurückrufen:

* Projekte
* Aufgaben
* Probleme
* Arbeitszeittabellen
* Dokumente
* Alle Anforderungen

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
   <p>Licht oder höher</p>
   <p>Anfragende oder höher</p>
   </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Konfigurationen der Zugriffsebene</td> 
   <td> <p>Anzeigen oder Erhöhen des Zugriffs auf Projekte, Aufgaben, Probleme, Arbeitszeittabellen, Dokumente</p></td> 
  </tr> 
  <tr> 
   <td role="rowheader">Objektberechtigungen</td> 
   <td> <p>Zugriff auf das mit der Genehmigung verknüpfte Objekt anzeigen oder höher </p></td> 
  </tr> 
 </tbody> 
</table>

Weitere Informationen finden Sie unter [Zugriffsanforderungen](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md) in der Dokumentation zu Workfront.

+++

## Projekte

Wenn Sie eine Projektgenehmigung zurückrufen, kehrt das Projekt zu dem Status zurück, in dem es sich vor der Initiierung des Genehmigungsprozesses befand.

Wenn Sie eine Genehmigung zurückrufen, die mit dem Anfangsstatus des Projekts verknüpft ist, wird der Genehmigungsprozess umgangen und das Projekt verbleibt im Anfangsstatus.

>[!NOTE]
>
>Sie können den ersten Status eines Projekts oder einer Aufgabe mithilfe einer Vorlage mit einem Genehmigungsprozess verknüpfen. Weitere Informationen zum Hinzufügen von Genehmigungen zu einer Vorlage finden Sie unter [Projektvorlagen bearbeiten](../../manage-work/projects/create-and-manage-templates/edit-templates.md).

So rufen Sie eine von Ihnen gesendete Projektgenehmigung ab:

1. Klicken Sie oben links in Adobe Workfront auf das Symbol **Startseite** ![Startseite](assets/home-icon-30x29.png).

   >[!NOTE]
   >
   >Ihr Workfront-Administrator kann die folgenden Änderungen am Startseiten-Symbol in Ihrer Umgebung vornehmen:
   >
   >* Ersetzen Sie sie durch ein Bild, das Ihre Organisation illustriert. In diesem Fall sieht das Symbol anders aus als in diesem Artikel gezeigt.
   >* Ersetzen Sie die damit verknüpfte Seite durch eine andere Seite. Klicken Sie in diesem Fall oben rechts auf der Seite auf das **Hauptmenü** ![Hauptmenüsymbol](assets/main-menu-icon.png) und dann auf **Startseite**.

1. Navigieren Sie im Bereich **Arbeitsliste** zu der Gruppierung **Gesendete Genehmigungen**.

1. Klicken Sie auf eine **Projekt**-Genehmigung in der Arbeitsliste.

   Dadurch wird das Projekt rechts neben der Arbeitsliste geöffnet.

   ![Projekt noch nicht genehmigt](assets/project-pending-approval-phome-nwe-350x106.png)

1. Klicken Sie oben rechts im rechten Bedienfeld auf **Aufrufen**.

## Aufgaben

Wenn Sie eine Aufgabengenehmigung zurückrufen, kehrt die Aufgabe zu dem Status zurück, in dem sie vor der Initiierung des Genehmigungsprozesses war.

Wenn Sie eine Genehmigung zurückrufen, die mit dem Anfangsstatus der Aufgabe verknüpft ist, wird der Genehmigungsprozess umgangen und die Aufgabe verbleibt im Anfangsstatus.

>[!NOTE]
>
>Sie können den ersten Status eines Projekts oder einer Aufgabe mithilfe einer Vorlage mit einem Genehmigungsprozess verknüpfen. Weitere Informationen zum Hinzufügen von Genehmigungen zu einer Vorlage finden Sie unter [Projektvorlagen bearbeiten](../../manage-work/projects/create-and-manage-templates/edit-templates.md).

So rufen Sie eine von Ihnen gesendete Aufgabengenehmigung ab:

1. Klicken Sie oben links in Adobe Workfront auf das Symbol **Startseite** ![Startseite](assets/home-icon-30x29.png).

   >[!NOTE]
   >
   >Ihr Workfront-Administrator kann die folgenden Änderungen am Startseiten-Symbol in Ihrer Umgebung vornehmen:
   >
   >* Ersetzen Sie sie durch ein Bild, das Ihre Organisation illustriert. In diesem Fall sieht das Symbol anders aus als in diesem Artikel gezeigt.
   >* Ersetzen Sie die damit verknüpfte Seite durch eine andere Seite. Klicken Sie in diesem Fall oben rechts auf der Seite auf das **Hauptmenü** ![Hauptmenüsymbol](assets/main-menu-icon.png) und dann auf **Startseite**.

1. Navigieren Sie im Bereich **Arbeitsliste** zu der Gruppierung **Gesendete Genehmigungen**.

1. Klicken Sie auf eine **Aufgabengenehmigung** in der Arbeitsliste.

   Dadurch wird die Aufgabe rechts neben der Arbeitsliste geöffnet.

   ![Aufgabe mit ausstehender Genehmigung](assets/task-pending-approval-home-nwe-350x97.png)

1. Klicken Sie oben rechts im rechten Bedienfeld auf **Aufrufen**.

## Probleme

Wenn Sie eine Problemgenehmigung zurückrufen, kehrt das Problem zu dem Status zurück, in dem es sich vor der Initiierung des Genehmigungsprozesses befand.

Wenn Sie sich an eine Genehmigung erinnern, die mit dem Anfangsstatus des Problems verknüpft ist, wird der Genehmigungsprozess umgangen und das Problem verbleibt im Anfangsstatus.

>[!NOTE]
>
>Sie können den ersten Status eines Problems mithilfe einer Vorlage mit einem Genehmigungsprozess verknüpfen. Weitere Informationen zum Erstellen einer Anfrage-Warteschlange finden Sie unter [Erstellen einer Anfrage-Warteschlange](../../manage-work/requests/create-and-manage-request-queues/create-request-queue.md).

1. Klicken Sie oben links in Adobe Workfront auf das Symbol **Startseite** ![Startseite](assets/home-icon-30x29.png).

   >[!NOTE]
   >
   >Ihr Workfront-Administrator kann die folgenden Änderungen am Startseiten-Symbol in Ihrer Umgebung vornehmen:
   >
   >* Ersetzen Sie sie durch ein Bild, das Ihre Organisation illustriert. In diesem Fall sieht das Symbol anders aus als in diesem Artikel gezeigt.
   >* Ersetzen Sie die damit verknüpfte Seite durch eine andere Seite. Klicken Sie in diesem Fall oben rechts auf der Seite auf das **Hauptmenü** ![Hauptmenüsymbol](assets/main-menu-icon.png) und dann auf **Startseite**.

1. Navigieren Sie im Bereich **Arbeitsliste** zu der Gruppierung **Gesendete Genehmigungen**.

1. Klicken Sie auf eine **Problem**-Genehmigung in der Arbeitsliste.

   Dadurch wird das Problem rechts neben der Arbeitsliste geöffnet.

   ![Problem mit ausstehender Genehmigung](assets/issue-pending-approval-home-nwe-350x103.png)

1. Klicken Sie oben rechts im rechten Bedienfeld auf **Aufrufen**.

## Arbeitszeittabellen

Wenn Sie eine Arbeitszeittabellen-Genehmigung zurückrufen, kehrt die Arbeitszeittabelle zu dem Status zurück, in dem sie sich befand, bevor sie zur Genehmigung eingereicht wurde.

1. Klicken Sie oben links in Adobe Workfront auf das Symbol **Startseite** ![Startseite](assets/home-icon-30x29.png).

   >[!NOTE]
   >
   >Ihr Workfront-Administrator kann die folgenden Änderungen am Startseiten-Symbol in Ihrer Umgebung vornehmen:
   >
   >* Ersetzen Sie sie durch ein Bild, das Ihre Organisation illustriert. In diesem Fall sieht das Symbol anders aus als in diesem Artikel gezeigt.
   >* Ersetzen Sie die damit verknüpfte Seite durch eine andere Seite. Klicken Sie in diesem Fall oben rechts auf der Seite auf das **Hauptmenü** ![Hauptmenüsymbol](assets/main-menu-icon.png) und dann auf **Startseite**.

1. Navigieren Sie im Bereich **Arbeitsliste** zu der Gruppierung **Gesendete Genehmigungen**.

1. Klicken Sie auf eine **Arbeitszeittabellen**-Genehmigung in der Arbeitsliste.

   Dadurch wird die Arbeitszeittabelle rechts neben der Arbeitsliste geöffnet.

   ![Arbeitszeittabelle mit ausstehender Genehmigung](assets/timesheet-pending-approval-home-nwe-350x157.png)

1. Klicken Sie oben rechts im rechten Bedienfeld auf **Aufrufen**.

## Dokumente

Um eine Dokumentengenehmigung zurückzurufen, müssen Sie einen oder alle Benutzer manuell aus der Genehmigung entfernen.

1. Klicken Sie oben links in Adobe Workfront auf das Symbol **Startseite** ![Startseite](assets/home-icon-30x29.png).

   >[!NOTE]
   >
   >Ihr Workfront-Administrator kann die folgenden Änderungen am Startseiten-Symbol in Ihrer Umgebung vornehmen:
   >
   >* Ersetzen Sie sie durch ein Bild, das Ihre Organisation illustriert. In diesem Fall sieht das Symbol anders aus als in diesem Artikel gezeigt.
   >* Ersetzen Sie die damit verknüpfte Seite durch eine andere Seite. Klicken Sie in diesem Fall oben rechts auf der Seite auf das **Hauptmenü** ![Hauptmenüsymbol](assets/main-menu-icon.png) und dann auf **Startseite**.

1. Navigieren Sie im Bereich **Arbeitsliste** zu der Gruppierung **Gesendete Genehmigungen**.

1. Klicken Sie auf eine **Dokument**-Genehmigung in der Arbeitsliste.

   Dadurch wird das Dokument rechts neben der Arbeitsliste geöffnet.

   ![Document.png](assets/document-350x232.png)

1. Klicken Sie oben rechts im rechten Bedienfeld auf **Genehmigungen verwalten**. Dadurch wird das Feld Genehmigungen verwalten geöffnet.
1. Klicken Sie auf das Symbol **Entfernen**, das inline mit dem Namen eines Benutzers im Feld Genehmigungen verwalten angezeigt wird. Entfernen Sie alle Benutzer, um die Dokumentgenehmigung vollständig zurückzurufen.

   ![Remove_User.png](assets/remove-user-350x41.png)

## Alle Anforderungen

1. Klicken Sie oben links in Adobe Workfront auf das Symbol **Startseite** ![Startseite](assets/home-icon-30x29.png).

   >[!NOTE]
   >
   >Ihr Workfront-Administrator kann die folgenden Änderungen am Startseiten-Symbol in Ihrer Umgebung vornehmen:
   >
   >* Ersetzen Sie sie durch ein Bild, das Ihre Organisation illustriert. In diesem Fall sieht das Symbol anders aus als in diesem Artikel gezeigt.
   >* Ersetzen Sie die damit verknüpfte Seite durch eine andere Seite. Klicken Sie in diesem Fall oben rechts auf der Seite auf das **Hauptmenü** ![Hauptmenüsymbol](assets/main-menu-icon.png) und dann auf **Startseite**.

1. Navigieren Sie im Bereich **Arbeitsliste** zu der Gruppierung **Gesendete Genehmigungen**.

1. Klicken Sie auf eine **Zugriffsanforderung** für Genehmigung in der Arbeitsliste.

   Dadurch wird die Zugriffsanfrage rechts neben der Arbeitsliste geöffnet.

   ![Zugriffsanforderung mit ausstehender Genehmigung](assets/access-request-pending-approval-nwe-350x104.png)

1. Klicken Sie oben rechts im rechten Bedienfeld auf **Aufrufen**.
