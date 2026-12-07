---
content-type: reference
product-area: reporting;projects
navigation-topic: custom-view-filter-and-grouping-samples
title: 'Filter: Übergeordnete Aufgaben anzeigen'
description: Sie können die folgenden Aufgabenfilter anwenden, um Arbeitsaufgaben anzuzeigen. Arbeitsaufgaben sind Aufgaben, die unabhängig voneinander bearbeitet werden können und anderen Aufgaben nicht übergeordnet sind. In einem Beispiel identifiziert ein Filter untergeordnete Aufgaben, die selbst übergeordnet sein könnten. In diesem Fall handelt es sich nicht um funktionierende Aufgaben.
author: Lisa and Courtney
feature: Reports and Dashboards
exl-id: 4c3956e1-59e0-4bf2-8739-8064271d6281
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/1hGzzefwLdDl3rU0A-O3JZVHOdhO8nmHxd38Fs0o6Yg'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: c6dd2ac5-f5bd-4e59-9101-25b156918623
    internal-label: Reports and dashboards
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 4c642a8ef31f3b9a03288f2d74e704be6ee86c55
workflow-type: tm+mt
source-wordcount: '833'
ht-degree: 7%
---
# Filter: Übergeordnete Aufgaben anzeigen

<!--Audited: 10/2024-->

Sie können die folgenden Aufgabenfilter anwenden, um Arbeitsaufgaben anzuzeigen. Arbeitsaufgaben sind Aufgaben, die unabhängig voneinander bearbeitet werden können und anderen Aufgaben nicht übergeordnet sind. In einem Beispiel identifiziert ein Filter untergeordnete Aufgaben, die selbst übergeordnet sein könnten. In diesem Fall handelt es sich nicht um funktionierende Aufgaben.

>[!TIP]
>
>* Wenn Sie erwägen, einem Bericht mehr als einen Filter hinzuzufügen, empfehlen wir, alle Ihre Filter über die Benutzeroberfläche von Report Builder hinzuzufügen und auf Zum Textmodus wechseln zu klicken, nachdem alle anderen Filterregeln hinzugefügt wurden. Anschließend können Sie den Code für den Filter der übergeordneten Aufgabe wie oben beschrieben hinzufügen. 
>* Es wird außerdem empfohlen, eine Gruppierung für Projektname hinzuzufügen, um die Lesbarkeit des Berichts zu vereinfachen. Weitere Informationen zum Hinzufügen von Gruppierungen zu Ihren Berichten finden Sie im Artikel [Gruppierungen - Übersicht in Adobe Workfront](../../../reports-and-dashboards/reports/reporting-elements/groupings-overview.md).
>

## Zugriffsanforderungen

+++ Erweitern, um die Zugriffsanforderungen für die in diesem Artikel beschriebene Funktionalität anzuzeigen. 

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Adobe Workfront-Paket</td> 
   <td> <p>Beliebig</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Adobe Workfront-Lizenz</td> 
   <td> 
   <p>Mitwirkender oder Anfrage zum Ändern eines Filters </p>
   <p>Standard oder Plan zum Ändern eines Berichts</p>
  </tr> 
  <tr> 
   <td role="rowheader">Konfigurationen der Zugriffsebene</td> 
   <td> <p>Zugriff auf Berichte, Dashboards und Kalender bearbeiten, um einen Bericht zu ändern</p> <p>Zugriff auf Filter, Ansichten, Gruppierungen bearbeiten, um einen Filter zu ändern</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Objektberechtigungen</td> 
   <td> <p>Berechtigungen für einen Bericht verwalten</p>  </td> 
  </tr> 
 </tbody> 
</table>

Weitere Details zu den Informationen in dieser Tabelle finden Sie unter [Zugriffsanforderungen in der Dokumentation zu Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Aufgaben ohne untergeordnete Elemente anzeigen (möglicherweise mit einem übergeordneten Element)

Sie können den folgenden Filter auf einen Aufgabenbericht anwenden, um Aufgaben ohne untergeordnete Elemente anzuzeigen. Sie könnten eigene Eltern haben und Kinder anderer Aufgaben sein.

1. Vom **Hauptmenü** ![Hauptmenüsymbol](assets/main-menu-icon.png) in der oberen rechten Ecke oder vom **Hauptmenü** ![Hauptmengelinien](assets/lines-main-menu.png) in der oberen linken Ecke, falls verfügbar, klicken Sie auf **Berichte**.

1. Klicken Sie auf **Neuer Bericht**.
1. Select a **Aufgabenbericht**.
1. Klicken Sie auf **Filter**.
1. Klicken Sie auf **Filterregel hinzufügen**.
1. Beginnen Sie in der Zeile **Feldnamen eingeben …** mit der Eingabe von **Anzahl der untergeordneten Elemente**. Klicken Sie dann auf **Aufgabe >> Anzahl der untergeordneten Elemente**, wenn sie in der Liste angezeigt wird.

1. Select **Gleich (von Schreibweise abhängig)** für Ihren Modifikator, dann **0** für die Anzahl der untergeordneten Elemente eingeben.\
   ![Filter der übergeordneten Aufgabe](assets/parent-task-filter-from-the-ui-350x76.png)

   ODER

   Klicken Sie auf **Wechseln Sie in den Textmodus**. Kopieren Sie im Textbearbeitungsfenster den folgenden Text und fügen Sie ihn ein

   ```
   numberOfChildren=0
   numberOfChildren_Mod=eq
   ```


1. Klicken Sie auf **Speichern + schließen**.

   Dadurch wird ein Bericht für alle Aufgaben abgerufen, die in Ihrem System laufende Aufgaben sind. Einige dieser Aufgaben könnten eine übergeordnete Aufgabe haben, sie sind jedoch selbst keine übergeordneten Aufgaben.

## Aufgaben mit übergeordneten Elementen anzeigen (möglicherweise untergeordnete Elemente)

Sie können den folgenden Filter auf einen Aufgabenbericht anwenden, um Aufgaben mit übergeordneten Elementen anzuzeigen, d. h. es handelt sich um untergeordnete Aufgaben. Diese Aufgaben können jedoch auch eigene untergeordnete Elemente haben, da der Filter deren untergeordnete Elemente nicht ausschließt. Untergeordnete Aufgaben, die anderen Aufgaben ebenfalls übergeordnet sind, werden nicht als Arbeitsaufgaben betrachtet.

1. Vom **Hauptmenü** ![Hauptmenüsymbol](assets/main-menu-icon.png) in der oberen rechten Ecke oder vom **Hauptmenü** ![Hauptmengelinien](assets/lines-main-menu.png) in der oberen linken Ecke, falls verfügbar, klicken Sie auf **Berichte**.

1. Klicken Sie auf **Neuer Bericht**.
1. Select a **Aufgabenbericht**.
1. Klicken Sie auf **Filter**.
1. Klicken Sie auf **Filterregel hinzufügen**.
1. Beginnen Sie in der Zeile **Feldnamen eingeben …** mit der Eingabe der **übergeordneten ID**. Wählen Sie dann **Aufgabe >> Übergeordnete ID** aus, wenn sie in der Liste angezeigt wird.
1. Select **ist für Ihren Modifikator nicht leer**.

   ![Übergeordnete ID ist nicht leer](assets/filter-parent-id-not-blank-350x100.png)

   ODER

   Klicken Sie auf **Wechseln Sie in den Textmodus**. Kopieren Sie im Textbearbeitungsfenster den folgenden Text und fügen Sie ihn ein: 

   `parentID_Mod=notblank`

1. Klicken Sie auf **Speichern + schließen**.

   Dadurch wird ein Bericht für alle Aufgaben in Ihrem System abgerufen, die Eltern haben und untergeordnete Aufgaben dieser Eltern sind. Einige dieser Aufgaben können auch selbst übergeordnet sein.

## Aufgaben ohne untergeordnete Elemente und ohne übergeordnete Elemente anzeigen (eigenständige Aufgaben)

Sie können den folgenden Filter auf einen Aufgabenbericht anwenden, um eigenständige Arbeitsaufgaben anzuzeigen. Diese Aufgaben haben keine Eltern und keine eigenen Kinder.

1. Vom **Hauptmenü** ![Hauptmenüsymbol](assets/main-menu-icon.png) in der oberen rechten Ecke oder vom **Hauptmenü** ![Hauptmengelinien](assets/lines-main-menu.png) in der oberen linken Ecke, falls verfügbar, klicken Sie auf **Berichte**.

1. Klicken Sie auf **Neuer Bericht**.
1. Select a **Aufgabenbericht**.
1. Klicken Sie auf **Filter**.
1. Klicken Sie auf **Filterregel hinzufügen**.
1. Beginnen Sie in der Zeile **Feldnamen eingeben …** mit der Eingabe von **Anzahl der untergeordneten Elemente**. Wählen Sie dann **Aufgabe >> Anzahl der untergeordneten Elemente** aus der Liste aus.
1. Select **Gleich (von Schreibweise abhängig)** für Ihren Modifikator, dann **0** für die Anzahl der untergeordneten Elemente eingeben.
1. Klicken Sie auf **Weitere Filterregel hinzufügen**.
1. Beginnen Sie in der Zeile **Feldnamen eingeben …** mit der Eingabe der **übergeordneten ID**, und wählen Sie dann **Aufgabe >> Übergeordnete ID** aus der Liste aus.
1. Select **ist für den Modifikator leer**.

   ![Übergeordnete ID ist leer und keine untergeordneten Elemente](assets/filter-parent-id-blank-and-zero-children-350x121.png)

   ODER

   Anstelle der Schritte 6-10 <!--ensure steps above stay accurate--> klicken Sie auf **Wechseln Sie in den Textmodus** und kopieren Sie im Textbearbeitungsfenster den folgenden Text und fügen Sie ihn ein:

   ```
   numberOfChildren=0
   numberOfChildren_Mod=eq
   parentID_Mod=isblank
   ```

1. Klicken Sie auf **Speichern + schließen**.

   Dadurch wird ein Bericht für alle Aufgaben in Ihrem System abgerufen, die keine Eltern oder Kinder haben. Hierbei handelt es sich um eigenständige Arbeitsaufgaben.
