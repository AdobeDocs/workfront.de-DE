---
title: Verwalten Sie Ihre Adobe Workfront Planning-Instanz als eigenständiges Produkt
description: In diesem Artikel wird beschrieben, wie Sie Voreinstellungen und die Kundeninformationen für Adobe Workfront Planning verwalten können, wenn Ihr Unternehmen Is als eigenständiges Produkt erworben hat.
author: Alina
feature: Workfront Planning
recommendations: noDisplay, noCatalog
role: User, Admin
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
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
source-git-commit: 794654629c4ae17208182ce05ff7a1211bf9ec64
workflow-type: tm+mt
source-wordcount: '731'
ht-degree: 2%
---

# Instanz von Adobe Workfront Planning als eigenständiges Produkt verwalten

<!--

Add to this article the  "Administrator experience" section in this document, after Lilit proof it: https://adobe-my.sharepoint.com/:w:/r/personal/alinaw_adobe_com/_layouts/15/Doc.aspx?sourcedoc=%7B0EC828A2-7D86-42B5-B262-C79017BCF02A%7D&file=Without%20pricing_WFP_Standalone_Documentation.docx&action=default&mobileredirect=true

-->

>[!IMPORTANT]
>
>Die Informationen in diesem Artikel beziehen sich auf Adobe Workfront Planning, wenn es als eigenständiges Produkt gekauft wird. Lesen Sie diesen Artikel, wenn Ihr Unternehmen ein reines Adobe Workfront Planning-Paket erworben und kein Workfront Workflow-Paket gekauft hat.
>
>Informationen zu Adobe Workfront Planning beim Kauf zusammen mit einem Workfront-Paket finden Sie unter [Erste Schritte mit Adobe Workfront Planning](/help/quicksilver/planning/general/planning-overview.md).

<span class="preview">Die hervorgehobenen Informationen auf dieser Seite beziehen sich auf Funktionen, die noch nicht allgemein verfügbar sind. Sie ist nur in der Vorschau -Umgebung für alle Kunden verfügbar. Nach der Veröffentlichung in der Vorschau sind dieselben Funktionen auch monatlich in der Produktionsumgebung für Kunden verfügbar, die schnelle Versionen aktiviert haben. </span>

<span class="preview">Informationen zu Schnellversionen finden Sie unter [Aktivieren oder Deaktivieren von Schnellversionen für Ihre Organisation](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>

Als Workfront Planning-Administrator können Sie Ihre Adobe Workfront Planning-Instanz verwalten.

Neben der Anmeldung als anderer Benutzer können Sie die folgenden Einstellungen für Workfront Planning konfigurieren:

* [Benutzerdefinierte Quartale oder <span class="preview">Daten und Ereignisse</span>](#configure-dates-and-events)

<!--
<div class="preview">

* Access Levels

</div>
-->

* [Kundeninfos](#configure-customer-info)
* [Einstellungen](#configure-your-systems-preferences)
* Teams

  Weitere Informationen finden Sie unter [Teams in Adobe Workfront Planning als eigenständiges Produkt verwalten](/help/quicksilver/planning/planning-sta/manage-teams-in-planning-sta.md).
* Benutzende

  Weitere Informationen finden Sie unter [Verwalten von Benutzern in Adobe Workfront Planning als eigenständiges Produkt](/help/quicksilver/planning/planning-sta/manage-users-in-planning-sta.md).

Die Konfiguration von Workfront Planning als eigenständiges Produkt ähnelt der Konfiguration einiger Einstellungen in Adobe Workfront. Es gibt jedoch Einschränkungen hinsichtlich der Informationen, die in Workfront Planning verfügbar sind.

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
   <td role="rowheader"><p>Adobe Workfront-Planungspaket</p></td> 
   <td> 
<p>Beliebige Workfront-Planung als eigenständiges Paket</p>

</td> </tr>
  <tr> 
   <td role="rowheader"><p>Adobe Workfront-Lizenz</p></td> 
   <td><p>Planungsadmin</p>
   </td> 
  </tr>

</tbody> 
</table>

Weitere Informationen zum Zugriff, der für Workfront als eigenständiges Paket erforderlich ist, finden Sie unter [Zugriff, der für Adobe Workfront Planning als eigenständiges Produkt erforderlich ist](/help/quicksilver/planning/planning-sta/access-needed-for-planning-sta.md).
+++    

## Anmelden als eine andere Person

Als Planning-Administrator können Sie sich als ein anderer Benutzer anmelden, um Probleme für ihn zu beheben. Die Anmeldung als anderer Benutzer in Workfront Planning ähnelt der Anmeldung als anderer Benutzer in Workfront.

So melden Sie sich als anderer Benutzer an:

1. Melden Sie sich in Workfront Planning als Systemadministrator an.
1. Klicken Sie auf das Symbol **Hauptmenü** ![Hauptmenü](assets/main-menu-shell.png).
1. Klicken Sie auf **Anmelden als**.

Weitere Informationen finden Sie unter [Als anderer Benutzer anmelden](/help/quicksilver/administration-and-setup/add-users/create-and-manage-users/log-in-as-another-user.md).


## Konfigurieren von Datumsangaben und Ereignissen

Sie können benutzerdefinierte Quartale, benutzerdefinierte Wochen, <span class="preview"> Feiertage und benutzerdefinierte Ereignisse für Ihr System konfigurieren. Sie werden dann in den Zeitleisten-Ansichten der Datensätze verfügbar. </span>

So konfigurieren Sie benutzerdefinierte Quartale, Wochen, Feiertage und Ereignisse:

1. Melden Sie sich in Workfront Planning als Systemadministrator an.
1. Klicken Sie auf das Symbol **Hauptmenü** ![Hauptmenü](assets/main-menu-shell.png).
1. Klicken Sie auf **Daten und Ereignisse** und wählen Sie dann eine der folgenden Optionen:

   * **Benutzerdefinierte Quartale**: Sie können benutzerdefinierte Quartale erstellen, wenn die Quartale Ihres Unternehmens auf bestimmten Kriterien basieren, die keine Kalenderdaten sind (z. B. Geschäftstage oder Einkaufstage).

     Sie können bis zu 100 Quartale für Ihre Workfront Planning-Instanz konfigurieren. Sie können diese benutzerdefinierten Quartale in der Zeitleisten -Ansicht verwenden.

     Die Konfiguration benutzerdefinierter Quartale in Workfront Planning ähnelt der Konfiguration benutzerdefinierter Quartale in Workfront.

   <div class="preview">

   * **Regionale Feiertage**: Sie können dem Kalender Ihrer Organisation Feiertage hinzufügen.
   * **Benutzerspezifische Ereignisse**: Sie können für Ihre Organisation eindeutige Ereignisse hinzufügen, die sich auf die Verfügbarkeit des Teams auswirken können.

     Weitere Informationen finden Sie unter [Benutzerdefinierte Quartale für Adobe Workfront Planning konfigurieren](/help/quicksilver/planning/architecture/configure-dates-and-events-for-planning.md).

   </div>

<!--
<div class="preview">

## Access Levels

<span class="preview">As a Planning administrator, you can control what users can see and do in the product. From the Access levels area in Setup, you can create, configure, and assign access levels to users. Planning as a standalone product includes a default Planning Standard license type. Access levels are available to all existing and new Planning customers.</span>

To configure access levels: 

1. Log in as a System administrator in Workfront Planning. 
1. Click the **Main Menu** icon ![Main Menu](assets/main-menu-shell.png).
1. Click **Access Levels**. 

1. Select the access level you want to copy and customize, then click **Copy**.

   Or

   If you are editing an existing access level, select the access level by clicking the box at the left of that access level, then click **Edit**.

1. In the box that displays, update the following to configure the custom access level:

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader">Name</td> 
      <td> <p>Type a name for your access level. </p> <p>If you just copied an access level to create a new one, the default name is Access Level Name (Copy), where Access Level Name is the access level you copied.</p> <p><strong>Tip</strong>: We recommend that you include the original name of the access level in the name of the copy. For example, at ACME company, a copy of the Standard access level might be named ACME Standard.</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Description </td> 
      <td>Type a description for the access level. It's helpful to list here what an user with this access level will be able to access.</td> 
     </tr> 
   
    </tbody> 
   </table>

1. Select any of the following: 


   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     
     <tr> 
      <td role="rowheader">View only updates in which they have been included in the conversation</td> 
      <td> Enables users to see only comments where their name or the name of their team has been included. <p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Never allow users to delete comments </td> 
      <td> Prevents users from deleting the comments they make on items.  <p><b>NOTE</b>:</p> <p>No one can delete the comments of other users.</p> </td> 
     </tr> 
     <tr>
      <td role="rowheader">Disable Ideation space</td> 
      <td>
      <p>Select this setting to allow users to access Ideation space.</p> 
      <p>This is selected by default.</p>
      <p>For more information, see <a href="/help/quicksilver/planning/ideation/get-started-with-planning-ideation.md" class="MCXref xref">Get started with Ideation space for Adobe Workfront Planning </a>.</p>
      <p>This is selected by default.</p>
      </td> 
     </tr>
     <tr>
      <td role="rowheader">Disable the CX Coworker panel in Workfront</td> 
      <td>
      <p>Select this setting to allow users to access the Coworker panel.</p> 
      <p>For more information, see <a href="/help/quicksilver/ai-in-workfront/coworker-in-workfront/use-coworker-in-workfront.md" class="MCXref xref">Use CX Enterprise Coworker in Workfront</a>.</p>
      <p><b>NOTE:</b></p>
      <p>Not all customers have access to Coworker.</p>
      </td> 
     </tr>
      
     
    
    </tbody> 
   </table>

  
1. Click **Save**.

   After the access level is created, you can assign it to a user (unless it is a System Administrator access level). 
   
   For more information, see [Edit a user's profile](../../../administration-and-setup/add-users/create-and-manage-users/edit-a-users-profile.md). 
   
   For information about how an Adobe administrator assigns a System Administrator access level to a users, see the section [Create system administrators in Workfront with the Adobe Admin Console](/help/quicksilver/administration-and-setup/add-users/create-and-manage-users/admin-console.md#create-system-administrators-in-workfront-with-the-adobe-admin-console). in the article Manage users in the Adobe Admin Console.

</div>

-->

## Konfigurieren von Kundeninformationen

Im Rahmen der Konfiguration Ihres Adobe Workfront Planning-Produkts können Sie Details zu Ihrem Unternehmen im Abschnitt Kundeninformationen von Setup verwalten.

Die Konfiguration des Abschnitts „Kundeninformationen“ in Workfront Planning ähnelt der Konfiguration in Workfront.

1. Melden Sie sich in Workfront Planning als Systemadministrator an.
1. Klicken Sie auf das Symbol **Hauptmenü** ![Hauptmenü](assets/main-menu-shell.png).
1. Klicken Sie auf **System** und dann auf **Kundeninformationen**.

   Weitere Informationen finden Sie unter [Konfigurieren der grundlegenden Informationen für Ihr System](/help/quicksilver/administration-and-setup/get-started-wf-administration/configure-basic-info.md).


## Systemeinstellungen konfigurieren

Als Planning-Administrator können Sie Voreinstellungen für Ihr Workfront Planning-System konfigurieren.

Änderungen, die Sie im Bereich „Systemeinstellungen“ von Setup vornehmen, wirken sich auf alle Benutzenden in Ihrem System und deren Erfahrung mit Workfront Planning aus.

Es wird empfohlen, Ihre Systemeinstellungen während der Workfront-Planung als eigenständige Produktimplementierung zu konfigurieren und sie danach nur gelegentlich erneut aufzurufen.

Die Konfiguration Ihrer Workfront Planning-Systemeinstellungen ähnelt der Konfiguration in Workfront.

1. Melden Sie sich in Workfront Planning als Systemadministrator an.
1. Klicken Sie auf das Symbol **Hauptmenü** ![Hauptmenü](assets/main-menu-shell.png).
1. Klicken Sie auf **System** und dann auf **Voreinstellungen**.

   Weitere Informationen finden Sie unter [Systemeinstellungen konfigurieren](/help/quicksilver/administration-and-setup/manage-workfront/security/configure-security-preferences.md).

