---
product-area: documents
navigation-topic: approvals
title: Aktualisieren von Workfront Fusion-Szenarien für eine einheitliche Überprüfung und Genehmigung
description: Inventarisieren, klassifizieren und beheben Sie Workfront Fusion-Szenarien, die auf dem alten Workfront-Proofing basieren, während Ihr Unternehmen Adobe Cloud-Speicher und einheitliche Prüfung und Genehmigung einsetzt.
author: Courtney
feature: Work Management, Digital Content and Documents
role: Admin
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
  - id: e14a7f57-c82c-4874-a495-5d036cbbdc3d
    internal-label: Resource management
subfeature_v2:
  - id: b70a979b-965d-47a9-a360-e7ec2a19b8c1
    internal-label: Digital content and documents
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 090bfa3ad1685d5f760abd7ddb0763290a4e9304
workflow-type: tm+mt
source-wordcount: '855'
ht-degree: 1%
---
# Aktualisieren von Workfront Fusion-Szenarien für eine einheitliche Überprüfung und Genehmigung

Wenn Ihr Unternehmen zum Adobe Cloud-Speicher wechselt, müssen einige Workfront Fusion-Szenarien aktualisiert werden, damit sie mit Projekten funktionieren, die den Adobe Cloud-Speicher verwenden. Szenarien, die Workfront Proof verwenden, Projekte erstellen oder mit Dokumenten arbeiten, sind davon am ehesten betroffen. Szenarien, die nur mit Projekten funktionieren, die sich auf veralteten Workfront-Speicher beziehen, funktionieren weiterhin so wie heute.

Die Fähigkeit zur Fusion-Migrationsbewertung liest Ihre Szenarien über den Adobe Workfront Fusion MCP-Server und teilt Ihnen mit, welche Änderungen erforderlich sind und was als Nächstes getan werden muss. Sie verwenden sie in einer unterstützten KI-Agent-Plattform wie Claude, ChatGPT oder Copilot.

Führen Sie die Bewertung durch, bevor Ihr Workfront-Administrator den Adobe-Cloud-Speicher für die Gruppen aktiviert, deren Projekte Ihre Szenarien verwenden. Dadurch haben Sie Zeit, die betroffenen Szenarien zuerst zu aktualisieren.

Eine Zusammenfassung der Änderungen, die auftreten, wenn Ihr Unternehmen zu Adobe Cloud Storage wechselt, finden Sie unter [Wechseln zu Workfront auf Adobe Cloud Storage](/help/quicksilver/review-and-approve-work/workfront-storage.md).

## Voraussetzungen

Bevor Sie die Kenntnisse verwenden können, müssen Sie:

* Verbinden Sie Fusion mit Ihrer KI-Agentenplattform mithilfe des Adobe Workfront Fusion MCP-Servers. Weitere Informationen finden Sie unter [Konfigurieren des Adobe Workfront Fusion MCP-Servers](https://experienceleague.adobe.com/en/docs/workfront-fusion/using/set-up-and-manage-fusion/use-fusion-mcp-server/configure-fusion-mcp-server) in der Dokumentation zu Workfront Fusion.
* Sie besitzen eine aktive Adobe Workfront Fusion-Lizenz und Zugriff auf die Fusion-Organisation, die Sie überprüfen möchten.
* Verwenden Sie eine Benutzerrolle und Teamrollen von Fusion, die Zugriff auf die Szenarien gewähren, die Sie überprüfen möchten.
* Zugriff auf eine MCP-kompatible KI-Agent-Plattform, die Fähigkeiten unterstützt, wie Claude, ChatGPT oder Copilot.

>[!IMPORTANT]
>
>Die Kenntnis liest nur Ihre Szenarien. Sie werden nicht erstellt, ausgeführt, aktualisiert oder gelöscht.


## Installieren der Kenntnisse

Installieren Sie die Kenntnisse einmal in Ihrer KI-Agent-Plattform und beginnen Sie dann eine neue Konversation, um sie zu verwenden.

* **Claude**: Laden Sie die Datei für Kenntnisse in „Anpassen“ > „Fähigkeiten“ hoch. Weitere Informationen finden Sie unter [Fähigkeiten in Claude verwenden](https://support.claude.com/en/articles/12512180-use-skills) in der Claude-Dokumentation.
* **ChatGPT**: Laden Sie die Kenntnisse in „Plug-ins“ > „Fähigkeiten“ hoch. Weitere Informationen finden Sie unter [Fähigkeiten in ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt) in der ChatGPT-Dokumentation.
* **Kopilot**: Fügen Sie die Qualifikation Ihrem Kopilot-Agenten oder -Arbeitsbereich hinzu. Weitere Informationen finden Sie in den folgenden Artikeln:
  * [Vorhandene Kenntnisse zu Ihrem Agenten hinzufügen](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/skills-add-existing) in der Dokumentation zu Microsoft Copilot Studio
  * [Hinzufügen von Agentenfähigkeiten für GitHub-Copilot](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/add-skills) in der GitHub-Copilot-Dokumentation

Um zu bestätigen, dass die Kenntnisse installiert sind, bitten Sie den Agenten, seine verfügbaren Fähigkeiten aufzulisten.

## Was man mit der Fähigkeit machen kann

Bitten Sie den Agenten nach der Installation der Kenntnisse, Ihre Szenarien in natürlicher Sprache zu überprüfen. Sie können die Kenntnisse für Folgendes verwenden:

* **Überprüfen Sie ein einzelnes Szenario.** Finden Sie heraus, ob ein Szenario betroffen ist, warum und wie es behoben werden kann. Es wird empfohlen, mit einem Szenario zu beginnen.
* **Überprüfen Sie alle Ihre Szenarien.** Erhalten Sie eine Zusammenfassung, in der Ihre Szenarien nach der erforderlichen Aufmerksamkeit gruppiert werden, damit Sie die Arbeit planen können.
* **Szenarien finden, die Workfront Proof verwenden.** Diese Szenarien erfordern höchstwahrscheinlich einen Neuaufbau.
* **Nächste Schritte löschen.** Für jedes betroffene Szenario wird erklärt, ob es aktualisiert, neu erstellt oder durch eine native Funktion wie Genehmigungsvorlagen ersetzt werden soll.
* **Überprüfen Sie neue Szenarien, während Sie sie erstellen.** Überprüfen Sie die Szenarien, die Sie in Zukunft erstellen, um sicherzustellen, dass sie mit dem Adobe Cloud-Speicher und der einheitlichen Überprüfung und Genehmigung funktionieren.

### Beispiel-Prompts

* *Nutzen Sie die Fähigkeit zur Bewertung der Fusion-Migration, um meine aktiven Szenarien zu überprüfen und mir mitzuteilen, welche Änderungen erforderlich sind, bevor wir zu Adobe Cloud Storage wechseln.*
* *Welche meiner Szenarien verwenden Workfront Proof?*
* *Was benötigt dieses Szenario, bevor es mit Adobe Cloud-Speicherprojekten arbeiten kann?*

Wenn Sie Zugriff auf mehr als eine Fusion-Organisation haben, können Sie während des Gesprächs zwischen Organisationen wechseln. Bitten Sie den Agenten, Ihre Organisationen aufzulisten, und wechseln Sie dann zu der Organisation, die Sie überprüfen möchten. Beispiel: _Wechseln Sie zur Organisation der Marketing-Vorgänge_.

Beim Neuerstellen eines Szenarios wird empfohlen, den einheitlichen Überprüfungs- und Genehmigungs-Connector von Adobe Workfront zu verwenden. Weitere Informationen finden Sie unter [Einheitliche Prüfungs- und Genehmigungsmodule für Adobe Workfront](https://experienceleague.adobe.com/en/docs/workfront-fusion/using/references/apps-and-their-modules/adobe-connectors/workfront-review-and-approvals-modules) in der Dokumentation zu Workfront Fusion.

>[!NOTE]
>
>Manchmal kann die Kenntnis nicht die nächsten Schritte für ein Szenario bestimmen. Wenden Sie sich in diesem Fall an den Kunden-Support von Workfront. Erklären Sie, dass Sie die Fähigkeit zur Bewertung der Fusion-Migration verwendet haben, und schließen Sie die Ergebnisse der Kenntnisse für dieses Szenario ein.

## Kenntnisse herunterladen

[Herunterladen der Fusion-Migrationsbewertungsfähigkeiten](assets/fusion-acs-ura-migration.zip)

## Verwandte Artikel

* [Konfigurieren des Adobe Workfront Fusion MCP-Servers](https://experienceleague.adobe.com/en/docs/workfront-fusion/using/set-up-and-manage-fusion/use-fusion-mcp-server/configure-fusion-mcp-server)
* [Wechseln zu Workfront auf Adobe Cloud-Speicher](/help/quicksilver/review-and-approve-work/workfront-storage.md)
* [Einheitliche Prüfung und Genehmigung - Übersicht](/help/quicksilver/review-and-approve-work/document-reviews-and-approvals/document-approvals-overview.md)
* [Erste Schritte mit der einheitlichen Überprüfung und Genehmigung](/help/quicksilver/review-and-approve-work/get-started-with-unified-approvals.md)
