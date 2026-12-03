---
user-type: administrator
product-area: system-administration;user-management
navigation-topic: organization-setup
title: Aufgabengebiet - Übersicht
description: Ein Aufgabengebiet stellt eine funktionale Kapazität oder eine Qualifikation dar, die ein Benutzer erfüllen kann. In diesem Artikel werden die verschiedenen Verwendungen von Aufgabengebieten in Adobe Workfront beschrieben.
author: Lisa
feature: System Setup and Administration
role: Admin
exl-id: dead6081-dfd2-4b1a-8be2-32a0ba813bc3
TQID: 'https://experienceleague.adobe.com/mnbklDR2PuLvTiu1QgzPih4Cp-jkZ2wy-pYj4-Qa5Zo'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: e14a7f57-c82c-4874-a495-5d036cbbdc3d
    internal-label: Resource management
  - id: d5896d07-2812-5418-8b18-8957a0d7f0fb
    internal-label: System Setup and Administration
subfeature_v2:
  - id: b04e3dc0-3a59-45b1-aa02-b0b6d5f87eff
    internal-label: Approvals
  - id: d3382524-5489-431b-bde9-271ab257bc37
    internal-label: Workfront Scenario Planner
  - id: e147ce9d-7675-49bd-8a32-44f27d865560
    internal-label: Get started
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b524776012c6437f9b753b437093ecfd8a8d387b
workflow-type: tm+mt
source-wordcount: '504'
ht-degree: 6%
---
# Aufgabengebiet - Übersicht

<!-- becky check me: Added the Preview notice below because this article now has highlighted date-effective job role content. The source says the date-effective-user-job-roles flag is currently on only for some customers (agency package, some sandboxes). Confirm whether the notice should instead say this is limited availability. Remove the notice and the preview highlighting when the feature is GA. -->

<div class="preview">Die hervorgehobenen Informationen auf dieser Seite beziehen sich auf Funktionen, die noch nicht allgemein verfügbar sind. Sie ist nur in der Vorschau -Umgebung für alle Kunden verfügbar.</div>


Ein Aufgabengebiet stellt eine funktionale Kapazität oder eine Qualifikation dar, die ein Benutzer erfüllen kann. In diesem Artikel werden die verschiedenen Verwendungen von Aufgabengebieten in [!DNL Adobe Workfront] beschrieben.

Weitere Informationen zum Verwalten von Aufgabengebieten finden Sie in den folgenden Artikeln:

* [Erstellen und Verwalten von Aufgabengebieten](../../../administration-and-setup/set-up-workfront/organizational-setup/create-manage-job-roles.md)
* [Löschen von Aufgabengebieten](../../../administration-and-setup/set-up-workfront/organizational-setup/delete-job-roles.md)
* [Deaktivieren von Aufgabengebieten](../../../administration-and-setup/set-up-workfront/organizational-setup/deactivate-job-roles.md)

Sie können Aufgabengebiete für die folgenden Zwecke verwenden:

* Sie können Benutzende mit Aufgabengebieten verknüpfen, um anzugeben, welche Fähigkeiten sie ausführen können. Sie können einen Benutzer mit mehreren Aufgabengebieten verknüpfen. Weitere Informationen finden Sie unter [Benutzer hinzufügen](../../../administration-and-setup/add-users/create-and-manage-users/add-users.md) und [Benutzerprofil bearbeiten](../../../administration-and-setup/add-users/create-and-manage-users/edit-a-users-profile.md).
<!-- becky check me: Added the next bullet to point to date effective job roles. Confirm the wording and placement. -->

* <span class="preview">Sie können einem Benutzer für unterschiedliche Zeiträume unterschiedliche Aufgabengebiete zuweisen. Workfront verwendet dann das Aufgabengebiet, das am Tag der Arbeit gültig ist, wenn es Kosten und Umsatz berechnet. Weitere Informationen finden Sie unter [Benutzerprofil bearbeiten](../../../administration-and-setup/add-users/create-and-manage-users/edit-a-users-profile.md).</span>
* Sie müssen Benutzer mit Aufgabengebieten verknüpfen, wenn Sie die Ressourcenverwaltungstools [!DNL Workfront] verwenden. In einigen Fällen ist dies eine Voraussetzung für die Verwaltung Ihrer Ressourcen in [!DNL Workfront]. Weitere Informationen finden Sie unter [Erste Schritte mit der Ressourcenverwaltung](../../../resource-mgmt/resource-mgmt-overview/get-started-resource-management.md).
* Sie können Aufgabengebiete zu Ressourcenpools hinzufügen. Alle Benutzer, die mit den hinzugefügten Rollen verknüpft sind, werden Teil des Ressourcenpools. Weitere Informationen finden Sie unter [Ressourcenpools erstellen](../../../resource-mgmt/resource-planning/resource-pools/create-resource-pools.md)
* Sie können Aufgabengebiete als Platzhalter verwenden, um sie Arbeitselementen zuzuweisen, wenn Sie noch nicht wissen, wer die Arbeit möglicherweise abschließen kann.

  Beispielsweise empfehlen wir, Aufgaben beim Erstellen von Vorlagen Aufgabengebieten zuzuordnen, wenn noch nicht klar ist, welcher Benutzer der eigentlichen Arbeit möglicherweise später zugewiesen wird. Weitere Informationen finden Sie in den folgenden Artikeln:

  * [Erstellen einer Projektvorlage](../../../manage-work/projects/create-and-manage-templates/create-template.md)
  * [Zuweisen von Aufgaben](../../../manage-work/tasks/assign-tasks/assign-tasks.md)
  * [Zuweisen von Problemen](../../../manage-work/issues/manage-issues/assign-issues.md)

* Sie können Aufgabengebiete mit Projekt-, Aufgaben- oder Problem-Genehmigungsprozessen verknüpfen und jeder der Benutzer, die das Aufgabengebiet erfüllen können, kann eine Entscheidung über die Genehmigung treffen. Weitere Informationen finden Sie unter [Erstellen eines Genehmigungsprozesses für Arbeitselemente](../../../administration-and-setup/customize-workfront/configure-approval-milestone-processes/create-approval-processes.md).
* Sie können die folgenden Objekte für Aufgabengebiete freigeben:

  * Projekte
  * Aufgaben
  * Probleme
  * Portfolios
  * Programme
  * Vorlagen
  * Vorlagenaufgaben
  * Berichte
  * Dashboards

    Informationen zum Freigeben von Objekten finden Sie unter [Übersicht über Freigabeberechtigungen für Objekte](../../../workfront-basics/grant-and-request-access-to-objects/sharing-permissions-on-objects-overview.md).

* Beim Erstellen von Anfrage-Warteschlangen können Sie Aufgabengebiete mit Routing-Regeln verknüpfen. Weitere Informationen finden Sie unter [Routing-Regeln erstellen](../../../manage-work/requests/create-and-manage-request-queues/create-routing-rules.md).
* Sie können Aufgabengebieten Layoutvorlagen zuweisen. Jeder, dem das Aufgabengebiet als Primäre Rolle zugewiesen ist, kann [!DNL Workfront] gemäß der zugewiesenen Layout-Vorlage anzeigen.

  >[!NOTE]
  >
  >Wenn Benutzenden eine Layout-Vorlage zugewiesen wird, hat diese Vorlage Vorrang vor derjenigen, die ihrer primären Aufgabenrolle zugewiesen wurde. Weitere Informationen finden Sie unter [Benutzer einer Layoutvorlage zuweisen](../../../administration-and-setup/customize-workfront/use-layout-templates/assign-users-to-layout-template.md).

* Sie können Plänen und Initiativen Aufgabengebiete zuweisen, um die Verfügbarkeit Ihrer Ressourcen bei Verwendung von [!DNL Adobe Workfront Scenario Planner] zu verwalten. Dies erfordert eine zusätzliche Lizenz für [!DNL Scenario Planner]. Weitere Informationen finden Sie unter [Erste Schritte mit  [!DNL Scenario Planner]](../../../scenario-planner/get-started-with-scenario-planning.md).

