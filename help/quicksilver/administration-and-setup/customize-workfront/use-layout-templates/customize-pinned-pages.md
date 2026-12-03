---
title: Anpassen von fixierten Seiten mithilfe einer Layout-Vorlage
user-type: administrator
product-area: system-administration;templates;setup
navigation-topic: layout-templates
description: In einer Layout-Vorlage können Sie oben in Adobe Workfront die Seiten anheften, für die Benutzerinnen und Benutzer immer verfügbar sein sollen. Dabei kann es sich entweder um Seiten handeln, auf die über das Hauptmenü oder über Dashboards zugegriffen wird.
author: Lisa
feature: System Setup and Administration
role: Admin
exl-id: 55cc75c5-8b8c-48e7-b114-b41fe3d545d8
TQID: 'https://experienceleague.adobe.com/B-e1dKHbwsebC--FculRfneM-uqojz6REb1Fo6O486I'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: d5896d07-2812-5418-8b18-8957a0d7f0fb
    internal-label: System Setup and Administration
subfeature_v2:
  - id: ce22a157-dd2c-405f-b740-c2f204bb4c1a
    internal-label: Timesheets
  - id: d3382524-5489-431b-bde9-271ab257bc37
    internal-label: Workfront Scenario Planner
  - id: e147ce9d-7675-49bd-8a32-44f27d865560
    internal-label: Get started
  - id: fceb5125-bb41-419a-b0db-31958cb42f6c
    internal-label: Workfront Goals
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 4dfc527b7be90a1d9cba77bad4fa0bf79ea6f50a
workflow-type: tm+mt
source-wordcount: '531'
ht-degree: 12%
---
# Anpassen von fixierten Seiten mithilfe einer Layout-Vorlage

{{preview-fast-release-general}}

In einer Layout-Vorlage können Sie oben in Adobe Workfront die Seiten anheften, für die Benutzerinnen und Benutzer immer verfügbar sein sollen. Dabei kann es sich entweder um Seiten handeln, auf die über das Hauptmenüsymbol ![Hauptmenüsymbol](assets/main-menu-icon-left-nav.png) zugegriffen wird, oder um Dashboards.

Alle Pins, die von Ihren Benutzerinnen und Benutzern eigenständig hinzugefügt wurden, werden rechts neben den Pins angezeigt, die Sie der Layout-Vorlage hinzufügen.

Weitere Informationen zum Anheften von Seiten finden Sie unter [Seiten anheften, um Ihren Arbeitsbereich anzupassen](../../../workfront-basics/the-new-workfront-experience/pin-pages.md).

Weitere Informationen zu Layout-Vorlagen finden Sie unter [Erstellen und Verwalten von Layout-Vorlagen](../../../administration-and-setup/customize-workfront/use-layout-templates/create-and-manage-layout-templates.md).

Informationen zu Layout-Vorlagen für Gruppen finden Sie unter [Erstellen und Ändern der Layout-Vorlagen einer Gruppe](../../../administration-and-setup/manage-groups/work-with-group-objects/create-and-modify-a-groups-layout-templates.md).

Nachdem Sie eine Layout-Vorlage konfiguriert haben, müssen Sie sie Benutzern zuweisen, damit die von Ihnen vorgenommenen Änderungen für andere sichtbar sind. Informationen zum Zuweisen einer Layout-Vorlage zu Benutzern finden Sie unter [Benutzer einer Layout-Vorlage zuweisen](../use-layout-templates/assign-users-to-layout-template.md).

## Zugriffsanforderungen

+++ Erweitern, um die Zugriffsanforderungen für die in diesem Artikel beschriebene Funktionalität anzuzeigen.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>Adobe Workfront-Paket</td> 
   <td><p>Beliebig</p></td> 
  </tr> 
  <tr> 
   <td>Adobe Workfront-Lizenz</td> 
   <td><p>Standard</p>
       <p>Abo</p></td>
  </tr> 
  </tr> 
  <tr> 
   <td>Konfigurationen der Zugriffsebene</td> 
   <td> <p>Um diese Schritte auf Systemebene durchzuführen, benötigen Sie die Zugriffsebene „Systemadministrator“.</p>
        <p>Um sie für eine Gruppe auszuführen, müssen Sie ein Manager dieser Gruppe sein.</p> </td> 
  </tr> 
 </tbody> 
</table>

Weitere Informationen finden Sie unter [Zugriffsanforderungen](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md) in der Dokumentation zu Workfront.

+++

## Seiten mithilfe einer Layout-Vorlage anheften

1. Beginnen Sie mit der Arbeit an einer Layout-Vorlage, wie unter [Erstellen und Verwalten von Layout-Vorlagen](../../../administration-and-setup/customize-workfront/use-layout-templates/create-and-manage-layout-templates.md) beschrieben.
1. Klicken Sie unter **Oberer Navigationsbereich** auf **Neue Nadel hinzufügen**.

1. Führen Sie im angezeigten Dropdown-Menü einen der folgenden Schritte aus:

   * Select aus den folgenden Bereichen:

     * Kalender
     * Dashboards
     * Dokumente
     * Ziele
     * Startseite
     * Meine Updates
     * Portfolios
     * Programme
     * Projekte
     * Berichte
     * Anfragen
     * Ressourcen- zuordnung
     * Szenarios
     * Teams
     * Vorlagen
     * Arbeitszeittabellen
     * Benutzende
     * Blueprints
     * In Planung
     * <span class="preview">Benutzerdefiniertes Programm</span>

     >[!NOTE]
     >
     > <span class="preview">Benutzerdefinierte Anwendungen müssen separat erstellt werden, bevor sie als Hauptmenüoptionen verfügbar werden. Weitere Informationen finden Sie unter [Erstellen eines benutzerdefinierten Programms für Workfront mit Adobe App Builder](/help/quicksilver/app-builder/app-builder.md).</span>

     >[!IMPORTANT]
     >
     >Für die Ansicht der Ziele, Szenarien und Planungsbereiche sind zusätzliche Lizenzen erforderlich.
     >
     >* Informationen zu Workfront-Zielen finden Sie unter [Übersicht über Adobe Workfront-Ziele](../../../workfront-goals/goal-management/wf-goals-overview.md).
     >
     >* Weitere Informationen zum Workfront-Szenarienplaner finden Sie unter [Überblick über den Szenarienplaner](../../../scenario-planner/scenario-planner-overview.md).
     >
     >* Informationen zur Workfront-Planung finden Sie unter [Erste Schritte mit Adobe Workfront-Planung](/help/quicksilver/planning/general/planning-overview.md).

   * Klicken Sie auf **Dashboard hinzufügen**.
     * Geben Sie einen beschreibenden Namen in das Feld **Name der Schnellverknüpfung** ein.
     * Wählen Sie den Dashboard-Typ Select und dann ein Dashboard aus.
     * Klicken Sie auf **Hinzufügen**.

1. Wiederholen Sie diesen Schritt, um alle weiteren Seiten anzuheften.

1. (Optional) So benennen Sie fixierte Seiten um, ordnen sie neu an und entfernen sie:

   1. Klicken Sie auf das Menüsymbol ![Mehr](assets/more-icon.png) in der Reihe der Pins und wählen Sie **Pins verwalten**.
   1. Führen Sie im Feld **Pins verwalten** einen oder mehrere der folgenden Schritte aus:

      * Klicken Sie auf das Symbol **Bearbeiten**, um eine angeheftete Seite umzubenennen. Geben Sie den neuen Namen ein und klicken Sie zur Bestätigung auf das Häkchen.
      * Ziehen Sie die fixierten Seiten in die gewünschte Reihenfolge.
      * Klicken Sie auf das Symbol **Löschen**, um eine angeheftete Seite aus der Liste zu entfernen.

1. Passen Sie die Layout-Vorlage weiter an. Sie können jederzeit auf **Anwenden** klicken, um Ihren Fortschritt zu speichern.

   ODER

   Wenn Sie mit der Anpassung fertig sind, klicken Sie auf **Speichern und schließen**.
