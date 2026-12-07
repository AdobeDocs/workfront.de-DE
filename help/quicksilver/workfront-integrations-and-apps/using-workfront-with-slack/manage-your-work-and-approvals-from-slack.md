---
product-area: workfront-integrations;projects
navigation-topic: workfront-for-slack
title: Verwalten Ihrer Arbeit und der Genehmigungen über Slack
description: Sie können direkt von Slack aus auf Ihre Startseiten-Arbeitsliste zugreifen, Aufgaben und Probleme überprüfen und der Arbeit an diesen zustimmen und Genehmigungen überprüfen oder Entscheidungen treffen.
author: Becky
feature: Workfront Integrations and Apps
exl-id: 802a2f16-d827-455e-9e49-f58f4c5fc482
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/VS7dMEKNRvRY7myBMTfkFVRtbvYqggxvACNSrmQBNKQ'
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
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 4c642a8ef31f3b9a03288f2d74e704be6ee86c55
workflow-type: tm+mt
source-wordcount: '932'
ht-degree: 5%
---
# Arbeit und Genehmigungen von [!DNL Slack] verwalten

Nach der Installation von [!DNL Adobe Workfront for Slack] haben Sie folgende Möglichkeiten:

* Auf Listen Ihrer [!UICONTROL Startseite] Elemente von [!DNL Slack] zugreifen
* Überprüfen und akzeptieren Sie die Bearbeitung von Aufgaben und Problemen ab [!DNL Slack]
* Genehmigungen von [!DNL Slack] überprüfen und Entscheidungen treffen

Weitere Informationen zum Konfigurieren von [!DNL Workfront] mit [!DNL Slack] finden Sie unter [Konfigurieren [!DNL Adobe Workfront for Slack]](../../workfront-integrations-and-apps/using-workfront-with-slack/configure-workfront-for-slack.md).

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

## Voraussetzungen

Bevor Sie Ihre Arbeit und Genehmigungen von [!DNL Slack] verwalten können, müssen Sie

* [!DNL Workfront for Slack] konfigurieren\
  Anweisungen zum Konfigurieren von [!DNL Workfront for Slack] finden Sie unter [Konfigurieren [!DNL Adobe Workfront for Slack]](../../workfront-integrations-and-apps/using-workfront-with-slack/configure-workfront-for-slack.md).

## Arbeit von [!DNL Slack] aus verwalten

1. Melden Sie sich bei Ihrer [!DNL Slack]-Instanz an und melden Sie sich von [!DNL Slack] bei [!DNL Workfront] an.\
   Weitere Informationen zum Anmelden bei [!DNL Workfront] von [!DNL Slack] finden Sie im Abschnitt „Anmelden bei [!DNL Workfront] von [!DNL Slack]&quot; in [Zugriff [!DNL Adobe Workfront] von [!DNL Slack]](../../workfront-integrations-and-apps/using-workfront-with-slack/access-workfront-from-slack.md).

1. Geben Sie in einem beliebigen Kanal den folgenden Befehl in das Feld Nachricht ein:

   `/workfront home`

   >[!NOTE]
   >
   >* Bei Befehlen wird zwischen Groß- und Kleinschreibung unterschieden.
   >* Sie können Ihren Befehl mit `/wf` anstelle von `/workfront` starten.

   Die Schaltflächen, über die Sie auf Listen Ihrer Aufgaben, Probleme und Genehmigungen zugreifen können, werden angezeigt. Durch Klicken auf eine der Schaltflächen werden die ersten 20 Elemente jeder Liste in [!DNL Slack] angezeigt.

1. (Optional) Klicken Sie auf **[!UICONTROL Aufgaben]**, um alle Ihre Aufgaben anzuzeigen.

   Weitere Informationen zum Verwalten von Aufgaben in [!DNL Slack] finden Sie unter [Verwalten Ihrer Aufgaben von [!DNL Slack]](#manage-your-tasks-from-slack-manage-your-tasks-from-slack).

1. (Optional) Klicken Sie auf **[!UICONTROL Probleme]**, um alle Ihre Probleme anzuzeigen.

   Weitere Informationen zum Verwalten von Problemen in [!DNL Slack] finden Sie unter [Verwalten Ihrer Probleme von  [!DNL Slack]](#manage-your-issues-from-slack-manage-your-issues-from-slack).

1. (Optional) Klicken Sie auf **[!UICONTROL Genehmigungen]**, um alle Genehmigungen anzuzeigen, die auf Ihre Entscheidung warten.\
   Weitere Informationen zum Verwalten Ihrer Genehmigungen in [!DNL Slack] finden Sie unter [Verwalten Ihrer Genehmigungen von [!DNL Slack]](#manage-your-approvals-from-slack-manage-your-approvals-from-slack).

## Aufgaben von [!DNL Slack] verwalten {#manage-your-tasks-from-slack}

1. Melden Sie sich bei Ihrer [!DNL Slack]-Instanz an und melden Sie sich von [!DNL Slack] bei [!DNL Workfront] an.\
   Informationen zum Anmelden bei [!DNL Workfront] von [!DNL Slack] finden Sie im Abschnitt „Anmelden bei [!DNL Workfront] von [!DNL Slack]&quot; in [Zugriff [!DNL Adobe Workfront] von [!DNL Slack]](../../workfront-integrations-and-apps/using-workfront-with-slack/access-workfront-from-slack.md).

1. Geben Sie in einem beliebigen Kanal einen der folgenden Befehle in das Feld Nachricht ein:

   `/workfront home`, dann auf **[!UICONTROL Aufgaben]** klicken

   ODER

   `/workfront tasks`

   >[!NOTE]
   >
   >* Bei Befehlen wird zwischen Groß- und Kleinschreibung unterschieden.
   >* Sie können Ihren Befehl mit `/wf` anstelle von `/workfront` starten.

   Die ersten 20 Aufgaben in Ihrer Liste werden angezeigt.

1. Klicken Sie auf **[!UICONTROL +`<remaining number>` Mehr]**, um zusätzliche Aufgaben anzuzeigen.
1. Sie sollten die folgenden Informationen zu Ihren Arbeitselementen überprüfen:

   * **[!UICONTROL Name]**
   * **[!UICONTROL Projektname]** oder **[!DNL Parent Object Name]**

   * **[!DNL Planned Completion Date]** des Arbeitselements.
   * **[!DNL Assigned By Name]**: Dies ist der Name des Benutzers, der Ihnen die Aufgabe zugewiesen hat.
   * **[!UICONTROL Status]**

1. (Optional) Klicken Sie auf den Namen eines Elements, um es in Workfront in einer separaten Browser-Registerkarte zu öffnen.
1. (Optional) Wählen Sie im Feld **[!UICONTROL Status]** einen neuen Status aus.
1. (Optional) Klicken Sie auf **[!UICONTROL Zeit erfassen]** und wählen Sie dann einen **[!UICONTROL Stundentyp]** und einen Stundenbetrag aus, um die Zeit für das Element zu erfassen.

   >[!NOTE]
   >
   >* Sie können Stunden nur in Schritten von einer ganzen oder halben Stunde, bis zu 12 Stunden und 30 Minuten protokollieren.
   >* Die Stunden, die Sie protokollieren, haben das Eingabedatum „Heute“. Die Zeit für ein vergangenes oder künftiges Datum kann nicht ab [!DNL Slack] protokolliert werden.

   Sie erhalten eine Bestätigung, dass die Zeit protokolliert wurde.

1. (Optional) Klicken Sie auf **[!UICONTROL Bearbeiten]**, um die Bearbeitung einer Aufgabe anzunehmen. Die Schaltfläche [!UICONTROL Bearbeiten] verschwindet.

## Probleme von [!DNL Slack] verwalten {#manage-your-issues-from-slack}

1. Melden Sie sich bei Ihrer [!DNL Slack]-Instanz an und melden Sie sich von [!DNL Slack] bei [!DNL Workfront] an.\
   Weitere Informationen zum Anmelden bei [!DNL Workfront] von [!DNL Slack] finden Sie unter [Anmelden bei [!DNL Workfront] von [!DNL Slack]](../../workfront-integrations-and-apps/using-workfront-with-slack/access-workfront-from-slack.md#logging-in-to-workfront) section in [Access [!DNL Adobe Workfront] von [!DNL Slack]](../../workfront-integrations-and-apps/using-workfront-with-slack/access-workfront-from-slack.md).

1. Geben Sie in einem beliebigen Kanal einen der folgenden Befehle in das Feld Nachricht ein:

   `/workfront home`, dann auf **[!UICONTROL Probleme]** klicken

   ODER

   `/workfront issues`

   >[!NOTE]
   >
   >* Bei Befehlen wird zwischen Groß- und Kleinschreibung unterschieden.
   >* Sie können Ihren Befehl mit `/wf` anstelle von `/workfront` starten.

   Die ersten 20 Probleme in Ihrer Liste werden angezeigt.

1. Klicken Sie auf **[!UICONTROL + verbleibende `<number>` weitere]**, um zusätzliche Elemente anzuzeigen.
1. Sie sollten die folgenden Informationen zu Ihren Arbeitselementen überprüfen:

   * **[!UICONTROL Name]**
   * **[!UICONTROL Projektname]** oder Name des übergeordneten Objekts
   * **[!UICONTROL Fällig am]** Datum: Dies ist das geplante Abschlussdatum des Arbeitselements.
   * **[!DNL Requested by]** Name: Dies ist der Primäre Kontakt (für Probleme) oder der Benutzer, der die Zuweisung vorgenommen hat (für Aufgaben).

1. (Optional) Klicken Sie auf den Namen des Problems, um es in Workfront in einer separaten Browser-Registerkarte zu öffnen.
1. (Optional) Klicken Sie auf **[!DNL Work on it]**, um mit Problemen zu arbeiten, die Sie noch nicht akzeptiert haben.

   Die Schaltfläche [!UICONTROL Bearbeiten] verschwindet.

## Genehmigungen von [!DNL Slack] verwalten {#manage-your-approvals-from-slack}

Genehmigungen beziehen sich auf Genehmigungen von veralteten Dokumenten. Einheitliche Dokumentgenehmigungen werden in [!DNL Microsoft Teams] derzeit nicht unterstützt. Weitere Informationen zu den verschiedenen Genehmigungssystemen in Workfront finden Sie unter [Verfügbare Funktionen für Dokumentgenehmigungen](/help/quicksilver/review-and-approve-work/document-reviews-and-approvals/asset-review-and-approval.md).

1. Melden Sie sich bei Ihrer [!DNL Slack]-Instanz an und melden Sie sich von [!DNL Slack] bei [!DNL Workfront] an.\
   Weitere Informationen zum Anmelden bei [!DNL Workfront] von [!DNL Slack] finden Sie im Abschnitt „Anmelden bei [!DNL Workfront] von [!DNL Slack]&quot; in [Zugriff [!DNL Adobe Workfront] von [!DNL Slack]](../../workfront-integrations-and-apps/using-workfront-with-slack/access-workfront-from-slack.md).

1. Geben Sie in einem beliebigen Kanal einen der folgenden Befehle in das Feld Nachricht ein:

   `/workfront home`, dann auf **[!UICONTROL Genehmigungen]** klicken

   ODER

   `/workfront approvals`

   >[!NOTE]
   >
   >* Bei Befehlen wird zwischen Groß- und Kleinschreibung unterschieden.
   >* Sie können Ihren Befehl mit `/wf` anstelle von `/workfront` starten.

   Die ersten 20 Elemente in Ihrer **[!UICONTROL Liste der Genehmigungen]** werden angezeigt. Es werden auch zusätzliche Informationen zu den Elementen angezeigt, z. B. der Name des Benutzers, der sie angefordert hat, oder der Name des Projekts, zu dem das Element gehört.

1. Klicken Sie auf **[!UICONTROL + verbleibende `<number>` weitere]**, um zusätzliche Elemente anzuzeigen.

1. Erwägen Sie, Genehmigungen für die folgenden Objekte zu verwalten:

   * **Projekte**

     Klicken Sie auf **[!UICONTROL Genehmigen]** oder **[!UICONTROL Ablehnen]**, um die Statusänderung eines Projekts zu akzeptieren oder abzulehnen.

   * **Aufgaben**

     Klicken Sie auf **[!UICONTROL Genehmigen]** oder **[!UICONTROL Ablehnen]**, um die Statusänderung einer Aufgabe zu akzeptieren oder abzulehnen.

   * **Probleme**

     Klicken Sie auf **[!UICONTROL Genehmigen]** oder **[!DNL Reject]**, um die Statusänderung eines Problems zu akzeptieren oder abzulehnen.

   * **Dokumente**

     Klicken Sie auf **[!UICONTROL Genehmigen]**, um ein Dokument zu genehmigen, auf **[!UICONTROL Ablehnen]**, um es abzulehnen, oder auf **[!UICONTROL Änderungen]**, um anzugeben, dass Sie es genehmigen, aber dass das Dokument zusätzliche Änderungen erfordert.\
     (Optional) Bewegen Sie den Mauszeiger über die Miniaturansicht des Dokuments, um auf die Lupe zu klicken und eine Vorschau des Dokuments anzuzeigen.

   * **Korrekturabzüge**&#x200B;Klicken Sie auf den Namen des Korrekturabzugs, um ihn in [!DNL Workfront] in einer separaten Registerkarte zu öffnen und die Genehmigung zu verwalten.
   * **Zugriffsanfragen**

     Klicken Sie auf **[!UICONTROL Zugriff gewähren]**, um dem angeforderten Objekt erweiterte Berechtigungen zu gewähren, oder auf **[!UICONTROL Ignorieren]**, um die Anfrage auf weiteren Zugriff zu ignorieren.

1. (Optional) Klicken Sie auf den Namen des Objekts, das zur Genehmigung eingereicht wurde, um es in [!DNL Workfront] in einer neuen Browser-Registerkarte zu öffnen.
