---
title: Erstellen und Verwalten von Layout-Vorlagen
user-type: administrator
content-type: overview
product-area: system-administration;templates
navigation-topic: layout-templates
description: Als Workfront-Administrator oder Gruppenadministrator können Sie Layout-Vorlagen erstellen und ändern, um Layout-Elemente in Workfront für Ihre Benutzerinnen und Benutzer anzupassen.
author: Lisa
feature: System Setup and Administration
role: Admin
exl-id: 53076920-3b13-4b65-85cb-38096cf2d04d
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/GCYA2gCPqH7WMG7n3Whi0VOzyzeZ-zz9mcezSVVfPbs'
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
source-wordcount: '577'
ht-degree: 9%
---
# Layout-Vorlagen erstellen und verwalten

{{preview-fast-release-general}}

<!--Audited: 12/2023-->

<!--
**DON'T DELETE, DRAFT OR HIDE THIS ARTICLE. IT IS LINKED TO THE PRODUCT, THROUGH THE CONTEXT SENSITIVE HELP LINKS.
-->

Als Adobe Workfront-Administrator oder Gruppenadministrator können Sie Layout-Vorlagen erstellen und ändern, um die folgenden Layout-Elemente in Workfront für Ihre Benutzerinnen und Benutzer anzupassen:

* Hauptmenü
* Linkes Navigationsfenster
* Wohngebiet
* Bedienfeld „Zusammenfassung“
* Ansichten, Filter und Gruppierungen, die Benutzer mit Listen und Berichten verwenden.
* Terminologie auf dem Bildschirm
* Objektkopfzeilen
* Menü „Mehr“ (Dreipunkt-Menü) für ein Objekt

Nachdem Sie eine Layout-Vorlage erstellt oder geändert haben, können Sie sie einzelnen Benutzern, Teams, Gruppen oder Aufgabengebieten zuweisen.

Das standardmäßige Workfront-Layout jedes Benutzers hängt von seiner Zugriffsebene und seinem Lizenztyp ab. Beispielsweise werden einigen Benutzern möglicherweise nicht alle Bereiche im Hauptmenü angezeigt. Weitere Informationen finden Sie unter [Über das standardmäßige Adobe Workfront-Layout](../../../administration-and-setup/customize-workfront/use-layout-templates/about-the-default-wf-layout.md).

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

## Überlegungen zum Erstellen und Verwalten von Layout-Vorlagen

* Benutzer können einige Bereiche ihres eigenen Layouts anpassen. Wenn Sie eine Layout-Vorlage ändern, werden Ihre Änderungen mit allen vorgenommenen Anpassungen zusammengeführt, ohne sie zu überschreiben oder zurückzusetzen. Dies gilt auch, wenn Sie Benutzende einer neuen Layout-Vorlage zuweisen.
* Gruppenadministratoren und Benutzer mit einer Standard- oder Plan-Lizenz, die andere Benutzer bearbeiten können, können den Benutzern, die sie bei der Bearbeitung ihres Profils verwalten können, Layoutvorlagen auf Systemebene und Gruppenebene hinzufügen.
* Gruppenadministratoren können Aufgabengebieten oder Teams keine Layoutvorlagen zuweisen.

Weitere Informationen zu Layout-Vorlagen finden Sie unter [Layout-Vorlagen](../../../administration-and-setup/customize-workfront/use-layout-templates/use-layout-templates-customize-ui.md).

## Layout-Vorlage erstellen oder ändern

{{step-1-to-setup}}

1. Klicken Sie im linken Bedienfeld auf **Benutzeroberfläche** > **Layoutvorlagen**.

1. Klicken Sie auf **Neue Layoutvorlage**.

   So bearbeiten Sie eine Layout-Vorlage:

   * Klicken Sie auf den Namen der Layout-Vorlage, die Sie ändern möchten, oder
   * <span class="preview">Aktivieren Sie das Kontrollkästchen neben der Layout-Vorlage in der Liste und klicken Sie auf **Bearbeiten** in der Aktionsleiste am unteren Bildschirmrand.</span>

     Informationen zur Aktionsleiste und anderen Funktionen der erweiterten Listen finden Sie unter [Verwenden der erweiterten Listen](/help/quicksilver/workfront-basics/navigate-workfront/use-lists/enhanced-lists.md).

1. Wenn Sie eine Layout-Vorlage erstellen, geben Sie einen **Namen der Layout-Vorlage** und (optional) eine **Beschreibung** dafür ein.

1. Passen Sie Bereiche der Benutzeroberfläche an, wie in den folgenden Artikeln beschrieben:

   * [Anpassen des Hauptmenüs mithilfe einer Layout-Vorlage](../../../administration-and-setup/customize-workfront/use-layout-templates/customize-main-menu.md)
   * [Anpassen des linken Bedienfelds mithilfe einer Layout-Vorlage](../../../administration-and-setup/customize-workfront/use-layout-templates/customize-left-panel.md)
   * [Anpassen des Menüs Mehr mithilfe einer Layout-Vorlage](/help/quicksilver/administration-and-setup/customize-workfront/use-layout-templates/customize-more-menu.md)
   * [Angeheftete Seiten mithilfe einer Layout-Vorlage anpassen](../../../administration-and-setup/customize-workfront/use-layout-templates/customize-pinned-pages.md)
   * [Anpassen der Detailansicht mithilfe einer Layout-Vorlage](../../../administration-and-setup/customize-workfront/use-layout-templates/customize-details-view-layout-template.md)
   * [Anpassen des Panels „Zusammenfassung“ mithilfe einer Layout-Vorlage](../../../administration-and-setup/customize-workfront/use-layout-templates/customize-home-summary-layout-template.md)
   * [Anpassen der Startseite mithilfe einer Layout-Vorlage](/help/quicksilver/administration-and-setup/customize-workfront/use-layout-templates/customize-new-home-layout-template.md)
   * [Anpassen der Landingpage mithilfe einer Layout-Vorlage](../../../administration-and-setup/customize-workfront/use-layout-templates/customize-landing-page.md)
   * [Anpassen von Filtern, Ansichten und Gruppierungen mithilfe einer Layout-Vorlage](../../../administration-and-setup/customize-workfront/use-layout-templates/customize-fvg-list-controls-layout-template.md)
   * [Anpassen der Terminologie der Benutzeroberfläche mithilfe einer Layout-Vorlage](../../../administration-and-setup/customize-workfront/use-layout-templates/customize-terminology.md)
1. (Optional) Klicken Sie auf Exportieren , um eine Liste der Layout-Vorlagen in eine Datei mit folgenden Formaten zu exportieren:

   * CSV
   * XLSX

1. Testen Sie Ihre Layout-Vorlage weiter und stellen Sie sie den Benutzern zur Verfügung, wie in den folgenden Artikeln beschrieben:

   * [Neue Layoutvorlage testen](../../../administration-and-setup/customize-workfront/use-layout-templates/test-a-layout-template.md)
   * [Administratorzugriff für eine Layout-Vorlage gewähren](../../../administration-and-setup/customize-workfront/use-layout-templates/grant-admin-access-layout-template.md)
   * [Zuweisen von Benutzern zu einer Layout-Vorlage](../../../administration-and-setup/customize-workfront/use-layout-templates/assign-users-to-layout-template.md)

>[!TIP]
>
>Sie können eine Layout-Vorlage auch erstellen, indem Sie sie kopieren und die kopierte Version ändern. Weitere Informationen finden Sie unter [Layout-Vorlage kopieren](../../../administration-and-setup/customize-workfront/use-layout-templates/copy-a-layout-template.md).

