---
title: Projektverbesserungen im dritten Quartal 2025
description: Projektverbesserungen im dritten Quartal 2025
author: Becky
feature: Product Announcements
recommendations: noDisplay, noCatalog
hide: true
exl-id: 33fa5a61-5300-402c-9f80-f2701f7999a8
TQID: 'https://experienceleague.adobe.com/DaxBkn2BAzxTm1LyIfts1KfghH2QmuOJGZj-XAl1VHA'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
subfeature_v2:
  - id: a29813d3-f0cc-4b60-9396-13b558370803
    internal-label: Product announcements
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 9a6ee6e2dfdb3de09092fffd8b4575e093c80703
workflow-type: tm+mt
source-wordcount: '913'
ht-degree: 1%
---
# Projektverbesserungen im dritten Quartal 2025

Auf dieser Seite werden die mit der Version vom dritten Quartal 2025 vorgenommenen Projektverbesserungen für die Vorschau-Umgebung beschrieben. Diese Verbesserungen werden wie angegeben in der Produktionsumgebung verfügbar gemacht.

Eine Liste aller Änderungen, die zu diesem Zeitpunkt im dritten Quartal 2025 verfügbar sind, finden Sie in der [Versionsübersicht für das dritte Quartal 2025](/help/quicksilver/product-announcements/product-releases/25-q3-release-activity/25-q3-release-overview.md).

## Aktualisierungen des Erlebnisses bei einer Anfrage

>[!NOTE]
>
>* Vorschau: 9. Juli 2025
>* Produktions-Schnellveröffentlichung: 17. Juli 2025
>* Produktion für alle Kunden: 17. Juli 2025

Wir haben das Erlebnis bei einer Anfrage in der neuen anfragenden -Version aktualisiert.

* Die verfügbaren Anfrageformulare und -pfade werden in einer Liste anstatt auf Karten angezeigt. Die neuesten werden in einem Bereich oben angezeigt.
* Alle Anfrageformulare, einschließlich Workfront- und Workfront Planning-Anfrageformularen, werden in der Liste angezeigt. Zuvor waren nur die ersten 50 erschienen.
* Anfragepfade und Anfrageformulare werden in separaten Abschnitten aufgelistet, sowohl im Bereich Zuletzt verwendet als auch in der umfangreicheren Liste unten.
* Wenn Sie nach einer Anfrage-Warteschlange suchen, filtert die Liste so, dass nur Formulare und Pfade angezeigt werden, die den Suchbegriff enthalten. Der Suchbegriff wird in jedem angezeigten Anfrageformular oder Pfad hervorgehoben.

Informationen zum Erstellen einer Anfrage finden Sie unter [Erstellen und Senden von Anfragen](/help/quicksilver/manage-work/requests/create-requests/create-submit-requests.md).

## Vorhandenes Feld „Tatsächliche Stunden“ wurde durch das Feld „Alte tatsächliche Stunden“ ersetzt und neues Feld „Tatsächliche Stunden“ erstellt

>[!NOTE]
>
> Vorschau und Produktion: 24. Juni 2025 

Wir haben ein neues Feld Tatsächliche Stunden hinzugefügt, das die für Projekte, Aufgaben und Probleme protokollierte Zeit dezimal in Stunden speichert. Das Feld wird in der Workfront-Datenbank als `actualWorkRequiredDouble` gespeichert.

Das vorhandene Feld „Tatsächliche Stunden“ wurde in „Frühere Tatsächliche Stunden“ umbenannt. Das Feld speichert die für Projekte, Aufgaben und Probleme protokollierte Zeit in Minuten und wird in der Workfront-Datenbank als `actualWorkRequired` gespeichert.

Sowohl die Felder Tatsächliche Stunden als auch Legacy Tatsächliche Stunden sind in Projekt-, Aufgaben- und Problemansichten und Berichten sichtbar.

Das Feld Tatsächliche Stunden , das im Abschnitt mit den Projekt-, Aufgaben- und Problemdetails sichtbar ist, stellt die neuen tatsächlichen Stunden dar.

>[!IMPORTANT]
>
>Je nachdem, wann die Stunden protokolliert wurden, kann es eine Diskrepanz zwischen den tatsächlichen Stunden und den veralteten tatsächlichen Stunden für ein Projekt, eine Aufgabe oder ein Problem geben.<br>
>Die folgenden Szenarien sind vorhanden:
>
>* Tatsächliche Stunden stellen die Stunden dar, die seit Mai 2021 für Projekte, Aufgaben und Probleme protokolliert wurden.
>* Ältere Ist-Stunden stellen Stunden dar, die für Projekte, Aufgaben und Probleme während der Laufzeit des Projekts, der Aufgabe oder des Problems protokolliert werden. Dies umfasst Stunden, die vor Mai 2021 bis zur aktuellen Zeit protokolliert wurden.
><br>Möglicherweise müssen Sie Ihre Berichte aktualisieren, um das neue Feld und seine Werte widerzuspiegeln.
><br>Workfront berechnet die tatsächlichen Lohnkosten anhand der Ist-Legacystunden.

Weitere Informationen finden Sie unter [Tatsächliche Stunden anzeigen](/help/quicksilver/manage-work/tasks/task-information/actual-hours.md).


## Änderung der Art und Weise, wie die tatsächlichen Stunden für API-Aufrufe in der Datenbank gespeichert werden

>[!NOTE]
>
>* Vorschau: Mit der nächsten API-Version, geplant für Ende 2025
>* Schnelle Veröffentlichung in der Produktion: Mit der nächsten API-Version, die für Ende 2025 geplant ist
>* Produktion für alle Kunden: Mit der nächsten API-Version, geplant für später im Jahr 2025
>
>Informationen zu API-Versionen finden Sie unter [API-Versionierung und Support-Zeitplan](/help/quicksilver/wf-api/api/api-version-support-schedule.md).

Diese Aktualisierung führt zu einer Änderung der Art und Weise, wie die tatsächlichen Stunden für Projekte, Aufgaben und Probleme in der Datenbank gespeichert werden. Ab dieser Aktualisierung verwenden die tatsächlichen Stunden ein Wertefeld von `actualWorkRequiredDouble` (mit einem Wert in Stunden).

Vor diesem Update wurden die tatsächlichen Stunden mit einem Wertfeld von `actualWorkRequired` (mit einem Wert in Minuten) gespeichert. Diese Aktualisierung stellt sicher, dass die tatsächlichen Stunden bei der Berechnung mithilfe eines API-Aufrufs genauer gezählt werden.

Aufgrund dieser Änderung müssen Sie möglicherweise alle API-Aufrufe aktualisieren, die auf das ursprüngliche Wertfeld verweisen. Sie sollten keine Änderungen vornehmen, wenn Sie ein Wertefeld von `actualWorkRequiredExpression` in den API-Aufrufen verwenden.

Diese Aktualisierung ändert nicht die Berechnungen für die tatsächlichen Stunden für Projekte, Aufgaben und Probleme in Spalten mit berechneten benutzerdefinierten Feldern.

## Aktualisierung in mithilfe des Schiebereglers Prozent abgeschlossen in einer Aufgaben- oder Problem-Kopfzeile

>[!NOTE]
>
>* Vorschau: 27. Mai 2025
>* Produktions-Schnellveröffentlichung: 27. Mai 2025
>* Produktion für alle Kunden: 27. Mai 2025

Die Funktionsweise des Schiebereglers Prozent abgeschlossen für Aufgaben und Probleme wurde aktualisiert.

Die folgende Funktion ist jetzt verfügbar:

* Wenn Sie die blaue Blase Prozent abgeschlossen in die Kopfzeile einer Aufgabe oder eines Problems schieben, wird der Prozentsatz der Fertigstellung der Aufgabe oder des Problems jetzt in Schritten von fünf Punkten aktualisiert. Vor diesem Update wurden durch Schieben der blauen Blase Prozent abgeschlossen die Aufgaben oder Probleme in Schritten von einem Punkt aktualisiert.

* Sie können auf die blaue Blase doppelklicken und sie manuell mit einer beliebigen Zahl aktualisieren, ohne den Schieberegler zu verwenden. Diese Funktion hat sich nicht geändert.

Es wurden keine weiteren Änderungen zur Aktualisierung des Prozentsatzes der abgeschlossenen Aufgaben und Probleme in anderen Bereichen von Workfront eingeführt.

Weitere Informationen finden Sie unter [Prozentwert der abgeschlossenen Aufgaben anzeigen und aktualisieren](/help/quicksilver/manage-work/projects/updating-work-in-a-project/view-update-percent-complete-for-tasks.md).

## Mehr Transparenz bei der Verwendung des KI-Assistenten für Projekte, Aufgaben und Probleme

>[!NOTE]
>
>* Vorschau: 19. Mai 2025
>* Produktions-Schnellveröffentlichung: 19. Mai 2025
>* Produktion für alle Kunden: 19. Mai 2025

Um klarer zu machen, wie der KI-Assistent Antworten auf Fragen zu Workfront-Projekten, -Aufgaben und -Problemen findet, haben wir diese Informationen zur Frageantwort hinzugefügt. Jetzt fügt der KI-Assistent seine Suchinformationen in die Ausgabe ein. Sie können diese Informationen verwenden, um zu überprüfen, ob der KI-Assistent die von Ihnen gestellte Frage korrekt identifiziert hat, und um den Kontext der Antwort zu verstehen.

Zuvor waren diese Informationen in der Antwort des KI-Assistenten nicht verfügbar.

Informationen zur Verwendung des KI-Assistenten, um Informationen zu Workfront-Elementen zu erhalten, finden Sie unter [Verwenden des KI-Assistenten zur Arbeit mit Projekten, Aufgaben und Problemen](/help/quicksilver/ai-in-workfront/ai-assistant/work-with-pti-through-ai-assisant.md).


