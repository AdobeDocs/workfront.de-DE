---
title: Verbesserungen für Administratoren im ersten Quartal 2027
description: Verbesserungen für Administratoren im ersten Quartal 2027
author: Becky
feature: Product Announcements
recommendations: noDisplay, noCatalog
source-git-commit: 19024c853245ac50d6935ecb999ba611ee5db091
workflow-type: tm+mt
source-wordcount: '1179'
ht-degree: 2%
---

# Verbesserungen für Administratoren im ersten Quartal 2027

Auf dieser Seite werden Admin-Verbesserungen beschrieben, die mit der Version vom ersten Quartal 2027 in der Vorschau-Umgebung vorgenommen wurden. Diese Verbesserungen werden wie angegeben in der Produktionsumgebung verfügbar gemacht.

Eine Liste aller Änderungen, die zu diesem Zeitpunkt im ersten Quartal 2027 verfügbar sind, finden Sie unter [Versionsübersicht 1. Quartal 2027](/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-release-overview.md).

## Neue Systemvoreinstellung zum Anwenden der erweiterten Anzeigelogik bei Massenbearbeitungen

>[!NOTE]
>
>Vorschau: 3. Dezember 2026
>Produktionsschnellveröffentlichung: 17. Dezember 2026
>Produktion für alle: 21. Januar 2027
>[!BADGE Workflow-Prime oder höher]{type=Informative}

Mit einer neuen Einstellung in den Systemeinstellungen können Sie jetzt konfigurieren, ob die erweiterte Anzeigelogik bei der Massenbearbeitung von Objekten funktioniert.

Wenn **Erweiterte Anzeigelogik in der Massenbearbeitung aktivieren** ausgewählt ist, wird die erweiterte Anzeigelogik während der Massenbearbeitung von Objekten ausgewertet und angewendet. Die Sichtbarkeit und das Verhalten von Feldern werden basierend auf den konfigurierten Regeln und Bedingungen dynamisch gesteuert.

Wenn die Option nicht ausgewählt ist, wird die Logik nicht auf Felder in Massenobjekten angewendet.

Derzeit ist die Option nur für erweiterte Anzeigelogik und nicht für andere Logiktypen verfügbar.

Weitere Informationen finden Sie unter [Systemeinstellungen konfigurieren](/help/quicksilver/administration-and-setup/manage-workfront/security/configure-security-preferences.md) und [Logikregeln zu benutzerdefinierten Formularen und Feldern hinzufügen](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/display-skip-logic-form-designer.md).

## Konvertieren der grundlegenden Anzeigelogik in die erweiterte Anzeigelogik

>[!NOTE]
>
>Vorschau: 3. Dezember 2026
>Produktionsschnellveröffentlichung: 17. Dezember 2026
>Produktion für alle: 21. Januar 2027
>[!BADGE Workflow-Prime oder höher]{type=Informative}

Wenn Sie eine grundlegende Anzeigelogik auf ein Feld in einem benutzerdefinierten Formular angewendet haben und die erweiterte Logik aktivieren, wird die vorhandene grundlegende Logik automatisch in eine erweiterte Anzeigelogik-Formel konvertiert. Sie müssen die Logik nicht neu erstellen.

Weitere Informationen finden Sie unter [Logikregeln zu benutzerdefinierten Formularen und Feldern hinzufügen](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/display-skip-logic-form-designer.md).

## Hinzufügen benutzerdefinierter Anwendungen als angeheftete Seiten in Layout-Vorlagen

>[!NOTE]
>
>Vorschau: 3. Dezember 2026
>Produktionsschnellveröffentlichung: 17. Dezember 2026
>Produktion für alle: 21. Januar 2027

Systembenutzer können derzeit zu einer benutzerdefinierten Anwendung in Workfront gehen und diese als persönliche angeheftete Seite festlegen. Diese Verbesserung ermöglicht es Admins, ein benutzerdefiniertes Programm als angeheftete Seite in einer Layout-Vorlage hinzuzufügen.

Benutzerdefinierte Programme müssen separat erstellt werden, bevor sie als Optionen für angeheftete Seiten in der Layout-Vorlage verfügbar werden.

Weitere Informationen finden Sie unter [Anpassen angehefteter Seiten mithilfe einer Layout-Vorlage](/help/quicksilver/administration-and-setup/customize-workfront/use-layout-templates/customize-pinned-pages.md) und [Erstellen benutzerdefinierter Programme für Workfront mit Adobe App Builder](/help/quicksilver/app-builder/app-builder.md).

<!--

## Control MCP tools access by access level

>[!NOTE]
>
>Preview: December 3, 2026
>Production fast release: December 17, 2026
>Production for everyone: January 21, 2027

You can now control what each user can do through the Workfront MCP server by setting an MCP tools access level on each access level. Choose from No access, Read, Create, or Update/Delete. Users see, and can call, only the MCP tools their access level allows.

You can set the access for a single access level or for multiple access levels at once.

The Read-only MCP tools and Write MCP tools options in System Preferences have been replaced by MCP tools access levels.

For more information, see [Grant access to MCP tools](/help/quicksilver/administration-and-setup/add-users/configure-and-grant-access/grant-access-mcp-tools.md).

## Share companies

>[!NOTE]
>
>Preview: December 3, 2026
>Production fast release: December 17, 2026
>Production for everyone: January 21, 2027

You can now share companies in Adobe Workfront, the same way you share other objects such as projects and tasks. Users with permission to share companies can grant other users, teams, roles, groups, companies, or business profiles View or Manage permissions on a company. You can also set whether only invited people can access a company or everyone in the system can view it, and copy a link to a company to send to someone.

Administrators can control who can share companies by enabling the Share option for companies in an access level.

For more information, see [Share a company](/help/quicksilver/workfront-basics/grant-and-request-access-to-objects/share-a-company.md) and [Grant access to companies](/help/quicksilver/administration-and-setup/add-users/configure-and-grant-access/grant-access-companies.md).

-->

## Benutzerdefinierte Quartale - Änderungen

>[!NOTE]
>
>Vorschau: 3. Dezember 2026
>Produktionsschnellveröffentlichung: 17. Dezember 2026
>Produktion für alle: 21. Januar 2027

Der Bereich Benutzerdefinierte Quartale in Setup wurde in „Daten und Ereignisse“ umbenannt.

Je nachdem, welche Pakete Ihr Unternehmen gekauft hat, können Sie als Systemadministrator Folgendes erleben:

* Für Kunden mit einem Workfront-Paket wurde der Bereich Benutzerdefinierte Quartale im Setup in „Daten und Ereignisse“ umbenannt. Die Funktionalität in diesem Bereich hat sich für diese Kunden nicht geändert.
* Für Kunden mit einem Workfront- und einem Planungspaket wurden zusätzlich zum Umbenennen des Bereichs „Benutzerdefinierte Quartale“ in „Daten und Ereignisse“ auch die folgenden drei Abschnitte zum neuen Bereich hinzugefügt:
  * Benutzerdefinierte Quartale
  * Regionale Feiertage
  * Benutzerspezifische Ereignisse

Sie können jetzt einen benutzerdefinierten Kalender in den zusätzlichen Bereichen konfigurieren, die Feiertage oder benutzerdefinierte Ereignisse enthalten. Feiertage und benutzerdefinierte Ereignisse werden in der Zeitleisten- und Kalenderansicht von Workfront Planning angezeigt. Sie sind in Workfront nicht sichtbar.

Weitere Informationen finden Sie unter [Konfigurieren von benutzerdefinierten Quartalen, Daten und Ereignissen](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-custom-quarters-projects.md).

## Formelkonstanten

>[!NOTE]
>
>Vorschau: 2. Dezember 2026
>Produktions-Schnellveröffentlichung: wird noch bekannt gegeben
>Produktion für alle: noch festzulegen

Administratoren können jetzt Formelkonstanten erstellen: global definierte, wiederverwendbare Ausdrücke, die in berechneten Feldern referenziert werden können. Definieren Sie einen Ausdruck einmal in **Setup** > **benutzerdefinierten Forms** > **Formelkonstanten** und verweisen Sie dann mit der Syntax {CONST:constantName} in berechneten Feldern über mehrere benutzerdefinierte Formulare hinweg darauf, ohne die Berechnungslogik zu duplizieren. Formelkonstanten können auch auf andere Formelkonstanten verweisen.

<!-- NEEDS HELP LINK: the CSV release note has an empty link "For more information, see []()." Add the article before publishing. -->

## Aktualisierung der Benutzeroberfläche für Arbeitszeittabellen-Profile und Stundentyplisten

>[!NOTE]
>
>Vorschau: 19. November 2026
>Produktionsschnellveröffentlichung: 19. November 2026
>Produktion für alle: 19. November 2026
>[!BADGE Außerplanmäßig]{type=Neutral}

Das Erscheinungsbild der Arbeitszeittabellen-Profile und -Stundentyplisten im Abschnitt Setup wurde aktualisiert und in erweiterte Listen konvertiert.

Weitere Informationen finden Sie unter [Erweiterte Listen verwenden](/help/quicksilver/workfront-basics/navigate-workfront/use-lists/enhanced-lists.md).

## Umgebungs-Promotion für Workfront Planning verfügbar

>[!NOTE]
>
>Schnellveröffentlichung für Produktion und Sandboxes: 12. November 2026
>Produktion, Vorschau, Sandboxes für alle: 17. Dezember 2026
>[!BADGE Außerplanmäßig]{type=Neutral}

>[!NOTE]
>
>Umgebungsaktion für Workfront Planning ist nur für Kunden verfügbar, die ein Workfront Planning-Paket zusätzlich zu einem Workflow-Paket erworben haben. Sie ist nicht für Kunden verfügbar, die Workfront Planning als eigenständiges Produkt erworben haben.

Workfront-Administratoren können jetzt Workfront Planning-Arbeitsbereiche und deren Objekte von einer Umgebung in eine andere übertragen, sodass Sie Konfigurationen nicht mehr manuell neu erstellen müssen. Dies spart Zeit und verringert die Fehler, die bei der manuellen Einrichtung auftreten.

Datensätze, Automatisierungen und Felder, die nicht zu den exportierten Arbeitsbereichen gehören, können nicht beworben werden.

Diese Funktion erfordert Workflow- und Planungspakete für Prime oder Ultimate, eine Standardlizenz und Workfront-Administratorzugriff.

Weitere Informationen finden Sie unter [Verwenden der Umgebungsförderung für Workfront Planning](/help/quicksilver/planning/general/planning-environment-promotion.md).

## Berechtigungen zum Entfernen eines beigefügten benutzerdefinierten Formulars

>[!NOTE]
>
>Vorschau: 29. Oktober 2026
>Produktions-Schnellveröffentlichung: 12. November 2026
>Produktion für alle: 21. Januar 2027

Beim Freigeben eines benutzerdefinierten Formulars können Sie jetzt Berechtigungen für Benutzende mit Verwaltungszugriff auf das Formular festlegen, um das Formular aus Objekten zu entfernen, an die es angehängt ist.

Weitere Informationen finden Sie unter [Freigeben eines benutzerdefinierten Formulars](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/share-access-to-a-custom-form.md).

## Benutzerdefiniertes Feld als vorgestelltes Feld markieren

>[!NOTE]
>
>Vorschau: 29. Oktober 2026
>Produktionsschnellveröffentlichung: 17. Dezember 2026
>Produktion für alle: 21. Januar 2027

Sie können jetzt ein benutzerdefiniertes Feld als vorgestelltes Feld markieren, entweder in der Feldliste oder im Designer für benutzerdefinierte Formulare. Wenn Sie in bestimmten Listen und Berichten (z. B. Projekt-, Aufgaben- und Problemlisten) arbeiten und Filter, Ansichten und Gruppierungen erstellen, werden diese Felder oben in der Liste der verfügbaren Felder im Abschnitt **Vorgestellte Felder** angezeigt.

Felder, die als vorgestellt gekennzeichnet sind, werden auch oben in der Feldbibliothek im Formular-Designer angezeigt.

Weitere Informationen finden Sie unter [Erstellen eines benutzerdefinierten Formulars](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/design-a-form.md).

## In benutzerdefinierten Feldern überprüfte Werte beim Ändern des Formats

>[!NOTE]
>
>Vorschau: 29. Oktober 2026
>Produktions-Schnellveröffentlichung: 12. November 2026
>Produktion für alle: 21. Januar 2027

Das System prüft jetzt auf inkompatible Werte, wenn Sie ein vorhandenes benutzerdefiniertes Textfeldformat in „Zahl“ oder „Währung“ ändern.

Wenn alle vorhandenen Werte für das Feld numerisch sind, aktualisiert das System einfach das Feldformat. Wenn einer der vorhandenen Werte jedoch nicht numerisch ist, zeigt das System eine Warnmeldung an, dass inkompatible Werte beim Speichern des Felds gelöscht werden.

Weitere Informationen finden Sie unter [Erstellen eines benutzerdefinierten Formulars](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/design-a-form.md).

## Der Änderungsverlauf verfolgt jetzt Canvas Dashboard-Objekte

>[!NOTE]
>
>Vorschau: 29. Oktober 2026
>Produktions-Schnellveröffentlichung: 29. Oktober 2026
>Produktion für alle: 29. Oktober 2026
>[!BADGE Außerplanmäßig]{type=Neutral}

Der Änderungsverlauf zeichnet jetzt Änderungen an den Arbeitsflächen-Dashboards auf. Sie können sehen, wer ein Dashboard oder einen Bericht erstellt, aktualisiert oder gelöscht hat, wann ein Dashboard oder ein Bericht erstellt wurde und was sich geändert hat.

Um Änderungen am Arbeitsflächen-Dashboard nachzuverfolgen, müssen Sie die Objekte **Dashboard**, **Bericht** und **Berichtskonfiguration** in „Setup“ > „Tracking ändern“ > „Konfiguration“ konfigurieren.

Weitere Informationen finden Sie unter [Änderungsverlauf anzeigen und verwalten](/help/quicksilver/administration-and-setup/add-users/create-and-manage-users/view-and-manage-change-history.md).
