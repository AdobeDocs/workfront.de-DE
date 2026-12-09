---
user-type: administrator
product-area: system-administration
navigation-topic: configure-system-defaults
title: Scorecard erstellen
description: Eine Scorecard misst, wie gut ein Projekt den zuvor festgelegten Kriterien eines Portfolios entspricht. Eine Scorecard spiegelt oft die Mission, die Werte und die strategischen Ziele eines Unternehmens wider.Portfolio-Manager definieren in der Regel die Scorecard-Fragen und -Antworten, um sicherzustellen, dass sie bei der Priorisierung und Auswahl des Projekts aussagekräftig und wertvoll sind. Ein [!DNL Adobe Workfront]-Administrator erstellt die Scorecards auf der Grundlage der Empfehlungen von Portfolio-Managern.
author: Alina
feature: System Setup and Administration
role: Admin
exl-id: 89c9b450-72a6-4b72-98d1-22956696543a
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/Moddac2gKcXbmssSrzrMMcxuj-7al8Md76Vkjw-CSoY'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: d5896d07-2812-5418-8b18-8957a0d7f0fb
    internal-label: System Setup and Administration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 0019ae4d6ee6cb5679c78285bd905e5007d6fa45
workflow-type: tm+mt
source-wordcount: '868'
ht-degree: 4%
---
# Erstellen von Scorecards

<!--Audited: 11/2025-->

<!--DON'T DELETE, DRAFT OR HIDE THIS ARTICLE. IT IS LINKED TO THE PRODUCT, THROUGH THE CONTEXT SENSITIVE HELP LINKS.-->


<span class="preview">Die hervorgehobenen Informationen auf dieser Seite beziehen sich auf Funktionen, die noch nicht allgemein verfügbar sind. Sie ist nur in der Vorschau -Umgebung für alle Kunden verfügbar. Nach der Veröffentlichung in der Vorschau sind dieselben Funktionen auch monatlich in der Produktionsumgebung für Kunden verfügbar, die schnelle Versionen aktiviert haben. </span>

<span class="preview">Informationen zu Schnellversionen finden Sie unter [Aktivieren oder Deaktivieren von Schnellversionen für Ihre Organisation](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>



Eine Scorecard misst, wie gut ein Projekt den zuvor festgelegten Kriterien eines Portfolios entspricht. Eine Scorecard spiegelt oft die Mission, die Werte und die strategischen Ziele eines Unternehmens wider.

Als Portfolio-Manager können Sie die Scorecard-Fragen und -Antworten definieren, um sicherzustellen, dass sie bei der Priorisierung und Auswahl des Projekts aussagekräftig und wertvoll sind.

Als [!DNL Adobe Workfront]-Administrator können Sie Scorecards auf der Grundlage der Empfehlungen von Portfolio-Managern erstellen.

Die für eine Scorecard ausgewählten Fragen und Antworten müssen quantifizierbar sein, damit ein Alignment-Wert zum Vergleich verschiedener Projekte bereitgestellt werden kann.

Sie können eine Scorecard wie folgt erstellen:

* Neu
* Durch Kopieren einer vorhandenen

## Zugriffsanforderungen

+++ Erweitern, um die Zugriffsanforderungen für die in diesem Artikel beschriebene Funktionalität anzuzeigen.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Workfront-Paket</td> 
   <td><p>Workfront oder Workflow-Prime oder höher</p></td> 
  </tr> 
  <tr> 
   <td role="rowheader">Adobe Workfront-Lizenz</td> 
   <td><p>Standard</p> <p>Abo</p></td> 
  </tr> 
  <tr> 
   <td role="rowheader">Konfigurationen der Zugriffsebene</td> 
   <td>Sie müssen ein Workfront-Administrator sein. </td> 
  </tr> 
 </tbody> 
</table>

Weitere Informationen finden Sie unter [Zugriffsanforderungen](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md) in der Dokumentation zu Workfront.

+++

## Scorecard komplett neu erstellen

{{step-1-to-setup}}

1. Klicken Sie auf **[!UICONTROL Scorecards]** und dann auf **[!UICONTROL Neue Scorecard]**.

   Das Feld **Neue Scorecard** wird geöffnet.

   ![Neues Scorecard-Feld](assets/new-scorecard-350x173.png)

1. Geben Sie einen **[!UICONTROL Scorecard-Namen]** und eine **[!UICONTROL Beschreibung]** an.

   Der Name wird angezeigt, wenn Sie die Scorecard mit dem Projekt verknüpfen. Die Beschreibung wird neben dem Scorecard-Namen in der Scorecard-Liste angezeigt.

1. Klicken Sie auf das Dropdown-Menü **[!UICONTROL Frage hinzufügen]**, um den Abschnitt [!UICONTROL Scorecard-Frage] zu öffnen, und geben Sie dann die folgenden Informationen für Ihre Frage an:

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader">[!UICONTROL -Frage]</td> 
      <td>Geben Sie die Frage ein, die Sie in die Scorecard aufnehmen möchten.</td> 
     </tr> 
     <tr> 
      <td role="rowheader">[!UICONTROL Points]</td> 
      <td>Geben Sie die maximal möglichen Punkte für diese Frage ein.</td> 
     </tr> 
     <tr> 
      <td role="rowheader">[!UICONTROL Negative Punkte]</td> 
      <td>Select : Diese Option gibt an, dass [!DNL Workfront] von der Gesamtzahl der möglichen Punkte subtrahieren soll. Negative Scores können nicht zu den maximal möglichen Punkten einer Scorecard hinzugefügt werden.</td> 
     </tr> 
     <tr> 
      <td role="rowheader">[!UICONTROL Anzeigetyp]</td> 
      <td>Select <strong>[!UICONTROL Value(0-100)]</strong>, wenn Sie ein numerisches Feld in der Scorecard anzeigen möchten, in dem Benutzerinnen und Benutzer einen beliebigen Wert zwischen 0-100 angeben können.<p>Oder wählen Sie <strong>[!UICONTROL Dropdown]</strong> oder <strong>[!UICONTROL Optionsschaltflächen]</strong> aus, um eine Antwort zu erstellen, die Benutzer mithilfe dieses Steuerelements angeben können. Klicken Sie auf <strong>[!UICONTROL Antwort hinzufügen]</strong> und geben Sie dann <strong>[!UICONTROL Wert]</strong> in Prozentpunkten für diese Antwort ein, falls sie erfüllt ist. Wenn Sie 100 % auswählen, wird die Anzahl der für diese Frage zugewiesenen Punkte vollständig erreicht. Wenn Sie angeben möchten, dass diese Antwort nur einen Teil der gesamten Punktzahl für diese Frage enthält, wählen Sie einen niedrigeren Prozentwert aus. Wenn Ihre Frage beispielsweise mit 10 Punkten bewertet wird und Sie möchten, dass diese Antwort 5 dieser Punkte enthält, wählen Sie 50 % für Ihren Wert.</p>
      <p>Select <strong>[!UICONTROL Standard]</strong>, wenn Sie angeben möchten, dass diese Antwort die Standardantwort ist.</strong></p>
     </tr> 
    </tbody> 
   </table>

1. Klicken Sie auf **[!UICONTROL Frage hinzufügen]**, um Ihrer Scorecard weitere Fragen und Antworten hinzuzufügen, indem Sie die gleichen Schritte ausführen.

   >[!NOTE]
   >
   >Sie können die Fragen in Ihrer Scorecard neu anordnen, indem Sie sie per Drag-and-Drop in die richtige Reihenfolge ziehen.

1. Klicken Sie auf **[!UICONTROL Speichern]**.

   Dadurch wird die Scorecard erstellt und Projektmanager können sie jetzt an ihren Projekt-Business-Case anhängen.


1. <span class="preview">(Optional) Um eine Scorecard zu bearbeiten, wählen Sie sie in der Liste der Scorecards aus und klicken Sie dann unten auf **Bearbeiten** ![Scorecard bearbeiten](assets/edit-scorecard-icon.png). </span>

1. <span class="preview">(Optional) Um eine Scorecard zu löschen, wählen Sie sie in der Liste der Scorecards aus und klicken Sie dann unten auf **Löschen** ![Scorecard löschen](assets/delete-scorecard-icon.png). </span>

## Kopieren einer vorhandenen Scorecard

Sie können eine Scorecard durch Kopieren und Bearbeiten einer vorhandenen Scorecard erstellen.

{{step-1-to-setup}}

1. Klicken Sie im linken Bedienfeld auf **[!UICONTROL Scorecards]**.
1. Select eine Scorecard in der Liste, und klicken Sie dann oben in der Scorecard-Liste auf <span class="preview"> **Kopieren** oder unten in der Liste auf **Scorecard-Symbol** ![Kopieren](assets/copy-scorecard-icon.png).</span>

   Das Scorecard-Feld **Kopieren** wird geöffnet.

   ![Scorecard-Feld kopieren](assets/copy-scorecard-box.png)

   >[!TIP]
   >
   >Der Name der Scorecard wird im Titel des Felds angezeigt.

1. Geben Sie die folgenden Informationen an:

   * **Scorecard**: Aktualisieren Sie den Namen der Scorecard.  Standardmäßig wird der Name automatisch im folgenden Format aktualisiert:

     `Original scorecard name (Copy)`
   * **Beschreibung**: Geben Sie zusätzliche Informationen über die Scorecard ein.
1. Klicken Sie auf **Speichern**.

   Dadurch wird eine neue Scorecard mit denselben Informationen wie bei der ursprünglichen Scorecard erstellt. Projektmanager können ihn jetzt ihrem Projekt-Business-Case zuordnen.
1. (Optional) Klicken Sie auf **Exportieren** und wählen Sie dann **CSV** oder **XLSX**, um eine Liste von Scorecards in eine kommagetrennte oder Excel-Datei zu exportieren.

## Scorecard auf ein Projekt anwenden

Ein Benutzer mit [!UICONTROL Verwaltungsberechtigungen] für ein Projekt kann eine Scorecard auf ein Projekt anwenden, nachdem die Scorecard vom [!DNL Workfront]-Administrator erstellt wurde.

Eine Scorecard wird einem Projekt beim Erstellen eines Business Case für das Projekt hinzugefügt. Weitere Informationen zum Hinzufügen einer Scorecard zu einem Projekt finden Sie unter [Anwenden einer Scorecard auf ein Projekt und Generieren eines Ausrichtungswerts](../../../manage-work/projects/define-a-business-case/apply-scorecard-to-project-to-generate-alignment-score.md).

Weitere Informationen zu Projektberechtigungen finden Sie unter [Freigeben eines Projekts in [!DNL Adobe Workfront]](../../../workfront-basics/grant-and-request-access-to-objects/share-a-project.md).


