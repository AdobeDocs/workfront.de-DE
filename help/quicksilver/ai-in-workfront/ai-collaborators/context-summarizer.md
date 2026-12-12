---
user-type: administrator
product-area: system-administration;setup
title: Kontextzusammenfassung
description: Erfahren Sie, wie der Kontext-Zusammenfasser, ein vordefinierter KI-Mitwirkender, einen Workfront-Planungsdatensatz zusammenfasst und die Zusammenfassung als Aktualisierung auf den zugehörigen Workfront-Objekten veröffentlicht.
author: Becky
feature: System Setup and Administration
role: Admin
source-git-commit: 391526087eb10492afff0d4e9e329533fb98a9c7
workflow-type: tm+mt
source-wordcount: '388'
ht-degree: 7%
---
# Kontextzusammenfassung

<div class="preview">Die Informationen auf dieser Seite beziehen sich auf Funktionen, die noch nicht allgemein verfügbar sind. Sie ist nur in der Vorschau -Umgebung für alle Kunden verfügbar.</div>

Der Kontextzusammenfasser ist ein vordefinierter KI-Mitwirkender, der einen Workfront-Planungsdatensatz zusammenfasst und die Zusammenfassung als Aktualisierung auf den zugehörigen Workfront-Objekten veröffentlicht. Jedes Mal, wenn Sie den Planungsdatensatz zusammenfassen, erhält das verbundene Objekt eine Aktualisierung über die Änderungen. Dadurch werden Informationen kurz nachgelagert, damit der Kontext zwischen Workfront Planning und Workfront nicht verloren geht.

Weitere Informationen zu vordefinierten KI-Mitwirkenden finden Sie unter [Vordefinierte KI-Mitwirkende konfigurieren](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-prebuilt-ai-collaborators.md).

## Zugriffsanforderungen

+++ Erweitern, um die Zugriffsanforderungen für die in diesem Artikel beschriebene Funktionalität anzuzeigen.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>[!DNL Adobe Workfront] Packstück</td> 
   <td><p>Beliebiges Workflow-Paket und beliebiges Planungspaket</p></td> 
  </tr> 
  <tr> 
   <td>[!DNL Adobe Workfront] Lizenz</td> 
   <td><p>[!UICONTROL Standard]</p></td> 
  </tr> 
  <tr> 
   <td>Konfigurationen der Zugriffsebene</td> 
   <td><p>Sie müssen ein [!UICONTROL Systemadministrator] oder Gruppenadministrator sein, um den Kontext-Zusammenfasser zu aktivieren.</p></td> 
  </tr> 
  </tbody> 
</table>

Weitere Informationen finden Sie unter [Zugriffsanforderungen](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md) in der Dokumentation zu Workfront.

+++

## Voraussetzungen

* Der Kontextzusammenfasser muss aktiviert sein, bevor er verwendet werden kann.

  Anweisungen finden Sie unter [Datensätze verbinden](/help/quicksilver/planning/records/connect-records.md)
* Ein Workfront-Objekt muss mit einem Workfront Planning-Datensatz verbunden sein, bevor der ContextSummarizer dieses Objekt mit Änderungen am Datensatz aktualisieren kann.
* Für Ihr Unternehmen muss Adobe CX Coworker aktiviert sein. Weitere Informationen finden Sie unter [Übersicht über CX Enterprise Coworker in Workfront](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md).
* Sie müssen über ausreichende CX Enterprise Coworker-Credits verfügen, um die vom Kontextzusammenfasser verwendeten Vorgänge auszuführen.

## Aktivieren des Kontext-Zusammenfassers

So aktivieren Sie den Kontextzusammenfasser:

{{step-1-to-setup}}

1. Klicken Sie in der linken Navigation auf **KI-Mitwirkende**.
1. Klicken Sie oben rechts auf dem Bildschirm auf **Neuer Mitarbeiter**.
1. Aktivieren Sie auf der Seite **Partner hinzufügen** im Bereich **Einsatzbereit** den Umschalter **Kontext-Zusammenfassung**.

Weitere Informationen zur Seite „Mitarbeiter hinzufügen“ finden Sie unter [Konfigurieren eines Mitarbeiters in der Vorschau-Umgebung](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-collaborator-in-the-preview-environment).

## Verwenden des Kontextzusammenfassers

{{step1-to-planning}}

1. Klicken Sie auf den Arbeitsbereich, dessen Datensätze Sie verbinden möchten.

   Der Arbeitsbereich wird geöffnet und die Datensatztypen werden als Karten angezeigt.
1. Klicken Sie auf die Karte eines Datensatztyps, um die Seite „Datensatztyp“ zu öffnen.
1. Aktivieren Sie das Kontrollkästchen neben dem Datensatz, den Sie zusammenfassen möchten.
1. Klicken Sie unten auf dem Bildschirm in der blauen Leiste auf **Aktualisierungen zusammenfassen**.

Die Zusammenfassung, einschließlich aller Änderungen seit der letzten Zusammenfassung, wird im Bereich Aktualisierungen des Workfront-Objekts angezeigt.
