---
title: Benutzer importieren
user-type: administrator
product-area: system-administration;user-management
navigation-topic: create-and-manage-users
description: Sie können Benutzende in die Adobe Workfront-Site importieren, indem Sie sie mit einem Netzwerkverzeichnisdienst (z. B. Active Directory oder einem anderen LDAP-Ordner) synchronisieren, oder Sie können Benutzende mithilfe einer Tabellenimportdatei importieren.
author: Becky
feature: System Setup and Administration
role: Admin
exl-id: 3dd99d01-a32f-4af8-90e3-f8c0e9027651
TQID: 'https://experienceleague.adobe.com/R-1JuM8RH2CYZM34FoUQUC6Bd9QBmBOqUj1Jmi8UP8g'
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
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 4c642a8ef31f3b9a03288f2d74e704be6ee86c55
workflow-type: tm+mt
source-wordcount: '490'
ht-degree: 11%
---
# Benutzende importieren

<!--

>[!IMPORTANT]
>
>The procedure described on this page applies only to organizations that have not yet been onboarded to the Admin Console. If your organization has been onboarded to the Adobe Admin Console, you must perform this action through the Adobe Admin Console.
>
>For instructions on editing a user's profile in the Adobe Admin Console, see the section "Add users" in the article [Bulk Upload Users](https://helpx.adobe.com/de/enterprise/using/bulk-upload-users.html) or contact your Adobe Admin Console Administrator.
>
>For a list of procedures that differ based on whether your organization has been onboarded to the Adobe Admin Console, see [Administration differences between Adobe Workfront and Adobe Business Platform](../../../administration-and-setup/get-started-wf-administration/actions-in-admin-console.md).

-->

Sie können Benutzer mithilfe einer Tabellenimportdatei importieren.

Bevor Sie einen neuen Benutzer erstellen, stellen Sie zunächst sicher, dass Sie alle Objekte erstellt haben, die Sie mit dem Benutzer verknüpfen möchten. Wenn Sie beispielsweise keinen Zeitplan erstellt haben, können Sie dem neuen Benutzer keinen Zeitplan zuweisen. Das Feld, mit dem Sie dem neuen Benutzer einen Zeitplan zuordnen, wird nicht im Bildschirm „Neuer Benutzer“ angezeigt.

## Zugriffsanforderungen

+++ Erweitern, um die Zugriffsanforderungen für die in diesem Artikel beschriebene Funktionalität anzuzeigen.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>Adobe Workfront-Paket</td> 
   <td><p>Beliebig</p></td> 
  </tr> 
  <tr> 
   <td>Adobe Workfront-Lizenz</td> 
   <td><p>Standard</p><p>Abo</p></td> 
  </tr> 
  <tr> 
   <td>Konfigurationen der Zugriffsebene</td> 
   <td> <p>Sie müssen eine der folgenden Möglichkeiten haben:</p> 
    <ul> 
     <li> <p>Die Zugriffsebene des Systemadministrators. </li> 
     <li> <p><b>Benutzer</b>-Einstellung in Ihrer Zugriffsebene konfiguriert zum <b>Bearbeiten</b>-Zugriff, mit <b>Erstellen</b> und mindestens einer der beiden <b>Benutzeradministratoroptionen</b>, die unter <b>Optimieren Sie Ihre Einstellungen</b><img src="assets/gear-icon-in-access-levels.png"> aktiviert sind. </p> <p>Wenn <b>Benutzeradministrator (Gruppenbenutzer)</b> aktiviert ist, müssen Sie Gruppenadministrator einer Gruppe sein, bei der der Benutzer Mitglied ist.</p> </li> 
    </ul> </td> 
  </tr> 
 </tbody> 
</table>

Weitere Informationen finden Sie unter [Zugriffsanforderungen](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md) in der Dokumentation zu Workfront.

+++

## Importieren von Benutzenden mit einer Tabellenkalkulationsimportdatei

{{step-1-to-users}}

1. Klicken Sie auf den Dropdownpfeil **Neuer Benutzer** und dann auf **Benutzer importieren**.

1. Laden Sie im angezeigten Feld **Benutzer importieren** die Beispieldatei herunter und aktualisieren Sie dann die Beispieldatei, um die persönlichen Informationen Ihrer eigenen Benutzer einzuschließen.

   Jede Zeile enthält die folgenden Felder:

   * **Vorname**
   * **Nachname**
   * **E-Mail-Adresse**

     E-Mail-Adressen müssen eindeutig sein.

   * **Zugriffsebene**

     Bei Zugriffsebenen wird zwischen Groß- und Kleinschreibung unterschieden.

   * **SSO-Anmelde-ID**

     Dieses Feld ist nur enthalten, wenn SSO in Ihrem System aktiviert ist. Sie müssen für jeden Benutzer die Federation ID in diesem Feld hinzufügen. Wenn Sie einen Benutzer über die Registerkarte Personen erstellen, können Sie ein Kennwort für den Benutzer einrichten, wenn Sie Benutzern die Anmeldung ohne SSO ermöglichen möchten. Die Importfunktion erlaubt es jedoch nicht, die SSO-ANMELDE-ID leer zu lassen.

   * Stellen Sie sicher, dass vor oder nach der E-Mail-Adresse eines Benutzers keine zusätzlichen Leerzeichen vorhanden sind.

   Wenn Sie mit einer Zeile fertig sind, sollte sie wie folgt aussehen:

   ![importing-new-users.png](assets/importing-new-users.png)

1. Speichern Sie die Datei an einem Speicherort auf Ihrer Workstation.
1. Klicken Sie auf **Datei auswählen** im Feld **Benutzer importieren**.

1. Navigieren Sie zu und wählen Sie die Datei aus, die Sie gespeichert haben.

<!--
1. (Optional) Select the **Send an invite email to this user** option to send an email invitation to the user, notifying them that a Workfront account has been created and prompting them to set their password.

   Deselect this option if you want to set the password for the user.

-->

1. Klicken Sie auf **Importieren**.

   Sie erhalten oben im Bildschirm eine Bestätigungsmeldung, dass die Benutzer erfolgreich importiert wurden.

>[!NOTE]
>
>Die Benutzer werden mit dem Status Deaktiviert und Ausstehende Genehmigung erstellt.
> 
>Wenn ein(e) Benutzende(r) den Status Deaktiviert und Ausstehende Genehmigung nicht innerhalb weniger Minuten verlässt und durch eine Bildschirmaktualisierung das Badge Ausstehende Genehmigung nicht entfernt wird, können Sie den Benutzerstapel direkt zur Adobe Admin Console hinzufügen.
>
>Anweisungen finden Sie unter [Verwalten mehrerer Benutzender | CSV-Massen-Upload](https://helpx.adobe.com/de/enterprise/using/bulk-upload-users.html) in der Adobe-Dokumentation.
