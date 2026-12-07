---
product-area: workfront-integrations;agile-and-teams;user-management
navigation-topic: workfront-for-microsoft-teams
title: Zugriff auf [!DNL Adobe Workfront] von [!DNL Microsoft] Teams
description: Sie können auf [!DNL Adobe Workfront] von [!DNL Microsoft Teams] aus zugreifen und mehrere Aktionen in [!DNL Workfront] durchführen, indem Sie Befehle entweder im Workfront-Bot-Kanal oder einem anderen Team-Kanal eingeben.
author: Becky
feature: Workfront Integrations and Apps
exl-id: a12277e8-2c2e-4b53-990f-6ee9a6541492
TQID: 'https://experienceleague.adobe.com/ztTWhJ3wias0xujQofaN-PZZfSM1BHNnCajJnruzdO8'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: f48b5020-b9cd-4d99-bc6e-42c35e90c1f8
    internal-label: Integrations
  - id: a1f87682-0525-5459-aa06-3560bb4c3b2a
    internal-label: Workfront Integrations and Apps
subfeature_v2:
  - id: a7ef0b24-c866-4849-a368-53678af2dfe5
    internal-label: Adobe Workfront for Microsoft Teams
  - id: b04e3dc0-3a59-45b1-aa02-b0b6d5f87eff
    internal-label: Approvals
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 4c642a8ef31f3b9a03288f2d74e704be6ee86c55
workflow-type: tm+mt
source-wordcount: '521'
ht-degree: 28%
---
# Zugriff auf [!DNL Adobe Workfront] von [!DNL Microsoft Teams]

<!--Audited: 01/2024-->

>[!IMPORTANT]
>
>Da [Microsoft auf den neuen Teams-Client umstellt](https://learn.microsoft.com/de-de/microsoftteams/teams-classic-client-end-of-availability), ist der Classic Teams-Client nach dem 1. Juli 2025 nicht mehr verfügbar. Um Microsoft Teams und integrierte Anwendungen wie Workfront weiterhin verwenden zu können, müssen Kundinnen und Kunden vor diesem Datum zum neuen Teams-Client wechseln.
>
>Die aktualisierte Workfront-Integration ist jetzt verfügbar und vollständig mit dem neuen Teams-Erlebnis kompatibel. In den meisten Fällen wird Workfront automatisch angezeigt, sobald Benutzende den Wechsel vollzogen haben. Ist dies nicht der Fall, kann die Integration manuell über den Microsoft Teams App Store installiert werden. Informationen zum Installieren oder Überprüfen der Workfront-Integration im neuen Teams-Client finden Sie unter [Installieren [!DNL Adobe Workfront]  für Microsoft Teams](/help/quicksilver/workfront-integrations-and-apps/using-workfront-with-microsoft-teams/install-workfront-ms-teams.md).


Sie können auf [!DNL Adobe Workfront] von [!DNL Microsoft Teams] aus zugreifen und mehrere Aktionen in [!DNL Workfront] durchführen, indem Sie Befehle entweder im Bot-Kanal [!DNL Workfront] oder einem anderen Team-Kanal eingeben.

Folgendes können Sie in [!DNL Workfront] von [!DNL Microsoft Teams] aus tun:

* Nach Projekten, Aufgaben oder Problemen suchen
* Erstellen persönlicher Aufgaben
* Auf Benachrichtigungen antworten
* Dokumentengenehmigungen verwalten

Die Befehle, die Sie von [!DNL Microsoft Teams] zur Durchführung dieser Aktionen verwenden, unterscheiden sich je nachdem, über welchen Kanal Sie auf [!DNL Workfront] zugreifen möchten.

>[!NOTE]
>
>[!DNL Microsoft Teams] unterstützt [!DNL Internet Explorer] nicht mehr. Um [!DNL Adobe Workfront for Microsoft Teams integration] zu verwenden, müssen Sie einen anderen Webbrowser als [!DNL Internet Explorer] verwenden.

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
   <td> <p>Standard</p>
   <p>Work oder höher</p> </td> 
  </tr> 
 </tbody> 
</table>

Weitere Informationen finden Sie unter [Zugriffsanforderungen](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md) in der Dokumentation zu Workfront.

+++

## Voraussetzungen

Sie können persönliche Aufgaben in [!DNL Adobe Workfront] von [!DNL Microsoft Teams] erstellen, wenn die folgenden Bedingungen erfüllt sind:

* Ein Teambesitzer hat [!DNL Workfront for Microsoft Teams] für Ihr Team installiert und konfiguriert.
* Sie sind bei [!DNL Workfront] von [!DNL Microsoft Teams] angemeldet.

## Zugriff auf [!DNL Workfront] über den Bot-Chat-Kanal [!DNL Workfront]

Sie müssen bei Workfront angemeldet sein.

1. Öffnen Sie den Bot-Chat-Kanal **[!DNL Workfront]**.
1. Klicken Sie auf das Symbol **[!DNL Workfront]** unter dem Textfeld, um das Suchfeld anzuzeigen.

   ![teams_search_box_in_the_bot_channel.PNG](assets/teams-search-box-in-the-bot-channel-350x456.png)

1. Beginnen Sie mit der Eingabe des Namens eines Projekts, einer Aufgabe oder eines Problems.

   Informationen zur Suche nach Elementen finden Sie im Abschnitt [Suchen nach und Freigeben von [!DNL Adobe Workfront] Elementen in [!DNL Microsoft Teams]](../../workfront-integrations-and-apps/using-workfront-with-microsoft-teams/search-for-and-share-wf-items-in-ms-teams.md) in the article [Search for and share [!DNL Adobe Workfront] Elementen in [!DNL Microsoft Teams]](../../workfront-integrations-and-apps/using-workfront-with-microsoft-teams/search-for-and-share-wf-items-in-ms-teams.md).

1. Klicken Sie auf das Feld **[!UICONTROL Fragen hier eingeben]**.

   ![ms_teams_type_your_questions_here_and_what_can_I_do_fields.png](assets/ms-teams-type-your-questions-here-and-what-can-i-do-fields-350x71.png)

1. Führen Sie einen der folgenden Schritte aus:

   * Klicken Sie auf **[!UICONTROL Was kann ich tun?]**, dann **[!UICONTROL Anmelden]** oder **[!UICONTROL Melden Sie sich ab]** von [!DNL Workfront], erstellen Sie eine **[!UICONTROL neue Aufgabe]** (persönliche Aufgabe) in [!DNL Workfront] oder erhalten Sie **[!UICONTROL Hilfe]**, indem Sie die verfügbaren Befehle auflisten.

   * Greifen Sie auf [!DNL Workfront] direkt zu, indem Sie einen Befehl in das Feld **[!UICONTROL Hier Ihre Fragen eingeben]**.

     Bei Befehlen wird nicht zwischen Groß- und Kleinschreibung unterschieden.

     Der Bot [!DNL Workfront] antwortet mit Ihrer Anfrage im Chat-Kanal [!DNL Workfront] für Bots.

## Zugriff auf [!DNL Workfront] über einen Team-Kanal

Sie müssen bei Workfront angemeldet sein.

1. Öffnen Sie einen Team-Kanal, geben Sie **@[!DNL Workfront]** ein und wählen Sie dann **[!DNL Workfront].** aus.

1. Klicken Sie auf **[!UICONTROL Suchen]**, um nach einem Projekt, einer Aufgabe oder einem Problem zu suchen.

   Informationen zum Suchen nach Elementen finden Sie im Artikel [Suchen nach und Freigeben von [!DNL Adobe Workfront] Elementen in [!DNL Microsoft Teams]](../../workfront-integrations-and-apps/using-workfront-with-microsoft-teams/search-for-and-share-wf-items-in-ms-teams.md) section in the [Search for and share [!DNL Adobe Workfront] Elementen in [!DNL Microsoft Teams]](../../workfront-integrations-and-apps/using-workfront-with-microsoft-teams/search-for-and-share-wf-items-in-ms-teams.md).

1. Geben Sie einen der folgenden Befehle ein, um diese Aktionen in Workfront durchzuführen.\
   Bei Befehlen wird nicht zwischen Groß- und Kleinschreibung unterschieden:

   * **[!UICONTROL Anmelden]**, um sich bei [!DNL Workfront] anzumelden
   * **[!DNL Log out]**, um sich von Workfront abzumelden
   * **[!DNL New task]**, um eine neue persönliche Aufgabe zu erstellen

     Informationen zum Erstellen von Aufgaben aus [!DNL Microsoft Teams] finden Sie unter [Erstellen [!DNL Adobe Workfront] Aufgaben aus [!DNL Microsoft Teams]](../../workfront-integrations-and-apps/using-workfront-with-microsoft-teams/create-workfront-tasks-from-ms-teams.md).

   * **[!UICONTROL Hilfe]** zum Anzeigen einer Liste aller verfügbaren Befehle.

     Der Bot [!DNL Workfront] antwortet mit Ihrer Anfrage im Chat-Kanal [!DNL Workfront] für Bots.

1. Wechseln Sie zum Bot-Chat-Kanal [!DNL Workfront], um auf [!DNL Workfront] zuzugreifen, und stellen Sie Ihre Anfrage ab.
