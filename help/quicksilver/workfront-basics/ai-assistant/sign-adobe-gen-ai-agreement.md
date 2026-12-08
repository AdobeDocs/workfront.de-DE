---
title: Unterzeichnen der Adobe GenAI-Vereinbarung
description: Erfahren Sie, wie ein Workfront-Administrator die Adobe Gen AI-Vereinbarung anfordern kann, die unterzeichnet werden muss, bevor KI-Funktionen für Ihr Unternehmen aktiviert werden können.
author: Becky
feature: Get Started with Workfront
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: c042179c-157b-516d-b27c-e3bf303e8567
    internal-label: Get Started with Workfront
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 0de9444072216df04c81e0fe669a9ae2a19d6404
workflow-type: tm+mt
source-wordcount: '360'
ht-degree: 68%
---
# Unterzeichnen der Adobe GenAI-Vereinbarung

<!--
becky check me: This article was created by moving the "Sign the Adobe Gen AI agreement" section out of "AI Assistant in Workfront" (ai-assistant-overview.md). Please check:
1. The steps still describe requesting the agreement from the AI Assistant panel. AI Assistant is transitioning to CX Enterprise Coworker. Confirm whether there is a different way to request the agreement, and whether AI features other than AI Assistant (AI Reviewer, brands, Project Health, auto-fill, AI Collaborators) use the same process.
2. The access requirements table was copied from the AI Assistant overview. Confirm that the package and license are correct for requesting the agreement, and what access level the administrator needs.
3. The article location (ai-assistant folder) and the TOC placement.
-->

Adobe erfordert, dass Ihr Unternehmen über eine unterzeichnete Adobe Gen AI-Vereinbarung verfügt, bevor KI-Funktionen in Adobe Workfront für Ihr Unternehmen aktiviert werden können. Beispielsweise ist die Vereinbarung erforderlich, um den KI-Assistenten, den KI-Reviewer und andere KI-gestützte Funktionen zu verwenden.

## Zugriffsanforderungen

+++ Erweitern, um die Zugriffsanforderungen für die in diesem Artikel beschriebene Funktionalität anzuzeigen.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Adobe Workfront-Paket</td> 
   <td> <p>Select oder höher </p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Adobe Workfront-Lizenz</td> 
   <td><p>Standard</p></td> 
  </tr> 
  <tr> 
   <td role="rowheader">Konfigurationen der Zugriffsebene</td> 
   <td><p>Sie müssen ein Workfront-Administrator sein.</p></td> 
  </tr> 
 </tbody> 
</table>

Weitere Informationen finden Sie unter [Zugriffsanforderungen](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md) in der Dokumentation zu Workfront.

+++

## Was Benutzende sehen, wenn die Vereinbarung nicht unterzeichnet ist

Wenn Ihre Organisation nicht über eine hinterlegte unterzeichnete Adobe GenAI-Vereinbarung verfügt, kann der KI-Assistent für Ihre Organisation nicht aktiviert werden.

Wenn ein Benutzer bzw. eine Benutzerin versucht, den KI-Assistenten zu verwenden, obwohl die Adobe GenAI-Vereinbarung nicht unterzeichnet wurde, wird eine Meldung angezeigt:

* Benutzende: Benutzende werden darüber informiert, dass der KI-Assistent für ihre Organisation nicht aktiviert wurde und sie sich an ihren bzw. ihre Workfront-Admin wenden können, um ihn für ihre Organisation anzufordern.
* Admins: Admins werden darüber informiert, dass keine unterzeichnete Adobe GenAI-Vereinbarung vorliegt, und können verlangen, dass eine Kopie der Vereinbarung zur Unterzeichnung gesendet wird.

## Adobe Gen AI-Vereinbarung anfordern

1. Klicken Sie als Workfront-Admin auf das Symbol „KI-Assistent“ (![Symbol „KI-Assistent“](/help/quicksilver/workfront-basics/ai-assistant/assets/ai-assistant-icon.png)).
1. Beginnen Sie mit der Eingabe im Panel des KI-Assistenten.
1. Wenn die Meldung zur Adobe GenAI-Vereinbarung angezeigt wird, klicken Sie auf **Vereinbarung prüfen**.
1. Geben Sie den Namen und die E-Mail-Adresse der Person in Ihrer Organisation ein, die die Adobe GenAI-Vereinbarung unterzeichnen wird.

   Die Vereinbarung wird dieser Person zur Unterzeichnung übermittelt. Nachdem die Vereinbarung unterzeichnet und zurückgegeben wurde, wird sie von Adobe überprüft. Danach wird der KI-Assistent für Ihre Organisation aktiviert.

   >[!NOTE]
   >
   >* Warten Sie nach der Unterzeichnung und Rückgabe der Vereinbarung 1–3 Werktage, damit Adobe den KI-Assistenten überprüfen und aktivieren kann.
   >* Wenn nach der Aktivierung keine KI-Assistentenoptionen in der Instanz Ihres Unternehmens verfügbar sind, wenden Sie sich an den Kunden-Support von Workfront.
