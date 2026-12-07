---
product-area: workfront-integrations
navigation-topic: workfront-for-slack
title: Zugriff auf [!DNL Adobe Workfront] von [!DNL Slack]
description: Durch die Integration von [!DNL Adobe Workfront] mit [!DNL Slack] können Sie von Slack aus auf [!DNL Workfront] zugreifen oder bestimmte Aktionen in [!DNL Workfront] mit einem Schrägstrich durchführen. Die Integration kann aus jeder [!DNL Slack]-Umgebung verwendet werden, einschließlich der [!DNL Slack]-Mobile-App.
author: Becky
feature: Workfront Integrations and Apps
exl-id: 5f531217-3bd6-4156-8b9f-eabc95d4df10
TQID: 'https://experienceleague.adobe.com/V4D5BMnBLj86eShUxyR6UP8lRM3ibi6fwdL8G9QbN0k'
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
  - id: b04e3dc0-3a59-45b1-aa02-b0b6d5f87eff
    internal-label: Approvals
  - id: e4fedd42-4a54-4109-859f-13c7f0366a72
    internal-label: Adobe Workfront for Slack
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 4c642a8ef31f3b9a03288f2d74e704be6ee86c55
workflow-type: tm+mt
source-wordcount: '1099'
ht-degree: 5%
---
# Zugriff auf [!DNL Adobe Workfront] von [!DNL Slack]

Durch die Integration von [!DNL Adobe Workfront] mit [!DNL Slack] können Sie auf [!DNL Workfront] von [!DNL Slack] aus zugreifen oder bestimmte Aktionen in [!DNL Workfront] mit einem Schrägstrich durchführen. Die Integration kann aus jeder [!DNL Slack]-Umgebung verwendet werden, einschließlich der [!DNL Slack]-Mobile-App.

Sie oder Ihr [!DNL Slack]-Administrator müssen die [!DNL Workfront]-App in Ihrer [!DNL Slack]-Instanz installieren, bevor Sie [!DNL Workfront] von [!DNL Slack] verwenden können. Weitere Informationen finden Sie unter [Konfigurieren von Adobe Workfront für Slack](../../workfront-integrations-and-apps/using-workfront-with-slack/configure-workfront-for-slack.md).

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
   <td> <p>Beliebig</p>
  </tr> 
 </tbody> 
</table>

Weitere Informationen finden Sie unter [Zugriffsanforderungen](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md) in der Dokumentation zu Workfront.

+++

## Über Schrägstriche {#about-slash-commands}

Bei Verwendung von [!DNL Slack] geben Sie Nachrichten in ein Nachrichtenfeld ein. Wenn Sie Ihre Nachricht mit einem Schrägstrich beginnen, wird sie zu einem Befehl und verhält sich anders als eine einfache Nachricht. Der Befehl weist [!DNL Slack] an, eine Aktion auszuführen.

Sie können von [!DNL Slack] aus auf Ihre [!DNL Workfront]-Instanz zugreifen, indem Sie einen Schrägstrich in einem beliebigen [!DNL Slack]-Kanal eingeben.

Beachten Sie Folgendes, wenn Sie einen Schrägstrich in [!DNL Slack] verwenden, um auf [!DNL Workfront] zuzugreifen:

* Bei Schrägstrichen wird zwischen Groß- und Kleinschreibung unterschieden.
* Die Befehle für [!DNL Workfront] sind nur für Sie sichtbar, unabhängig davon, in welchen Kanal Sie sie eingeben.
* Der Befehl sollte immer mit `/workfront` oder `/wf` beginnen, gefolgt von einem Leerzeichen und dem Namen einer Aktion, die Sie in [!DNL Workfront] ausführen möchten.

  Dies bedeutet, dass Ihr Befehl für die App [!DNL Workfront] vorgesehen ist. Die Befehle für [!DNL Workfront] funktionieren nur, wenn Sie die [!DNL Workfront]-App bereits mit Ihrer [!DNL Slack]-Instanz konfiguriert haben.

Eine Liste aller Befehle, die Sie von Slack für [!DNL Workfront] ausführen können, finden Sie unter [Zugriff [!DNL Workfront] über einen Schrägstrich in [!DNL Slack]](#access-workfront-from-a-slash-command-in-slack-access-workfront-from-a-slash-command-in-slack).

## Anmelden bei [!DNL Workfront] von [!DNL Slack] {#log-in-to-workfront-from-slack}

Wenn Sie einen Befehl in das Nachrichtenfeld in Slack eingeben, werden Sie aufgefordert, sich zuerst bei [!DNL Workfront] anzumelden.\
Eine vollständige Liste der [!DNL Workfront] Befehle von [!DNL Slack] finden Sie im Abschnitt [Zugriff [!DNL Workfront]  über einen Schrägstrich in [!DNL Slack]](#access-workfront-from-a-slash-command-in-slack-access-workfront-from-a-slash-command-in-slack) in diesem Artikel.

Anmeldung bei [!DNL Workfront] von [!DNL Slack]:

1. Anmelden bei Ihrer [!DNL Slack]-Instanz.
1. Geben Sie in einem beliebigen Kanal einen der folgenden Befehle ein:\
   `/workfront log in`

   ODER

   `/wf log in`

1. Klicken Sie auf den Link [!DNL Workfront] **[!UICONTROL Anmelden]**, der in der Antwort angezeigt wird.\
   Eine neue Registerkarte wird mit Feldern für [!DNL Workfront] Anmeldeinformationen geöffnet.

1. Befolgen Sie die Anweisungen, um sich mit der erweiterten Authentifizierung, OAuth 2.0 oder Ihrer SAML-URL (Security Assertion Markup Language) bei [!DNL Workfront] anzumelden.

   >[!NOTE]
   >
   >* Wenn Sie aufgefordert werden, den Host Ihres [!DNL Workfront]-Kontos einzugeben, geben Sie ihn in folgendem Format ein: *yourCompany&#39;sDomain.my.workfront.com*. Die Domain Ihres Unternehmens ist normalerweise der Name Ihres Unternehmens.
   >* Die erweiterte Authentifizierung ist erst verfügbar, wenn sie von einem [!DNL Workfront]-Administrator für diese Integration aktiviert wurde.


   Die Konfigurationsseite für [!DNL Workfront] Benachrichtigungen in [!DNL Slack] wird geöffnet.

1. (Optional) Deaktivieren Sie alle [!DNL Workfront] Benachrichtigungen, die Sie in [!DNL Slack] nicht erhalten möchten.

   Informationen zum Konfigurieren von [!DNL Workfront] Einstellungen für [!DNL Slack] finden Sie im Abschnitt [Einstellungen konfigurieren](#configure-settings-configure-settings) in diesem Artikel

1. Zurück zum Kanal [!DNL Slack] navigieren.

   Sie sind bei [!DNL Workfront] von Ihrer [!DNL Slack]-Instanz angemeldet.

## Zugriff auf [!DNL Workfront] von [!DNL Slack]

* [Über Schrägstriche](#about-slash-commands-about-slash-commands)
* [Zugriff auf  [!DNL Workfront]  über einen freigegebenen Link in  [!DNL Slack]](#access-workfront-from-a-shared-link-in-slack-access-workfront-from-a-shared-link-in-slack)

## Zugriff auf [!DNL Workfront] über einen Schrägstrich in [!DNL Slack] {#access-workfront-from-a-slash-command-in-slack}

1. Melden Sie sich bei Ihrer [!DNL Slack]-Instanz an und melden Sie sich von [!DNL Slack] bei [!DNL Workfront] an.\
   Weitere Informationen zum Anmelden bei [!DNL Workfront] von [!DNL Slack] finden Sie unter [Anmelden bei [!DNL Workfront] von [!DNL Slack]](#log-in-to-workfront-from-slack-log-in-to-workfront-from-slack)

1. Geben Sie in einem beliebigen Kanal den folgenden Befehl in das Feld Nachricht ein:

   `/workfront help`

   ODER

   `/wf help`

1. Select durch folgende Befehle:

   * `/wf home`

     Zeigt Schaltflächen an, über die Sie auf Listen Ihrer Aufgaben, Probleme und Genehmigungen zugreifen können. Durch Klicken auf eine der Schaltflächen werden die ersten 20 Elemente jeder Liste in [!DNL Slack] angezeigt.

     Weitere Informationen zum Verwalten von [!DNL Workfront] Arbeitselementen von [!DNL Slack] finden Sie unter [Verwalten Ihrer Arbeit und Genehmigungen von [!DNL Slack]](../../workfront-integrations-and-apps/using-workfront-with-slack/manage-your-work-and-approvals-from-slack.md).

   * `/wf add task <TaskName>`

     Fügen Sie den Namen der Aufgabe ein, wie er in der Oberfläche [!DNL Workfront] angezeigt wird.

     Fügt [!DNL Workfront] eine Aufgabe hinzu.

     Weitere Informationen zum Hinzufügen von Aufgaben zu [!DNL Workfront] aus Slack finden Sie im Abschnitt „Erstellen von Aufgaben aus [!DNL Slack]&quot; in [Erstellen von Aufgaben und Problemen aus [!DNL Slack]](../../workfront-integrations-and-apps/using-workfront-with-slack/create-tasks-and-issues-from-slack.md).

   * `/wf add issue <Issue Name>`

     Binden Sie den Namen des Problems ein, wie es in der [!DNL Workfront]-Oberfläche angezeigt wird.

     Fügt ein Problem zu [!DNL Workfront] hinzu

     Weitere Informationen zum Hinzufügen von Problemen zu [!DNL Workfront] von [!DNL Slack] finden Sie im Abschnitt „Erstellen von Problemen von [!DNL Slack]&quot; in [Erstellen von Aufgaben und Problemen von  [!DNL Slack]](../../workfront-integrations-and-apps/using-workfront-with-slack/create-tasks-and-issues-from-slack.md).

   * `/wf favorites`

     Zeigt die Liste Ihrer [!DNL Workfront] Favoriten an.

     Weitere Informationen zum Zugriff auf Ihre Favoriten über [!DNL Slack] finden Sie im Abschnitt [Zugriff auf Ihre [!UICONTROL Favoritenliste] von [!DNL Slack]](../../workfront-integrations-and-apps/using-workfront-with-slack/access-favorites-and-recent-items-from-slack.md#accessing-favorites) im Artikel [Zugriff auf Ihre Favoriten und zuletzt verwendete Elemente über [!DNL Slack]](../../workfront-integrations-and-apps/using-workfront-with-slack/access-favorites-and-recent-items-from-slack.md).

   * `/wf recent`

     Zeigt die Liste Ihrer zuletzt aufgerufenen Elemente in [!DNL Workfront] an.

     Weitere Informationen zum Zugriff auf Ihre letzten Elemente von [!DNL Slack] finden Sie im Artikel [Zugriff auf Ihre [!UICONTROL letzten Elemente] Liste von [!DNL Slack]](../../workfront-integrations-and-apps/using-workfront-with-slack/access-favorites-and-recent-items-from-slack.md#accessing-recent-items) section in the [[!UICONTROL Access your favorites] und [!UICONTROL letzten Elemente von [!DNL Slack]]](../../workfront-integrations-and-apps/using-workfront-with-slack/access-favorites-and-recent-items-from-slack.md).

   * `wf tasks`

     Zeigt eine Liste Ihrer Aufgaben an.

     Weitere Informationen zum Verwalten Ihrer Aufgaben von [!DNL Slack] finden Sie im Abschnitt „Verwalten Ihrer Aufgaben von [!DNL Slack]&quot; in [Verwalten Ihrer Arbeit und Genehmigungen von  [!DNL Slack]](../../workfront-integrations-and-apps/using-workfront-with-slack/manage-your-work-and-approvals-from-slack.md).

   * `/wf issues`

     Zeigt eine Liste Ihrer Probleme an.

     Weitere Informationen zum Verwalten Ihrer Probleme von [!DNL Slack] aus finden Sie im Abschnitt „Verwalten Ihrer Probleme von [!DNL Slack]&quot; in [Verwalten Ihrer Arbeit und Genehmigungen von [!DNL Slack]](../../workfront-integrations-and-apps/using-workfront-with-slack/manage-your-work-and-approvals-from-slack.md).

   * `/wf approvals` Zeigt Ihre [!DNL Workfront] Genehmigungen an.\

     Weitere Informationen zum Verwalten Ihrer Genehmigungen von [!DNL Slack] finden Sie im Abschnitt „Verwalten Ihrer Genehmigungen von [!DNL Slack]&quot; in [Verwalten Ihrer Arbeit und Genehmigungen von [!DNL Slack]](../../workfront-integrations-and-apps/using-workfront-with-slack/manage-your-work-and-approvals-from-slack.md).

   * `/wf search <keyword>`

     Schlüsselwort einschließen.

     Suchen Sie nach einem bestimmten Keyword. Sie können nach den folgenden Objekttypen suchen:

     * Projekt
     * Aufgabe
     * Problem
     * Bericht
     * Personen
     * Vorlage
     * Dokument
     * Portfolio
     * Programm
     * Dashboard
     * Firma
     * Hinweis \

       Weitere Informationen zum Suchen in [!DNL Slack] finden Sie unter [Suchen nach [!DNL Adobe Workfront] Elementen aus Slack](../../workfront-integrations-and-apps/using-workfront-with-slack/search-for-wf-items-from-slack.md).
   * `/wf log in`

     Sie werden von [!DNL Slack] bei [!DNL Workfront] angemeldet.

   * `/wf log out`

     Sie werden von [!DNL Workfront] von [!DNL Slack] abgemeldet. Sie bleiben bei [!DNL Workfront] angemeldet, wenn Sie eine separate [!DNL Workfront]-Instanz in einer anderen Browser-Registerkarte in einer anderen Anwendung geöffnet haben.
   * `/wf settings`

     Ermöglicht Ihnen die Konfiguration Ihrer [!DNL Workfront]-Einstellungen in [!DNL Slack].

     Informationen zum Konfigurieren von [!DNL Workfront] Einstellungen in Slack finden Sie unter [Einstellungen konfigurieren](#configure-settings-configure-settings).

   * `/wf help`
     Zeigt eine vollständige Liste der Befehle für [!DNL Workfront] an.


   * `Visit Workfront Help`: Öffnet den Abschnitt [!UICONTROL Slack] auf der [!DNL Workfront]-Hilfeseite in einer neuen Browser-Registerkarte.


1. (Optional) Um die Nachricht eines beliebigen Befehls zu löschen, bewegen Sie den Mauszeiger über die rechte obere Ecke der Slack-Nachricht, die den Befehl enthält, und klicken Sie auf&#x200B;**[!UICONTROL Nachrichtenaktionen anzeigen]**. Klicken Sie dann auf **[!UICONTROL Nachricht löschen]**.

1. (Optional und bedingt) Klicken Sie auf **[!UICONTROL Löschen]**, um zu bestätigen, dass Sie diese Nachricht löschen möchten.

### Zugriff auf [!DNL Workfront] über einen freigegebenen Link in [!DNL Slack] {#access-workfront-from-a-shared-link-in-slack}

Sie können auf [!DNL Workfront] Objekte über einen Link zu diesen Objekten zugreifen, der für Sie in [!DNL Slack] freigegeben ist.

Weitere Informationen zum Zugriff auf [!DNL Workfront] über einen freigegebenen Link finden Sie unter [Zugriff auf  [!DNL Adobe Workfront] Objekte über einen freigegebenen Link in [!DNL Slack]](../../workfront-integrations-and-apps/using-workfront-with-slack/access-wf-objects-from-shared-linked-in-slack.md).

## Einstellungen konfigurieren {#configure-settings}

1. Geben Sie in ein Nachrichtenfeld [!DNL Slack] den folgenden Befehl ein:

   `/workfront settings`

   ODER

   `/wf settings`

   Alle Einstellungen sind standardmäßig aktiviert.

1. Deaktivieren Sie die Auswahl aus den folgenden Optionen, um Ihre Einstellungen für Workfront zu deaktivieren:

   * Deaktivieren Sie im Bereich **[!UICONTROL Allgemeine Einstellungen]** die Einstellung **[!UICONTROL Beim Einfügen einer [!DNL Workfront]-URL in einen [!DNL Slack]-Kanal zusätzliche Beschreibung, Fälligkeitsdatum oder Anfragenamen anzeigen]**&#x200B; wenn [!DNL Slack] keine zusätzlichen Informationen zu Ihren [!DNL Workfront]-Objekten hinzufügen soll, wenn Sie eine URL für das Objekt in [!UICONTROL Slack] freigeben.

   * Deaktivieren Sie im Bereich **[!UICONTROL Benachrichtigungseinstellungen]** die Benachrichtigungen, die Sie nicht mehr von Workfront erhalten möchten.\

     Weitere Informationen zum Empfang von [!DNL Workfront] Benachrichtigungen in [!DNL Slack] finden Sie unter [Benachrichtigungen in [!DNL Slack]](../../workfront-integrations-and-apps/using-workfront-with-slack/receive-workfront-notifications-in-slack.md) empfangen. [!DNL Adobe Workfront] 

## Abmelden von [!DNL Workfront] von [!DNL Slack]

1. Geben Sie in ein Nachrichtenfeld [!DNL Slack] den folgenden Befehl ein:\
   `/workfront log out` oder\
   `/wf log out`\
   Sie erhalten eine Bestätigung, dass Sie von [!DNL Workfront] abgemeldet wurden.\
   Sie bleiben bei [!DNL Workfront] angemeldet, wenn Sie eine separate [!DNL Workfront]-Instanz in einer anderen Browser-Registerkarte in einer anderen Anwendung geöffnet haben.
