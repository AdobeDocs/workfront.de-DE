---
user-type: administrator
product-area: system-administration;setup
title: Produktionsspezialist bzw. -spezialistin
description: Erfahren Sie, wie der Produktionsspezialist, ein vordefinierter KI-Mitwirkender, die Größe hochgeladener Bilder in den Spezifikationen in der Beschreibung der Aufgabe ändert.
author: Becky
feature: System Setup and Administration
role: Admin
source-git-commit: cff3c02a978a15bb3f9e9ec2f2b70ac847fd7a34
workflow-type: tm+mt
source-wordcount: '461'
ht-degree: 7%
---
# Produktionsspezialist bzw. -spezialistin

<div class="preview">Die Informationen auf dieser Seite beziehen sich auf Funktionen, die noch nicht allgemein verfügbar sind. Sie ist nur in der Vorschau -Umgebung für alle Kunden verfügbar.</div>

Der Produktionsspezialist ist ein vorgefertigter KI-Mitarbeiter, der Bilder in jeder benötigten Größe erstellt, sodass Designer ihre Größe nicht manuell ändern müssen. Die Größe der hochgeladenen Bilder wird den Spezifikationen in der Beschreibung der Aufgabe angepasst.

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
   <td><p>Sie müssen ein [!UICONTROL Systemadministrator] oder Gruppenadministrator sein, um den Produktionsspezialisten zu konfigurieren.</p><p>Für die Verwendung des Produktionsspezialisten ist keine spezielle Zugriffsebene erforderlich.</p></td> 
  </tr> 
  </tbody> 
</table>

Weitere Informationen finden Sie unter [Zugriffsanforderungen](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md) in der Dokumentation zu Workfront.

+++

## Voraussetzungen

<!--
becky check me: Added the Firefly entitlement and credits and Coworker prerequisites from the Slack thread in #ai-collaborators (Dec 11). Confirm the wording of "Firefly entitlement and credits", which is not used elsewhere in the docs.
-->

* Der Produktionsspezialist muss von einem Workfront-Administrator aktiviert werden, bevor er verwendet werden kann.
* Ihr Unternehmen muss die neue Dokumentenerfahrung verwenden. Weitere Informationen finden Sie unter [Übersicht über den Adobe-Cloud-Speicher](/help/quicksilver/review-and-approve-work/esm-overview.md).
* Ihr Unternehmen muss über eine Berechtigung für Adobe Firefly und Adobe Firefly-Credits verfügen.
* Für Ihr Unternehmen muss Adobe CX Coworker aktiviert sein. Weitere Informationen finden Sie unter [Übersicht über CX Enterprise Coworker in Workfront](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md).
* Sie müssen über ausreichende CX Enterprise Coworker-Credits verfügen, um die vom Produktionsspezialisten verwendeten Vorgänge ausführen zu können.

## Konfigurieren des Produktionsspezialisten

So aktivieren Sie den Produktionsspezialisten:

{{step-1-to-setup}}

1. Klicken Sie in der linken Navigation auf **KI-Mitwirkende**.
1. Klicken Sie oben rechts auf dem Bildschirm auf **Neuer Mitarbeiter**.
1. Aktivieren Sie auf der Seite **Mitarbeiter hinzufügen** im Bereich **Einsatzbereit** den Umschalter **Produktionsspezialist**.

Weitere Informationen zur Seite „Mitarbeiter hinzufügen“ finden Sie unter [Konfigurieren eines Mitarbeiters in der Vorschau-Umgebung](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-collaborator-in-the-preview-environment).

## Verwenden des Produktionsspezialisten

So erstellen Produktionsspezialisten skalierte Versionen eines oder mehrerer Bilder:

1. Aufgabe erstellen.
1. Geben Sie im Feld **Beschreibung** der Aufgabe die Abmessungen für jedes Bild und alle anderen Details ein, die der Produktionsspezialist benötigt.
1. Hängen Sie im Bereich **Dokumente** der Aufgabe das Bild oder die Bilder an, deren Größe Sie ändern möchten.
1. Führen Sie einen der folgenden Schritte aus:

   * Weisen Sie den Produktionsspezialisten der Aufgabe zu. Informationen zum Zuweisen eines Mitarbeiters zu einer Aufgabe finden Sie unter [Verwenden von Arbeitsagenten](/help/quicksilver/manage-work/tasks/assign-tasks/use-task-collaborators.md).
   * Geben Sie im Bereich **Aktualisierungen** der Aufgabe **@** ein, wählen Sie den Produktionsspezialisten aus und senden Sie dann die Aktualisierung.

   Der Produktionsspezialist benötigt 3-5 Minuten für die Ausführung und veröffentlicht seinen Status im Bereich Updates .

1. (Bedingt) Wenn der Produktionsspezialist weitere Informationen benötigt, veröffentlicht er sie im Bereich Updates . Antworten Sie auf den Beitrag mit den angeforderten Informationen.

   Die Produktionsspezialisten listen die geplanten Änderungen an den Bildern im Bereich Updates auf.

   Der Produktionsspezialist erstellt dann skalierte Versionen des angehängten Bildes in den in der Aufgabe aufgeführten Größen.
