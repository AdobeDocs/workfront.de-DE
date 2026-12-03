---
title: Verbesserungen beim Finanzmanagement für das erste Quartal 2027
description: Verbesserungen beim Finanzmanagement für das erste Quartal 2027
author: Becky
feature: Product Announcements
recommendations: noDisplay, noCatalog
source-git-commit: 9a7d78f5d4d248a7335e9ae53e72c42b5eb2a9f0
workflow-type: tm+mt
source-wordcount: '366'
ht-degree: 3%
---

# Verbesserungen beim Finanzmanagement für das erste Quartal 2027

Auf dieser Seite werden die Verbesserungen des Finanzmanagements beschrieben, die mit der Version für das erste Quartal 2027 in der Vorschau-Umgebung vorgenommen wurden. Diese Verbesserungen werden wie angegeben in der Produktionsumgebung verfügbar gemacht.

Eine Liste aller Änderungen, die zu diesem Zeitpunkt im ersten Quartal 2027 verfügbar sind, finden Sie unter [Versionsübersicht 1. Quartal 2027](/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-release-overview.md).

## Datumsbasierte Aufgabengebiete für Benutzer

>[!NOTE]
>
>Vorschau: 3. Dezember 2026
>Produktionsschnellveröffentlichung: 17. Dezember 2026
>Produktion für alle: 21. Januar 2027

Sie können Benutzenden jetzt für unterschiedliche Zeiträume unterschiedliche Aufgabengebiete zuweisen. Wenn Sie das Profil eines Benutzers bearbeiten, klicken Sie auf **Rollen nach Datum definieren**, wählen Sie die Primäre Rolle und andere Rollen aus, geben Sie den Zuordnungsprozentsatz für jede Rolle ein und wählen Sie das Datum aus, an dem die Rollen aktiv werden. Sie können das Startdatum in der Zukunft festlegen, die vorherigen Rollen des Benutzers anzeigen und die Datumsdefinition entfernen.

Workfront verwendet bei der Berechnung von Finanzinformationen die Aufgabengebiete, die am Datum der Arbeit aktiv sind. Beispielsweise werden Stunden, die ein Benutzer während seiner Zeit als Junior Designer angemeldet hat, mit dem Tarif für Junior Designer verrechnet, auch nachdem der Benutzer zu Senior Designer hochgestuft wurde. Datumswirksame Aufgabengebiete werden in den Ressourcenplanern für die tatsächlichen Kosten und Einnahmen, die geplanten Kosten und Einnahmen, die Personalpläne und die Kosten pro Stunde verwendet.

Ein Kostensatz oder Abrechnungssatz, der direkt auf dem Profil des Benutzers festgelegt wird, hat immer noch Vorrang vor einem Aufgabengebiets-Satz.

Weitere Informationen finden Sie unter [Benutzerprofil bearbeiten](/help/quicksilver/administration-and-setup/add-users/create-and-manage-users/edit-a-users-profile.md) und [Übersicht über die Umsatz- und Kostenhierarchie](/help/quicksilver/manage-work/projects/project-finances/overview-revenue-cost-hierarchy.md).

<!--

## Apply markup to billable expenses

>[!NOTE]
>
>Preview: December 3, 2026
>Production fast release: December 17, 2026
>Production for everyone: January 21, 2027

You can now apply markup to billable expenses. When an expense is marked as Billable, the billable amount, based on the calculation strategy you select, is added to the Planned Revenue and Actual Revenue of the project, and the markup is applied when you bill clients.

You can select one of the following calculation strategies:

* Pass-through: The cost is billed to the client with no markup.
* Flat amount: A set amount is billed to the client, regardless of the cost.
* Markup percent: The cost is increased by the specified percent, and the increased amount is billed to the client.
* Markup fixed: The cost is increased by the specified amount, and the increased amount is billed to the client.

Administrators can add expense types, with markup, to a rate card. When the rate card is attached to a project, the expense types and their markup are applied to the project. You can also set the calculation strategy and billing rate on individual project and task expenses, which overrides the markup from the rate card.

For more information, see [Overview of billable expenses, revenue, and markup](/help/quicksilver/manage-work/projects/project-finances/expense-markup-overview.md), [Manage project expenses](/help/quicksilver/manage-work/projects/project-finances/manage-project-expenses.md), and [Manage rate cards](/help/quicksilver/administration-and-setup/manage-enterprise-operations/manage-rate-cards.md).

-->

## Deaktivierung der Wechselkurse

>[!NOTE]
>
>Vorschau: 3. Dezember 2026
>Produktionsschnellveröffentlichung: 17. Dezember 2026
>Produktion für alle: 21. Januar 2027

Systemadministratoren können jetzt Währungen aus der Liste der Wechselkurse deaktivieren.

Wenn Sie eine Währung deaktivieren, anstatt sie zu löschen, können Sie sie später erneut aktivieren.

Deaktivierte Währungen werden nicht als Listenoptionen angezeigt. Beispielsweise kann eine deaktivierte Währung nicht als Standardwährung für ein Projekt festgelegt werden. Wenn ein Projekt vor der Deaktivierung mit dieser Währung und diesem Wechselkurs festgelegt wurde, bleibt die Währung im Projekt erhalten.

Weitere Informationen finden Sie unter [Wechselkurse einrichten](/help/quicksilver/administration-and-setup/manage-workfront/exchange-rates/set-up-exchange-rates.md).
