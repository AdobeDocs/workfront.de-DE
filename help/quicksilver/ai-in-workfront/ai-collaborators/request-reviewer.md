---
user-type: administrator
product-area: system-administration;setup
title: Reviewer anfordern
description: Erfahren Sie, wie der Anforderungs-Reviewer, ein vordefinierter KI-Mitwirkender, Anfragen auf fehlende, unklare oder inkonsistente Informationen prüft.
author: Becky
feature: System Setup and Administration
role: Admin
source-git-commit: 4122da6486db9acb0d3cddb9b6bd39cbc6fd8198
workflow-type: tm+mt
source-wordcount: '529'
ht-degree: 5%
---
# Reviewer anfordern

<div class="preview">Die Informationen auf dieser Seite beziehen sich auf Funktionen, die noch nicht allgemein verfügbar sind. Sie ist nur in der Vorschau -Umgebung für alle Kunden verfügbar.</div>

Der Anfrage-Reviewer ist ein vordefinierter KI-Mitarbeiter, der Details, benutzerdefinierte Formulare und Anhänge von Anfragen auf fehlende, unklare oder inkonsistente Informationen prüft. Es veröffentlicht Feedback oder nimmt Änderungen mit Genehmigung des Benutzers vor.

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
   <td><p>Sie müssen ein [!UICONTROL Systemadministrator] oder Gruppenadministrator sein, um den Anforderungsprüfer zu konfigurieren.</p><p>Für die Verwendung des Anforderungs-Reviewers ist keine bestimmte Zugriffsebene erforderlich.</p></td> 
  </tr> 
  </tbody> 
</table>

Weitere Informationen finden Sie unter [Zugriffsanforderungen](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md) in der Dokumentation zu Workfront.

+++

## Voraussetzungen

* Für Ihr Unternehmen muss Adobe CX Coworker aktiviert sein. Weitere Informationen finden Sie unter [Übersicht über CX Enterprise Coworker in Workfront](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md).
* Sie müssen über ausreichende CX Enterprise Coworker-Credits verfügen, um die vom Anforderungs-Reviewer verwendeten Vorgänge auszuführen.

## Konfigurieren des Anforderungs-Reviewers

{{step-1-to-setup}}

1. Klicken Sie in der linken Navigation auf **KI-Mitwirkende**.
1. Klicken Sie oben rechts auf dem Bildschirm auf **Neuer Mitarbeiter**.
1. Klicken Sie auf der Seite **Mitarbeiter hinzufügen** unter **Native Adobe-Mitwirkende** auf **Prüfer anfordern**.
1. Geben Sie im Feld **Name des KI-Mitarbeiters** einen Namen für den Mitarbeiter ein. Dies ist der Name, der in der Liste der verfügbaren Bevollmächtigten für eine Aufgabe angezeigt wird.
1. Geben Sie im Feld **KI-Mitwirkende-Beschreibung** eine Beschreibung des Zwecks oder der Aktionen des Mitwirkenden ein.
1. Wählen Sie im Feld **Zugriffsebene** eine Zugriffsebene für diesen Mitarbeiter aus. Diese Zugriffsebene steuert, was der Mitarbeiter tun kann, auf dieselbe Weise wie eine Zugriffsebene steuert, was ein Benutzer tun kann.
1. (Optional) Wählen Sie im Feld **Gruppen** die Gruppen aus, mit denen der Mitarbeiter verknüpft werden soll.

   >[!NOTE]
   >
   >Wenn Sie Gruppenadministrator sind, werden in diesem Feld nur Gruppen angezeigt, für die Sie Administrator sind. Gruppenadministratoren müssen mindestens eine Gruppe auswählen.

1. Überprüfen Sie im Bereich **Trigger**, wann der Mitarbeiter mit den Aufgaben oder Problemen beginnt, denen er zugewiesen ist. Standardmäßig startet der Mitarbeiter, wenn er zugewiesen wurde und die Arbeit startbereit ist. Um dies zu ändern, klicken Sie auf das Symbol **Bearbeiten** und wählen Sie einen Trigger aus. Weitere Informationen erhalten Sie, indem Sie auf **Funktionsweise dieser Trigger** klicken.
1. Klicken Sie auf **Speichern**.

   >[!NOTE]
   >
   >Sie müssen keine externen Plattform-Anmeldeinformationen für den Anforderungs-Reviewer angeben. Nach dem Einschalten dauert die Bereitstellung etwa 30 Sekunden. Ein Spinner wird angezeigt, bis der Mitarbeiter bereit ist.

Weitere Informationen zur Seite „Mitarbeiter hinzufügen“ und zu den anderen Typen von Partnern finden Sie unter [Konfigurieren eines Mitarbeiters in der Vorschau-Umgebung](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-collaborator-in-the-preview-environment).

## Anforderungs-Reviewer verwenden

So lassen Sie den Anforderungs-Reviewer eine Anforderung überprüfen:

1. Navigieren Sie zu der Anfrage, die Sie überprüfen möchten.
1. Weisen Sie der Anfrage den Reviewer zu. Informationen zum Zuweisen eines Mitarbeiters finden Sie unter [Verwenden von Arbeitsagenten](/help/quicksilver/manage-work/tasks/assign-tasks/use-task-collaborators.md).

   Die Überprüfenden von Anfragen veröffentlichen ihre Ergebnisse im Bereich **Aktualisierungen** der Anfrage. Die Ergebnisliste enthält Informationen, die fehlen oder nicht übereinstimmen.
1. (Optional) Beantworten Sie die Nachricht des Reviewers der Anfrage im Bereich **Aktualisierungen**.

   Der Anforderungs-Reviewer aktualisiert die Anforderung entsprechend Ihrer Antwort.
