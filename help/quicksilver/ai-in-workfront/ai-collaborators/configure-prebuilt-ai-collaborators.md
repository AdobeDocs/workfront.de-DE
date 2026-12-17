---
user-type: administrator
product-area: system-administration;setup
title: Konfigurieren von vordefinierten KI-Mitwirkenden
description: Als Adobe Workfront-Administrator können Sie vorgefertigte KI-Mitwirkende aus Adobe, wie z. B. den Anforderungs-Reviewer, als Arbeitsagenten konfigurieren, die Benutzende Aufgaben und Problemen zuweisen können.
author: Becky
feature: System Setup and Administration
role: Admin
source-git-commit: cff3c02a978a15bb3f9e9ec2f2b70ac847fd7a34
workflow-type: tm+mt
source-wordcount: '756'
ht-degree: 4%
---
# Konfigurieren von vordefinierten KI-Mitwirkenden

<div class="preview">Die hervorgehobenen Informationen auf dieser Seite beziehen sich auf Funktionen, die noch nicht allgemein verfügbar sind. Sie ist nur in der Vorschau -Umgebung für alle Kunden verfügbar.</div>

## Überblick

Vordefinierte KI-Mitwirkende sind vorgefertigte Arbeitsagenten von Adobe, die für eine bestimmte Aufgabe eingerichtet sind, z. B. zum Überprüfen von Anfragen auf fehlende Informationen. Sie sind als native Adobe-Arbeitsagenten verfügbar, sodass Sie keinen Agenten in einer externen Plattform konfigurieren oder Anmeldeinformationen für externe Plattformen angeben müssen.

Wenn Sie einen Arbeitsagenten konfigurieren, wählen Sie einen vordefinierten Mitarbeiter als Quelle des Agenten aus. Anschließend können Sie den Arbeitsagenten benennen, seine Zugriffsebene festlegen und die Aktionen auswählen, die er ausführen kann. Benutzer weisen den konfigurierten Arbeitsagenten Aufgaben oder Problemen auf dieselbe Weise zu wie andere Arbeitsagenten. Benutzer müssen nicht wissen, dass es sich bei dem Agenten um einen vorgefertigten Mitarbeiter handelt.

Weitere Informationen zu Arbeitsagenten und den anderen KI-Mitwirkungstypen finden Sie unter [Konfigurieren von KI-Mitwirkenden](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md).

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
   <td>[!UICONTROL Systemadministrator] oder Gruppenadministrator</td> 
  </tr> 
  </tbody> 
</table>

Weitere Informationen finden Sie unter [Zugriffsanforderungen](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md) in der Dokumentation zu Workfront.

+++

<!--
becky check me: Updated the steps below for the new Add Collaborator page. Confirm that the Adobe Native cards and the Ready to use toggles are how an administrator turns on a prebuilt collaborator, and confirm the Ready to use list.
-->

## Voraussetzungen

Für Ihr Unternehmen muss Adobe CX Coworker aktiviert sein. Weitere Informationen finden Sie unter [Übersicht über CX Enterprise Coworker in Workfront](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md).

## Konfigurieren eines vordefinierten KI-Mitwirkenden

### In der Produktionsumgebung

Sie konfigurieren einen vordefinierten KI-Mitwirkenden, wenn Sie einen Arbeitsagenten konfigurieren. Wählen Sie im Bereich **Herkunft des Agenten auswählen** die Option **Native Adobe** und wählen Sie dann den vorgefertigten Mitarbeiter, den Sie verwenden möchten, aus der folgenden Liste aus.

Die vollständigen Schritte finden Sie unter [Konfigurieren eines Arbeitsagenten in der Produktionsumgebung](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-work-agent-in-workfront).

### In der Vorschau-Umgebung

<div class="preview">

Sie können einen vordefinierten KI-Mitwirkenden über die Seite **Mitwirkenden hinzufügen** aktivieren. Klicken Sie unter **Native Adobe-Mitwirkende** auf den Mitwirkenden, den Sie konfigurieren möchten, z. B. **Validierungsverantwortliche anfordern** oder **CX Enterprise Coworker**. Einige vorgefertigte Mitwirkende sind unter **Einsatzbereit** aufgeführt, wo Sie sie mit einem Umschalter aktivieren können.

Die Schritte für die Bereiche Details und Trigger finden Sie unter [Konfigurieren eines Mitarbeiters in der Vorschau-Umgebung](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-collaborator-in-the-preview-environment).

</div>

Nachdem der Mitarbeiter konfiguriert wurde, können Benutzer ihn Aufgaben oder Problemen zuweisen. Weitere Informationen finden Sie unter [Verwenden von Arbeitsagenten](/help/quicksilver/manage-work/tasks/assign-tasks/use-task-collaborators.md).

## Verfügbare vordefinierte KI-Mitwirkende

### CX Enterprise Coworker {#cx-enterprise-coworker}

Verwendet Adobe CX Enterprise Coworker, um Arbeitsaufträge zu erfüllen.

Weitere Informationen finden Sie unter [Übersicht über CX Enterprise Coworker in Workfront](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md).

### Reviewer anfordern {#request-reviewer}

Der Anforderungs-Reviewer prüft die Details, benutzerdefinierten Formulare und Anlagen von Anforderungen auf fehlende oder inkonsistente Informationen. Es veröffentlicht Feedback oder nimmt Änderungen mit Genehmigung des Benutzers vor.

Weitere Informationen finden Sie unter [Validierungsverantwortliche anfordern](/help/quicksilver/ai-in-workfront/ai-collaborators/request-reviewer.md).

>[!NOTE]
>
>Sie können den Anforderungs-Reviewer einer Routingregel zuweisen, wenn die Regel erstellt wird, sie aber später nicht mehr zuweisen.

<!--
becky check me: Added the next section for the Ready to use collaborators, which are in Preview. Please check:
1. The four collaborators and their descriptions. The descriptions come from the Add Collaborator page cards, combined with earlier source descriptions.
2. The Requirement lines. They came from earlier sources (Context Carrier, Production Specialist, Version Comparer, Metadata Manager). Confirm they are still accurate.
3. The Context Summarizer was called Context Carrier and Campaign Summarizer in earlier sources. Confirm that they are the same collaborator.
4. The steps for turning on and using each collaborator are not documented yet (the previous "Steps to be added" placeholders were removed from the visible text). The only information is that you turn each one on with a toggle on the Add Collaborator page.
5. Whether more Ready to use collaborators display below the screenshot, such as the Resource PTO Detector (still commented out below).
-->

## Einsatzbereite KI-Mitarbeiter

<div class="preview">

Die folgenden KI-Mitwirkenden sind einsatzbereit. Aktivieren Sie auf der Seite **Mitarbeiter hinzufügen** im Bereich **Einsatzbereit** den Umschalter für den Mitarbeiter, den Sie verwenden möchten.

### Kontextzusammenfassung {#context-summarizer}

Der Kontextzusammenfasser fasst Änderungen an einem Workfront-Planungsdatensatz zusammen und sendet die Zusammenfassung an die verbundenen Projekte dieses Datensatzes. Es fließen kurze Informationen nach unten, sodass der Kontext nicht verstreut wird. Dadurch können Datensatzmanager und Projektmanager das Projektteam auf dem neuesten Stand halten, ohne Berichte zu erstellen.

Anforderungen: Ein Workfront-Projekt und ein Workfront Planning-Projekt müssen mit einem Planning-Datensatz verbunden sein. Die Ausführung des Kontextzusammenfassers muss ausgelöst werden.

Weitere Informationen finden Sie unter [Kontextzusammenfassung](/help/quicksilver/ai-in-workfront/ai-collaborators/context-summarizer.md).

### Produktionsspezialist bzw. -spezialistin {#production-specialist}

Der Produktionsspezialist erstellt Bilder in jeder gewünschten Größe, sodass Designer die Größe nicht manuell ändern müssen. Die Größe der hochgeladenen Bilder wird den Spezifikationen in der Beschreibung der Aufgabe angepasst.

Anforderung: Benutzer müssen den Produktionsspezialisten einer Aufgabe oder einem Problem zuweisen.

Weitere Informationen finden Sie unter [Produktionsspezialist](/help/quicksilver/ai-in-workfront/ai-collaborators/production-specialist.md).

### Versionsvergleich {#version-comparer}

Der Versionsvergleich vergleicht zwei Versionen eines Dokuments, damit Projektteams Inhalte schneller verschieben können, anstatt Unterschiede von Hand zu erkennen. Er vergleicht die neueste Dokumentversion mit der vorherigen Version und kommentiert sie mit einer Zusammenfassung der Änderungen.

Anforderung: Das Dokument muss mehr als eine Version aufweisen.

Weitere Informationen finden Sie unter [Versionsvergleich](/help/quicksilver/ai-in-workfront/ai-collaborators/version-comparer.md).

### Metadaten-Manager {#metadata-manager}

Der Metadaten-Manager hilft Marketing-Teams beim Suchen, Markieren und Beschriften von Dokumenten während der Arbeit und nicht erst später im Prozess. Er schlägt durchsuchbare Bildmetadaten vor und wendet sie dann nach der Benutzergenehmigung an.

Anforderung: Der Metadaten-Manager ist verfügbar, wenn Sie ein Dokument hochladen. Benutzende müssen Trigger von der Symbolleiste aus erzeugen.

Weitere Informationen finden Sie unter [Metadaten-Manager](/help/quicksilver/ai-in-workfront/ai-collaborators/metadata-manager.md).

</div>

<!--
### Resource PTO Detector {#resource-pto-detector}

The Resource PTO Detector helps project teams make sure delivery isn't affected by time off, by identifying tasks assigned to people who are out of office.

Requirements: Tasks must be assigned, and PTO must be logged in Workfront.

Steps to be added.
-->
