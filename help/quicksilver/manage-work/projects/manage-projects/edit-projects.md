---
product-area: projects
navigation-topic: manage-projects
title: Projekte bearbeiten
description: Sie können ein Projekt in Adobe Workfront so oft wie nötig bearbeiten. Idealerweise sollten Sie ein Projekt bearbeiten, wenn sich das Projekt im Status Planung befindet. In diesem Artikel wird beschrieben, wie Sie nach einem Projekt suchen, es suchen und bearbeiten können, wenn Sie dazu berechtigt sind.
author: Alina
feature: Work Management, Projects
role: User
exl-id: a6a1f178-189a-4c41-835b-7726081a2b49
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: https://experienceleague.adobe.com/MnBBlX0pGftQLRqy6tLxUpIezwXo9zPczxo65FpxneI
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
  - id: ce22a157-dd2c-405f-b740-c2f204bb4c1a
    internal-label: Timesheets
  - id: d87de1f9-8e24-4c4d-aa4c-a403075091a1
    internal-label: Custom forms
  - id: f0dd7b45-76b5-49d4-afe3-39f436b6fbd3
    internal-label: Projects
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 473ca817dc86415a268b95428abe20f34539c8c9
workflow-type: tm+mt
source-wordcount: '8298'
ht-degree: 2%
---
# Bearbeiten von Projekten

<!--Audited: 07/2024-->

<!--
<span class="preview">The highlighted information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>
-->

<!--
<p>***Linked to many articles,</p>
<p>The Resource Pools part also duplicates in the "Working with Resource Pools" article </p>
<p>The Update Type section is also documented in Selecting the Project Update Type article</p>
<p>Keep the reference link to the other article that also documents the Update Type) </p>
<p>(NOTE 2: information described here also exists in these articles:</p>
<p>** Project Overview area</p>
<p>**Manage project Finance area</p>
<p>If you need to update just one field, check to see if that field is also listed there and update in both places.)</p>
</div>
-->

Sie können ein Projekt in Adobe Workfront so oft wie nötig bearbeiten. Es wird empfohlen, Projekte nur minimal zu bearbeiten, wenn sich ihr Status in „Aktuell“ ändert, um Verwirrung zu vermeiden, indem Sie Benachrichtigungen über die Änderungen an das gesamte Projekt-Team senden.

Idealerweise sollten Sie ein Projekt bearbeiten, wenn sich das Projekt im Status Planung befindet. Informationen zum Projektteam finden Sie in der [Übersicht über das Projektteam](../../../manage-work/projects/planning-a-project/project-team-overview.md).

## Zugriffsanforderungen

+++ Erweitern, um die Zugriffsanforderungen für die in diesem Artikel beschriebene Funktionalität anzuzeigen.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Adobe Workfront-Paket</td> 
   <td> <p>So legen Sie Wechselkurse auf Systemebene für das Projekt fest und behalten die Projekt-Abrechnungssätze bei: Workflow Ultimate</p>
      <p>So bearbeiten Sie alle anderen Einstellungen: Beliebiges Workfront- oder Workflow-Paket</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Adobe Workfront-Lizenz</td> 
   <td><p>Standard</p> 
   <p>Abo</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Konfigurationen der Zugriffsebene</td> 
   <td> <p>Zugriff auf Projekte bearbeiten</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Objektberechtigungen</td> 
   <td> 
     <p>Verwalten von Berechtigungen für ein Projekt</p> 
     </td> 
  </tr> 
 </tbody> 
</table>

*Weitere Informationen zu den Informationen in dieser Tabelle finden Sie unter [Zugriffsanforderungen in der Dokumentation zu Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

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
   <td><p>New: Standard </p> 
   Or
   <p>Current: Plan </p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Access level configurations</td> 
   <td> <p>Edit access to Projects</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Object permissions</td> 
   <td> 
     <p>Manage permissions to a project </p> 
     </td> 
  </tr> 
 </tbody> 
</table>

*For more detail about the information in this table, see [Access requirements in Workfront documentation](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).
-->

## Einschränkungen beim Bearbeiten von Projekten

Es gibt einige Einschränkungen, die Sie möglicherweise daran hindern, Projekte zu bearbeiten.

Beachten Sie beim Bearbeiten von Projekten Folgendes:

* Projekte, die sich in einem Genehmigungsprozess befinden, können nicht bearbeitet werden, es sei denn, die Zeit wird protokolliert und der Status wird geändert.
* Sie können Dokumente oder Vorlagen nur dann an ein Projekt anhängen, das den Status „Abgeschlossen“, „Eingestellt“ oder „Ausstehende Genehmigung“ hat, wenn diese Funktion von Ihrem Workfront-Administrator oder einem Gruppenadministrator im Bereich „Projektvoreinstellungen“ aktiviert wurde. Informationen zum Festlegen von Projektvoreinstellungen finden Sie unter [Systemweite Projektvoreinstellungen konfigurieren](../../../administration-and-setup/set-up-workfront/configure-system-defaults/set-project-preferences.md).
* Sie können nur die folgenden Informationen zu einem Projekt mit dem Status „Eingestellt“ oder „Abgeschlossen“ bearbeiten:

  * Bestehende Ausgaben ändern.
  * Hinzufügen, Entfernen oder Bearbeiten benutzerdefinierter Formulare.

## Bearbeiten eines Projekts

Durch die Bearbeitung eines Projekts können Sie Informationen und Einstellungen für das Projekt sowie Aufgaben und Probleme im Projekt ändern.

Einige in diesem Artikel erwähnte Einstellungen können durch ihren Status in der Vorlage, aus der das Projekt erstellt wurde, von ihrem Standardstatus abweichen.

Informationen zum Bearbeiten von Vorlagen finden Sie unter [Projektvorlagen bearbeiten](../../../manage-work/projects/create-and-manage-templates/edit-templates.md).

Informationen zum Erstellen eines Projekts über eine Vorlage finden Sie unter [Erstellen eines Projekts über eine Vorlage](/help/quicksilver/manage-work/projects/create-projects/create-project-from-template.md).

{{step1-to-projects}}

1. (Optional) Klicken Sie auf **Projekte, an denen ich mitwirke** oder **Projekte, an denen ich besitze** in der oberen rechten Ecke, um Projekte anzuzeigen, bei denen Sie der Eigentümer sind, oder Projekte, bei denen Sie Teil des Projektteams sind.

   ![Projekte auf meinen eigenen Schaltflächen](assets/projects-on-my-own-buttons-350x302.png)

   >[!NOTE]
   >
   >Als Gruppenadministrator können Sie die Projekte Ihrer Gruppe sowohl im Bereich Gruppen als auch im Bereich Projekte anzeigen und bearbeiten. Weitere Informationen finden Sie unter [Erstellen und Ändern der Projekte einer Gruppe](../../../administration-and-setup/manage-groups/work-with-group-objects/create-and-modify-a-groups-projects.md).

1. Klicken Sie auf den Namen des Projekts, das Sie bearbeiten möchten, um die Projektseite zu öffnen.

1. (Optional) Um eingeschränkte Informationen zu einem Projekt zu bearbeiten, klicken Sie im linken Bedienfeld auf **Projektdetails**. Wenn Sie alle Informationen zum Projekt bearbeiten möchten, fahren Sie mit Schritt 5 fort. <!--accurate?!-->

   ![Projektdetails erweitert](assets/nwe-project-details-expanded-350x298.png)

   >[!NOTE]
   >
   >Je nachdem, wie Workfront-Admins oder Gruppenadmins Ihre Layout-Vorlage geändert haben, werden die Felder im Bereich Projektdetails möglicherweise neu angeordnet oder nicht angezeigt. Weitere Informationen finden Sie unter [Anpassen der Detailansicht mithilfe einer Layout-Vorlage](../../../administration-and-setup/customize-workfront/use-layout-templates/customize-details-view-layout-template.md).

   Um Informationen im Abschnitt **Details** zu bearbeiten, gehen Sie wie folgt vor:

   1. (Optional) Klicken Sie auf das Symbol **Alle reduzieren** ![Alle reduzieren](assets/collapse-icon.png) in der oberen rechten Ecke, um alle Bereiche zu reduzieren.
   1. (Optional und bedingt) Wenn ein Bereich reduziert ist, klicken Sie auf den **Nach rechts zeigenden Pfeil** ![Nach rechts zeigenden Pfeil](assets/right-pointing-arrow.png) neben jedem Bereich, um den Bereich zu erweitern, den Sie bearbeiten möchten. Oder klicken Sie auf den **nach rechts zeigenden Pfeil** in der oberen rechten Ecke, um alle Bereiche zu erweitern.

      Weitere Informationen zum Bearbeiten von Informationen auf der Registerkarte Projektdetails finden Sie in den folgenden Artikeln:

      * [Informationen im Projektübersichtsbereich verwalten](../../../manage-work/projects/manage-projects/understand-project-overview-area.md)
      * [Verwalten von Informationen im Bereich für Projektfinanzen](../../../manage-work/projects/project-finances/manage-project-finance-area.md)

   1. (Optional) Um ein benutzerdefiniertes Formular anzuhängen, geben Sie zunächst den Namen eines Formulars in das Feld **Benutzerdefiniertes Formular hinzufügen** ein, wählen Sie es aus, wenn es in der Liste angezeigt wird, und klicken Sie dann auf **Änderungen speichern**.
   1. (Optional) Klicken Sie auf das Symbol **Exportieren**-Symbol ![Exportieren](assets/export.png), um die Informationen zu Übersicht und benutzerdefinierten Formularen in eine PDF-Datei zu exportieren, und klicken Sie dann auf **Exportieren**. Select aus dem Folgenden:

      * Select - alle (wird nur angezeigt, wenn mindestens ein benutzerdefiniertes Formular angehängt ist)
      * Übersicht
      * Der Name eines oder mehrerer benutzerdefinierter Formulare

      Die PDF-Datei wird auf Ihren Computer heruntergeladen.

      ![Auswahlfeld „Problemdetails exportieren“ mit Exportschaltfläche](assets/export-issue-details-selection-box-with-export-button-350x418.png)

      Weitere Informationen finden Sie unter [Exportieren von benutzerdefinierten Formularen und Objektdetails](../../../workfront-basics/work-with-custom-forms/export-custom-forms-details.md).

   Um Informationen zu den im Abschnitt Projektdetails angezeigten Feldern zu erhalten, fahren Sie mit dem Bearbeiten des Projekts im Feld Projekt bearbeiten wie unten beschrieben fort.
1. Um alle Informationen zum Projekt zu bearbeiten, klicken Sie auf das Menü **Mehr** ![Mehr](assets/qs-more-menu.png) neben dem Namen des Projekts und dann auf **Bearbeiten**.

   ODER

   Wählen Sie aus einer Projektliste ein oder mehrere Projekte aus und klicken Sie dann oben in der Liste auf das Symbol **Bearbeiten** ![Bearbeiten](assets/edit-icon.png).

   Weitere Informationen zur Massenbearbeitung von Projekten finden Sie im Abschnitt [Projekte stapelweise bearbeiten](#edit-projects-in-bulk) in diesem Artikel.

   Das Feld **Projekt bearbeiten** wird geöffnet.

   >[!IMPORTANT]
   >
   >Sie müssen über Verwaltungsberechtigungen für das Projekt verfügen, um die Option Bearbeiten anzeigen zu können.

   Alle Projektfelder sind im Feld Projekt bearbeiten verfügbar und werden nach den im linken Bedienfeld aufgelisteten Bereichen gruppiert.

   >[!NOTE]
   >
   >Je nachdem, wie der Workfront-Administrator oder der Gruppenadministrator Ihre Layout-Vorlage geändert hat, werden die Bereiche im linken Bereich des Felds Projekt bearbeiten oder die in diesen Bereichen aufgelisteten Felder möglicherweise neu angeordnet oder nicht angezeigt. Weitere Informationen finden Sie unter [Anpassen der Detailansicht mithilfe einer Layout-Vorlage](../../../administration-and-setup/customize-workfront/use-layout-templates/customize-details-view-layout-template.md).

1. (Bedingt) Wenn Sie auf das Menü **Mehr** und dann auf **Bearbeiten** geklickt haben, aktualisieren Sie die Informationen in einem der folgenden Bereiche, die im linken Bedienfeld aufgeführt sind:

   * [Projektname](#project-name)
   * [Übersicht](#overview)
   * [Benutzerdefinierte Formulare](#custom-forms)
   * [Finanzen](#finance)
   * [Projekteinstellungen](#project-settings)
   * [Aufgabeneinstellungen](#task-settings)
   * [Problemeinstellungen](#issue-settings)
   * [Zugriff](#access)
   * [Kommentar](#comment)


   >[!NOTE]
   >
   >Je nachdem, wie Ihr Workfront-Administrator Ihre Layout-Vorlage für den Detailbereich des Projekts einrichtet, können die Abschnitte und Felder im Feld Projekt bearbeiten in Ihrer Umgebung unterschiedlich sein. Weitere Informationen finden Sie unter [Anpassen der Detailansicht mithilfe einer Layout-Vorlage](../../../administration-and-setup/customize-workfront/use-layout-templates/customize-details-view-layout-template.md).

### Projektname {#project-name}

1. Beginnen Sie mit der Bearbeitung Ihres Projekts wie oben beschrieben.
1. Klicken Sie im linken Bedienfeld auf **Projektname**.

   ![Projektnamenbereich im Feld „Projekt bearbeiten“](assets/nwe-project-name-in-edit-project-box-350x125.png)

1. Aktualisieren Sie den Namen des Projekts.

   Der Projektname kann nicht bearbeitet werden, wenn Projekte stapelweise bearbeitet werden.

### Übersicht {#overview}

1. Beginnen Sie mit der Bearbeitung Ihres Projekts wie oben beschrieben.
1. Klicken Sie im linken Bedienfeld auf **Übersicht**.

   ![Übersichtsbereich im Projekt-Bearbeitungsfeld](assets/nwe-overview-in-edit-project-box-350x172.png)

1. Aktualisieren Sie die folgenden Informationen zum Projekt:

   <table style="table-layout:auto"> 
      <col> 
      <col> 
      <tbody> 
      <tr> 
         <td role="rowheader"><strong>Beschreibung</strong> </td> 
         <td> <p>Fügen Sie zusätzliche Informationen über das Projekt hinzu.</p> </td> 
      </tr> 
      <tr> 
         <td role="rowheader"><strong>Status</strong> </td> 
         <td> <p>Select : Der Status des Projekts. Sie können ein Projekt nicht als abgeschlossen markieren, bevor alle Aufgaben und Probleme abgeschlossen sind. Informationen zum Projektstatus finden Sie unter <a href="../../../administration-and-setup/customize-workfront/creating-custom-status-and-priority-labels/project-statuses.md" class="MCXref xref">Zugriff auf die Liste der Systemprojektstatus</a></p> </td> 
      </tr> 
      <tr> 
         <td role="rowheader"><strong>Priorität</strong> </td> 
         <td> <p> <p>Dies ist nur eine visuelle Markierung, mit der Sie Ihre Projekte nach Priorität ordnen können.</p> <p>Je nach den vom Workfront-Administrator ausgewählten Projektvoreinstellungen können die Namen der Prioritäten für Sie unterschiedlich sein. Weitere Informationen zum Bearbeiten von Prioritäten finden Sie unter <a href="../../../administration-and-setup/customize-workfront/creating-custom-status-and-priority-labels/create-customize-priorities.md" class="MCXref xref">Prioritäten erstellen und anpassen</a></p> </p> </td> 
      </tr> 
      <tr> 
         <td role="rowheader"><strong>URL</strong> </td> 
         <td> <p>Geben Sie einen Weblink an, der sich auf Informationen zu diesem Projekt bezieht.</p> </td> 
      </tr> 
      <tr> 
         <td role="rowheader"><strong>Bedingungstyp</strong> </td> 
         <td> <p>Select zwischen den folgenden Bedingungstypen: 
         <ul> 
         <li><strong>Manuell:</strong> Der Projektbesitzer legt die Bedingung für das Projekt manuell fest.</li> 
         <li><strong>Fortschrittsstatus:</strong> Workfront legt die Bedingung automatisch anhand des Fortschrittsstatus von Aufgaben auf dem kritischen Pfad fest. Weitere Informationen zum Verstehen des Fortschrittsstatus finden Sie unter <a href="../../../manage-work/tasks/task-information/task-progress-status.md" class="MCXref xref">Übersicht über den Aufgabenstatus</a>.</li> 
         </ul><p>Der Workfront-Administrator<span> oder ein Gruppenadministrator</span> wählt den Standard für die Berechnung der Projektbedingung für Ihr System <span> oder Ihre Gruppe </span> aus. Informationen zum Festlegen von Projektstandards finden Sie unter <a href="../../../administration-and-setup/set-up-workfront/configure-system-defaults/set-project-preferences.md" class="MCXref xref">Systemweite Projektvoreinstellungen konfigurieren</a>. </p></p> </td> 
      </tr> 
      <tr> 
         <td role="rowheader"><strong>Bedingung</strong> </td> 
         <td> <p> <p>(Wird nur angezeigt, nachdem Sie <strong>Manuell</strong> für den <strong>Bedingungstyp</strong> ausgewählt haben): Select verfügt über eine Bedingung, die angibt, wie das Projekt verläuft. </p> <p>Informationen dazu, wie Projektbedingungen automatisch oder manuell festgelegt werden können, finden Sie unter <a href="../../../manage-work/projects/manage-projects/project-condition-and-condition-type.md" class="MCXref xref">Übersicht über Projektbedingung und Bedingungstyp</a></p> </p> </td> 
      </tr> 
      <tr> 
         <td role="rowheader"><strong>Zeitplanmodus</strong> </td> 
         <td> <p>Geben Sie an, ob das Projekt ab dem Startdatum oder ab dem Abschlussdatum geplant ist. Diese Auswahl bestimmt die geplanten Termine der Aufgaben im Projekt. 
         <ul> 
         <li><strong>Startdatum</strong>: Die erste Aufgabe des Projekts hat standardmäßig dasselbe geplante Startdatum wie das Projekt. Informationen zum geplanten Startdatum der Aufgabe finden Sie unter <a href="../../../manage-work/tasks/task-information/task-planned-start-date.md" class="MCXref xref">Übersicht über das geplante Startdatum der Aufgabe</a>. Die Zeitleiste des Projekts berechnet sich aus dem Start- und Abschlussdatum des Projekts und wird vom System auf der Grundlage der Dauer aller Aufgaben berechnet. </li> 
         <li><strong>Abschlussdatum</strong>: Die letzte Aufgabe des Projekts hat dasselbe geplante Abschlussdatum wie das Projekt. Die Zeitleiste des Projekts berechnet sich anhand des Abschlussdatums, und das Startdatum des Projekts wird vom System berechnet, indem die Dauer aller Aufgaben vom Abschlussdatum des Projekts abgezogen wird. </li> 
         </ul><p>Ihr Workfront-Administrator<span> oder ein Gruppenadministrator</span> wählt die Standardeinstellung für den Zeitplanmodus für Ihr System oder Ihre Gruppe aus. Informationen zum Festlegen von Projektstandards finden Sie unter <a href="../../../administration-and-setup/set-up-workfront/configure-system-defaults/set-project-preferences.md" class="MCXref xref">Systemweite Projektvoreinstellungen konfigurieren</a>.</p></p> </td> 
      </tr> 
      <tr> 
         <td role="rowheader"><strong>Geplantes Startdatum und Uhrzeit</strong> </td> 
         <td> <p> <p>Geben Sie das Datum an, an dem Sie <strong>Ab Startdatum planen</strong> auswählen. <br></p> <p>Dies ist ein schreibgeschütztes Feld, wenn Sie <strong>Zeitplan ab Abschlussdatum</strong> auswählen.<br></p> </p> </td> 
      </tr> 
      <tr> 
         <td role="rowheader"><strong>Geplantes Abschlussdatum und -zeit</strong> </td> 
         <td> <p>Geben Sie das Datum an, an dem Sie <strong>Zeitplan ab Abschlussdatum</strong> auswählen. </p> <p>Dies ist ein schreibgeschütztes Feld, wenn Sie <strong>Zeitplan ab Startdatum</strong> auswählen.<br></p> </td> 
      </tr> 
      <tr> 
      <td role="rowheader"><strong>Portfolio</strong></td> 
      <td>Geben Sie eine Portfolio an, zu der das Projekt gehört. Sie müssen zunächst eine Portfolio erstellen, bevor sie in der Dropdown-Liste angezeigt wird. Einem Projekt können nur aktive Portfolios zugeordnet werden. Weitere Informationen zum Erstellen von Portfolios finden Sie unter <a href="../../../manage-work/portfolios/create-and-manage-portfolios/create-portfolios.md" class="MCXref xref">Erstellen eines Portfolios </a>.
      <p><b>NOTIZEN</b></p>
      <ul>
      <li>Sie müssen über Verwaltungsberechtigungen für das Portfolio verfügen, um es zum Projekt hinzufügen oder daraus entfernen zu können.</li>
      <li>Wenn Ihr Unternehmen sowohl den alten Workfront-Speicher als auch den Adobe-Cloud-Speicher verwendet, können Sie Aufgaben zwischen Projekten verschieben oder kopieren, die dasselbe Speichermodell verwenden. Sie können auch Aufgaben aus einem alten Workfront-Speicherprojekt in ein Adobe-Cloud-Speicherprojekt verschieben oder kopieren. Sie können keine Aufgaben aus einem Adobe Cloud-Speicherprojekt in ein Legacy-Workfront-Speicherprojekt verschieben oder kopieren. Weitere Informationen finden Sie unter <a href="/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md#object-portability">Objektportabilität</a> in <a href="/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md">Unterschiede im Adobe Cloud-Speicher</a>.</li>
      <li>Sie können kein älteres Speicherprojekt in ein Adobe-Cloud-Speicherportfolio oder -Programm oder ein Adobe-Cloud-Speicherprojekt in ein älteres Portfolio oder Programm verschieben.</li>
      </ul> <p>Ihre Workfront-Instanz verfügt möglicherweise nicht über beide Arten von Dokumentspeicher.</p>
      Weitere Informationen finden Sie unter <a href="/help/quicksilver/manage-work/projects/manage-projects/manage-documents-on-projects.md">Übersicht über die Dokumentverwaltung für Projekte und zugehörige Objekte</a>. 
      </td> 
      </tr> 
      <tr> 
         <td role="rowheader"><strong>Programm</strong></td> 
         <td> <p>Wenn Sie eine Portfolio für das Projekt ausgewählt haben, geben Sie ein Programm für das Projekt an. Einige Portfolios verfügen möglicherweise nicht über Programme. Sie müssen zuerst ein Programm erstellen, bevor es in dieser Dropdown-Liste angezeigt wird. Einem Projekt können nur aktive Programme zugeordnet werden. </p> <p>Weitere Informationen zum Erstellen von Programmen finden Sie unter <a href="../../../manage-work/portfolios/create-and-manage-programs/create-program.md" class="MCXref xref">Programm erstellen</a>.</p> 
      <p><b>NOTIZEN</b></p>
      <ul>
      <li>Sie müssen über Verwaltungsberechtigungen für das Programm verfügen, um es zum Projekt hinzufügen oder entfernen zu können.</li>
      <li>Wenn Ihr Unternehmen sowohl Workfront als auch Adobe Cloud Storage für Dokumente verwendet, können Sie kein Legacy-Workfront-Speicherprojekt mit einem Adobe Cloud Storage-Programm verknüpfen. Auch das Gegenteil ist wahr. Ihre Workfront-Instanz verfügt möglicherweise nicht über beide Arten von Dokumentspeicher. Programme übernehmen den Speichertyp aus dem Portfolio, zu dem sie gehören. </li></ul>

   Weitere Informationen finden Sie unter <a href="/help/quicksilver/manage-work/projects/manage-projects/manage-documents-on-projects.md">Übersicht über die Dokumentverwaltung für Projekte und zugehörige Objekte</a>.

   </td> 
      </tr> 
      <tr> 
         <td role="rowheader"><strong>Gruppe</strong></td> 
         <td> <p> <p>Geben Sie den Namen der mit dem Projekt verknüpften Gruppe an. </p>Dies ist ein Pflichtfeld. Sie können kein Projekt haben, das keiner Gruppe zugeordnet ist. </p> <p>Sie können sicherstellen, dass Sie die richtige Gruppe auswählen, indem Sie den Mauszeiger darüber bewegen und auf das Informationssymbol <img src="assets/info-icon.png"> klicken, das neben der Gruppe angezeigt wird. Dadurch wird eine QuickInfo angezeigt, die Informationen über die Gruppe auflistet, wie z. B. die Hierarchie der darüber liegenden Gruppen und deren Administratoren.</p> Standardmäßig wird eine der folgenden Gruppen bei der Erstellung automatisch einem Projekt zugeordnet, es sei denn, Sie geben eine andere Gruppe an:</p> 
         <ul> 
         <li> <p><span>Wenn das Projekt im Bereich „Projekte“ erstellt wird, wird die Hauptgruppe des Projekterstellers mit dem Projekt verknüpft.</span> </p> <p>Dies gilt auch, wenn das Projekt über den Abschnitt Projekte in einem Portfolio oder Programm erstellt wird.</p> </li> 
         <li> <p>Wenn das Projekt auf der Hauptseite einer Gruppe im Bereich Setup erstellt wird, wird diese Gruppe mit dem Projekt verknüpft.</p> </li> 
         </ul> </p> <p> <img src="assets/group-details-widget-350x351.png" style="width: 350;height: 351;"> </p> 
         <p><b>NOTIZEN</b></p>
         <ul>
         <li><p>Wenn das Projekt bzw. seine Aufgaben oder Probleme mit einem benutzerdefinierten Status auf Gruppenebene verknüpft sind, kann eine Änderung der Gruppe des Projekts dazu führen, dass sich der Status des Projekts bzw. der Aufgaben oder Probleme so ändert, dass er mit der neuen Gruppe übereinstimmt.</p></li>
         <li><p>Wenn das Projekt bzw. seine Aufgaben oder Probleme bereits mit einem Genehmigungsprozess auf Gruppenebene unter Verwendung benutzerdefinierter Status auf Gruppenebene verknüpft sind, kann eine Änderung der Gruppe zu einem Konflikt zwischen den Genehmigungsstatus der vorherigen Gruppe und den auf Systemebene vorhandenen Status führen.</p>
         <p>Erwägen Sie, die Genehmigungsprozesse auf Gruppenebene für das Projekt oder seine Aufgaben oder Probleme zu entfernen, bevor Sie die Gruppe aktualisieren.</p>
         <p>Informationen zum Erstellen von Genehmigungsprozessen auf Gruppenebene finden Sie unter <a href="../../../administration-and-setup/manage-groups/work-with-group-objects/create-and-modify-groups-approval-processes.md" class="MCXref xref">Genehmigungsprozesse auf Gruppenebene</a>.</p>
         <p>Informationen zum Erstellen eines benutzerdefinierten Status auf Gruppenebene finden Sie unter <a href="../../../administration-and-setup/manage-groups/manage-group-statuses/create-or-edit-a-group-status.md" class="MCXref xref">Erstellen oder Bearbeiten eines Gruppenstatus</a></p></li></ul> </td> 
      </tr> 
      <tr> 
         <td role="rowheader"><strong>Unternehmen</strong> </td> 
         <td> <p>Geben Sie eine Firma an, die mit dem Projekt verknüpft ist. Sie müssen eine Firma erstellen, bevor Sie sie mit einem Projekt verknüpfen können. Einem Projekt können nur aktive Unternehmen zugeordnet werden. Informationen zum Erstellen von Unternehmen finden Sie unter <a href="../../../administration-and-setup/set-up-workfront/organizational-setup/create-and-edit-companies.md" class="MCXref xref">Erstellen und Bearbeiten von Unternehmen</a>.</p> </td> 
      </tr> 
      <tr> 
         <td role="rowheader"><strong>Projektbesitzer</strong> </td> 
         <td> <p>Beginnen Sie mit der Eingabe des Namens eines Benutzers, um ihn zum Projekt hinzuzufügen, und wählen Sie ihn aus, wenn er in der Liste angezeigt wird. Der Benutzer wird dem Projekt-Team hinzugefügt und erhält automatisch Verwaltungsberechtigungen für das Projekt. Der Benutzer, der als Projektbesitzer festgelegt ist, muss ein aktiver Workfront-Benutzer sein.</p>
         </td> 
      </tr> 
      <tr> 
         <td role="rowheader"><strong>Projektsponsor</strong> </td> 
         <td> <p>Beginnen Sie mit der Eingabe des Namens eines Benutzers, um ihn zum Projekt hinzuzufügen, und wählen Sie ihn aus, wenn er in der Liste angezeigt wird. Der Benutzer wird dem Projekt-Team hinzugefügt und erhält automatisch Ansichtsberechtigungen für das Projekt. Der Benutzer, der als Projektsponsor festgelegt ist, muss ein aktiver Workfront-Benutzer sein.<br></p> </td> 
      </tr> 
      <tr> 
         <td role="rowheader"><strong>Ressourcenmanager</strong> </td> 
         <td> <p> Geben Sie die Namen der Benutzer ein, die dem Projekt hinzugefügt werden sollen, und wählen Sie sie aus, wenn sie in der Liste angezeigt werden. Die Benutzer werden dem Projekt-Team hinzugefügt und erhalten automatisch Verwaltungsberechtigungen für das Projekt, sodass sie den Aufgaben und Problemen im Projekt Ressourcen zuweisen können. Benutzer behalten die Verwaltungsberechtigungen für das Projekt bei, selbst wenn sie aus dem Feld Ressourcen-Manager entfernt werden. Sie können mehr als einen Ressourcen-Manager angeben.<br></p> </td> 
      </tr>

   <tr> 
         <td role="rowheader"><strong>Urheber des konvertierten Problems</strong> </td> 
         <td> <p> Standardmäßig wird dieses Feld automatisch mit dem Namen des Benutzers ausgefüllt, der das Problem erstellt hat, aus dem das Projekt konvertiert wurde. Sie können diesen Namen mit dem Namen eines anderen Benutzers in Workfront aktualisieren. <br></p> </td> 
      </tr>

   </tbody> 
      </table>

   >[!TIP]
   >
   >Beachten Sie beim Aktualisieren der Felder Projektbesitzer, Projektsponsor und Ressourcen-Manager den Avatar, die Primäre Rolle des Benutzers oder seine E-Mail-Adresse, um zwischen Benutzern mit identischen Namen zu unterscheiden.
   >
   >Benutzende müssen mindestens einem Aufgabengebiet zugeordnet sein, damit sie es beim Hinzufügen anzeigen können.
   >
   >Die Einstellung Kontaktinformationen anzeigen muss in Ihrer Zugriffsebene aktiviert sein, damit Benutzer die E-Mails von Benutzern anzeigen können. Weitere Informationen finden Sie unter [Benutzern Zugriff gewähren](../../../administration-and-setup/add-users/configure-and-grant-access/grant-access-other-users.md).

1. (Optional) Fahren Sie je nach den Informationen, die Sie ändern möchten, mit der Bearbeitung der folgenden Abschnitte fort

   ODER

   Klicken Sie auf **Speichern**.

### Benutzerdefinierte Formulare {#custom-forms}

Je nach Ihrer Zugriffsebene und Ihrer Berechtigung für das Projekt gibt es die folgenden Szenarien:

* Wenn Sie für das Projekt keine Bearbeitungsberechtigungen für benutzerdefinierte Formulare haben, können Sie die Felder in keinem der angehängten benutzerdefinierten Formulare bearbeiten. Sie können nur die Felder auf den benutzerdefinierten Formularen anzeigen, die an das Projekt angehängt sind.
* Wenn Sie Lesezugriff (und nicht Bearbeitungszugriff) auf einen Abschnitt in einem benutzerdefinierten Formular haben, können Sie die Felder in diesem Abschnitt nicht bearbeiten.
* Wenn Sie keinen Zugriff auf einen Abschnitt in einem der benutzerdefinierten Formulare haben, die an das Projekt angehängt sind, wird der Abschnitt nicht im Feld Projekt bearbeiten angezeigt.

Wenn Sie mehr als ein Projekt auswählen, um sie stapelweise zu bearbeiten, gibt es die folgenden Szenarien:

* Wenn Sie für mindestens eines der ausgewählten Projekte keine Berechtigung zum Bearbeiten eines benutzerdefinierten Formulars haben, können Sie die Felder in keinem der angehängten benutzerdefinierten Formulare bearbeiten. Sie können nur die Felder in den angehängten benutzerdefinierten Formularen anzeigen
* Wenn Sie Lesezugriff (und nicht Bearbeitungszugriff) auf einen Abschnitt in einem benutzerdefinierten Formular haben, können Sie die Felder in diesem Abschnitt nicht bearbeiten. Sie können nur die Felder in diesem Abschnitt anzeigen.
* Wenn Sie keinen Zugriff auf einen Abschnitt in einem der benutzerdefinierten Formulare haben, die an mindestens eines der Projekte angehängt sind, wird der Abschnitt nicht im Feld Projekte bearbeiten angezeigt.
* Wenn Pflichtfelder in einem der benutzerdefinierten Formulare an alle Projekte angehängt sind und Sie ein Feld auswählen, ohne es tatsächlich zu bearbeiten, müssen Sie Ihre Änderungen an diesem Feld verwerfen oder ihm Informationen hinzufügen, bevor Sie die ausgewählten Projekte speichern können. Wenn Sie kein erforderliches Feld auswählen, können Sie die ausgewählten Projekte speichern, auch wenn das erforderliche Feld leer ist.

Informationen zum Zugriff auf benutzerdefinierte Formulare finden Sie in den folgenden Artikeln:

* [Freigeben eines benutzerdefinierten Formulars](../../../administration-and-setup/customize-workfront/create-manage-custom-forms/share-access-to-a-custom-form.md)
* [Organisieren eines Formulars und Anzeige in der Vorschau](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/organize-a-form.md)

So bearbeiten Sie beim Bearbeiten eines Projekts Informationen zu benutzerdefinierten Formularen:

1. Beginnen Sie mit der Bearbeitung Ihres Projekts wie oben beschrieben.
1. Klicken Sie im linken Bedienfeld auf **Benutzerdefinierte Forms**.

   ![Benutzerdefinierte Formulare im Feld „Projekt bearbeiten“](assets/nwe-custom-forms-in-edit-project-box-350x170.png)

1. Klicken Sie auf das Feld **Benutzerdefiniertes Formular hinzufügen** und wählen Sie ein Formular aus der Liste aus, um es an das Projekt anzuhängen. Standardmäßig werden die ersten 40 Formulare in alphabetischer Reihenfolge angezeigt. Wenn das Formular nicht in der Liste angezeigt wird, fangen Sie an, seinen Namen einzugeben, und wählen Sie es aus, wenn es in der Liste angezeigt wird.

   >[!NOTE]
   >
   >Sie müssen die benutzerdefinierten Formulare erstellen, bevor sie in diesem Feld ausgewählt werden können. In der Liste werden nur aktive benutzerdefinierte Formulare angezeigt. Weitere Informationen zum Erstellen benutzerdefinierter Formulare finden Sie unter [Erstellen eines benutzerdefinierten Formulars](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/design-a-form.md). Sie können einem Projekt bis zu zehn benutzerdefinierte Formulare hinzufügen.


1. (Bedingt) Wenn Sie ein benutzerdefiniertes Formular an das Projekt angehängt haben, bearbeiten Sie alle Felder im Formular. Sie müssen alle erforderlichen Felder angeben, bevor Sie das Projekt speichern können.
1. (Optional) Klicken Sie auf das Symbol **X** rechts neben dem Namen eines benutzerdefinierten Formulars, um es zu entfernen, und klicken Sie dann auf **Entfernen**.
1. (Optional) Fahren Sie je nach den Informationen, die Sie ändern möchten, mit der Bearbeitung der folgenden Abschnitte fort

   ODER

   Klicken Sie auf **Speichern**.

### Finanzielle Details {#finance}

Je nach Ihrer Zugriffsebene und Ihrer Berechtigung für das Projekt gibt es die folgenden Szenarien:

* Wenn Sie für das Projekt über Anzeigeberechtigungen für Finanzdaten und allgemeine Finanzdaten verfügen, können Sie die Felder nur im Abschnitt Finanzen anzeigen. Die Felder in diesem Abschnitt können nicht bearbeitet werden.
* Wenn Sie für das Projekt über Bearbeitungsberechtigungen für Finanzdaten und allgemeine Finanzen verfügen, können Sie die Felder in diesem Abschnitt aktualisieren.

Wenn Sie mehr als ein Projekt auswählen, um sie stapelweise zu bearbeiten, gibt es die folgenden Szenarien:

* Wenn Sie mindestens ein Projekt auswählen, für das Sie über die Berechtigung „Allgemeine Finanzen anzeigen“ (anstelle von „Allgemeine Finanzen bearbeiten„) verfügen, können Sie die Felder in diesem Abschnitt nur für alle ausgewählten Projekte anzeigen. Die Felder im Abschnitt Finanzen können nicht stapelweise bearbeitet werden.
* Wenn Sie mindestens ein Projekt auswählen, für das Sie keine Finanzberechtigungen haben, wird dieser Abschnitt überhaupt nicht angezeigt.

So bearbeiten Sie Felder im Bereich Finanzen:

1. Beginnen Sie mit der Bearbeitung Ihres Projekts wie oben beschrieben.
1. Klicken Sie im linken Bedienfeld auf **Finanzen**.

   ![Finanzbereich im Projekt-Bearbeitungsfeld](assets/edit-project-finance-section.png)

1. Aktualisieren Sie die folgenden Finanzinformationen für das Projekt:

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr>
      <td><strong>Verwenden von datumswirksamen Wechselkursen aus dem System</strong></td>
      <td><p>Select : Mit dieser Option können Sie immer die datumswirksamen Wechselkurse auf Systemebene verwenden und Wechselkursüberschreibungen im Projekt verhindern.</p><p>Weitere Informationen zu Wechselkursen finden Sie unter <a href="../../../administration-and-setup/manage-workfront/exchange-rates/set-up-exchange-rates.md" class="MCXref xref">Wechselkurse einrichten</a>. </p></td> 
     </tr>
     <tr><td><strong>Wechselkursdatum</strong></td>
     <td><p>Wenn Sie die Option auswählen, um die datumswirksamen Wechselkurse aus dem System zu verwenden, müssen Sie auch ein Datum auswählen. Dieses Datum wird verwendet, um die Wechselkurse für geplante Kosten und Einnahmen zu definieren.</p><p>Beispiel: Wenn das Wechselkursdatum der 12. Februar ist, verwendet Workfront den Wechselkurs auf Systemebene vom 12. Februar für geplante Währungsumrechnungen der Kosten und des Umsatzes, auch wenn die geplanten Arbeiten an anderen Daten erfolgen.</p><p>Für Istkosten und Umsatz wird der Wechselkurs für das Datum verwendet, an dem die Stunden protokolliert werden.</p></td>
     </tr>
     <tr>
      <td><strong>Informationen zu Projektabrechnungssätzen beibehalten</strong></td>
      <td><p>Wenn Sie diese Option aktivieren, werden alle Zuweisungs-Abrechnungssätze dauerhaft auf den höchsten anwendbaren Satz aus der Abrechnungshierarchie eingefroren. Dies ist eine einmalige Auswahl, und Sie können die Option nicht deaktivieren, sobald das Projekt Arbeitsaufträge oder Stunden hat. Nach der Beibehaltung können Abrechnungssätze für Zuweisungen an keiner Stelle im Projekt geändert, bearbeitet oder überschrieben werden.</p></td>
     </tr>
     <tr data-mc-conditions=""> 
      <td role="rowheader"><strong>Währung</strong> </td> 
      <td> <p>Geben Sie die Währung für das Projekt an, wenn sie sich von der Standardwährung Ihres Systems unterscheidet. Sie können die Währung eines Projekts nicht ändern, wenn bereits Finanzinformationen zu dem Projekt vorhanden sind. Dieses Feld ist nicht sichtbar, wenn Sie nur die Standardwährung im System haben. </p> <p>Weitere Informationen zur Währung finden Sie unter <a href="../../../administration-and-setup/manage-workfront/exchange-rates/set-up-exchange-rates.md" class="MCXref xref">Wechselkurse einrichten</a>. </p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>Budget</strong> </td> 
      <td> Geben Sie ein Budget für das Projekt an. </td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>Leistungsindexmethode</strong> </td> 
      <td> <p>Select <b>Stundenbasiert</b> oder <b>Kostenbasiert</b>, um anzugeben, ob die Earned-Value-Metriken des Projekts (wie Kostenentwicklungsindex oder Estimated Actual Cost) anhand von Stunden oder Kosten berechnet werden. </p> <p>Weitere Informationen zur Leistungsindexmethode finden Sie unter <a href="../../../manage-work/projects/project-finances/set-pim.md" class="MCXref xref">Festlegen der Leistungsindexmethode (PIM)</a>. </p> <p>Ihr Workfront-Administrator<span> oder ein Gruppenadministrator</span> wählt die Standardeinstellung für die Leistungsindexmethode für Ihr System oder Ihre Gruppe aus. Informationen zum Festlegen von Projektstandards finden Sie unter <a href="../../../administration-and-setup/set-up-workfront/configure-system-defaults/set-project-preferences.md" class="MCXref xref">Systemweite Projektvoreinstellungen konfigurieren</a>.</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>Schätzung bei Abschluss</strong> </td> 
      <td> <p> <p>Geben Sie an, wie Workfront die Schätzung bei Abschluss (EAC) berechnen soll. </p>
      Wählen Sie aus den folgenden Optionen aus: 
      <ul><li><b>Kalkulation auf Projektebene</b></li>
      <li><b>Rollup aus Aufgaben/Teilaufgaben</b></li> </ul>
      <p>Weitere Informationen dazu, wie die Schätzung zum Abschluss berechnet wird, finden Sie unter <a href="../../../manage-work/projects/project-finances/calculate-eac.md" class="MCXref xref">Schätzung zum Abschluss berechnen (EAC)</a>.</p> <p>Der Workfront- oder Gruppenadministrator wählt die Standardeinstellung für Schätzung bei Abschluss für Ihr System oder Ihre Gruppe aus. Informationen zum Festlegen von Projektstandards finden Sie unter <a href="../../../administration-and-setup/set-up-workfront/configure-system-defaults/set-project-preferences.md" class="MCXref xref">Systemweite Projektvoreinstellungen konfigurieren</a>.</p> </p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>Geplanter Nutzen</strong> </td> 
      <td> <p>Schätzen Sie den geplanten Nutzen des Projekts. Dies wird im Business Case des Projekts und in Portfolio Optimizer verwendet. Weitere Informationen zum geplanten Nutzen eines Projekts finden Sie unter <a href="../../../manage-work/projects/project-finances/project-planned-benefit.md" class="MCXref xref">Übersicht über den geplanten Nutzen des Projekts</a>. Der geplante Nutzen eines Projekts wird bei der Berechnung des Nettowerts eines Projekts berücksichtigt. </p> <p>Weitere Informationen finden Sie unter <a href="../../../manage-work/portfolios/portfolio-optimizer/manage-projects-in-portfolio-optimizer.md" class="MCXref xref">Projekte verwalten im Portfolio Optimizer: Artikelindex</a> .<br></p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>Tatsächlicher Nutzen</strong> </td> 
      <td> <p>Schätzen Sie den tatsächlichen Nutzen des Projekts. Dies ist ein Währungsbetrag, der den Vorteil darstellt, den Ihr Unternehmen oder Ihre Abteilung nach Abschluss dieses Projekts erhalten würde. </p> </td> 
     </tr> 
      <tr> 
      <td role="rowheader"><strong>Fixkosten</strong> </td> 
      <td> <p>Geben Sie die Fixkosten für das Projekt an. Dies unterscheidet sich von den Lohnkosten, die aus den Stunden für das Projekt und den Ausgaben, die aus dem Betrag der Ausgaben für das Projekt stammen. Die Fixkosten eines Projekts werden bei der Berechnung des Nettowerts eines Projekts berücksichtigt und sind Teil der budgetierten Kosten.<br></p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>Festeinnahmen</strong> </td> 
      <td> <p>Geben Sie die Festeinnahmen für das Projekt an.<br></p> </td> 
     </tr> 
    </tbody> 
   </table>

1. (Optional) Fahren Sie je nach den Informationen, die Sie ändern möchten, mit der Bearbeitung der folgenden Abschnitte fort.

   ODER

   Klicken Sie auf **Speichern**.

### Projekteinstellungen {#project-settings}

1. Beginnen Sie mit der Bearbeitung Ihres Projekts wie oben beschrieben.
1. Klicken Sie im linken Bedienfeld auf **Projekteinstellungen**.

   ![Projekteinstellungen im Projektbearbeitungsfeld](assets/nwe-project-settings-in-edit-project-box-350x380.png)

1. Aktualisieren Sie die folgenden Informationen:

   <table style="table-layout:auto"> 
      <col> 
      <col> 
      <tbody> 
      <tr> 
      <td role="rowheader"><strong>Meilensteinpfad</strong> </td> 
       <td> <p>Select ist ein Meilensteinpfad für das Projekt. In der Liste werden nur aktive Meilensteinpfade angezeigt.</p> <p>Weitere Informationen zu Meilensteinpfaden finden Sie unter <a href="../../../administration-and-setup/customize-workfront/configure-approval-milestone-processes/create-milestone-path.md" class="MCXref xref">Meilensteinpfad erstellen</a>.</p> </td> 
      </tr> 
      <tr> 
      <td role="rowheader"><strong>Fertigstellungsmodus</strong> </td> 
      <td> <p>Steuert, wie das Projekt als Abgeschlossen markiert wird. Wählen Sie aus den folgenden Optionen aus: 
       <ul> 
       <li><p><strong>Automatisch</strong>: Das Projekt wird als abgeschlossen markiert, wenn alle Aufgaben und Probleme abgeschlossen sind.</p><p>Der Projektstatus wird nur dann automatisch in Abgeschlossen geändert, wenn der Projektstatus bei Abschluss der Aufgaben aktuell ist. </p></li> 
       <li><strong>Manuell</strong>: Sie müssen den Abschlussstatus für das Projekt manuell auswählen, wenn alle Aufgaben und Probleme abgeschlossen sind.</li> 
       </ul></p> </td> 
       </tr> 
       <tr> 
       <td role="rowheader"><strong>Zusammenfassung - Fertigstellungsmodus</strong></td> 
       <td> <p>Steuert, wie die übergeordneten Aufgaben als Abgeschlossen markiert werden. Wählen Sie aus den folgenden Optionen aus: 
       <ul> 
       <li><strong>Automatisch</strong>: Die übergeordneten Aufgaben werden als „Abgeschlossen“ markiert und ihr Prozentwert wird automatisch aktualisiert, wenn die untergeordneten Aufgaben abgeschlossen sind und der Prozentwert der abgeschlossenen untergeordneten Aufgaben aktualisiert wird. </li> 
       <li><strong>Manuell</strong>: Sie müssen den abgeschlossenen Prozentsatz und den Status der übergeordneten Aufgaben manuell aktualisieren, unabhängig davon, welche Änderungen an den untergeordneten Aufgaben vorgenommen wurden. Auf diese Weise können Sie eine übergeordnete Aufgabe als abgeschlossen markieren, auch wenn die Teilaufgaben noch nicht abgeschlossen sind. </li> 
       </ul></p> </td> 
       </tr> 
       <tr> 
       <td role="rowheader"><strong>Update-Typ</strong></td> 
       <td> <p>Steuert, wann die Änderungen, die Sie an der Projekt-Zeitleiste vornehmen, im Projekt oder in den übergeordneten Aufgaben gespeichert werden. Beispielsweise wird durch die folgenden Änderungen am Projekt-Trigger die Zeitleiste des Projekts aktualisiert: 
       <ul> 
       <li>Aktualisieren der Daten von Aufgaben</li> 
       <li>Vorgängerbeziehungen von Aufgaben ändern</li> 
       <li><p>Ändern Sie die hierarchischen Beziehungen, indem Sie zusätzlich zur Änderung der Aufgabenbeschränkung oder des Dauertyps Zuweisungen hinzufügen oder entfernen.</p><p>Wenn die Aufgaben aktualisiert werden, werden ihre übergeordneten Objekte (übergeordnete Aufgaben oder das Projekt) zu dem Zeitpunkt aktualisiert, der durch den Aktualisierungstyp angegeben wird. </p><p>Wenn die übergeordneten Objekte bei Auswahl von „Automatisch und bei Änderung“ oder „Nur Änderung“ nicht sofort nach der Änderung aktualisiert werden, aktualisieren Sie die Seite</p><p>Wählen Sie aus den folgenden Optionen aus: </p><p>- <strong>Automatisch und Bei Änderung</strong> (Standardeinstellung): Die Zeitleiste des Projekts wird jedes Mal aktualisiert, wenn eine Änderung im Projekt oder in einem anderen Projekt auftritt, von dem das Projekt abhängig ist (Bei Änderung). Die Zeitleiste des Projekts wird ebenfalls jede Nacht aktualisiert (automatisch).</p><p>Dies ist die empfohlene Einstellung für dieses Feld, da dadurch sichergestellt wird, dass das Projekt immer auf dem neuesten Stand ist.</p><p>Wenn Sie eine Aktion für eine Aufgabe oder ein Projekt durchführen, die bzw. das eine Neuberechnung der Zeitleiste Trigger, werden alle verfügbaren Daten sofort angezeigt, sodass Sie weiterarbeiten können. Bei Projekten mit mehr als 100 Aufgaben werden Datumsangaben, die längere Neuberechnungen erfordern, kurz als Fragezeichen angezeigt (zwischen 1 und 5 Sekunden oder bis zu einer Minute bei großen Projekten). Dies bedeutet, dass die Neuberechnung noch nicht abgeschlossen ist und sich die Daten ändern können.</p><p>- <strong>Nur ändern</strong>: Die Zeitleiste des Projekts wird jedes Mal aktualisiert, wenn eine Änderung im Projekt oder in einem anderen Projekt auftritt, von dem das Projekt abhängig ist. Sie können diese Option auswählen, wenn Änderungen nur selten im Projekt oder in anderen Projekten auftreten, von denen die Zeitleiste abhängig ist.</p><p>- <strong>Nur automatisch</strong>: Die Zeitleiste des Projekts wird jede Nacht aktualisiert. Die Zeitleiste wird nicht sofort nach den Änderungen aktualisiert.</p><p>Sie können diese Option auswählen, wenn an jedem Tag viele Änderungen im Projekt oder in anderen Projekten auftreten, von denen die Zeitleiste abhängig ist. Beachten Sie jedoch, dass Sie diese Einstellung gewählt haben, da das Projekt nicht gleichzeitig mit den Änderungen aktualisiert wird.</p><p>- <strong>Nur manuell</strong>: Die Zeitleiste des Projekts wird nur aktualisiert, wenn die Option zur Neuberechnung der Zeitleiste ausgewählt wird. Weitere Informationen zur manuellen Neuberechnung der Projekt-Zeitleiste finden Sie unter <a href="../../../manage-work/projects/manage-projects/recalculate-project-timeline.md" class="MCXref xref">Projektzeitleisten neu berechnen</a>. </p><p>Sie können diese Option auswählen, wenn Sie mehrere Änderungen am Projekt gleichzeitig vornehmen und die Neuberechnung der Zeitleiste nach allen Änderungen (und nicht nach jeder einzelnen Änderung) durchgeführt werden soll.</p></li> 
       </ul></p> </td> 
       </tr> 
       <tr> 
       <td role="rowheader"><strong>Zeitplan</strong> </td> 
       <td> <p>Select : Ein Zeitplan für Ihr Projekt. Dies sollte derselbe Zeitplan sein, der den meisten Personen zugewiesen wird, die an dem Projekt arbeiten. Sie müssen einen Zeitplan erstellen, bevor Sie ihn einem Projekt oder einem Benutzer zuweisen können. Wenn Sie in Ihrem System keine benutzerdefinierten Zeitpläne erstellt haben, wird der Standardzeitplan ausgewählt.</p> <p>Weitere Informationen zum Erstellen von Zeitplänen finden Sie unter <a href="../../../administration-and-setup/set-up-workfront/configure-timesheets-schedules/create-schedules.md" class="MCXref xref">Zeitplan erstellen</a>. </p> </td> 
       </tr> 
       <tr> 
       <td role="rowheader"><strong>Ausfallzeit für Benutzer</strong> </td> 
       <td> <p>Legt fest, ob die Ausfallzeit des Primären Verantwortlichen für eine Aufgabe die geplanten Termine für die Aufgabe im Projekt anpasst. </p><p>Ihr Workfront-Administrator<span> oder ein Gruppenadministrator</span> wählt den Standard für diese Einstellung für Ihr System <span> oder Ihre Gruppe </span> aus. Informationen zum Festlegen von Projektstandards finden Sie unter <a href="../../../administration-and-setup/set-up-workfront/configure-system-defaults/set-project-preferences.md" class="MCXref xref">Systemweite Projektvoreinstellungen konfigurieren</a>. </p><p>Select aus den folgenden Optionen:<br>-<strong>Auszeiten der Benutzenden in Aufgabendauer berücksichtigen</strong>: Bei Auswahl dieser Option werden die geplanten Termine der Aufgaben entsprechend der Auszeit des Primären Verantwortlichen der Aufgabe angepasst, wenn die Auszeit während der Aufgabendauer eintritt. </p><p>Wenn beispielsweise ein Vorgang mit der Einschränkung So bald wie möglich für den 1. Juni geplant ist, um ihn am 3. Juni abzuschließen, und der Primäre Verantwortliche für den 2. Juni eine Ausfallzeit markiert hat, sind bei Aktivierung dieser Option die geplanten Termine für den Vorgang der 1. Juni bis der 4. Juni. Je nach Aufgabenbeschränkung gibt es die folgenden Szenarien: </p> 
       <ul> 
       <li>Bei Aufgabenbeschränkungen, die sich auf die Planung ab einem Startdatum beziehen (So bald wie möglich, Früheste verfügbare Zeit, Start nicht früher als, Start nicht später als, Muss beginnen am), ändert sich das geplante Startdatum nicht, aber das geplante Abschlussdatum ändert sich.</li> 
       <li>Bei Aufgabenbeschränkungen, die sich auf die Planung ab einem Abschlussdatum beziehen (So spät wie möglich, Späteste verfügbare Zeit, Ende nicht früher als, Ende nicht später als, Muss abgeschlossen sein am), ändert sich das geplante Abschlussdatum nicht, aber das geplante Startdatum ändert sich.</li> 
       <li>Bei Aufgaben mit einer Beschränkung auf feste Termine ändern sich weder das geplante Start- noch das Abschlussdatum. </li> 
       </ul><p>Die Dauer der Aufgabe ändert sich nicht, wenn Sie diese Einstellung auswählen. Je nach Aufgabenbeschränkung ändern sich nur die geplanten Termine. Informationen zur Aufgabenbeschränkung finden Sie unter <a href="../../../manage-work/tasks/task-constraints/task-constraint-overview.md" class="MCXref xref">Übersicht über die Aufgabenbeschränkung</a>. </p><p>- <strong>Ausfallzeit der Benutzenden in Aufgabendauer ignorieren</strong>: Bei Auswahl dieser Option bleiben die geplanten Termine der Aufgaben im Projekt wie ursprünglich geplant, auch wenn der Primäre Zugewiesene der Aufgabe während der Aufgabendauer Ausfallzeiten hat. </p><p>Beachten Sie bei der Auswahl von Optionen für diese Einstellung Folgendes:</p> 
       <ul> 
       <li><p>Die Standardoption für diese Einstellung bei einem neuen Projekt entspricht der Projektvoreinstellung auf Systemebene. </p><p>Informationen zu den Projektvoreinstellungen auf Systemebene finden Sie unter <a href="../../../administration-and-setup/set-up-workfront/configure-system-defaults/set-project-preferences.md" class="MCXref xref">Konfigurieren von systemweiten Projektvoreinstellungen</a>. </p></li> 
       <li>Wenn Sie eine Vorlage an ein vorhandenes Projekt anhängen, wird die Einstellung im Projekt aktualisiert, damit sie mit der der Vorlage übereinstimmt. </li> 
       <li><p>Workfront entscheidet, welche Termine für geplante Aufgaben entsprechend dem Wert der Aufgabenbeschränkung der Aufgabe angepasst werden sollen. Je nachdem, was das ist, können entweder der geplante Start oder das geplante Abschlussdatum oder beide betroffen sein oder sogar gleich bleiben. Wenn beispielsweise eine Aufgabe eine Beschränkung für feste Termine aufweist, werden die Termine nicht angepasst, wenn der Primäre Verantwortliche Ausfallzeiten hat, selbst wenn <strong>Auszeiten von Benutzenden in Aufgabendauer berücksichtigen</strong> ausgewählt ist. </p></li> 
       </ul></td> 
      </tr> 
      <tr> 
       <td role="rowheader"><strong>Abgleichsmodus für Ressourcen</strong> </td> 
       <td> <p> <p>Wählen Sie aus den folgenden Optionen aus:</p> <p>- <strong>Manuell</strong>: Sie müssen Ihre Ressourcen manuell abgleichen (dies ist die Standardeinstellung)</p> <p>- <strong>Automatisch</strong>: Workfront gleicht Ihre Ressourcen ab.</p> <p>Weitere Informationen zum Abgleichen von Ressourcen finden Sie unter <a href="../../../manage-work/gantt-chart/use-the-gantt-chart/level-resources-in-gantt.md" class="MCXref xref">Ressourcen abgleichen im Gantt-Diagramm </a>.</p> </p> </td> 
      </tr> 
      <tr> 
       <td role="rowheader"><strong>Risiko</strong> </td> 
       <td> <p> <p>Definieren Sie den Risikograd Ihres Projekts. Das Risiko ist nur ein Indikator dafür, wie riskant ein Projekt sein kann. Sie können die Ausführung Ihrer Projekte nach der Risikostufe priorisieren.</p> <p> <p>Erwägen Sie die Auswahl aus den folgenden Risikostufen:</p> <p>- Sehr niedrig</p> <p>- niedrig</p> <p>- MEDIUM</p> <p>- Hoch</p> <p>- Sehr hoch</p> <p>Die Risikostufen, die Sie hier angeben, können nicht angepasst werden.</p> <p>Diese stehen nicht in Zusammenhang mit den potenziellen Risiken, die während der Lebensdauer eines Projekts auftreten könnten und die Sie auf der Registerkarte „Risiken“ des Projekts oder im Business Case aufzeichnen sollten. Informationen zu potenziellen Projektrisiken finden Sie unter <a href="../../../administration-and-setup/set-up-workfront/configure-system-defaults/edit-create-risk-types.md" class="MCXref xref">Risikotypen bearbeiten und erstellen</a>. </p> </p> </p> </td> 
      </tr> 
      <tr> 
       <td role="rowheader"><strong>Ressourcenpools</strong> </td> 
       <td> <p> <p>Geben Sie die dem Projekt zugeordneten Ressourcenpools an. Ressourcenpools sind Sammlungen von Benutzern, die gleichzeitig für den Abschluss eines Projekts benötigt werden und die Projektbudgetierung im Ressourcenplaner ermöglichen. Weitere Informationen zu Ressourcenpools finden Sie unter <a href="../../../resource-mgmt/resource-planning/resource-pools/work-with-resource-pools.md" class="MCXref xref"> Ressourcenpools - Übersicht </a>. </p> <p>Wenn Sie Projekte stapelweise bearbeiten, werden in diesem Feld nur die Ressourcenpools angezeigt, die für alle ausgewählten Projekte gelten. Wenn die ausgewählten Projekte keine freigegebenen Ressourcenpools haben, ist dieses Feld leer. Die hier angegebenen Ressourcenpools überschreiben die einzelnen Ressourcenpools der Projekte.</p> </p> </td> 
      </tr> 
      <tr> 
       <td role="rowheader"> <strong>Zulassen, dass Abrechnungssätze auf Firmenebene Abrechnungssätze auf Projektebene überschreiben</strong></td> 
       <td>Select : Mit dieser Option können Abrechnungssätze auf Firmenebene historische Abrechnungssätze für Aufgabengebiete überschreiben, es sei denn, diese Sätze sind als „In Rechnung gestellt“ gekennzeichnet. Wenn diese Option aktiviert ist, werden historische Vorgangsrollensätze außer Kraft gesetzt, es sei denn, sie sind als „In Rechnung gestellt“ gekennzeichnet. <br>Weitere Informationen finden Sie unter <a href="../../../manage-work/projects/project-finances/override-project-level-with-company-level-billing-rates.md" class="MCXref xref">Überschreiben von Abrechnungssätzen auf Projektebene mit Abrechnungssätzen auf Firmenebene</a>.</td> 
      </tr> 
      <tr> 
       <td role="rowheader"><strong>Genehmigung des Zeitaufwands für dieses Projekt verlangen</strong></td> 
       <td> <p> Select verwendet diese Option, um von der Projektbesitzerin bzw. dem Projektbesitzer die Genehmigung der für das Projekt protokollierten Zeit zu verlangen. Wenn Sie Rechnungsnachweise verwenden und diese Option wählen, werden nur die genehmigten Stunden für das Projekt als verfügbare fakturierbare Stunden für die Rechnungsnachweise angezeigt. Die Genehmigung der Zeit für das Projekt ist unabhängig von der Genehmigung von Arbeitszeittabellen. </p> <p>Weitere Informationen dazu, wie viel Zeit für die Genehmigung eines Projekts benötigt wird, finden Sie unter <a href="../../../manage-work/projects/manage-projects/require-time-approval-for-projects.md" class="MCXref xref">Zeit für die Genehmigung eines Projekts benötigen</a>.</p> </td> 
      </tr> 
      <tr> 
       <td role="rowheader"><strong>Stundentypen filtern</strong> und</span> <strong>Stundentypen</strong></td> 
       <td> <p> <p>Wählen Sie aus den folgenden Optionen aus:</p> 
       <ul> 
       <li> <p>Select <strong>Nein</strong>, um alle projektspezifischen Stundentypen für das Projekt verfügbar zu machen. (Dies ist die Standardauswahl)</p> <p>ODER</p> </li> 
       <li>Select <strong>Ja</strong>, um nur eine Teilmenge der projektspezifischen Stundentypen für das Projekt verfügbar zu machen, wählen Sie dann die Stundentypen, die Sie verfügbar machen möchten, aus dem Feld <b>Stundentypen</b> aus.</li> 
       <p><b>TIPP</b></p>
       <p>Das Feld <b>Stundentypen</b> kann nicht bearbeitet werden, wenn Sie <b>Nein</b> auswählen.</p> 
       <p>Wenn Sie diese Option wählen, stehen nur die ausgewählten Stundentypen zur Auswahl, wenn Stunden für das Projekt (oder für Aufgaben und Probleme innerhalb des Projekts) protokolliert werden. Es muss mindestens ein Stundentyp ausgewählt werden. Wenn Sie diese Option auswählen und keine Stundentypen auswählen, werden alle Stundentypen für das Projekt verfügbar gemacht.</p> </ul>

   <p>Die Auswahl desselben Stundentyps muss auf der Ebene der einzelnen Benutzenden erfolgen, damit diese Optionen für den Stundentyp im Projekt angezeigt werden. Weitere Informationen zur Definition von Stundentypen auf Benutzerebene finden Sie unter <a href="../../../timesheets/create-and-manage-timesheets/log-time.md" class="MCXref xref">Zeit protokollieren</a>. </p> </p> </td> 
      </tr> 
      <tr data-mc-conditions=""> 
       <td role="rowheader"><strong>Erinnerungsnachricht</strong> </td> 
       <td> <p> <p>Select : Die Erinnerungsnachricht, die mit dem Projekt verknüpft werden soll. Sie müssen Erinnerungsnachrichten für Projekte konfigurieren, damit dieses Feld beim Bearbeiten eines Projekts angezeigt wird. Weitere Informationen zum Konfigurieren von Erinnerungsnachrichten finden Sie unter <a href="../../../administration-and-setup/manage-workfront/emails/set-up-reminder-notifications.md"><a href="../../../administration-and-setup/manage-workfront/emails/set-up-reminder-notifications.md" class="MCXref xref">Einrichten von Erinnerungsnachrichten</a> .</a></p> </p> </td> 
      </tr> 
      <tr data-mc-conditions=""> 
       <td role="rowheader"><strong>Genehmigungsprozess</strong></td> 
       <td> <p>Select : Der Genehmigungsprozess, den Sie mit dem Projekt verknüpfen möchten. Ihr Workfront-Administrator muss Genehmigungsprozesse auf Systemebene definieren, bevor Sie sie mit Projekten verknüpfen können. <span>Benutzende mit administrativem Zugriff auf Genehmigungsprozesse können auch gruppenspezifische Genehmigungsprozesse erstellen.</span> Weitere Informationen zum Erstellen von Genehmigungsprozessen finden Sie unter <a href="../../../administration-and-setup/customize-workfront/configure-approval-milestone-processes/create-approval-processes.md" class="MCXref xref">Erstellen eines Genehmigungsprozesses für Arbeitselemente</a>.</p> <p>Beachten Sie beim Hinzufügen von Genehmigungsprozessen Folgendes: </p> 
       <ul> 
       <li>In der Liste werden nur aktive Genehmigungsprozesse angezeigt. </li> 
       <li> <p>In der Liste werden systemweite und gruppenspezifische Genehmigungsprozesse angezeigt. Ein Genehmigungsprozess, der mit einer anderen Gruppe als der des Projekts verknüpft ist, wird nicht in der Liste angezeigt.</p> <p>Wenn sich die mit dem Projekt verknüpfte Gruppe ändert, wird der gruppenspezifische Genehmigungsprozess zu einem einmaligen Genehmigungsprozess. Weitere Informationen darüber, wie sich Änderungen an der Gruppe des Projekts oder Änderungen im Genehmigungsprozess auf die Genehmigungseinstellungen auswirken, finden Sie unter <a href="../../../administration-and-setup/customize-workfront/configure-approval-milestone-processes/how-changes-affect-group-approvals.md" class="MCXref xref">Auswirkungen von Änderungen an Gruppen- und Genehmigungsprozessen auf zugewiesene Genehmigungsprozesse</a>. </p> </li> <!--(NOTE: this bullet stays here although the sections it might appear in are QS only, so we can use the snippet for both Qs and classic)-->
       <p>Bei der Massenbearbeitung von Projekten gibt es die folgenden Szenarien:</p> 
       <ul> 
       <li> <p>Wenn Sie Projekte aus derselben Gruppe auswählen, werden in diesem Feld sowohl Genehmigungsprozesse auf Systemebene als auch auf Gruppenebene angezeigt.</p> </li> 
       <li> <p>Wenn Sie Projekte aus verschiedenen Gruppen auswählen, werden in diesem Feld nur Genehmigungsprozesse auf Systemebene angezeigt.</p> </li> 
       <li> <p>Wenn an eines der Projekte ein Genehmigungsprozess für den einmaligen Gebrauch angehängt ist, wird es durch den von Ihnen ausgewählten Genehmigungsprozess auf Systemebene oder Gruppenebene ersetzt. </p> </li> 
      </ul> </td> 
      </tr> 
      <tr> 
      </tr> 
      </tbody> 
      </table>

1. (Optional) Fahren Sie je nach den Informationen, die Sie ändern möchten, mit der Bearbeitung der folgenden Abschnitte fort.

   ODER

   Klicken Sie auf **Speichern**.

### Einstellungen für die Aufgabe {#task-settings}

Sie können die Standardwerte festlegen, die mit allen neuen Aufgaben verknüpft werden, wenn Sie sie zum Projekt hinzufügen.

Informationen darüber, wie sich diese Einstellungen auf das Erstellen neuer Aufgaben auswirken, finden Sie im Abschnitt [Aufgabenstandardwerte beim Hinzufügen von Aufgaben zu einem Projekt](../../../manage-work/tasks/create-tasks/create-tasks-overview.md#understa) im Artikel [Übersicht über das Erstellen von Aufgaben](../../../manage-work/tasks/create-tasks/create-tasks-overview.md).

1. Beginnen Sie mit der Bearbeitung Ihres Projekts wie oben beschrieben.
1. Klicken Sie im linken Bedienfeld auf **Aufgabeneinstellungen**.

   ![Aufgabeneinstellungen im Feld „Projekt bearbeiten“](assets/nwe-task-settings-in-edit-project-box-350x211.png)

1. Wählen Sie im Feld **Standardmäßiger Aufgabengenehmigungsprozess** den Aufgabengenehmigungsprozess aus, den Sie allen neuen Aufgaben zuordnen möchten, wenn Sie sie zum Projekt hinzufügen.

   Ihr Workfront-Administrator (oder ein Benutzer mit administrativem Zugriff auf Genehmigungsprozesse) muss einen Genehmigungsprozess auf Systemebene oder Gruppenebene für eine Aufgabe erstellen, bevor Sie sie mit einem Projekt verknüpfen können. In der Liste werden nur aktive Genehmigungsprozesse angezeigt. Informationen zum Erstellen von Genehmigungsprozessen finden Sie unter [Erstellen eines Genehmigungsprozesses für Arbeitselemente](../../../administration-and-setup/customize-workfront/configure-approval-milestone-processes/create-approval-processes.md). Informationen darüber, wie sich Änderungen an der Projektgruppe oder Änderungen im Genehmigungsprozess auf die Genehmigungseinstellungen auswirken, finden Sie unter [Auswirkungen von Änderungen an Gruppen- und Genehmigungsprozessen auf zugewiesene Genehmigungsprozesse](../../../administration-and-setup/customize-workfront/configure-approval-milestone-processes/how-changes-affect-group-approvals.md).

   Bei der Massenbearbeitung von Projekten gibt es die folgenden Szenarien:

   * Wenn Sie mehrere Projekte aus derselben Gruppe auswählen, werden in diesem Feld sowohl systemweite als auch gruppenspezifische Aufgabengenehmigungsprozesse angezeigt.
   * Wenn Sie mehrere Projekte aus verschiedenen Gruppen auswählen, werden in diesem Feld nur Aufgabengenehmigungsprozesse auf Systemebene angezeigt.

1. Wählen Sie im Feld **Standardaufgabe für benutzerdefinierte Forms** das benutzerdefinierte Formular bzw. die benutzerdefinierten Formulare aus, die Sie mit allen neuen Aufgaben verknüpfen möchten, wenn Sie sie zum Projekt hinzufügen. Sie müssen die benutzerdefinierten Formulare erstellen, bevor sie in diesem Feld ausgewählt werden können. In der Liste werden nur aktive benutzerdefinierte Formulare angezeigt. Weitere Informationen zum Erstellen benutzerdefinierter Formulare finden Sie unter [Erstellen eines benutzerdefinierten Formulars](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/design-a-form.md). Sie können bis zu zehn benutzerdefinierte Formulare mit einer Aufgabe verknüpfen.
1. (Optional) Select **Verwenden Sie Work Effort, um die geplanten Stunden für die Aufgabe automatisch zu berechnen**, wenn Sie die Verwaltung des Aufgabenaufwands aktivieren möchten, indem Sie Work Effort anstelle von Planned Hours verwenden.

   ![Arbeitsaufwand im Feld „Projekt bearbeiten“](assets/nwe-work-effort-on-projects-350x182.png)

1. (Bedingt und optional) Wenn Sie Work Effort verwenden ausgewählt haben, um die geplanten Stunden für die Aufgabe automatisch zu berechnen, klicken Sie für jede Aufwandsebene auf das Dropdown-Menü und wählen Sie für jede Stufe einen Prozentsatz aus. Die folgenden Prozentwerte sind Standardwerte:

   | Größe | Prozentsatz |
   |---|---|
   | Klein | 25% |
   | Mittel | 50 % |
   | Groß | 75% |

   >[!TIP]
   >
   >Wenn als Projektaktualisierungstyp „Automatisch“ festgelegt ist und Sie diese Einstellung auswählen, werden die geplanten Stunden der Aufgaben entsprechend der Aufgabendauer und dem Work Effort-Prozentsatz aktualisiert, wenn sie auf null gesetzt sind. Weitere Informationen zur Verwendung von Work Effort zum Planen des Aufwands für eine Aufgabe finden Sie unter [Work Effort - Übersicht](../../../manage-work/tasks/task-information/work-effort.md).

1. (Optional) Fahren Sie je nach den Informationen, die Sie ändern möchten, mit der Bearbeitung der folgenden Abschnitte fort.

   ODER

   Klicken Sie auf **Speichern**.

### Problemeinstellungen {#issue-settings}

1. Beginnen Sie mit der Bearbeitung Ihres Projekts wie oben beschrieben.
1. Klicken Sie im linken Bedienfeld auf **Problemeinstellungen**.

   ![Problemeinstellungen im Feld „Projekt bearbeiten“](assets/nwe-issue-settings-in-edit-project-box-350x306.png)

1. (Optional) Deaktivieren Sie die Option **Benutzer dürfen Probleme inline hinzufügen**. Er ist standardmäßig ausgewählt.

   Wenn diese Option deaktiviert wird, können Benutzende keine Probleme inline zum Projekt oder zu den Aufgaben im Abschnitt „Probleme“ hinzufügen.

   >[!TIP]
   >
   >Deaktivieren Sie diese Option, wenn Sie Benutzerinnen und Benutzer zwingen möchten, die Felder für neue Probleme oder die benutzerdefinierten Formulare, die mit neuen Problemen verknüpft sind, auszufüllen. Wenn Benutzende Probleme inline eingeben können, können sie die Felder für neue Probleme und die benutzerdefinierten Formulare beim Erstellen von Problemen umgehen. Informationen zum Festlegen von Feldern und benutzerdefinierten Formularen für neue Probleme finden Sie unter [Erstellen einer Anfrage-Warteschlange](../../../manage-work/requests/create-and-manage-request-queues/create-request-queue.md).

   Wenn Sie diese Option deaktivieren, können Benutzende mit der Berechtigung, Probleme zum Projekt oder zu den Aufgaben hinzuzufügen, dies auf folgende Weise tun:

   * Klicken Sie oben in der Problemliste im Abschnitt „Probleme“ des Projekts oder der Aufgaben auf „Neues Problem“.
   * Wenn das Projekt als Anfrage-Warteschlange konfiguriert ist, kann im Bereich Anfragen eine neue Anfrage eingegeben werden.

   >[!NOTE]
   >
   >Beim Massenbearbeiten von Projekten ist diese Einstellung aktiviert, wenn sie für mindestens ein Projekt aktiviert ist, und deaktiviert, wenn sie für alle ausgewählten Projekte deaktiviert ist.

   <!--drafted for bulk edit projects: the statement above needs to be corrected when the new UI for bulk edit projects is updated; not sure if we'll need to describe this at all or we can cover this in  a "Considerations" mini section inside the Editing in bulk section below- ??? -->

1. (Optional) Fahren Sie je nach den Informationen, die Sie ändern möchten, mit der Bearbeitung der folgenden Abschnitte fort.

   ODER

   Klicken Sie auf **Speichern**.

### Zugriff {#access}

Sie können festlegen, welche Berechtigungen Benutzerinnen und Benutzer für das Projekt erhalten, sowie die Aufgaben und Probleme im Projekt, wenn sie mit einem dieser Objekttypen interagieren.

>[!IMPORTANT]
>
>Wenn Sie die Berechtigungen für das Projekt, die Aufgaben und die Probleme beim Bearbeiten des Projekts ändern, wird festgelegt, wie die Berechtigungen gewährt werden, wenn Benutzende mit diesen Objekttypen interagieren, nachdem der Zugriff geändert wurde.
>
>Wenn Sie diese Konfiguration ändern, werden die Benutzerberechtigungen für diese Objekttypen nicht rückwirkend auf Elemente geändert, denen die Benutzer bereits zugewiesen oder darin enthalten waren.


1. Beginnen Sie mit der Bearbeitung Ihres Projekts wie oben beschrieben.
1. Klicken Sie im linken Bedienfeld auf **Zugriff**.

   ![Zugriffsbereich im Feld „Projekt bearbeiten“](assets/nwe-access-in-edit-project-box-350x262.png)

1. Geben Sie die folgenden **Zugriffsinformationen** für das Projekt an:

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr data-mc-conditions=""> 
      <td role="rowheader"><strong>Wenn jemand einer Aufgabe zugewiesen wird</strong></td> 
      <td><p>Select von <strong>Anzeigen</strong>, <strong>Beitragen,</strong> oder <strong>Verwalten</strong> des Zugriffs auf eine Aufgabe. Dem Benutzer, der einer Aufgabe zugewiesen ist, wird automatisch dieser Zugriff auf die Aufgabe gewährt.</p></td> 
     </tr> 
     <tr data-mc-conditions=""> 
      <td role="rowheader"><strong>Gewährt auch Zugriff auf das Projekt</strong></td> 
      <td><p>Select von <strong>Anzeigen</strong>, <strong>Beitragen</strong> oder <strong>Verwalten</strong> des Zugriffs auf das Projekt. Der/die Benutzende, der/die einer Aufgabe zugewiesen wurde, erhält automatisch auch diesen Zugriff auf das Projekt.<br></p></td> 
     </tr> 
     <tr data-mc-conditions=""> 
      <td role="rowheader"><strong>Wenn jemand einem Problem zugewiesen wird</strong></td> 
      <td><p>Select von <strong>Anzeigen</strong>, <strong>Beitragen,</strong> oder <strong>Verwalten</strong> des Zugriffs auf ein Problem. Der Person, die einem Problem zugewiesen wurde, wird automatisch dieser Zugriff auf das Problem gewährt. Weitere Informationen finden Sie unter <a href="../../../workfront-basics/grant-and-request-access-to-objects/share-an-issue.md" class="MCXref xref">Problem freigeben </a>.<br></p></td> 
     </tr> 
     <tr data-mc-conditions=""> 
      <td role="rowheader"><strong>Gewährt auch Zugriff auf das Projekt</strong></td> 
      <td><p>Select von <strong>Anzeigen</strong>, <strong>Beitragen</strong> oder <strong>Verwalten</strong> des Zugriffs auf das Projekt. Der einem Problem zugewiesene Benutzer erhält automatisch auch diesen Zugriff auf das Projekt.<br></p></td> 
     </tr> 
     <tr data-mc-conditions=""> 
      <td role="rowheader"><strong>Wenn jemand eine Anfrage einreicht: Erteilen Sie ihm Zugriff</strong></td> 
      <td><p>Zugriff auf die Anfrage über Select von <strong>Anzeigen</strong>, <strong>Beitragen</strong> oder <strong>Verwalten</strong>. Wenn es sich bei dem Projekt auch um eine Anfrage-Warteschlange handelt und ein(e) Benutzende(r) eine Anfrage an das Projekt sendet, erhält er/sie diesen Zugriff auf die gesendete Anfrage. Informationen zum Einrichten eines Projekts als Anfrage-Warteschlange finden Sie unter <a href="../../../manage-work/requests/create-and-manage-request-queues/create-request-queue.md" class="MCXref xref">Erstellen einer Anfrage-Warteschlange</a>.<br></p></td> 
     </tr> 
     <tr data-mc-conditions=""> 
      <td role="rowheader"><strong>Personen im selben Unternehmen erben für alle Anforderungen dieselben Berechtigungen</strong></td> 
      <td><p>Select : Dieses Feld ermöglicht es Ihnen, Benutzern desselben Unternehmens den gleichen Zugriff auf alle Projektanfragen zu gewähren, unabhängig davon, ob sie sie gesendet haben oder nicht.<br></p></td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>Wenn jemand Zugriff auf dieses Projekt erhält: Geben Sie den Standardzugriff für an…</strong></td> 
      <td><p>Select enthält die Zugriffsoptionen, die Benutzende im Projekt haben sollen, wenn das Projekt für sie freigegeben ist. Select legt die spezifischen Optionen für deren Zugriff fest, wenn sie bei der Freigabe des Projekts als <strong>Betrachter</strong>, <strong>Mitwirkende</strong> oder <strong>Manager</strong> benannt werden. </p><p>Der Zugriff <strong>Löschen</strong> in der Berechtigungsstufe <strong>Verwalten</strong> bestimmt, ob Benutzer das Projekt selbst löschen können. Benutzer mit <strong>Verwaltungszugriff</strong> auf das Projekt können Aufgaben und Probleme innerhalb des Projekts löschen, unabhängig davon, ob diese Option aktiviert ist, wenn sie <strong>Verwaltungsberechtigungen</strong> für die Aufgaben und Probleme haben. </p></td> 
     </tr> 
    </tbody> 
   </table>

1. Klicken Sie auf **Speichern**.


### Kommentar

1. Beginnen Sie mit der Bearbeitung Ihres Projekts wie oben beschrieben.
1. Klicken Sie im linken Bedienfeld auf **Kommentar**.

   ![project-comment-in-edit-project-box](assets/project-comment-in-edit-project-box.png)

1. Fügen Sie in das bereitgestellte Feld einen Kommentar ein. Workfront fügt den Kommentar im Bereich Aktualisierungen des Projekts hinzu. Weitere Informationen zum Aktualisieren von Arbeit finden Sie unter [Arbeit aktualisieren](/help/quicksilver/workfront-basics/updating-work-items-and-viewing-updates/update-work.md).
1. Klicken Sie auf **Speichern**.


## Bearbeiten eines Projekts im Projekt-Header (eingeschränkt)

Sie können eine begrenzte Menge an Informationen im Projekt-Header bearbeiten.

Ihr System- oder Gruppenadministrator kann die Felder anpassen, die Sie im Projekt-Header sehen.

![Projekt-Kopfzeile](assets/project-header-350x18.png)

Die folgenden Felder sind standardmäßig in der Projekt-Kopfzeile enthalten.

* Projektname
* Prozent abgeschlossen
* Projektbesitzer
* Geplantes Abschlussdatum und -zeit

  >[!NOTE]
  >
  >Sie können dieses Feld nur bearbeiten, wenn das Projekt ab Abschlussdatum geplant ist. Wenn das Projekt ab dem Startdatum geplant ist, berechnet Workfront das geplante Abschlussdatum und die geplante Abschlusszeit basierend auf der Dauer der Aufgaben.

* Bedingung

  >[!NOTE]
  >
  >Dieses Feld kann nur bearbeitet werden, wenn der Bedingungstyp des Projekts „Manuell“ ist. Wenn als Bedingungstyp Fortschrittsstatus festgelegt ist, berechnet Workfront die Bedingung basierend auf dem Fortschritt der Aufgaben. Weitere Informationen finden Sie unter [Übersicht über Projektbedingung und Bedingungstyp](../../../manage-work/projects/manage-projects/project-condition-and-condition-type.md).

* Status
* Treffen von Genehmigungsentscheidungen, wenn Sie in einem aktuellen Genehmigungsprozess als genehmigende Person festgelegt sind

## Projekte stapelweise bearbeiten

Sie können Projekte stapelweise bearbeiten und die Informationen für alle ausgewählten Projekte gleichzeitig aktualisieren.

Beachten Sie beim Massenbearbeiten von Projekten Folgendes:

* Die Informationen, die Sie für alle ausgewählten Projekte ändern, überschreiben die vorhandenen Informationen zu den einzelnen Projekten, mit Ausnahme des Felds Ressourcen-Manager .

  Durch Hinzufügen eines neuen Ressourcen-Managers bei der Massenbearbeitung von Projekten wird dieser Manager allen ausgewählten Projekten hinzugefügt. Wenn andere Ressourcenmanager mit den ausgewählten Projekten verknüpft sind, bleiben sie zusätzlich zu dem durch Massenbearbeitung hinzugefügten Projekt in den Projekten.

* Wenn Sie Projekte auswählen, die unterschiedliche Werte für dasselbe Feld haben, wird im Feld Projekte bearbeiten die Kennzeichnung „Mehrere Werte“ angezeigt. Bei Feldern, die Kontrollkästchen, Optionsfelder und Umschalter sind, wird neben diesen ein Indikator für „Mehrere Werte“ angezeigt.

  ![Mehrwertanzeige für Datumsangaben im Feld für die Massenbearbeitung von Projekten](assets/multiple-values-indicator-dates-bulk-edit-projects.png)

* Wenn die ausgewählten Optionen in mindestens einem der ausgewählten Projekte unterschiedlich sind, werden zusätzlich zum Indikator „Mehrere Werte“ Felder mit mehreren Optionen auf eine der folgenden Arten angezeigt:

  * Kontrollkästchen-Felder enthalten eine Zeile anstelle eines Kontrollkästchens für die Option, die für einige, aber nicht für alle ausgewählten Projekte aktiviert ist.

    ![Kontrollkästchen für die Anzeige mehrerer Werte im Feld für die Massenbearbeitung von Projekten](assets/multiple-values-indicator-check-boxes-bulk-edit-projects.png)

  * Felder vom Typ Umschalter werden abgeblendet angezeigt, wobei der Umschalter in der Mitte für die Option steht, die für einige, aber nicht für alle ausgewählten Projekte aktiviert ist.

  ![Mehrere Werte, die in Massenbearbeitungsprojekten hervorgehoben werden](assets/multiple-values-highlighted-bulk-edit-projects.png)

  * Für Felder vom Typ Optionsfelder, für die einige Optionen ausgewählt sind, aber nicht alle, werden alle Optionsfelder als leer angezeigt.

    ![Optionsfelder für die Anzeige mehrerer Werte für das Projekt zur Massenbearbeitung](assets/multiple-values-indicator-radio-buttons-bulk-edit-projects.png)

* Wenn Sie eine Option in einem Feld mit mehreren Optionen aktualisieren (z. B. in einem Feld, das als eine Reihe von Ein-/Ausschaltern oder Kontrollkästchen angezeigt wird), müssen alle anderen Optionen zwischen den ausgewählten Projekten übereinstimmen.

  >[!IMPORTANT]
  >
  >Beispielsweise könnte ein Kontrollkästchen mit drei Kontrollkästchen (Option 1, Option 2 und Option 3) vorhanden sein, wobei Option 1 für alle Projekte deaktiviert ist und Option 2 und 3 für einige Projekte aktiviert sind und für andere ausgewählte Projekte deaktiviert ist. Wenn Sie Option 1 für alle Projekte aktivieren möchten, müssen Sie auch Option 2 und 3 für alle ausgewählten Projekte übereinstimmen lassen, bevor Sie Ihre Änderungen speichern können. Daher müssen Sie sie entweder auswählen oder die Auswahl aufheben, damit sie in allen ausgewählten Projekten übereinstimmen. Wenn Sie keine der Optionen ändern, können Sie das Feld unverändert speichern, und die Projekte behalten ihre aktuelle Auswahl für alle Optionen bei.

* Wenn Sie mehrere Projekte auswählen, die verschiedenen Gruppen angehören, handelt es sich bei den im Feld Status angezeigten Status um Status auf Systemebene und nicht um auf Gruppenebene.

* Wenn Sie mehrere Projekte auswählen, die unterschiedliche Arten von Dokumentspeicher aufweisen, und die Portfolio oder das Programm für die ausgewählten Projekte aktualisieren möchten, können Sie kein Legacy-Workfront-Speicherprojekt mit einem Adobe Cloud-Speicherportfolio verknüpfen. Auch das Gegenteil ist wahr. Stellen Sie in diesem Fall sicher, dass Sie jeweils nur Projekte auswählen, die ähnliche Speichertypen haben.

  Ihre Workfront-Instanz verfügt möglicherweise nicht über beide Arten von Dokumentspeicher.

So bearbeiten Sie Projekte stapelweise:

{{step1-to-projects}}

1. Select umfasst mehrere Projekte in der Liste.
1. Klicken Sie oben in der Liste auf das Symbol **Bearbeiten** ![Symbol bearbeiten](assets/edit-icon.png).
Das Dialogfeld **Projekte bearbeiten** wird geöffnet.

   ![Projekte stapelweise bearbeiten](assets/edit-projects-in-bulk-modal-unshimmed.png)

Je nachdem, wie der Workfront-Administrator oder der Gruppenadministrator Ihre Layout-Vorlage geändert hat, werden die Bereiche im linken Bereich des Felds Projekt bearbeiten oder die in diesen Bereichen aufgelisteten Felder möglicherweise neu angeordnet oder nicht angezeigt. Weitere Informationen finden Sie unter [Anpassen der Detailansicht mithilfe einer Layout-Vorlage](../../../administration-and-setup/customize-workfront/use-layout-templates/customize-details-view-layout-template.md).

1. Klicken Sie auf **Übersicht**, um allgemeine Informationen zu den ausgewählten Projekten zu bearbeiten.  Weitere Informationen zum Bearbeiten des Übersichtsbereichs finden Sie im Abschnitt [Übersicht](#overview) in diesem Artikel.

   >[!TIP]
   >
   >Felder, die Sie bearbeiten, werden mit einem hellvioletten Hintergrund angezeigt.

1. Klicken Sie auf **Benutzerdefinierte Forms**, um die benutzerdefinierten Formulare zu bearbeiten, hinzuzufügen oder zu ersetzen, die mit den ausgewählten Projekten verknüpft sind.

   Die benutzerdefinierten Formulare, die an alle ausgewählten Projekte angehängt sind, werden im Unterabschnitt **Benutzerdefinierte Formulare im gemeinsamen** im Bereich **Benutzerdefinierte Forms** angezeigt.

   ![Benutzerdefinierte Formulare, die in Massenbearbeitungsprojekten gemeinsam verwendet werden](assets/custom-forms-in-common-unshimmed.png)

   >[!TIP]
   >
   >   Die Namen der Formulare, die allen ausgewählten Projekten gemeinsam sind, werden im linken Bereich des Felds Projekte bearbeiten angezeigt.

1. Geben Sie den Namen eines benutzerdefinierten Formulars in das Feld **Benutzerdefiniertes Formular hinzufügen** ein.


   Der Indikator ![Forms ist bereits in Massenbearbeitungsprojekten angefügt](assets/forms-already-attached-indication-in-bulk-editing-projects-unshimmed.png)

   Die benutzerdefinierten Formulare, die bereits mit den ausgewählten Projekten verbunden sind, werden im Unterabschnitt **Angehängte Formulare** im Feld **Benutzerdefiniertes Formular hinzufügen** angezeigt.

   Zusätzliche benutzerdefinierte Formulare, die mit Projekten verknüpft werden können, aber mit keinem der ausgewählten Projekte verbunden sind, werden im Unterabschnitt **Forms zum Hinzufügen** im Feld **Benutzerdefiniertes Formular hinzufügen** angezeigt.

1. Klicken Sie, um in den **benutzerdefinierten Formularen hinzufügen** oder in **Forms weitere benutzerdefinierte Formulare auszuwählen, um** Unterabschnitte hinzuzufügen, wenn sie in der Liste angezeigt werden.

   Wenn ein benutzerdefiniertes Formular bereits an einige der ausgewählten Projekte angehängt ist, gibt es neben dem Namen des Formulars einen Hinweis darauf, wie viele Projekte das Formular bereits angehängt haben, wenn Sie ein Formular hinzufügen.

1. (Optional) Klicken Sie auf das Symbol **x** rechts neben dem Namen eines benutzerdefinierten Formulars und dann auf **Entfernen**, um es aus allen ausgewählten Projekten zu entfernen.

   >[!CAUTION]
   >
   >Durch Entfernen benutzerdefinierter Formulare gehen alle vorhandenen Informationen zu benutzerdefinierten Feldern auf den Formularen verloren. Dies kann nicht wiederhergestellt werden.

   Weitere Informationen zum Bearbeiten benutzerdefinierter Formulare finden Sie im Abschnitt [Benutzerdefinierte Forms](#custom-forms) in diesem Artikel.

1. Klicken Sie auf **Finanzen**, um Finanzinformationen für alle ausgewählten Projekte zu bearbeiten.
Weitere Informationen zum Bearbeiten des Bereichs Finanzen finden Sie im Abschnitt [Finanzen](#finance) in diesem Artikel.
1. Klicken Sie auf **Projekteinstellungen**, um die Einstellungen für alle ausgewählten Projekte zu bearbeiten.
Weitere Informationen zum Bearbeiten des Bereichs Projekteinstellungen finden Sie im Abschnitt [Projekteinstellungen](#project-settings) in diesem Artikel.
1. Klicken Sie auf **Aufgabeneinstellungen**, um die Aufgabeneinstellungen für alle ausgewählten Projekte zu bearbeiten.
Weitere Informationen zum Bearbeiten des Bereichs Aufgabeneinstellungen finden Sie im Abschnitt [Aufgabeneinstellungen](#task-settings) in diesem Artikel.
1. Klicken Sie auf **Anfrageeinstellungen**, um die Anfrageeinstellungen für alle ausgewählten Projekte zu bearbeiten.
Weitere Informationen zum Bearbeiten des Bereichs „Anfrageeinstellungen“ finden Sie im Abschnitt [Anfrageeinstellungen](#issue-settings) in diesem Artikel.
1. Klicken Sie auf **Zugriff**, um die Zugriffseinstellungen für alle ausgewählten Projekte zu bearbeiten.
Weitere Informationen zum Bearbeiten des Zugriffsbereichs finden Sie im Abschnitt [Zugriff](#access) in diesem Artikel.
1. Klicken Sie auf **Kommentar** und fügen Sie dann einen Kommentar in das bereitgestellte Feld ein. Workfront fügt den Kommentar im Bereich **Aktualisierungen** jedes Projekts hinzu. Informationen zum Aktualisieren von Arbeit finden Sie unter [Arbeit aktualisieren](/help/quicksilver/workfront-basics/updating-work-items-and-viewing-updates/update-work.md).
1. (Optional) Um Informationen zu entfernen, die Sie im Feld „Projekte bearbeiten“ hinzugefügt haben, bewegen Sie den Mauszeiger über ein bearbeitetes Feld und klicken Sie dann oben rechts im Feld auf das Symbol **x** zum Verwerfen.

   ![Symbol „Verwerfen“ für Feld „Projekte stapelweise bearbeiten](assets/discard-icon-for-field-edit-projects-in-bulk-unshimmed.png)

1. (Optional) Klicken Sie unten auf der Seite **Projekte bearbeiten** auf **Abbrechen**, um alle an allen Projekten vorgenommenen Änderungen zu entfernen.
1. Klicken Sie auf **Speichern**.


<!--
 Old information for how to bulk edit in classic/ before project bulk edit redesign: 

### Edit projects in bulk in the Production environment

To edit projects in bulk:

1. Click the **Main Menu** icon ![Main Menu icon](assets/main-menu-icon.png) in the upper-right corner of Adobe Workfront.

1. Click **Projects**.  
1. Select several projects in the list.
1. Click **Edit**.

   The **Edit Projects** dialog box opens.

   ![Edit projects in bulk](assets/edit-projects-in-bulk-nwe-350x303.png)

1. Specify the information on all selected projects in the following sections:

   * **Overview**

     For information, see the [Overview](#overview) section in this article.
   
   * **Finance**

     For information, see the [Finance](#finance) section in this article.
   
   * **Portfolio**

     For information, see the "Project association" section in the [Overview](#overview) section in this article.
   
   * **Settings**

     For information, see the [Project Settings](#project-settings) section in this article.
   
   * **Access**

     For information, see the [Access](#access) section in this article.
   
   * **Custom Forms**

     For information, continue with step 7 below.

     <!--   
     <p>(NOTE: make sure this stays accurate)</p>   
     

   * **Tasks**

     For information, see the [Task Settings](#task-settings) section in this article.
   
   * **Issues**

     For information, see the   [Issue Settings](#issue-settings) section in this article.
   
   * **Comment**

     For information, continue with step 9 below.

     <!--   
     <p>(NOTE: ensure this step stays accurate)</p>   
     


1. (Optional) In the Settings area, select any of the following options:

   * **Recalculate Costs and Revenues**: Select this option to recalculate Costs and Revenues on all projects selected.
   * **Recalculate Timelines**: Select this option to recalculate the Timelines of all projects selected.
   * **Recalculate Scorecards**: Select this option to recalculate the Scorecard values for all projects selected.

   ![recalculate_costs__scorecards__etc_in_bulk_edit_for_projects.PNG](assets/recalculate-costs--scorecards--etc-in-bulk-edit-for-projects-350x225.png)

1. Click **Custom Forms** to edit the custom forms attached to all the projects selected.

   If the projects selected do not have any common custom forms, no forms are listed in this section.

   You can edit only the fields on the forms that are attached to all projects selected and which you have permissions to edit. 

1. (Optional) In the Custom Forms section, select the **Recalculate Custom Expressions** option to ensure that all Calculated Custom Fields that are on the Custom Forms attached to the projects selected are up to date.

   >[!IMPORTANT]
   >
   >We recommend not to select more than 500 projects at a time when you recalculate custom expressions.

1. (Optional) Click **Comment**, then select the Post an update to each project box and specify a comment that you want to display in the updates stream of the project in the available field and do one of the following:

   * Click the **People** icon ![People icon](assets/people-icon-updates-classic.png) to tag a user who will be notified about your comment.
   * Click the **Lock** icon ![Lock icon](assets/lock-icon-open-updates-classic.png) to restrict your comment only to people within your company.

   This comment is visible for everyone with View access to the project and with access to view Notes.

1. Click **Save Changes**.

   All changes you made are now visible on all the selected projects.

-->
