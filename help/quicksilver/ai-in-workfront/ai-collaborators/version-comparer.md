---
user-type: administrator
product-area: system-administration;setup
title: Versionsvergleich
description: Erfahren Sie, wie der Versionsvergleich, ein vordefinierter KI-Mitwirkender, zwei Versionen eines Dokuments und Kommentare mit einer Zusammenfassung der Änderungen vergleicht.
author: Becky
feature: System Setup and Administration
role: Admin
source-git-commit: 391526087eb10492afff0d4e9e329533fb98a9c7
workflow-type: tm+mt
source-wordcount: '366'
ht-degree: 6%
---
# Versionsvergleich

<div class="preview">Die Informationen auf dieser Seite beziehen sich auf Funktionen, die noch nicht allgemein verfügbar sind. Sie ist nur in der Vorschau -Umgebung für alle Kunden verfügbar.</div>

Der Versionsvergleich ist ein vordefinierter KI-Mitwirkender, der zwei Versionen eines Dokuments vergleicht, damit Projektteams Inhalte schneller verschieben können, anstatt Unterschiede von Hand zu erkennen. Er kommentiert mit einer kurzen Zusammenfassung dessen, was sich geändert hat.

Weitere Informationen zu vordefinierten KI-Mitwirkenden finden Sie unter [Vordefinierte KI-Mitwirkende konfigurieren](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-prebuilt-ai-collaborators.md).

## Zugriffsanforderungen

+++ Erweitern, um die Zugriffsanforderungen für die in diesem Artikel beschriebene Funktionalität anzuzeigen.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>[!DNL Adobe Workfront] Packstück</td> 
   <td><p>Select, Prime oder Ultimate</p></td> 
  </tr> 
  <tr> 
   <td>[!DNL Adobe Workfront] Lizenz</td> 
   <td><p>[!UICONTROL Standard]</p></td> 
  </tr> 
  <tr> 
   <td>Konfigurationen der Zugriffsebene</td> 
   <td><p>Sie müssen [!UICONTROL Systemadministrator] oder Gruppenadministrator sein, um den Versionsvergleich zu konfigurieren.</p><p>Für die Verwendung des Versionsvergleichs ist keine bestimmte Zugriffsebene erforderlich.</p></td> 
  </tr> 
  </tbody> 
</table>

Weitere Informationen finden Sie unter [Zugriffsanforderungen](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md) in der Dokumentation zu Workfront.

+++

## Voraussetzungen

* Der Versionsvergleich muss von einem Workfront-Administrator aktiviert werden, bevor er verwendet werden kann.
* Ihr Unternehmen muss die neue Dokumentenerfahrung verwenden. Weitere Informationen finden Sie unter [Übersicht über den Adobe-Cloud-Speicher](/help/quicksilver/review-and-approve-work/esm-overview.md).
* Für Ihr Unternehmen muss Adobe CX Coworker aktiviert sein. Weitere Informationen finden Sie unter [Übersicht über CX Enterprise Coworker in Workfront](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md).
* Sie müssen über ausreichende CX Enterprise Coworker-Credits verfügen, um die vom Versionsvergleich verwendeten Vorgänge ausführen zu können.

## Konfigurieren des Versionsvergleichs

**Anforderung:** Das Dokument muss mehr als eine Version haben.

So aktivieren Sie den Versionsvergleich:

{{step-1-to-setup}}

1. Klicken Sie in der linken Navigation auf **KI-Mitwirkende**.
1. Klicken Sie oben rechts auf dem Bildschirm auf **Neuer Mitarbeiter**.
1. Aktivieren Sie auf der Seite **Partner hinzufügen** im Bereich **Einsatzbereit** den Umschalter **Versionsvergleich**.

Weitere Informationen zur Seite „Mitarbeiter hinzufügen“ finden Sie unter [Konfigurieren eines Mitarbeiters in der Vorschau-Umgebung](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-collaborator-in-the-preview-environment).

## Verwenden des Versionsvergleichs

Vergleichen von Versionen eines Dokuments:

1. Wählen Sie aus einer Dokumentliste das Dokument aus, dessen Versionen Sie vergleichen möchten.
1. Klicken Sie in der blauen Leiste unten auf dem Bildschirm auf **Versionen vergleichen**.

   >[!NOTE]
   >
   >Möglicherweise müssen Sie auf das Symbol **Mehr** (drei Punkte) in der Leiste klicken, um die Option **Versionen vergleichen** anzuzeigen.

Der Versionsvergleichskommentar im Bereich **Aktualisiert** mit einer kurzen Zusammenfassung der Änderungen.
