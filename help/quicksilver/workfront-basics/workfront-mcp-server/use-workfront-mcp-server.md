---
product-area: workfront-basics
navigation-topic: workfront-mcp-server
title: Verwenden des Adobe Workfront MCP-Servers
description: Verwenden Sie den Adobe Workfront-MCP-Server, um Workfront-Elemente über eine Sprachkonversation in einer KI-Agentenplattform zu suchen, zu erstellen, zu aktualisieren und zu verwalten.
author: Courtney
feature: Get Started with Workfront
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c042179c-157b-516d-b27c-e3bf303e8567
    internal-label: Get Started with Workfront
source-git-commit: 64b421c1e1b00d37f55458b49510d9ca496f70e8
workflow-type: tm+mt
source-wordcount: '2383'
ht-degree: 0%
---

# Verwenden des Adobe Workfront MCP-Servers

Mit dem [!DNL Adobe Workfront] MCP-Server können Sie Workfront-Elemente suchen, erstellen, aktualisieren und verwalten, indem Sie eine KI-Agentenplattform in natürlicher Sprache anfordern. Die -Plattform entscheidet, welche Workfront-Aktionen aufgerufen werden sollen, und übernimmt die Unterhaltung mit Workfront für Sie.

## Voraussetzungen

* Sie müssen die Verbindung zwischen Ihrer KI-Agentenplattform und dem Workfront MCP-Server einrichten. Setup-Anweisungen finden Sie unter [Konfigurieren des Adobe Workfront MCP-Servers](/help/quicksilver/workfront-basics/workfront-mcp-server/configure-workfront-mcp-server.md).
* Ihre Workfront-Instanz muss auf dem Adobe Identity Management System (IMS) aktiviert sein.
* Sie müssen über ein Workfront-Konto mit der erforderlichen Zugriffsebene und den erforderlichen Objektberechtigungen für die Elemente verfügen, mit denen Sie arbeiten möchten.
* Um MCP mit Workfront Planning verwenden zu können, muss Ihr Unternehmen ein Workfront-Paket verwenden, das Adobe Workfront Planning enthält.

In diesem Artikel wird davon ausgegangen, dass Sie die Verbindung bereits eingerichtet haben. Informationen zum Setup finden Sie unter [Konfigurieren des Adobe Workfront MCP-Servers](/help/quicksilver/workfront-basics/workfront-mcp-server/configure-workfront-mcp-server.md).

## Verfügbare Tools

Der Workfront MCP-Server stellt eine Reihe von Tools bereit, die die KI-Agentenplattform in Ihrem Namen aufruft. Beispielsweise Tools zum Durchsuchen von Workfront, Erstellen von Elementen, Aktualisieren von Feldern und Verwalten von Genehmigungen. Die vollständige Referenzliste finden Sie unter [Adobe Workfront MCP-Server-Tools](/help/quicksilver/workfront-basics/workfront-mcp-server/workfront-mcp-server-tools.md).

Die Verfügbarkeit der Tools hängt von den Produktberechtigungen Ihres Unternehmens ab, zusätzlich zu Ihrer Workfront-Zugriffsebene, Objektberechtigungen und allen MCP-Admin-Steuerelementen.

>[!IMPORTANT]
>
>Wenn Sie eine KI-Agentenplattform mit Workfront verbinden, wird sie in Workfront mithilfe Ihres Workfront-Kontos und Ihrer Berechtigungen ausgeführt. Die Aktionen der Plattform haben dieselbe Wirkung wie Aktionen, die Sie direkt in der Workfront-Benutzeroberfläche ausführen.<br>
>
>Sie und Ihr KI-Agent-Plattformanbieter sind für die Aktionen verantwortlich, die die Plattform in Workfront durchführt. Adobe übernimmt keine Verantwortung für Änderungen, die die KI-Agentenplattform an Ihren Workfront-Daten vornimmt.<br>
>
>Bevor Sie die KI-Agent-Plattform mit einer Anfrage fortfahren lassen, bestätigen Sie, dass Sie verstehen, was sie zu tun beabsichtigt, insbesondere für Aktionen, die Daten ändern oder löschen.

## Auswirkungen von Produktberechtigungen auf verfügbare Tools

Der Workfront MCP-Server zeigt nur die Tools an, zu deren Verwendung Ihr Unternehmen berechtigt ist.

Es gelten die folgenden Szenarien:

* Wenn Ihr Unternehmen nur über Workfront Planning verfügt, zeigt die KI-Agentenplattform Planungswerkzeuge, aber keine Workflow-Tools an.
* Wenn Ihr Unternehmen nur über Workfront Workflow verfügt, zeigt die KI-Agentenplattform Workflow-Tools, aber keine Planungs-Tools an.
* Wenn Ihr Unternehmen sowohl über Workfront Workflow- als auch über Workfront-Planung verfügt, zeigt die KI-Agentenplattform beide Tools an.
* Einblicke und Kontextwerkzeuge stehen allen Kunden zur Verfügung.

Wenn für die Berechtigungen Ihres Unternehmens kein Tool verfügbar ist, wird es nicht in der Toolliste für diese Verbindung angezeigt. Wenn eine KI-Agent-Plattform sowieso versucht, dieses Tool direkt aufzurufen, wird die Anfrage blockiert und gibt einen berechtigungsbezogenen Fehler zurück.

Beachten Sie bei Agent Buildern und fortgeschrittenen Benutzern Folgendes:

* Die Liste der verfügbaren Tools kann je nach Kunde unterschiedlich sein.
* Die Werkzeugliste wird beim Verbindungsstart erstellt.
* Wenn sich die Berechtigungen eines Kunden ändern, wird die aktualisierte Toolliste angezeigt, wenn der Kunde das nächste Mal eine neue Verbindung zum Workfront MCP-Server herstellt.

>[!NOTE]
>
>Der Workfront-Workflow wird derzeit als grundlegender Produktbereich für die Verfügbarkeit der MCP-Tools behandelt. Planungstools werden nach Berechtigung gefiltert. Es gibt derzeit keine Berechtigungsbeschränkungen für Genehmigungs-Tools.


## Beispiele für Fragen

Geben Sie nach der Herstellung der Verbindung Anfragen in natürlicher Sprache in Ihre KI-Agentenplattform ein. Die KI-Agentplattform entscheidet, welche Workfront-Aktionen aufgerufen werden sollen, und gibt die Ergebnisse zurück.

>[!NOTE]
>
>Einige Aktionen sind möglicherweise aufgrund von Admin-Steuerelementen im Bereich &quot;Workfront-Setup“ nicht verfügbar oder weil Ihr Unternehmen nicht zum zugehörigen Produktbereich berechtigt ist. Beispielsweise können Sie möglicherweise keine Elemente erstellen, wenn der Workfront-Administrator Schreibaktionen für den MCP-Server deaktiviert hat, oder Sie sehen möglicherweise keine Planungstools, wenn Ihr Unternehmen nicht für Workfront Planning lizenziert ist.


### Suchen und Anzeigen Ihrer Arbeit

Um in Workfront nach Elementen zu suchen, die dem Gesuchten entsprechen, fragen Sie:

* *Zeigen Sie mir alle aktiven Projekte für das Marken-Marketing-Team.*
* *Erhalten Sie mir alle Aufgaben, die Joan Harris zugewiesen wurden.*
* *Zeigen Sie mir alle Probleme im Projekt „Website-Neugestaltung“ unter der Kategorie „Technisch“.*

### Elemente erstellen

Um Projekte, Aufgaben oder andere Workfront-Elemente zu erstellen, fragen Sie:

* *Erstellen Sie ein leeres Projekt mit dem Namen „Q2 Innovation Sandbox“, das am 10. März beginnt und am 30. April endet. Legen Sie mich als Besitzer fest.*
* *Fügen Sie eine neue Aufgabe mit dem Namen „Landingpage-QA“ zum Projekt hinzu und planen Sie sie vom 22. April bis zum 26. April*.
* *Erstellen Sie einen neuen Kampagnendatensatz mit dem Namen „Sommerschlussverkauf 2026“.*

### Vorhandene Elemente aktualisieren

Um Änderungen an Elementen vorzunehmen, die sich bereits in Workfront befinden, fragen Sie:

* *Aktualisieren Sie die Aufgabe „Design Review“ so, dass sie am 18. April abgeschlossen ist, und weisen Sie sie dem Kreativ-Team zu.*
* *Stellen Sie für das Projekt „Lucent AI Launch - NA“ die Ziellinie auf Mitte April und erhöhen Sie das Budget auf 150.000 Dollar.*
* *Aktualisieren Sie das Budgetfeld im Datensatz „Sommerkampagne“ auf 75.000 $.*

### Elemente löschen

Um Workfront-Elemente zu entfernen, fragen Sie:

* *Löschen Sie das Projekt „Q1-Testkampagne“.*
* *Entfernen Sie die Aufgabe „Asset-Produktion drucken“ aus dem Projekt.*
* *Löschen Sie den Kampagnendatensatz mit dem Namen „Alte Promotion“.*

>[!WARNING]
>
>Das Löschen von Elementen in Workfront über eine KI-Agentenplattform entspricht dem Löschen in der Workfront-Benutzeroberfläche. Bestätigen Sie, was die KI-Agent-Plattform löschen soll, bevor Sie sie fortfahren lassen.

### Arbeiten mit Genehmigungen

Um Dokument- und Asset-Genehmigungen zu verwalten, fragen Sie:

* *Fügen Sie Sarah Chen und Miguel Alvarez als genehmigende Personen für das aktuelle Dokument hinzu.*
* *Senden Sie eine Erinnerung an genehmigende Personen, die nicht geantwortet haben, zum Asset „Frühlingsvideo für Kampagnen“.*
* *Wenden Sie die Genehmigungsvorlage „Marketing-Launch“ auf das Asset „Frühling-Kampagnenvideo“ an.*

<!--
* *Remove Anna Jones from all approvals in this project, and replace with Sione Carter.*
-->


### Arbeiten mit Planungsdatensätzen

>[!IMPORTANT]
>
>* Um MCP mit Workfront Planning verwenden zu können, muss Ihr Unternehmen ein Workfront-Paket verwenden, das Adobe Workfront Planning enthält.

Um Planungsdatensätze zu verwalten, fragen Sie:

* *Erstellen Sie einen Planungsdatensatz mit dem Namen „Q2-Marketing-Plan“ für das Marken-Marketing-Team.*
* *Fügen Sie ein neues Projekt mit dem Namen „Social Media Audit“ zum Planungsdatensatz hinzu.*
* *Aktualisieren Sie das Projekt „Social Media Audit“, sodass es am 18. April abgeschlossen ist, und weisen Sie seine Aufgaben dem Creative-Team zu.*
<!--
* *Create / update / fix a business rule*
* *Add a validation rule to a business rule*
* *List the business rules on record type "X"*
-->

### Arbeiten mit Workflows

Um den Workflow zu verwalten, fragen Sie:

* *Führen Sie das Projekt „Q2 Innovation Sandbox“ an das Innovation Review Board weiter.*
* *Aktualisieren Sie den Datensatz „Sommerkampagne“ auf den Status „Startbereit“.*
* *Validieren des Datensatzes „Sommerkampagne“.*


### Anforderungen in einer Konversation verketten

Sie können Anfragen in einer einzigen Konversation verketten. Die KI-Agent-Plattform behält den Kontext bei, sodass jede Anfrage auf der vorherigen aufbauen kann. Beispiel:

1. Nach einem Satz von Elementen fragen: *Finde meine überfälligen Aufgaben.*
1. Nachdem Sie die Liste erhalten haben, bitten Sie um eine Aktion bezüglich der Ergebnisse: *Aktualisieren Sie alle bis zum nächsten Freitag.*


## Zu beachten

Beachten Sie bei der Verwendung des Workfront MCP-Servers die folgenden Punkte:

### Die KI-Agent-Plattform kann Informationen aus früheren Gesprächen verwenden

KI-Agentenplattformen verwenden manchmal Daten aus früheren Konversationen, anstatt Workfront nach den neuesten zu fragen. Wenn sich in Workfront seit der letzten Ansicht der KI-Agentenplattform etwas geändert hat, werden möglicherweise veraltete Informationen angezeigt.

Um die KI-Agent-Plattform zu zwingen, neue Daten abzurufen, fragen Sie explizit danach. Beispiel:

* *Aktuelle Daten von Workfront abrufen. Keine zwischengespeicherten Ergebnisse verwenden.*

### Insights-Daten sind nahezu in Echtzeit und nicht sofort verfügbar

Die Insights-Tools, die zum Suchen und Filtern von Workfront-Daten sowie zum Erstellen von Berichten verwendet werden, spiegeln Änderungen nahezu in Echtzeit wider, mit einem service level agreement (SLA) von bis zu etwa 15 Minuten. Wenn Sie eine Änderung an Workfront vornehmen und sofort danach fragen, spiegelt die Antwort diese Änderung möglicherweise nicht wider.

Wenn Sie eine kürzlich vorgenommene Änderung bestätigen müssen, warten Sie einige Minuten und fragen Sie erneut oder checken Sie direkt in Workfront ein.

### Suchen Sie nach Updates für den Workfront MCP-Server

Sie sollten Ihre Verbindung zum Workfront MCP-Server regelmäßig aktualisieren, um sicherzustellen, dass Sie über die neuesten Tools und Funktionen verfügen.

Die meisten Aktualisierungen sollten automatisch erfolgen. Es wird jedoch empfohlen, die Versionshinweise zu Workfront regelmäßig zu lesen.


## Daten und Sicherheit

Die Workfront MCP-Server-Tools sind konsistent mit der Funktionsweise von API-Aufrufen. Workfront speichert keine Eingabeaufforderungen, Antworten oder andere Daten. Die gewünschten Workfront-Daten sind über die Workfront-Plattform verfügbar.

Ihre Zugriffsebene und Ihre Objektberechtigungen bestimmen, wonach Sie Abfragen durchführen oder in Workfront schreiben können. Ihr Workfront-Administrator hat die Kontrolle über die MCP-Lese- und Schreibaktionen im Bereich &quot;Workfront Setup“.

### Welche Daten Workfront verlassen

Der Anbieter der KI-Agentenplattform hat Zugriff auf die Workfront-Daten, mit denen Sie über den Workfront MCP-Server interagieren. Weitere Informationen erhalten Sie von Ihrem KI-Agenten-Plattformanbieter.


### Handhabung von Workfront-Daten durch KI-Plattformanbieter

Workfront hat keine Kontrolle darüber, wie der KI-Plattformanbieter Ihre Workfront-Daten verarbeitet. Weitere Informationen erhalten Sie von Ihrem KI-Agenten-Plattformanbieter.

## Fehlerbehebung bei der täglichen Verwendung

+++ Erweitern Sie , um Tipps zur Fehlerbehebung bei der täglichen Verwendung des Workfront MCP-Servers zu erhalten.

| Problem | Wahrscheinliche Ursache | Korrigieren |
| --- | --- | --- |
| Die KI-Agent-Plattform liefert Ihnen veraltete Informationen. | Die KI-Agentenplattform verwendet Daten aus früheren Phasen der Konversation wieder. | Neue Daten von Workfront anfordern. |
| Daten, die Sie gerade in Workfront geändert haben, werden noch nicht angezeigt. | Die Insights-Daten sind nahezu in Echtzeit, mit einem SLA von bis zu etwa 15 Minuten. | Warten Sie ein paar Minuten und fragen Sie erneut, oder überprüfen Sie direkt in Workfront. |
| Die KI-Agent-Plattform hat Daten von falschen Workfront-Elementen zurückgegeben. | Die KI-Agentenplattform wählte die falschen Elemente basierend auf mehrdeutigen Formulierungen aus. | Fragen Sie erneut mit spezifischeren Namen, IDs oder Filtern. |
| Eine Aktualisierung oder Löschung wurde in Workfront nicht wirksam. | Ihr Workfront-Administrator hat Schreibaktionen für den Workfront MCP-Server deaktiviert oder Sie sind nicht berechtigt, die Aktion für das jeweilige Element durchzuführen. | Bestätigen Sie mit der KI-Agent-Plattform, dass die Aktion ausgeführt wurde. Vergewissern Sie sich anschließend, dass Schreibaktionen für den Workfront MCP-Server aktiviert sind und dass Sie berechtigt sind, das Element zu ändern. |
| Ein Tool, das ein anderer Kunde verwenden kann, erscheint mir nicht. | Ihre Organisation hat keine Berechtigung für diesen Produktbereich, oder Sie haben die Verbindung gestartet, bevor eine Berechtigungsänderung wirksam wurde. | Überprüfen Sie, für welche Workfront-Produkte Ihr Unternehmen lizenziert ist. Wenn Berechtigungen kürzlich geändert wurden, starten Sie eine neue MCP-Verbindung und überprüfen Sie die Toolliste erneut. |

Weitere Informationen zu Setup- und Authentifizierungsproblemen finden Sie unter [Fehlerbehebung bei Setup und Authentifizierung](/help/quicksilver/workfront-basics/workfront-mcp-server/configure-workfront-mcp-server.md#troubleshoot-setup-and-authentication) in [Konfigurieren des Adobe Workfront MCP-Servers](/help/quicksilver/workfront-basics/workfront-mcp-server/configure-workfront-mcp-server.md).

+++

## Häufig gestellte Fragen

+++ Erweitern Sie , um häufig gestellte Fragen zur Verwendung des Workfront MCP-Servers anzuzeigen.

### Was ist eine KI-Agentenplattform?

Eine KI-Agent-Plattform ist ein KI-Tool, mit dem Sie in Ihrem Namen Aktionen durchführen können.
Andere Systeme beantworten nicht nur Fragen. Wenn Sie eine Verbindung zu Workfront herstellen
über den MCP-Server kann es Workfront finden, erstellen, aktualisieren und löschen
Elemente basierend auf dem, was Sie es in natürlicher Sprache fragen. Beispiele sind Claude
Desktop, ChatGPT und andere MCP-kompatible KI-Clients.


### Muss ich Workfront-Administrator sein, um den Workfront MCP-Server zu verwenden?

Nein. Jeder Workfront-Benutzer kann den Workfront MCP-Server über eine verbundene
KI-Agent-Plattform. Die KI-Agentenplattform verwendet Ihre Workfront
Konto-, Zugriffsebenen- und Objektberechtigungen, sodass Sie nur das tun können, was Sie auch tun
Konnte bereits direkt in Workfront.

### Warum kann die KI-Agent-Plattform keine Elemente für mich erstellen, aktualisieren oder löschen?

Ihr Workfront-Administrator steuert, welche MCP-Aktionen in der
Workfront-Setup-Bereich. Wenn Schreibaktionen deaktiviert sind, nutzt die KI-Agent-Plattform
Workfront-Elemente können weiterhin gefunden und gelesen, aber keine Änderungen vorgenommen werden. Sie auch
Sie benötigen die richtige Zugriffsebene und Objektberechtigungen für die spezifischen Elemente
Du arbeitest mit.

### Fragt mich die KI-Agentenplattform, bevor sie Workfront-Daten ändert oder löscht?

Das hängt von der KI-Agentenplattform ab, nicht von Workfront. Die meisten Plattformen
Sie vor der Ausführung einer Aktion zur Bestätigung auffordern, insbesondere bei Löschvorgängen.
Bevor Sie eine Anfrage genehmigen, lesen Sie, was die Plattform sagt, dass sie tun wird —
Die Änderungen erfolgen in Workfront auf die gleiche Weise wie bei einer Vornahme
sich selbst in der Benutzeroberfläche.

<!--

### Can I undo something the AI agentic platform did in Workfront?

Changes the AI agentic platform makes in Workfront work the same way as 
changes you make in the interface. If Workfront supports undoing or 
restoring a particular action (for example, restoring a deleted item from 
the Recycle Bin), the same options apply. If Workfront doesn't normally let 
you undo an action, you can't undo it through the AI agentic platform either.

-->

### Warum hat die KI-Agent-Plattform die falschen Workfront-Elemente zurückgegeben?

Die KI-Agent-Plattform wählt Elemente basierend auf den von Ihnen verwendeten Wörtern aus. Wenn Ihre Anfrage mehrdeutig ist - z. B. zwei Projekte ähnliche Namen haben - kann der falsche ausgewählt werden. Bitten Sie erneut mit spezifischeren Namen, IDs, Daten oder Filtern, um die Ergebnisse einzugrenzen.


### Mit welchen Workfront-Elementen kann ich über eine KI-Agentenplattform arbeiten?

Alle Elemente, auf die Sie in Workfront über Ihre Zugriffsebene und Objektberechtigungen Zugriff haben. Dazu gehören Projekte, Aufgaben, Probleme, Dokumente, Genehmigungen, Planungsunterlagen und mehr.

### Können andere Leute meine Konversationen mit der KI-Agentenplattform sehen?

Workfront speichert weder Ihre Eingabeaufforderungen noch die Antworten der KI-Agentenplattform.
Wer auch immer Ihre KI-Agent-Plattform bereitstellt, steuert, wie Ihre Konversationen gespeichert oder freigegeben werden. Weitere Informationen erhalten Sie von Ihrem KI-Agenten-Plattformanbieter.

### Muss ich die Workfront-API kennen oder welches MCP-Tool ich verwenden?

Nein. Die KI-Agentenplattform übersetzt Ihre Anforderung in natürlicher Sprache in die richtigen Workfront-Aktionen und wählt die richtigen Tools für Sie aus. Wenn Sie
Sie sind bereits mit der Workfront-API vertraut und die Aktionen werden Ihnen vertraut vorkommen, dies ist jedoch keine Voraussetzung.

### Werden meine Workfront-Daten an den Anbieter der KI-Agentenplattform gesendet oder von diesem gespeichert?

Weitere Informationen finden Sie unter [Daten und Sicherheit](#data-and-security) in diesem Dokument
Artikel.

### Was passiert, wenn eine neue Version des Workfront MCP-Servers veröffentlicht wird?

Der MCP-Server wird im Allgemeinen automatisch aktualisiert. Möglicherweise müssen Sie jedoch Ihre Verbindung zum MCP-Server gelegentlich aktualisieren, um die neuesten Tools und Funktionen zu sehen.

### Warum sehe ich nicht dieselben MCP-Tools wie ein anderer Kunde?

Die verfügbaren MCP-Tools können je nach Kunde unterschiedlich sein, da der Workfront-MCP-Server einige Tools auf der Grundlage von Produktberechtigungen filtert. Beispielsweise können Kunden mit einer Lizenz für Workfront Planning-Tools sehen, während Kunden ohne diese Berechtigung dies nicht tun. Kunden mit einer Lizenz für Workfront Workflow können die Workflow-Tools anzeigen.

Die Werkzeugliste wird festgelegt, wenn die Verbindung beginnt. Wenn sich die Berechtigungen Ihres Unternehmens ändern, starten Sie eine neue Verbindung, um die aktualisierte Liste anzuzeigen.

### Kann ich den Workfront MCP-Server verwenden, wenn meine Workfront-Instanz auf dem Adobe Identity Management System (IMS) nicht aktiviert ist?

Nein. Ihre Workfront-Instanz muss auf dem Adobe Identity Management System (IMS) aktiviert sein, damit der Workfront MCP-Server verwendet werden kann. Wenden Sie sich an Ihren Workfront-Administrator, wenn Sie nicht sicher sind, ob Ihre Instanz für IMS aktiviert ist.


+++
