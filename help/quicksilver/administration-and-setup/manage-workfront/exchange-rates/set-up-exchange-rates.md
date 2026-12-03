---
user-type: administrator
product-area: system-administration;setup
navigation-topic: exchange-rates
title: Einrichten von Wechselkursen
description: Wechselkurse wirken sich auf alle Finanzelemente in Workfront aus. Die Basiswährung ist die Standardwährung für alle Projekte im System.
feature: System Setup and Administration
role: Admin
author: Lisa
exl-id: 149c08de-fd3a-465a-afd1-0b53012d30d8
TQID: 'https://experienceleague.adobe.com/7D54XR0cFqGEbzYzRh9dWHVEKj0xZLR-GYLIe5-0NMo'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: d5896d07-2812-5418-8b18-8957a0d7f0fb
    internal-label: System Setup and Administration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 6160084b5c3bafd50c86fe70b40bc02b184b0553
workflow-type: tm+mt
source-wordcount: '1085'
ht-degree: 4%
---
# Einrichten von Wechselkursen

{{preview-fast-release-general}}

<!--
<p data-mc-conditions="QuicksilverOrClassic.Draft mode">*** DON'T DELETE, DRAFT OR HIDE THIS ARTICLE. IT IS LINKED TO THE PRODUCT, THROUGH THE CONTEXT SENSITIVE HELP LINKS. **</p>
-->


Als Adobe Workfront-Administrator können Sie in Workfront Wechselkurse einrichten. Dazu gehört Folgendes:

* Festlegen der Standardwährung für das Workfront-System
* Wechselkurse in Workfront werden entsprechend den aktuellen Wechselkursen aktualisiert
* Konfigurieren der Wechselkurse für mehrere Währungen (dadurch können Benutzer eine Standardwährung für einzelne Projekte auswählen)

Wechselkurse wirken sich auf alle Finanzelemente in Workfront aus. Die Basiswährung ist die Standardwährung für alle Projekte und Berichte im gesamten System, es sei denn, sie wird für ein bestimmtes Projekt oder Aufgabengebiet überschrieben. Die aktuelle Basis- oder Standardwährung wird in der Liste mit dem Symbol ![Standardwährungssymbol](assets/default-icon.png) gekennzeichnet. Sie können auch festlegen, dass Finanzinformationen in Währungen angezeigt werden sollen, die in Ihrem System verfügbar sind und sich von der Basiswährung oder der des Projekts unterscheiden, wenn Sie sie in einem Bericht oder einer Liste anzeigen. Weitere Informationen finden Sie unter [Erstellen von Finanzdatenberichten mit eindeutigen Wechselkursen](../../../reports-and-dashboards/reports/creating-and-managing-reports/create-financial-data-reports-unique-exchange-rates.md).

Weitere Informationen zum Überschreiben der Basiswährung in Workfront für Projekte und Aufgabengebiete finden Sie in den folgenden Artikeln:

* [Projektwährung ändern](../../../manage-work/projects/project-finances/change-project-currency.md)
* [Erstellen und Verwalten von Aufgabengebieten](../../../administration-and-setup/set-up-workfront/organizational-setup/create-manage-job-roles.md)

Die Art und Weise, wie Sie Wechselkurse einrichten, wirkt sich darauf aus, ob die Benutzer die Wechselkurse für ein bestimmtes Projekt ändern können.

>[!IMPORTANT]
>
>Wechselkurse in Workfront sind nicht dynamisch. Der von Ihnen festgelegte Wert muss aktualisiert werden, wenn Wechselkursänderungen auftreten.

## Zugriffsanforderungen

+++ Erweitern, um die Zugriffsanforderungen für die in diesem Artikel beschriebene Funktionalität anzuzeigen.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>Adobe Workfront-Paket</td> 
   <td><p>So richten Sie Wechselkurse ein: Beliebiges Workfront- oder Workflow-Paket</p>
       <p>So wenden Sie ein Gültigkeitsdatum auf Wechselkurse an: Workflow-Ultimate-Paket</p></td> 
  </tr> 
  <tr> 
   <td>Adobe Workfront-Lizenz</td> 
   <td><p>Standard</p>
       <p>Abo</p></td>
  </tr> 
  <tr> 
   <td>Konfigurationen der Zugriffsebene</td> 
   <td>Systemadmin</td> 
  </tr> 
 </tbody> 
</table>

Weitere Informationen finden Sie unter [Zugriffsanforderungen in der Dokumentation zu Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Einrichten von Wechselkursen

{{step-1-to-setup}}

1. Klicken Sie auf **Projekteinstellungen** > **Wechselkurse**.
1. Klicken Sie auf **Währung hinzufügen**.
1. Geben Sie in das Feld **Währung hinzufügen** den Namen der Währung ein und klicken Sie darauf, wenn sie in der Dropdown-Liste angezeigt wird.
1. Geben Sie im Feld **Wechselkurs** den Kurs für die von Ihnen ausgewählte Währung ein, verglichen mit der Währung, die im System als Basiswährung festgelegt ist.
1. Klicken Sie auf **Hinzufügen**, um die neue Währung und deren Wechselkurs hinzuzufügen.
1. (Optional) Führen Sie einen der folgenden Schritte aus, um die Basiswährung (Standard) zu ändern:

   * Aktivieren Sie das Kontrollkästchen neben dem Währungsnamen und wählen Sie in der Aktionsleiste am unteren Bildschirmrand **Standard festlegen** aus.
   * Bewegen Sie den Mauszeiger über den Währungsnamen und klicken Sie auf das angezeigte Menü **Mehr**. Wählen Sie dann **Standard festlegen**.

     Die neue Standardwährung wird mit dem Symbol ![Standardwährungssymbol](assets/default-icon.png) aktualisiert.

     >[!NOTE]
     >
     >Die Standardwährung wird immer zuerst in der Liste angezeigt, unabhängig davon, wie die Liste sortiert ist.

1. <span class="preview">(Optional) Um eine Währung für die Verwendung in Wechselkursen zu deaktivieren, aktivieren Sie das Kontrollkästchen neben dem Währungsnamen, wählen Sie **Deaktivieren** in der Aktionsleiste am unteren Bildschirmrand aus und klicken Sie im Bestätigungsfeld auf **Deaktivieren**. Die Standardwährung kann nicht deaktiviert werden.</span>

   <span class="preview">Wenn Sie eine Währung deaktivieren, anstatt sie zu löschen, können Sie sie später erneut aktivieren. Deaktivierte Währungen werden nicht in Listen angezeigt und eine deaktivierte Währung kann nicht als Standardwährung für ein Projekt festgelegt werden. Wenn für ein Projekt vor der Deaktivierung die Währung und der Wechselkurs festgelegt wurden, bleibt die Währung im Projekt.</span>

   <span class="preview">Bei einer deaktivierten Währung ist das Feld **Aktiv** deaktiviert. Um die Währung erneut zu aktivieren, aktivieren Sie das Kontrollkästchen neben dem Währungsnamen, wählen Sie **Aktivieren** in der Aktionsleiste am unteren Bildschirmrand aus und klicken Sie im Bestätigungsfeld auf **Aktivieren**.</span>

1. (Optional) Um eine Währung zu löschen, aktivieren Sie das Kontrollkästchen neben dem Währungsnamen, wählen Sie **Löschen** in der Aktionsleiste am unteren Bildschirmrand aus und klicken Sie im Bestätigungsfeld auf **Löschen**. Die Standardwährung kann nicht gelöscht werden.

## Festlegen eines effektiven Datums für die Wechselkurse einer Währung

Termine für die Wechselkurse einer Währung sind so konfiguriert, dass ein Kurswert an einem bestimmten Datum endet und ein anderer Kurs beginnt. Der Wechselkurs für das richtige Datum wird dann in finanziellen Berechnungen verwendet.

>[!NOTE]
>
>Durch die Konfiguration datumswirksamer Wechselkurse wird festgelegt, welcher Systemwechselkurs für ein bestimmtes Datum gilt. Dies bedeutet nicht, dass alle finanziellen Berechnungen des Projekts für jeden Tag einen anderen Wechselkurs verwenden.
>
>Wenn die Einstellung **Datumsbasierte Wechselkurse verwenden aus dem System** für ein Projekt aktiviert ist, verwenden die geplanten Kosten und Einnahmen den Systemwechselkurs, der am **Wechselkursdatum** des Projekts gültig ist. Sie verwenden nicht automatisch den effektiven Tarif für jeden Tag der geplanten Arbeit.
>
>Informationen dazu, wie Sie ein Projekt so einrichten, dass es die datumswirksamen Wechselkurse auf Systemebene verwendet, finden Sie unter [Projekte bearbeiten](/help/quicksilver/manage-work/projects/manage-projects/edit-projects.md#finance).

{{step-1-to-setup}}

1. Klicken Sie auf **Projekteinstellungen** > **Wechselkurse**.
1. Select nimmt in der Liste eine Währung auf und klickt in der Aktionsleiste auf **Daten verwalten**.
1. Wählen Sie im Dialogfeld **(Währungsname) Gültigkeitskurse** ein **Enddatum** für den aktuellen Wechselkurs.

   ODER

   Wählen Sie ein **Startdatum** für den neuen Wechselkurs.

   Der erste Wechselkurs hat kein Startdatum und der letzte Kurs hat kein Enddatum. Einige Daten werden automatisch hinzugefügt. Wenn beispielsweise der erste Kurs kein Enddatum hat und Sie einen Wechselkurs mit dem Startdatum 1. Dezember 2025 hinzufügen, wird dem ersten Kurs das Enddatum 30. November 2025 hinzugefügt, damit keine Lücken entstehen.

   ![Dialog „Datumswirksame Wechselkurse“](assets/euro-date-effective-rates.png)

1. Geben Sie den neuen **Wechselkurs**-Wert ein.
1. (Optional) Klicken Sie auf **Gültigkeitsdatum hinzufügen**, um weitere Wechselkurse mit Gültigkeitsdaten für diese Währung hinzuzufügen.
1. Klicken Sie auf **Speichern**.

## Benutzern ermöglichen, die Standardwährung für ein Projekt zu ändern

Benutzer können die Standardwährung für ein Projekt ändern, wenn die folgenden Bedingungen erfüllt sind:

* Der Benutzer verfügt über eine Standard- oder Planlizenz mit administrativem Zugriff auf Wechselkurse.

  Weitere Informationen finden Sie unter [Benutzern administrativen Zugriff auf bestimmte Bereiche gewähren](../../../administration-and-setup/add-users/configure-and-grant-access/grant-users-admin-access-certain-areas.md).

* Auf dem Workfront-System ist mehr als eine Währung aktiviert.

Informationen dazu, wie Benutzer die Standardwährung für ein bestimmtes Projekt ändern können, finden Sie unter [Ändern der Projektwährung](../../../manage-work/projects/project-finances/change-project-currency.md).

## Benutzern ermöglichen, die Standardwährung für ein Aufgabengebiet zu ändern

Benutzer können die Währung für ein Aufgabengebiet ändern, wenn die folgenden Bedingungen erfüllt sind:

* Der Benutzer verfügt über eine Standard- oder Planlizenz mit administrativem Zugriff auf Aufgabengebiete.

  Weitere Informationen finden Sie unter [Benutzern administrativen Zugriff auf bestimmte Bereiche gewähren](../../../administration-and-setup/add-users/configure-and-grant-access/grant-users-admin-access-certain-areas.md).

* Im Workfront-System sind mehrere Währungen aktiviert.

Informationen dazu, wie Benutzer die Standardwährung für ein bestimmtes Aufgabengebiet ändern können, finden Sie unter [Aufgabengebiete erstellen und verwalten](../../../administration-and-setup/set-up-workfront/organizational-setup/create-manage-job-roles.md).



