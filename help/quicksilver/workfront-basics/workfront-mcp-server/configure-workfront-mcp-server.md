---
product-area: workfront-basics
navigation-topic: workfront-mcp-server
title: Konfigurieren des Adobe Workfront MCP-Servers
description: Konfigurieren Sie Ihre Workfront-Instanz und Ihre KI-Agentenplattform, damit Sie über Konversationen in natürlicher Sprache mit Workfront arbeiten können.
author: Courtney
feature: Get Started with Workfront
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c042179c-157b-516d-b27c-e3bf303e8567
    internal-label: Get Started with Workfront
source-git-commit: 20cb536b40af2dc7d3c5ddd1e3c08d6fbccb8466
workflow-type: tm+mt
source-wordcount: '2484'
ht-degree: 1%
---

# Konfigurieren des Adobe Workfront MCP-Servers

Mit dem [!DNL Adobe Workfront] MCP-Server können Sie mit Ihren Workfront-Daten über eine Konversation in natürlicher Sprache auf einer unterstützten KI-Agentenplattform arbeiten.

Bevor Sie eine KI-Agentenplattform mit Workfront verbinden können, muss ein Workfront-Administrator den MCP-Serverzugriff in Ihrer Workfront-Instanz aktivieren. Die genauen Schritte zum Verbinden einer KI-Agent-Plattform unterscheiden sich für jede unterstützte KI-Agent-Plattform.

## Unterstützte KI-Agentenplattformen

Der Workfront MCP-Server arbeitet mit jeder KI-Agentenplattform, die das Model Context Protocol (MCP) unterstützt.

Dieser Artikel führt Sie durch die Schritte zur Verbindung von:

* [!DNL Claude]
* [!DNL ChatGPT]

Wenn Sie eine andere MCP-kompatible KI-Agent-Plattform verwenden (z. B. [!DNL Gemini] oder [!DNL Microsoft Copilot]), führen Sie die Schritte zum Hinzufügen eines benutzerdefinierten MCP-Servers in der Dokumentation dieser Plattform aus. Geben Sie nach Aufforderung zur Eingabe der MCP-Server-URL Folgendes ein:

```
https://mcp.workfront.adobe.com/mcp/v1/workfront
```

>[!NOTE]
>
>Um die Größe des MCP-Katalogs für Clients zu reduzieren, die alle Tools im Voraus laden, können Sie den Abfrageparameter `toolsets` zur Workfront MCP-Server-URL hinzufügen. Beispiel:
>
>```
>https://mcp.workfront.adobe.com/mcp/v1/workfront?toolsets=core,comment-stream
>```
>
>Weitere Informationen zu Toolsets finden Sie unter [Toolsets im Workfront MCP-Server](/help/quicksilver/workfront-basics/workfront-mcp-server/workfront-mcp-server-tools.md#toolsets-in-the-workfront-mcp-server) im Artikel Adobe Workfront MCP-Server-Tools.

## Voraussetzungen

Bevor Sie Workfront mit einer KI-Agentenplattform verbinden können, müssen Sie Folgendes tun:

* Ein aktives [!DNL Adobe Workfront]-Konto mit der Berechtigung zum Zugriff auf die Daten haben, mit denen Sie arbeiten möchten
* Zugriff auf eine KI-Agentenplattform wie [!DNL Claude] haben
* Ihre Workfront-Instanz muss auf dem Adobe Identity Management System (IMS) aktiviert sein.
* Um MCP mit Workfront Planning verwenden zu können, muss Ihr Unternehmen ein Workfront-Paket verwenden, das Adobe Workfront Planning enthält.


### Voraussetzungen für Admin

Der Zugriff auf MCP-Server wird von zwei separaten Administratoren gesteuert.

* Ihr Workfront-Administrator steuert den MCP-Serverzugriff für Ihre Workfront-Instanz über zwei Umschalter in den Systemeinstellungen: **Schreibgeschützte MCP-Tools** (standardmäßig aktiviert) und **MCP-Tools schreiben** (standardmäßig deaktiviert). Wenn Sie Workfront-Elemente über die KI-Agentenplattform finden, sie jedoch nicht erstellen, aktualisieren oder löschen können, bitten Sie Ihren Workfront-Administrator, Schreibaktionen zu aktivieren.

  Weitere Informationen finden Sie unter [Systemeinstellungen konfigurieren](/help/quicksilver/administration-and-setup/manage-workfront/security/configure-security-preferences.md).

* Wenn Sie eine Unternehmensversion einer KI-Agentenplattform verwenden, muss der Administrator für diese Plattform den [!DNL Adobe Workfront]-Connector für Ihr Unternehmen aktivieren oder Ihnen benutzerdefinierten URL-Zugriff gewähren, um eine Verbindung zum Workfront MCP-Server herzustellen.

* Wenn Sie eine benutzerdefinierte Anwendung oder Agentenplattform mit einer eindeutigen OAuth-Callback-URL pro Kunde verbinden, muss Ihr Workfront-Administrator diese URL der Liste **Autorisierte Umleitungs-URLs** in **Systemeinstellungen > MCP-Voreinstellungen** hinzufügen. Andernfalls wird die Authentifizierung abgelehnt. Weitere Informationen finden Sie unter [Verbindung mit OAuth herstellen](#connect-with-oauth) in diesem Artikel.


## Workfront mit Claude verbinden

Sie stellen eine Verbindung zu Workfront einmal pro [!DNL Claude]-Konto her. Die Verbindung authentifiziert Sie für eine bestimmte Workfront-Instanz, und Sie bleiben in Verbindung, bis Sie die Verbindung trennen.

* [Verbinden mit Claude Desktop über das Connector-Verzeichnis](#connect-to-claude-desktop-from-the-connectors-directory)
* [Verbindung mit Claude über eine URL herstellen](#connect-to-claude-with-a-url)
* [Claude-Verhalten mit Fähigkeiten anpassen](#customize-claude-behavior-with-skills)

### Verbinden mit Claude Desktop über das Connector-Verzeichnis

+++ Erweitern Sie , um eine schrittweise Anleitung zum Verbinden von Workfront mit [!DNL Claude] anzuzeigen.

So verbinden Sie Workfront mit [!DNL Claude]:

1. [!DNL Claude] öffnen.
1. Klicken Sie auf **Anpassen**.
1. Klicken Sie in der linken Navigation auf **Connectoren**.
1. **[!DNL Adobe Workfront]** in der Connector-Liste suchen.

   Falls Sie sie nicht sehen, lesen Sie [Admin-Voraussetzungen](#admin-prerequisites) in diesem Artikel.
1. Klicken Sie auf **Verbinden**.
1. Melden Sie sich bei Aufforderung bei Ihrer Workfront-Instanz an. Möglicherweise müssen Sie ein Profil und eine Workfront-Instanz auswählen. Das ausgewählte Profil bestimmt, welcher Arbeitsbereich verbunden ist.

   Nach Abschluss der Authentifizierung wird der Workfront MCP-Server verbunden.



+++

### Verbindung mit Claude über eine URL herstellen

+++ Erweitern Sie , um eine schrittweise Anleitung zum Verbinden von Workfront mit [!DNL Claude] über eine URL zu erhalten.

>[!NOTE]
>
>Sie müssen Eigentümer in einer Enterprise-Claude-Umgebung sein, um dieses Verfahren durchzuführen.
>
>Claudes Aussage zur Eigentümeranforderung finden Sie unter [Hinzufügen eines benutzerdefinierten Connectors](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp#:~:text=Note%3A%20While,has%20access%20to) in der Claude-Dokumentation.

So verbinden Sie Workfront mit [!DNL Claude] über eine URL:

1. Melden Sie sich mit Ihren Anmeldedaten bei [Claude](https://claude.ai) an.
1. Wählen Sie im linken Menü das Symbol **Anpassen** aus.
1. Wählen Sie in der linken Navigation **Connectoren** aus.
1. Klicken Sie auf das Symbol **+** und wählen Sie dann **Benutzerdefinierten Connector hinzufügen** aus.
1. Geben Sie dem Connector einen gewünschten Namen (z. B. &quot;Workfront„) und die MCP-Server-URL:

   ```
   https://mcp.workfront.adobe.com/mcp/v1/workfront
   ```

1. Klicken Sie auf **Verbinden**.
Ein Workfront-Anmeldefenster wird angezeigt.
1. Authentifizieren Sie sich mit Ihren Adobe ID-Anmeldeinformationen.
Möglicherweise müssen Sie ein Profil und eine Workfront-Instanz auswählen. Das ausgewählte Profil bestimmt, welcher Arbeitsbereich verbunden ist.

+++

### Claude-Verhalten mit Fähigkeiten anpassen

[!DNL Claude] unterstützt von Benutzern erstellte Befehlssätze namens „Fähigkeiten“. Sie können eine Kenntnis verwenden, um anzupassen, wie sich [!DNL Claude] bei Workfront verhält. Sie können beispielsweise eine Fertigkeit erstellen, die [!DNL Claude] anweist, immer neue Daten aus Workfront abzurufen, anstatt sich auf frühere Ergebnisse zu verlassen.

Weitere Informationen zu [!DNL Claude] Kenntnissen finden Sie in der [Claude-Benutzerdokumentation](https://code.claude.com/docs/en/skills) oder bitten Sie Claude um Hilfe zu Kenntnissen.

## Mit ChatGPT verbinden

Das Verfahren zum Verbinden des Workfront MCP-Servers mit ChatGPT unterscheidet sich, je nachdem, ob Sie ChatGPT Desktop oder Codex oder ChatGPT im Web verwenden.

* [Verbinden mit ChatGPT Desktop oder ChatGPT Codex](#connect-to-chatgpt-desktop-or-chatgpt-codex)
* [Mit ChatGPT im Web verbinden](#connect-to-chatgpt-on-the-web)
* [Anpassen des ChatGPT-Verhaltens mit benutzerdefinierten GPTs](#customize-chatgpt-behavior-with-custom-gpts)

### Verbinden mit ChatGPT Desktop oder ChatGPT Codex

+++ Erweitern Sie , um eine schrittweise Anleitung zum Verbinden von Workfront mit ChatGPT Desktop oder ChatGPT Codex anzuzeigen.

1. Öffnen Sie in ChatGPT **Einstellungen**.
1. Klicken Sie im linken Navigationsbereich auf **Plug-ins**.
1. Klicken Sie oben rechts im Fenster auf **Server hinzufügen**.
1. Geben Sie einen Namen für den Server ein.
1. Wählen Sie als Typ **Streamable HTTP** aus.
1. MCP-Server-URL festlegen:

   ```
   https://mcp.workfront.adobe.com/mcp/v1/workfront
   ```

1. Klicken Sie auf **Speichern**.
1. Klicken Sie in der angezeigten Liste auf **Authentifizieren** für den MCP-Server, den Sie hinzufügen.
1. Melden Sie sich bei Workfront an.
Möglicherweise müssen Sie ein Profil und eine Workfront-Instanz auswählen. Das ausgewählte Profil bestimmt, welcher Arbeitsbereich verbunden ist.
1. Stellen Sie in ChatGPT sicher, dass in der Liste der MCP-Server der Umschalter rechts neben dem neuen MCP-Server aktiviert bleibt.

+++

### Mit ChatGPT im Web verbinden

+++ Erweitern Sie , um eine schrittweise Anleitung zum Verbinden von Workfront mit ChatGPT im Web anzuzeigen.

1. Melden Sie sich mit Ihren Anmeldeinformationen bei [ChatGPT](https://chatgpt.com) an.
1. Klicken Sie unten links auf Ihren Namen und dann auf **Einstellungen**.
1. Wählen Sie in der linken Navigation **Sicherheit und Anmeldung** aus.
1. Rufen Sie die Seite der ChatGPT-Plug-ins unter https://chatgpt.com/plugins auf.
1. Klicken Sie auf das Pluszeichen oben rechts auf der Seite Plug-ins .
1. Geben Sie im Feld **Name** einen Namen für den MCP-Server ein.
1. Wählen Sie im Feld **Verbindung** die Option **Server-URL** aus und geben Sie die MCP-Server-URL ein:

   ```
   https://mcp.workfront.adobe.com/mcp/v1/workfront
   ```

1. Stellen Sie sicher, dass die Authentifizierung auf **OAuth** (standardmäßig festgelegt) eingestellt ist.
1. Lesen Sie die Risikomeldung, und aktivieren Sie das Kontrollkästchen, um anzuzeigen, dass Sie sie gelesen haben.
1. Klicken Sie auf **Erstellen**.
1. Nachdem die App erstellt wurde, wird ein Workfront-Anmeldefenster angezeigt. Authentifizieren Sie sich mit Ihren Adobe ID-Anmeldeinformationen. Möglicherweise müssen Sie ein Profil und eine Workfront-Instanz auswählen. Das ausgewählte Profil bestimmt, welcher Arbeitsbereich verbunden ist.

+++

### Anpassen des ChatGPT-Verhaltens mit benutzerdefinierten GPTs

ChatGPT unterstützt von Benutzern erstellte Assistenten, die als benutzerdefinierte GPTs bezeichnet werden. Sie können ein benutzerdefiniertes GPT verwenden, um anzupassen, wie sich ChatGPT mit Ihrem Connector verhält. Sie können beispielsweise ein benutzerdefiniertes GPT erstellen, das ChatGPT anweist, immer neue Daten von Ihrem verbundenen Service abzurufen, anstatt sich auf frühere Ergebnisse zu verlassen.

Weitere Informationen zu benutzerdefinierten GPTs finden Sie in der [ChatGPT-Benutzerdokumentation](https://help.openai.com/en/articles/8554397-creating-and-editing-gpts) oder bitten Sie ChatGPT um Hilfe zu benutzerdefinierten GPTs.

## Workfront mit Copilot verbinden


* [Verbinden von Workfront mit Copilot Studio](#connect-workfront-to-copilot-with-copilot-studio)
* [Workfront mit GitHub Copilot verbinden](#connect-workfront-to-github-copilot)

### Verbinden von Workfront mit Copilot Studio

+++ Erweitern Sie , um schrittweise Anleitungen zum Verbinden von Workfront mit Copilot Studio anzuzeigen.

Verwenden Sie Copilot Studio, um einen benutzerdefinierten Copilot-Agenten zu erstellen, mit dem sich der Workfront-MCP verbinden kann.

1. Klicken Sie in Copilot Studio auf **Leeren Agenten erstellen**.
1. Benennen Sie den Agenten und klicken Sie auf **Erstellen**.
Das Fenster des Agenten wird geöffnet.

1. Beschreiben Sie im Feld **Anweisungen**, was der Agent tun soll. Schließen Sie Informationen wie Ihre Prozesse und die Verwendung von Workfront ein. Es wird empfohlen, sehr viele Details anzugeben.
1. Klicken Sie in der oberen Navigation auf **Tools** und dann auf **Tool hinzufügen**.
1. Select die Kachel **Modellkontext-Protokoll**.
1. Geben Sie im angezeigten Bedienfeld einen Namen und eine Beschreibung für diese Verbindung ein.
1. Geben Sie in das Feld Server-URL die URL ein:

   ```
   https://mcp.workfront.adobe.com/mcp/v1/workfront`
   ```

1. Wählen Sie für die Authentifizierung **OAuth 2.0** und dann **Dynamische Erkennung** aus.
1. Klicken Sie unten im Bedienfeld auf **Erstellen**.

   Die App ist registriert.

1. Nachdem die App registriert wurde, klicken Sie im angezeigten Bedienfeld auf **Nicht verbunden**, klicken Sie dann auf **Neue Verbindung erstellen** und anschließend auf **Erstellen**.
1. Richten Sie eine Verbindung ein, indem Sie auf **Nicht verbunden**, dann auf **Neue Verbindung erstellen** und dann auf **Erstellen** klicken.
1. Melden Sie sich im angezeigten Anmelde-Panel bei Workfront an, wählen Sie die zu verwendende Instanz aus (wenn Sie Zugriff auf mehr als eine Instanz haben) und klicken Sie dann auf **Weiter**.
1. Klicken Sie im Bedienfeld, das Ihren Server anzeigt, auf **Hinzufügen und konfigurieren**.

   Sie können jetzt mit der Verwendung und Konfiguration von Tools für Ihren MCP-Server beginnen.
1. Wenn ein Tool konfiguriert und getestet wurde, klicken Sie auf **Veröffentlichen**.

   Sie sind möglicherweise nicht berechtigt, Folgendes zu veröffentlichen. Wenden Sie sich in diesem Fall an Ihren Copilot-Administrator.

+++


### Workfront mit GitHub Copilot verbinden

+++ Erweitern Sie , um eine schrittweise Anleitung zum Verbinden von Workfront mit GitHub Copilot anzuzeigen.

>[!NOTE]
>
>Wenn GitHub Copilot angibt, dass die dynamische Client-Registrierung nicht unterstützt wird, oder Sie um eine OAuth-Client-ID bittet, verwenden Sie die folgende Problemumgehung anstelle der standardmäßigen HTTP-Konfiguration. Einige GitHub-Copilot-MCP-Clients unterstützen den im Standardsetup verwendeten dynamischen Erkennungsfluss nicht.
>
>Um dies zu umgehen, konfigurieren Sie GitHub-Copilot, um den Workfront MCP-Server über `mcp-remote` zu starten und `NODE_OPTIONS=--use-system-ca` festzulegen:
>
>```json
>{
>   "servers": {
>       "wf-mcp": {
>           "command": "npx.cmd",
>           "args": [
>               "-y",
>               "mcp-remote",
>               "https://mcp.workfront.adobe.com/mcp/v1/workfront"
>           ],
>           "env": {
>               "NODE_OPTIONS": "--use-system-ca"
>           }
>       }
>   }
>}
>```
>

1. Wechseln Sie in GitHub-Copilot zu **Anpassen**.
1. Klicken Sie auf **Hinzufügen** > **MCP-Server**.
1. Geben Sie als Namen &quot;Workfront&quot; ein.
1. Legen Sie den **Servertyp** auf `HTTP` fest.
1. URL auf `https://mcp.workfront.adobe.com/mcp/v1/workfront` festlegen.

+++

## Workfront mit einer benutzerdefinierten MCP-Lösung verbinden

Wenn Sie Ihr eigenes benutzerdefiniertes Programm oder Ihren eigenen Agenten erstellen, können Sie direkt eine Verbindung zum Workfront MCP-Server herstellen.

Es gibt zwei Möglichkeiten, eine Verbindung herzustellen:

* [Verbindung mit einem Service-to-Service-Token herstellen](#connect-with-a-service-to-service-token)
* [Verbindung mit OAuth herstellen](#connect-with-oauth)

### Verbindung mit einem Service-to-Service-Token herstellen

1. Erstellen von Service-Anmeldeinformationen mit der Adobe Developer Console. Weitere Informationen finden Sie unter [Server-zu-Server-Authentifizierung](https://developer.adobe.com/developer-console/docs/guides/authentication/ServerToServerAuthentication/).
1. Stellen Sie mithilfe der folgenden Informationen eine Verbindung zum Workfront MCP-Server her:

   * **URL:** `https://mcp.workfront.adobe.com/mcp/v1/workfront`
   * **Kopfzeilen**:

     * `Authorization: Bearer <access_token>`
     * `wf-url: <your_subdomain>.my.workfront.com` (erforderlich, wenn Ihre Anmeldedaten Zugriff auf mehr als eine Workfront-Instanz haben, z. B. Vorschau und Produktion).

### Verbindung mit OAuth herstellen

Wenn die KI-Agentenplattform oder die benutzerdefinierte Anwendung, die Sie verbinden, eine eindeutige OAuth-Rückruf-(Umleitungs-)URL pro Kunde haben, z. B. eine URL, die eine Verbindungs- oder Mandanten-ID enthält, muss Ihr Workfront-Administrator diese URL der Liste der autorisierten Umleitungs-URLs Ihres Unternehmens hinzufügen, bevor Sie sich authentifizieren können.

>[!NOTE]
>
>Dies ist nur für Integrationen erforderlich, die nicht zu den nativ unterstützten Plattformen gehören, wie Claude oder Copilot. Wenn Sie eine nativ unterstützte Plattform verwenden, lesen Sie den Abschnitt für diese Plattform in diesem Artikel.

Ihr Workfront-Administrator fügt in den Systemeinstellungen autorisierte Umleitungs-URLs hinzu.

Anweisungen zum Hinzufügen von Umleitungs-URLs für MCP-Server finden Sie unter [Hinzufügen oder Entfernen einer autorisierten Umleitungs-URL](/help/quicksilver/administration-and-setup/manage-workfront/security/configure-security-preferences.md#add-or-remove-an-authorized-redirect-url).

Nachdem die URL hinzugefügt wurde, können Sie Ihre benutzerdefinierte Anwendung oder Agentenplattform mit der Workfront MCP-Server-URL verbinden:

```
https://mcp.workfront.adobe.com/mcp/v1/workfront
```

Beim Verbinden werden Sie aufgefordert, sich mit Ihren Adobe ID-Anmeldeinformationen zu authentifizieren.

>[!IMPORTANT]
>
>Callback-URLs müssen genau übereinstimmen. Workfront unterstützt keine Platzhalter- oder Präfixabgleiche für benutzerdefinierte Callback-URLs. Nur URLs auf dieser Liste können die Anmeldung für Ihre MCP-Agenten abschließen - entfernen Sie eine URL sofort, wenn der verknüpfte Agent nicht mehr verwendet wird oder kompromittiert wurde.

Wenn sich Ihre Callback-URL nicht auf der Liste befindet, wird die Authentifizierungsanfrage abgelehnt. Bitten Sie Ihren Workfront-Administrator, zu bestätigen, dass die URL genau so eingegeben wird, wie es Ihre Integration vorsieht.


## Verbindung überprüfen

Um zu bestätigen, dass die KI-Agentenplattform mit Workfront verbunden ist, bitten Sie die KI-Agentenplattform, die Aktionen aufzulisten, die der Workfront-MCP-Server zur Verfügung stellt. Beispiel:

* *Welche Workfront-Aktionen können Sie durchführen?*
* *Listen Sie die Workfront-Tools auf, auf die Sie Zugriff haben.*

Eine vollständige Liste der Tools finden Sie auch unter [Adobe Workfront MCP-Server-Tools](/help/quicksilver/workfront-basics/workfront-mcp-server/workfront-mcp-server-tools.md).

## Verfügbare Tools

Der Workfront MCP-Server stellt eine Reihe von Tools bereit, die die verbundene KI-Agentenplattform in Ihrem Namen aufruft, z. B. Tools zum Durchsuchen von Workfront, Erstellen von Elementen, Aktualisieren von Feldern und Verwalten von Genehmigungen. Die vollständige Referenzliste, gruppiert nach Workfront-Bereich, finden Sie unter [Adobe Workfront MCP-Server-Tools](/help/quicksilver/workfront-basics/workfront-mcp-server/workfront-mcp-server-tools.md).

## Zu einer anderen Workfront-Instanz wechseln

Jede Verbindung authentifiziert die KI-Agent-Plattform für eine einzelne Workfront-Instanz. Um eine andere Instanz zu verwenden, trennen Sie die Verbindung und stellen Sie erneut eine Verbindung her.

So stellen Sie eine Verbindung zu einer anderen Workfront-Instanz her:

1. Trennen Sie in der KI-Agentenplattform den Workfront MCP-Server.
1. Schließen Sie den Connector wieder an.
1. Authentifizierung bei der neuen Workfront-Instanz.

>[!NOTE]
>
>* Durch die Abmeldung allein wird die Workfront-Instanz nicht gewechselt. Sie müssen den Stecker trennen und erneut anschließen.


<!--

## Connect to Gemini

>[!IMPORTANT]
>
>You must be an administrator on the Gemini platform to set up the MCP server. If you aren't an administrator, share these instructions with your administrator so they can set up the connection for you.


To set up the connection between Gemini and the Workfront MCP server, follow the instructions provided by Google for [connecting Gemini to external tools using MCP](https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server). 

When prompted for the MCP Server URL, enter the following URL for your Workfront MCP server:  
   ```
   https://mcp.workfront.adobe.com/mcp/v1/workfront|
   
-->

<!--
## Connect to Microsoft Copilot

✅ 1) Copilot Studio (most common for agents / enterprise use)
This is the cleanest "paste a URL" flow.
Steps
1. Open your Copilot Studio agent
2. Go to Tools
3. Click:
    * Add a tool → New tool → Model Context Protocol
4. In the wizard, fill in:
    * Server name (anything)
    * Server description
    * ✅ Server URL (your MCP endpoint)
5. Choose auth (if needed):
    * None / API key / OAuth
6. Click Create
👉 That's it—your MCP server is now attached to the agent.
This flow is explicitly documented:
* You add MCP via Tools → Add tool → Model Context Protocol
* Then provide Server name, description, and URL ￼
￼
What happens next
* Copilot discovers tools automatically from the MCP server
* You can enable/disable tools per agent
* The agent calls them when relevant

-->

## Fehlerbehebung bei Setup und Authentifizierung

+++ Erweitern Sie , um Tipps zur Fehlerbehebung bei der Einrichtung und Authentifizierung des Workfront MCP-Servers zu erhalten.

| Problem | Wahrscheinliche Ursache | Korrigieren |
| --- | --- | --- |
| Der Connector [!DNL Adobe Workfront] wurde in [!DNL Claude] nicht gefunden. | Ihr [!DNL Claude]-Administrator hat sie nicht aktiviert. | Wenden Sie sich an Ihren [!DNL Claude]-Administrator (nicht an Ihren Workfront-Administrator) und bitten Sie ihn, den [!DNL Adobe Workfront]-Connector zu aktivieren. |
| Sie haben verbunden, aber Sie können Ihre Daten nicht sehen. | Sie haben sich bei der falschen Workfront-Instanz authentifiziert. | Trennen Sie den Connector, stellen Sie erneut eine Verbindung her, und authentifizieren Sie sich bei der richtigen Instanz. |
| Die Authentifizierung ist fehlgeschlagen, oder die Verbindung funktioniert nicht mehr. | Ihre Authentifizierungssitzung ist abgelaufen oder es liegt ein Verbindungsfehler vor. | Den Stecker abziehen und wieder anschließen. |
| Sie möchten zu einer anderen Workfront-Instanz wechseln. | Eine einzige Verbindung verbindet Sie mit einer Instanz. | Trennen Sie die Verbindung zur neuen Instanz und stellen Sie erneut eine Verbindung her, und authentifizieren Sie sich für sie. |
| Sie können keine Verbindung zu Workfront herstellen, oder es wird eine Meldung angezeigt, dass der Zugriff auf den MCP-Server deaktiviert ist. | Ihr Workfront-Administrator hat den MCP-Serverzugriff für Ihre Instanz deaktiviert. | Wenden Sie sich an Ihren Workfront-Administrator und bitten Sie ihn, den MCP-Serverzugriff in den Systemeinstellungen zu aktivieren. |
| Die KI-Agentenplattform kann Ihre Workfront-Elemente finden, sie jedoch nicht erstellen, aktualisieren oder löschen. | Ihr Workfront-Administrator hat Schreibaktionen für den Workfront MCP-Server deaktiviert. | Wenden Sie sich an Ihren Workfront-Administrator und bitten Sie ihn, Schreibaktionen in den Systemeinstellungen zu aktivieren. |

Eine tägliche Fehlerbehebung nach der Verbindung (z. B. veraltete Ergebnisse oder unerwartetes Verhalten) finden Sie unter [Verwenden des Adobe Workfront MCP-Servers](/help/quicksilver/workfront-basics/workfront-mcp-server/use-workfront-mcp-server.md).


+++

## Häufig gestellte Fragen zum Setup

+++ Erweitern Sie , um häufig gestellte Fragen zur Einrichtung des Workfront MCP-Servers anzuzeigen.

* [Kann ich gleichzeitig eine Verbindung zu mehreren Workfront-Instanzen herstellen?](#can-i-connect-to-multiple-workfront-instances-at-the-same-time)
* [Welcher Administrator aktiviert dies?](#which-administrator-enables-this)
* [Kann ich den Workfront MCP-Server verwenden, wenn meine Workfront-Instanz auf dem Adobe Identity Management System (IMS) nicht aktiviert ist?](#can-i-use-the-workfront-mcp-server-if-my-workfront-instance-isnt-enabled-on-adobe-identity-management-system-ims)

### Kann ich gleichzeitig eine Verbindung zu mehreren Workfront-Instanzen herstellen?

Nein. Jede Verbindung verknüpft eine KI-Agentenplattform mit einer einzelnen Workfront-Instanz. Um zu wechseln, die Verbindung zu trennen und erneut herzustellen, authentifizieren Sie sich bei der neuen Instanz.

### Welcher Administrator aktiviert dies?

Sowohl der Workfront-Administrator als auch der Administrator für Ihre KI-Agentenplattform. Ihr Workfront-Administrator aktiviert den MCP-Serverzugriff auf der Workfront-Seite. Der Administrator für Ihre KI-Agentenplattform ermöglicht den Workfront-Zugriff auf der Plattformseite. Für [!DNL Claude] aktiviert der [!DNL Claude] Enterprise-Administrator den [!DNL Adobe Workfront]-Connector.

### Kann ich den Workfront MCP-Server verwenden, wenn meine Workfront-Instanz auf dem Adobe Identity Management System (IMS) nicht aktiviert ist?

Nein. Ihre Workfront-Instanz muss auf dem Adobe Identity Management System (IMS) aktiviert sein, damit der Workfront MCP-Server verwendet werden kann. Wenden Sie sich an Ihren Workfront-Administrator, wenn Sie nicht sicher sind, ob Ihre Instanz für IMS aktiviert ist.

+++ 

