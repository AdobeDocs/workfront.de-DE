---
product-area: projects
navigation-topic: approvals
title: Anzeigen von Genehmigungen
description: Genehmigungsprozesse bieten die Flexibilität, mehrstufige Genehmigungen für Projekte, Aufgaben und Probleme zu erstellen. Adobe Workfront-Administratoren definieren Genehmigungsprozesse, um im gesamten System für Konsistenz zu sorgen.
author: Courtney
feature: Work Management, Digital Content and Documents
exl-id: 1071e456-f111-4c52-b13a-ac1113f69cec
TQID: 'https://experienceleague.adobe.com/yAn-wNxLfDdPMOqoalYmuZjI5X8wu7RAkIIFbHj8OC0'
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
  - id: b91c0848-76c4-4da4-8b81-3aade0518dd0
    internal-label: Tasks
  - id: ce22a157-dd2c-405f-b740-c2f204bb4c1a
    internal-label: Timesheets
  - id: e147ce9d-7675-49bd-8a32-44f27d865560
    internal-label: Get started
  - id: f0dd7b45-76b5-49d4-afe3-39f436b6fbd3
    internal-label: Projects
  - id: b70a979b-965d-47a9-a360-e7ec2a19b8c1
    internal-label: Digital content and documents
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 2a09adb1557b0bf92603358516dc4d4143974cfb
workflow-type: tm+mt
source-wordcount: '772'
ht-degree: 5%
---
# Anzeigen von Genehmigungen

<span class="preview">Die hervorgehobenen Informationen auf dieser Seite beziehen sich auf Funktionen, die noch nicht allgemein verfügbar sind. Sie ist nur in der Sandbox-Vorschau-Umgebung verfügbar.</span>

Genehmigungsprozesse bieten die Flexibilität, mehrstufige Genehmigungen für Projekte, Aufgaben und Probleme zu erstellen. Adobe Workfront-Administratoren definieren Genehmigungsprozesse, um im gesamten System für Konsistenz zu sorgen.

Informationen zum Erstellen von Genehmigungsprozessen finden Sie unter [Erstellen eines Genehmigungsprozesses für Arbeitselemente](../../administration-and-setup/customize-workfront/configure-approval-milestone-processes/create-approval-processes.md).

Informationen zum Verknüpfen von Genehmigungen mit Arbeiten in Workfront finden Sie unter [Verknüpfen eines neuen oder vorhandenen Genehmigungsprozesses mit Arbeiten](../../review-and-approve-work/manage-approvals/associate-approval-with-work.md).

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
   <p></p>Licht oder höher</p>
   <p>Überprüfen oder höher</p>
   </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Konfigurationen der Zugriffsebene</td> 
   <td><p>Zugriff auf Objekte, die mit Genehmigungen verknüpft sind, anzeigen oder höher</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Objektberechtigungen</td> 
   <td> <p>Anzeigen von oder höheren Berechtigungen für die Objekte, die mit Genehmigungen verbunden sind</p></td> 
  </tr> 
 </tbody> 
</table>

Weitere Informationen finden Sie unter [Zugriffsanforderungen](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md) in der Dokumentation zu Workfront.

+++

## Suchen von Validierungen in Adobe Workfront

Sie können Validierungen aus verschiedenen Bereichen von Workfront anzeigen oder verwalten. Informationen zum Verwalten von Validierungen in verschiedenen Bereichen finden Sie unter [Arbeit validieren](../../review-and-approve-work/manage-approvals/approving-work.md).

Sie können Validierungen aus den folgenden Bereichen anzeigen oder verwalten:

* Im Bereich Home

  * Alle Projekte, Aufgaben, Probleme, Arbeitszeittabellen, Dokumente, Zugriffe und <span class="preview">Workfront-Planungsanfragen</span>, die auf Ihre Genehmigung warten, werden im Widget Meine Genehmigungen im Bereich Startseite angezeigt.
  * Genehmigungen, die Sie selbst gesendet haben, werden auch im Widget Meine Genehmigungen im Bereich Startseite angezeigt, wenn Sie die Filteroption Von mir gesendete Genehmigungen auswählen. Weitere Informationen finden Sie im Abschnitt [Prüfungsarbeit, die Sie zur Genehmigung einreichen, im Startseiten-Bereich](#review-work-you-submit-for-approval-in-the-home-area) in diesem Artikel.
  * Arbeitsgenehmigungen werden aus dem Widget Meine Genehmigungen entfernt, wenn das Projekt, die Aufgabe oder das Problem als „Gelöst“, „Gesperrt“, „Geschlossen“ oder „Abgebrochen“ gekennzeichnet ist.
  * Einheitliche Dokument- und Korrekturabzugs-Genehmigungen werden aus dem Widget Meine Genehmigungen entfernt, wenn der Dokument- oder Korrekturabzugs-Workflow abgeschlossen oder gelöscht ist.

  Informationen zur Verwendung der Startseite finden Sie unter [Erste Schritte mit der Startseite](../../workfront-basics/using-home/using-the-home-area/get-started-with-home.md).

* In der Kopfzeile eines Projekts, einer Aufgabe, eines Problems, eines Dokuments oder eines Korrekturabzugs
* Im Abschnitt Genehmigungen eines Projekts, einer Aufgabe oder eines Problems
* In einem Bericht

  >[!NOTE]
  >
  >Sie können keine Entscheidung über eine Genehmigung anhand eines Berichts treffen.

  Sie können einen Projekt-, Aufgaben-, Problem- oder Dokumentgenehmigungsbericht erstellen, der Genehmigungsinformationen enthält.

  Informationen zum Erstellen von Berichten finden Sie unter [Erstellen eines benutzerdefinierten Berichts](../../reports-and-dashboards/reports/creating-and-managing-reports/create-custom-report.md).

## Prüfungsarbeit, die zur Genehmigung im Bereich Startseite eingereicht wird {#review-work-you-submit-for-approval-in-the-home-area}

1. Klicken Sie oben rechts auf das **[!UICONTROL Hauptmenü]** ![Hauptmenüsymbol](assets/main-menu-icon.png) und dann auf **[!UICONTROL Startseite]**.
1. (Bedingt) Klicken Sie auf **Anpassen**, um das Widget **Meine Genehmigungen** hinzuzufügen.
1. (Bedingt) Klicken Sie auf das Dropdown-Menü **Filter** und wählen Sie dann **Von mir gesendete Genehmigungen** aus, um die von Ihnen gesendeten Genehmigungen anzuzeigen.


## Anzeigen des Genehmigungsstatus eines Objekts

Sie können den Genehmigungsstatus eines Objekts in den folgenden Abschnitten des Objekts einsehen:

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Updates </td> 
   <td> <p>Zeigt alle Genehmigungsstatus an, wenn sie auftreten. Der Genehmigungsstatus wird zusammen mit anderen Status im Abschnitt <strong>Aktualisierungen</strong> angezeigt.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Genehmigungen</td> 
   <td> <p>Zeigt detailliertere Informationen zum Genehmigungsprozess an, z. B. jede Phase des Genehmigungsprozesses und ob die genehmigenden Personen die Genehmigung erteilt haben.</p> </td> 
  </tr> 
 </tbody> 
</table>

### Im Bereich Aktualisierungen können Sie einen Genehmigungsstatus anzeigen {#use-the-updates-area-to-view-an-approval-status}

Wenn eine Genehmigung für ein Projekt, eine Aufgabe oder ein Problem initiiert wird, wird auf der Registerkarte **Aktualisierungen** des Objekts ein Status angezeigt, der den Genehmigungsstatus angibt. Ein neuer Status wird immer dann angezeigt, wenn das Objekt den Genehmigungsprozess durchläuft. Dazu gehören die folgenden Ereignisse:

* Für ein Objekt wird ein Genehmigungsprozess gestartet. Der Genehmigungsprozess wird gestartet, wenn der Status geändert wird.
* Das Objekt wird abgelehnt
* Das Objekt wurde genehmigt

>[!TIP]
>
>Wenn eine Genehmigung auf eine Aufgabe angewendet wird, werden die Genehmigungsaktualisierungen auf der Registerkarte Aktualisierungen der Aufgabe angezeigt und nicht auf der Registerkarte Aktualisierungen des Projekts, in dem sich die Aufgabe befindet.

### Im Bereich Genehmigungen können Sie einen Genehmigungsstatus anzeigen. {#use-the-approvals-area-to-view-an-approval-status}

Sie erhalten Einblick in die Position einer Aufgabe oder eines Problems, an der bzw. dem Sie gerade arbeiten, im Genehmigungsprozess. Sie können die folgenden Informationen anzeigen:

* Die Phase des Genehmigungsprozesses
* Welche genehmigenden Personen haben es bereits genehmigt?
* Welche genehmigenden Personen haben es noch nicht genehmigt?

So zeigen Sie den aktuellen Status an, in dem sich eine Aufgabe oder ein Problem im Genehmigungsprozess befindet:

1. Zu dem Projekt, der Aufgabe oder dem Problem gehen, mit dem/dem die Genehmigung verknüpft ist.
1. Klicken Sie im linken Bedienfeld auf **Genehmigungen**.

   Die Registerkarte Genehmigungen enthält vollständige Informationen zu allen früheren Genehmigungspfaden und -schritten. Sie können genau sehen, wer eine Entscheidung über die Genehmigung getroffen hat oder ob die Genehmigung für ein Team, ein Aufgabengebiet oder einen Benutzer festgelegt ist.

   ![Registerkarte „Genehmigungen“ erweitert](assets/approvals-tab-expanded-on-issue-nwe-350x320.png)

   Informationen zum Erstellen eines Genehmigungsprozesses finden Sie unter [Erstellen eines Genehmigungsprozesses für Arbeitselemente](../../administration-and-setup/customize-workfront/configure-approval-milestone-processes/create-approval-processes.md).
