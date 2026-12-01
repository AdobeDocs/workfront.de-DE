---
product-area: projects
navigation-topic: approvals
title: Delegieren von Genehmigungsanfragen
description: Durch das Delegieren von Genehmigungsanfragen können Sie einen anderen Benutzer zuweisen, der Ihre Anfragen für einen bestimmten Zeitraum genehmigt, z. B. wenn Sie im Urlaub abwesend sind.
author: Courtney
feature: Work Management, Digital Content and Documents
exl-id: 01b76dd5-98cb-4f0d-97ff-7e665f843a9c
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/NaHz1Kof1NTCYBST3qhAy-K8BQZKvqOoI1VCEyA2yXM'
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
  - id: c10f2e93-7a58-4212-aa24-684c265ebe76
    internal-label: Requests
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
source-wordcount: '1203'
ht-degree: 3%
---
# Delegieren von Genehmigungsanfragen

Sie können die Ihnen zugewiesene Arbeit vorübergehend delegieren, während Sie abwesend sind. Sie können Aufgaben- und Problemzuweisungen oder Genehmigungsanfragen delegieren. In diesem Artikel wird beschrieben, wie Sie Genehmigungsanforderungen delegieren. Informationen zum Delegieren von Aufgaben- und Problemzuweisungen finden Sie unter [Aufgaben und Probleme delegieren](../../manage-work/delegate-work/how-to-delegate-work.md).

Sie können die folgenden Arten von Genehmigungen delegieren, unabhängig davon, wie die Genehmigung Ihnen zugewiesen wurde (unabhängig davon, ob sie direkt Ihnen, einem Team, dem Sie angehören, oder Ihrem Aufgabengebiet zugewiesen wurden):

* Projektgenehmigungen
* Aufgabengenehmigungen
* Genehmigungen erteilen

Sie können keine Genehmigungen für Arbeitszeittabellen, Dokumente oder Korrekturabzüge delegieren.

>[!NOTE]
>
>Um sicherzustellen, dass es nicht zu Inkonsistenzen mit den Daten kommt, die Sie für die Delegierung Ihrer Genehmigungen planen, empfehlen wir, dass die Zeitzone Ihres Benutzerprofils mit der Ihres Zeitplans übereinstimmt. Weitere Informationen finden Sie in den folgenden Artikeln:
>
>* [Zeitplan erstellen](../../administration-and-setup/set-up-workfront/configure-timesheets-schedules/create-schedules.md)
>* [Benutzerprofil bearbeiten](../../administration-and-setup/add-users/create-and-manage-users/edit-a-users-profile.md)
>

## Zugriffsanforderungen

+++ Erweitern, um die Zugriffsanforderungen für die in diesem Artikel beschriebene Funktionalität anzuzeigen.

<table style="table-layout:auto"> 
 <col> 
 </col> 
 <col> 
 </col> 
 <tbody> 
  <tr> 
   <td role="rowheader"><p>Adobe Workfront-Paket</p></td> 
   <td> <p>Beliebig</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Adobe Workfront-Lizenz</p></td> 
   <td>
   <p>Licht oder höher</p>
   <p>Überprüfen oder höher</p> 
   </td> 
  </tr> 
 </tbody> 
</table>

Weitere Informationen finden Sie unter [Zugriffsanforderungen](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md) in der Dokumentation zu Workfront.

+++

## Grundlegendes zum Benutzerzugriff für delegierte Genehmigungen

Während des festgelegten Genehmigungszeitraums hat der Benutzer, an den Sie eine Genehmigungsanfrage delegieren, die folgenden Fähigkeiten:

* Kann vorhandene Genehmigungsanforderungen genehmigen oder ablehnen, wenn keine Entscheidung getroffen wurde
* Kann neue Genehmigungsanforderungen, die innerhalb eines bestimmten Zeitraums empfangen werden, genehmigen und ablehnen
* Hat Ansichtszugriff auf Objekte, die auf Genehmigung warten

  >[!NOTE]
  >
  > Der Adobe Workfront-Administrator kann den Zugriff von Benutzenden auf bestimmte Objekttypen einschränken. Wenn ein(e) Benutzende(r) keinen Zugriff auf einen Objekttyp hat und dem/r Benutzenden eine Genehmigung dieses Typs delegiert wird, hat der/die Benutzende keinen Lesezugriff auf das Objekt. Der Benutzer kann jedoch weiterhin Genehmigungsanfragen von der **Startseite** genehmigen oder ablehnen, wie unter [Genehmigen von Arbeit](../../review-and-approve-work/manage-approvals/approving-work.md) beschrieben.\
  >Beispiel: Benutzer A gehört zu Gruppe A. Der Workfront-Administrator hat die Zugriffsrechte von Gruppe A eingeschränkt, sodass Benutzende in dieser Gruppe keine Aufgaben in Workfront sehen können. Wenn eine Aufgabengenehmigungsanfrage an einen Benutzer delegiert wird, kann Benutzer A die Aufgabe, mit der die Genehmigung verknüpft ist, nicht anzeigen. Benutzer A kann jedoch die Genehmigungsanfrage von der Startseite aus genehmigen oder ablehnen.

  Informationen dazu, wie der Workfront-Administrator den Zugriff auf Objekttypen innerhalb von Setup einschränken kann, finden Sie unter [Erstellen oder Ändern benutzerdefinierter Zugriffsebenen](../../administration-and-setup/add-users/configure-and-grant-access/create-modify-access-levels.md). 

Nachdem die Delegierung der Genehmigung gestoppt oder abgebrochen wurde, hat der Benutzer als genehmigende Person angegeben:

* hat keinen Zugriff mehr auf die Genehmigung von Arbeiten für Elemente, die eine Genehmigung erfordern
* Hat weiterhin Ansichtszugriff auf Arbeitselemente\
  Benutzende, denen über eine Genehmigungsdelegierung Ansichtszugriff auf Objekte gewährt wurde, behalten diesen Ansichtszugriff selbst dann, wenn die Genehmigungsdelegierung beendet oder zurückgerufen wird. Um den Ansichtszugriff auf alle Objekte zu entfernen, auf die der Benutzer während der Zeit, in der Genehmigungen delegiert wurden, Zugriff hatte, müssen Sie zum -Objekt gehen und Zugriffsrechte direkt aus dem -Objekt entfernen.

## Delegieren Ihrer Genehmigungen an einen anderen Benutzer {#delegate-your-approvals-to-another-user}

Sie können die folgenden Arten von Genehmigungen delegieren, unabhängig davon, wie die Genehmigung Ihnen zugewiesen wurde (unabhängig davon, ob sie direkt Ihnen, einem Team, dem Sie angehören, oder Ihrem Aufgabengebiet zugewiesen wurden):

* Projektgenehmigungen
* Aufgabengenehmigungen
* Genehmigungen erteilen

Sie können keine Genehmigungen für Arbeitszeittabellen, Dokumente oder Korrekturabzüge delegieren.

Beachten Sie beim Delegieren von Genehmigungen Folgendes:

* Wenn Sie Genehmigungen delegieren, werden alle Ihre Genehmigungen delegiert. Einzelne Genehmigungsanforderungen können nicht delegiert werden.
* Sie können Genehmigungen nur an einen Benutzer delegieren. Genehmigungen können nicht gleichzeitig an mehrere Benutzer delegiert werden.\
  Alle Genehmigungen für alle Projekte, Aufgaben und Probleme werden an den von Ihnen bestimmten Benutzer delegiert.
* Maximal 5 Benutzer können gleichzeitig Genehmigungen an denselben Benutzer delegieren. Mit anderen Worten: Ein einzelner Benutzer kann nicht als temporäre genehmigende Person für mehr als 5 Benutzer gleichzeitig benannt werden.
* Auf der Registerkarte Aktualisierungen wird eine Aktivität bezüglich Validierungen angezeigt. Sie müssen „Systemaktualisierungen anzeigen“ aktiviert haben. Sowohl der Benutzer, der die Genehmigung delegiert, als auch der Benutzer, an den die Genehmigungen delegiert werden, erhalten eine E-Mail-Benachrichtigung bezüglich der Genehmigungsaktivität.

### Delegieren von Genehmigungen aus dem Bereich Startseite


So delegieren Sie Genehmigungen an einen anderen Benutzer:

1. Klicken Sie oben rechts auf das **[!UICONTROL Hauptmenü]** ![Hauptmenüsymbol](assets/main-menu-icon.png) und dann auf **[!UICONTROL Startseite]**.
1. (Bedingt) Klicken Sie auf **Anpassen**, um das Widget **Meine Genehmigungen** hinzuzufügen.
1. Gehen Sie zum Widget Meine Genehmigungen und klicken Sie dann auf **Meine Genehmigungen delegieren**.

   >[!NOTE]
   >
   >Workfront-Admins können die Delegierung von Genehmigungen über den Bereich „Setup“ deaktivieren. Wenn die Delegierung von Genehmigungen deaktiviert ist, wird die Schaltfläche Genehmigungen delegieren nicht angezeigt.

   ![Genehmigungen auf der Startseite delegieren](assets/delegate-approvals-home.png)

1. Geben Sie im Abschnitt „Meine Genehmigungen delegieren“ folgende Informationen an:

   * **Name**: Geben Sie den Namen des Benutzers ein, an den Sie Genehmigungen delegieren möchten, und klicken Sie auf den Namen, wenn er im Dropdown-Menü angezeigt wird.
   * **Startdatum**: Wählen Sie das Datum aus, an dem die Genehmigungen weitergeleitet werden sollen. Die Weiterleitung beginnt um 12:00 Uhr an dem von Ihnen ausgewählten Datum.\
     Das Startdatum muss das aktuelle Datum oder ein Datum in der Zukunft sein.
   * **Enddatum**: Führen Sie einen der folgenden Schritte aus:
     * Wählen Sie das Datum aus, an dem Genehmigungen nicht mehr weitergeleitet werden sollen. Die Weiterleitung endet um 23:59 Uhr an dem von Ihnen ausgewählten Datum.
     * Wählen Sie **Kein Enddatum** aus, um Workfront so zu konfigurieren, dass Genehmigungen auf unbestimmte Zeit delegiert werden.

1. Klicken Sie auf **Speichern**.

### Delegieren von Genehmigungen von Ihrem Benutzerprofil

1. Klicken Sie auf das Symbol **Hauptmenü** > **Ihr Name** > **Urlaub** im linken Bedienfeld.
1. Klicken Sie auf **Genehmigungen delegieren**.

   >[!NOTE]
   >
   >Workfront-Admins können die Delegierung von Genehmigungen über den Bereich „Setup“ deaktivieren. Wenn die Delegierung von Genehmigungen deaktiviert ist, wird die Schaltfläche Genehmigungen delegieren nicht angezeigt.

1. Geben Sie im Abschnitt „Meine Genehmigungen delegieren“ folgende Informationen an:

   * **Name**: Geben Sie den Namen des Benutzers ein, an den Sie Genehmigungen delegieren möchten, und klicken Sie auf den Namen, wenn er im Dropdown-Menü angezeigt wird.
   * **Startdatum**: Wählen Sie das Datum aus, an dem die Genehmigungen weitergeleitet werden sollen. Die Weiterleitung beginnt um 12:00 Uhr an dem von Ihnen ausgewählten Datum.\
     Das Startdatum muss das aktuelle Datum oder ein Datum in der Zukunft sein.
   * **Enddatum**: Führen Sie einen der folgenden Schritte aus:
     * Wählen Sie das Datum aus, an dem Genehmigungen nicht mehr weitergeleitet werden sollen. Die Weiterleitung endet um 23:59 Uhr an dem von Ihnen ausgewählten Datum.
     * Wählen Sie **Kein Enddatum** aus, um Workfront so zu konfigurieren, dass Genehmigungen auf unbestimmte Zeit delegiert werden.

## Aktualisieren oder Beenden einer Genehmigungsdelegierung {#update-or-stop-an-approval-delegation}

1. Klicken Sie oben rechts auf das **[!UICONTROL Hauptmenü]** ![Hauptmenüsymbol](assets/main-menu-icon.png) und dann auf **[!UICONTROL Startseite]**.
1. (Bedingt) Klicken Sie auf **Anpassen**, um das Widget **Meine Genehmigungen** hinzuzufügen.

1. Gehen Sie zum Widget Meine Genehmigungen und klicken Sie dann auf **Delegierung bearbeiten**.
   ![Delegationen bearbeiten](assets/edit-delegations.png)
<!--
   Or

   If your system or group administrator enabled task and issue delegation, click **Edit delegation**, then click **Delegate approvals**.
   -->

1. (Bedingt) Führen Sie einen der folgenden Schritte aus:

   * Um die vorhandene Genehmigungsdelegierung zu aktualisieren: Ändern Sie die angezeigten Informationen und klicken Sie dann auf **Speichern**.

   * Um die vorhandene Delegierung zu stoppen: Klicken Sie auf **Delegierung stoppen** und klicken Sie dann auf **Delegierung stoppen**, um sie zu bestätigen.

## Delegierte Genehmigungen anzeigen {#view-delegated-approvals}

Im Widget Meine Genehmigungen können Sie nur die folgenden Arten von Genehmigungsdelegierungen anzeigen:

* Projektgenehmigungen
* Aufgabengenehmigungen
* Genehmigungen erteilen

So zeigen Sie delegierte Genehmigungen an:

1. Klicken Sie oben rechts auf das **[!UICONTROL Hauptmenü]** ![Hauptmenüsymbol](assets/main-menu-icon.png) und dann auf **[!UICONTROL Startseite]**.
1. (Bedingt) Klicken Sie auf **Anpassen**, um das Widget **Meine Genehmigungen** hinzuzufügen.
1. Klicken Sie im Widget **Meine Genehmigungen** auf das Dropdown-Menü **Filter** und dann auf **Delegierte Genehmigungen**.\
   Alle an Sie delegierten Genehmigungen werden in der Liste angezeigt.
