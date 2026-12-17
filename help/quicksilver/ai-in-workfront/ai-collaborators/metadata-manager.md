---
user-type: administrator
product-area: system-administration;setup
title: Metadaten-Manager
description: Erfahren Sie, wie der Metadaten-Manager, ein vordefinierter KI-Mitwirkender, durchsuchbare Bildmetadaten vorschlägt und sie dann nach der Benutzergenehmigung anwendet.
author: Becky
feature: System Setup and Administration
role: Admin
source-git-commit: cff3c02a978a15bb3f9e9ec2f2b70ac847fd7a34
workflow-type: tm+mt
source-wordcount: '448'
ht-degree: 6%
---
# Metadaten-Manager

<div class="preview">Die Informationen auf dieser Seite beziehen sich auf Funktionen, die noch nicht allgemein verfügbar sind. Sie ist nur in der Vorschau -Umgebung für alle Kunden verfügbar.</div>

Der Metadaten-Manager ist ein vordefinierter KI-Mitwirkender, der Marketing-Teams dabei hilft, Dokumente während der Arbeit zu finden, zu taggen und zu beschriften, anstatt später im Prozess. Er schlägt durchsuchbare Bildmetadaten vor und wendet sie dann nach der Benutzergenehmigung an.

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
   <td><p>Sie müssen ein [!UICONTROL Systemadministrator] oder Gruppenadministrator sein, um den Metadaten-Manager zu konfigurieren.</p><p>Für die Verwendung des Metadaten-Managers ist keine bestimmte Zugriffsebene erforderlich.</p></td> 
  </tr> 
  </tbody> 
</table>

Weitere Informationen finden Sie unter [Zugriffsanforderungen](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md) in der Dokumentation zu Workfront.

+++

## Voraussetzungen

* Der Metadaten-Manager muss von einem Workfront-Administrator aktiviert werden, bevor er verwendet werden kann.
* Ihr Unternehmen muss die neue Dokumentenerfahrung verwenden. Weitere Informationen finden Sie unter [Übersicht über den Adobe-Cloud-Speicher](/help/quicksilver/review-and-approve-work/esm-overview.md).
* Für Ihr Unternehmen muss Adobe CX Coworker aktiviert sein. Weitere Informationen finden Sie unter [Übersicht über CX Enterprise Coworker in Workfront](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md).
* Sie müssen über ausreichende CX Enterprise Coworker-Credits verfügen, um die vom Metadaten-Manager verwendeten Vorgänge ausführen zu können.

## Konfigurieren des Metadaten-Managers

So aktivieren Sie den Metadaten-Manager:

{{step-1-to-setup}}

1. Klicken Sie in der linken Navigation auf **KI-Mitwirkende**.
1. Klicken Sie oben rechts auf dem Bildschirm auf **Neuer Mitarbeiter**.
1. Aktivieren Sie auf der Seite **Partner hinzufügen** im Bereich **Einsatzbereit** den Umschalter **Metadaten-Manager**.

Weitere Informationen zur Seite „Mitarbeiter hinzufügen“ finden Sie unter [Konfigurieren eines Mitarbeiters in der Vorschau-Umgebung](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-collaborator-in-the-preview-environment).

## Verwenden des Metadaten-Managers

Der Metadaten-Manager ist beim Hochladen eines Dokuments verfügbar. Benutzende müssen Trigger von der Symbolleiste aus erzeugen.

So generieren Sie Metadaten:

1. Navigieren Sie zur Liste der Dokumente, die die Dokumente enthalten, für die Sie Metadaten generieren möchten.
1. Klicken Sie, um jedes Dokument auszuwählen, für das Sie Metadaten generieren möchten.
1. Klicken Sie in der blauen Leiste am unteren Bildschirmrand auf **Metadaten generieren**.

   Für die Dokumente werden Metadaten generiert. Der Metadaten-Manager hängt ein benutzerdefiniertes Formular an das Dokument an und fügt eine Aktualisierung zum Dokument hinzu, in dem die hinzugefügten Metadaten beschrieben werden.

   Darüber hinaus wird ein Kommentar im Bereich Aktualisierungen des übergeordneten Objekts gepostet, zu dem die Dokumente gehören. Diese Aktualisierung listet Links zu den betroffenen Dokumenten auf und markiert den Benutzer, der die Metadatengenerierung ausgeführt hat.

1. Zeigt die Metadaten an, die in der Aktualisierung des Dokuments veröffentlicht wurden.

1. Um Metadaten anzupassen oder zu verfeinern, antworten Sie auf die im Dokument gepostete Aktualisierung. Der Metadaten-Manager führt die Aktion basierend auf Ihrer Antwort aus.

