---
user-type: administrator
product-area: system-administration
navigation-topic: configure-system-defaults
title: Risikotypen bearbeiten und erstellen
description: Sie können einem Projekt in der Planungsphase Risiken hinzufügen, um potenzielle Hindernisse vor der Genehmigung von Arbeiten zu identifizieren. Risiken sind mögliche Ereignisse, die den termingerechten oder budgetären Abschluss des Projekts verhindern könnten.
author: Lisa
feature: System Setup and Administration
role: Admin
exl-id: f929806f-9087-4b64-be4b-70bbceaaeab0
TQID: 'https://experienceleague.adobe.com/KwUrEyHt6dqTcmP3JrTObsfvkcjP9q7O6-msiBuZVP4'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: e14a7f57-c82c-4874-a495-5d036cbbdc3d
    internal-label: Resource management
  - id: d5896d07-2812-5418-8b18-8957a0d7f0fb
    internal-label: System Setup and Administration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 0019ae4d6ee6cb5679c78285bd905e5007d6fa45
workflow-type: tm+mt
source-wordcount: '558'
ht-degree: 7%
---
# Risikotypen bearbeiten und erstellen

<!--Audited: 03/2025-->

<!--DON'T DELETE, DRAFT OR HIDE THIS ARTICLE. IT IS LINKED TO THE PRODUCT, THROUGH THE CONTEXT SENSITIVE HELP LINKS.-->

<!--remove preview and production references-->

<!--
<span class="preview">The information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>
-->

Adobe Workfront verfügt über eine Reihe von Standardrisikotypen, die Sie Projekten in der Planungsphase zuordnen können, um potenzielle Hindernisse zu identifizieren, bevor Sie Arbeiten genehmigen.

Risiken sind mögliche Ereignisse, die den termingerechten oder budgetären Abschluss des Projekts verhindern könnten.

Zusätzlich zu den standardmäßigen Risikotypen können Sie einen neuen Risikotyp hinzufügen, um die Anforderungen in Ihrem Unternehmen widerzuspiegeln.

Sie können Risikotypen mit Projektrisiken verknüpfen, um festzustellen, auf welche Art von Risiko ein Projekt stoßen könnte.

## Zugriffsanforderungen

+++ Erweitern, um die Zugriffsanforderungen für die in diesem Artikel beschriebene Funktionalität anzuzeigen.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>[!DNL Adobe Workfront] Packstück</td> 
   <td><p>Beliebig</p></td> 
  </tr> 
  <tr> 
   <td>[!DNL Adobe Workfront] Lizenz</td> 
   <td><p>[!UICONTROL Standard]</p>
       <p>[!UICONTROL Plan]</p></td>
  </tr> 
  <tr> 
   <td>Konfigurationen der Zugriffsebene</td> 
   <td>[!UICONTROL Systemadministrator]</td> 
  </tr> 
 </tbody> 
</table>

Weitere Informationen finden Sie unter [Zugriffsanforderungen](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md) in der Dokumentation zu Workfront.

+++

## Risikotypen

Risikotypen sind Kennzeichnungen, die Sie Ihren Risiken zuordnen können, um sie zu Berichtszwecken zu kategorisieren.

Als [!DNL Workfront]-Administrator können Sie [!UICONTROL Risikotypen] im Bereich [!UICONTROL **Setup**] erstellen.

Nach der Einrichtung der Risikotypen sind sie für Ihr System universell.

Alle Projekteigentümer können für ihre Projekte dieselben Risikotypen verwenden.

## Risikotypen bearbeiten und erstellen

Einige Risikotypen befinden sich standardmäßig bereits in [!DNL Workfront].


Sie können Folgendes tun, um die Anzahl der Risikotypen in Ihrer Workfront-Instanz zu erhöhen:

* [Bestehende Risikotypen bearbeiten](#edit-existing-risk-types)
* [Risikotypen erstellen](#create-risk-types)

### Bestehende Risikotypen bearbeiten {#edit-existing-risk-types}

{{step-1-to-setup}}

1. Klicken Sie auf **[!UICONTROL Risikotypen]**.
1. Select Der Risikotyp, den Sie bearbeiten möchten.
1. Klicken Sie auf das Symbol **[!UICONTROL Bearbeiten]** in der blauen Leiste unten in der Liste.

   Das Feld [!UICONTROL **Risikotyp bearbeiten**] wird geöffnet.

   ![Risikotyp-Feld bearbeiten](assets/edit-risk-type-box.png)

   >[!TIP]
   >
   >Sie können Risikotypinformationen inline bearbeiten, wenn Sie auf den Namen oder die Beschreibung eines Risikotyps in einer Liste von Risikotypen doppelklicken.

1. (Optional) Ändern Sie den Namen und die Beschreibung des Risikotyps.

   Für die Felder **[!UICONTROL Name]** und **[!UICONTROL Beschreibung]** besteht eine Zeichenbeschränkung von 50 Zeichen.

1. Klicken Sie auf **[!UICONTROL Änderungen speichern].**

1. (Optional) Um einen Risikotyp zu löschen, wählen Sie ihn in der Liste aus und klicken Sie dann auf das Symbol [!UICONTROL **Löschen**] und anschließend auf [!UICONTROL **Ja, Löschen**]. Der Risikotyp wurde gelöscht und kann nicht wiederhergestellt werden.

1. (Optional) Um eine Liste der Risikotypen zu exportieren, klicken Sie auf [!UICONTROL **Exportieren**]. Sie können in die folgenden Dateitypen exportieren:

* Excel (xlsx)
* CSV

  <!--
      * PDF
      * Excel
      * Tab Delimited
    -->


  <!--
    PM confirmed that these lists should be the same: https://workfront.slack.com/archives/C05DPT67BD3/p1788465805975249?thread_ts=1788436678.273019&cid=C05DPT67BD3 
      <div class="preview">
      * In the Preview environment: 
        * CSV
        * XLSX 
      </div>
    -->

<!--
  >[!TIP]
  >
  >In the Production environment, you can first select a limited number of risk types, and then export them for a smaller list.
  ><span class="preview">This capability has been removed from the Preview environment.</span> 
-->

<!--
not sure if this should be logged as a bug because it's not working with the new Gtable list in Preview??
-->

### Risikotypen erstellen {#create-risk-types}

Zusätzlich zu den Standardtypen können Sie Risikotypen erstellen.

{{step-1-to-setup}}

1. Klicken Sie auf **[!UICONTROL Risikotypen]**.

1. Klicken Sie auf **[!UICONTROL Neuer Risikotyp]**, um das Feld [!UICONTROL **Neuer Risikotyp**] zu öffnen

   ODER

   Klicken Sie unten in der Risikotypliste auf [!UICONTROL **Neue Zeile**], um Risikotypen inline hinzuzufügen.

   ![Neues Risikotypfeld](assets/new-risk-type-box.png)

1. (Bedingt) Wenn Sie das Feld **Neuer Risikotyp** geöffnet haben, fügen Sie einen **[!UICONTROL Namen]** (erforderlich) und eine **[!UICONTROL Beschreibung]** (optional) für den Risikotyp hinzu.

   Für die Felder **[!UICONTROL Name]** und **[!UICONTROL Beschreibung]** besteht eine Zeichenbeschränkung von 50 Zeichen.

1. Klicken Sie auf **[!UICONTROL Risikotyp erstellen]**,

   Oder klicken Sie abschließend auf **[!UICONTROL Eingabe]**, wenn Sie die Inline-Bearbeitung zum Hinzufügen Ihres Risikotyps verwendet haben.

   >[!TIP]
   >
   >Informationen zum Bearbeiten eines benutzerdefinierten Risikotyps finden Sie im Abschnitt [[!UICONTROL Bearbeiten vorhandener] Risikotypen](#edit-existing-risk-types) in diesem Artikel.

## Risiken mit Risikotypen an Projekte anhängen

Sie können Risikotypen verwenden, um zu Ihren Projekten hinzugefügte Risiken zu kennzeichnen.

Weitere Informationen zum Hinzufügen von Risiken zu Projekten finden Sie unter [Erstellen und Bearbeiten von Risiken in Projekten](../../../manage-work/projects/define-a-business-case/create-edit-risks-on-projects.md).
