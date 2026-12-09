---
title: Konfigurieren von benutzerdefinierten Quartalen für Adobe Workfront Planning
description: Sie können benutzerdefinierte Quartale, Wochen, Ereignisse und Feiertage in einem Kalender auf Systemebene konfigurieren, um sie in der Ansicht „Planung - Zeitleiste“ verfügbar zu machen.
feature: Workfront Planning
role: User, Admin
author: Alina
recommendations: noDisplay, noCatalog
autotag-review: '2026-12-09T17:05:24.237Z'
TQID: 'https://experienceleague.adobe.com/JIJ8wKReXCs81KDTSOSZfxl-9ZR-VH1GWYq4rrG-Pf8'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: ea962a3458b52b2bd7f18f5922930b4929dd9440
workflow-type: tm+mt
source-wordcount: '1495'
ht-degree: 6%
---
<!--add to TOC-->
<!--add to miniTOC-->

# Benutzerdefinierte Quartale für Adobe Workfront Planning konfigurieren

<!--at Production release - change the title to: Configure Dates and events for Adobe Workfront Planning-->

{{planning-important-intro}}

<span class="preview">Die hervorgehobenen Informationen auf dieser Seite beziehen sich auf Funktionen, die noch nicht allgemein verfügbar sind. Sie ist nur in der Vorschau -Umgebung für alle Kunden verfügbar. Nach der Veröffentlichung in der Vorschau sind dieselben Funktionen auch monatlich in der Produktionsumgebung für Kunden verfügbar, die schnelle Versionen aktiviert haben. </span>

<span class="preview">Informationen zu Schnellversionen finden Sie unter [Aktivieren oder Deaktivieren von Schnellversionen für Ihre Organisation](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>


Als Workfront-Administrator können Sie bei der Konfiguration der benutzerdefinierten Quartale für Ihr Unternehmen einen benutzerdefinierten Ereigniskalender für Adobe Workfront Planning erstellen.

Je nachdem, welche Produkte Ihr Unternehmen gekauft hat, können Sie die folgende Anzahl von Quartalen in Ihrem Workfront-Setup-Bereich konfigurieren:

* Kunden, die nur Workfront erworben haben, können bis zu acht benutzerdefinierte Quartale für ihr Adobe Workfront-System konfigurieren.

* Kunden, die Workfront und Workfront Planning erworben haben, können bis zu 100 Quartale für ihr Workfront-System konfigurieren, die auch in Planning verfügbar sind.

* Kunden, die Workfront und Workfront Planning erworben haben, können benutzerdefinierte Wochen für jedes benutzerdefinierte Quartal konfigurieren. Die benutzerdefinierten Wochen sind in den Ansichten „Planung - Zeitleiste“ sichtbar.

Sie können Folgendes in Ihren Kalender für benutzerdefinierte Ereignisse einfügen:

* Benutzerdefinierte Quartale und Wochen
* <span class="preview">Regionale Feiertage zu Ihrem Standort</span>
* <span class="preview">Benutzerspezifische Ereignisse</span>

Nachdem diese Ereignisse eingerichtet wurden, werden sie allen Personen in der Organisation in der Zeitleisten -Ansicht angezeigt, sofern diese im Einstellungsbereich der Ansicht aktiviert ist.

Weitere Informationen finden Sie unter [Verwalten der Timeline-Ansicht](/help/quicksilver/planning/views/manage-the-timeline-view.md).

Diese Funktion ist auch in Coworker for Workfront und anderen MCP-Tools verfügbar.

>[!IMPORTANT]
>
>In diesem Artikel wird beschrieben, wie Sie benutzerdefinierte Quartale, Wochen, Daten und Ereignisse konfigurieren können, wenn Ihr Unternehmen zusätzlich zu einem Workflow-Paket ein Workfront Planning-Paket erworben hat. Die hier beschriebene Funktion ist in Workfront nicht verfügbar, wenn sie als separates Paket ohne Planungspaket erworben wird.
>
>Informationen zum Konfigurieren benutzerdefinierter Quartale für Workfront Planning, wenn Ihr Unternehmen kein Planning-Paket erworben hat, finden Sie unter [Benutzerdefinierte Quartale aktivieren](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-custom-quarters-projects.md).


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
   <td>[!DNL Adobe Workfront Planning] Packstück</td> 
   <td><p>Jedes Planungspaket zusätzlich zu einem Workfront-Paket oder jedes Planungspaket, wenn es als eigenständiges Produkt gekauft wird</p></td> 
  </tr>
  <tr> 
   <td>[!DNL Adobe Workfront] Lizenz</td> 
   <td><p>[!UICONTROL Workflow Standard], wenn ein Workflow-Paket gekauft wurde</p>
       <p></p></td>
  </tr> 
  <tr> 
   <td>[!DNL Adobe Workfront Planning] Lizenz</td> 
   <td><p>[!UICONTROL Planungsstandard]</p>
       <p></p></td>
  </tr> 
  <tr> 
   <td>Konfigurationen der Zugriffsebene</td> 
   <td>[!UICONTROL Systemadministrator]</td> 
  </tr> 
 </tbody> 
</table>

Weitere Informationen finden Sie unter [Zugriffsanforderungen](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md) in der Dokumentation zu Workfront.

+++

## Konfigurieren von benutzerdefinierten Quartalen, Daten und Ereignissen für Workfront Planning

<!--title might change at production??-->

Je nachdem auf welche Umgebung Sie zugreifen, variiert die Konfiguration benutzerdefinierter Quartale, Daten und Ereignisse.

### Benutzerdefinierte Quartale für Workfront Planning in der Produktionsumgebung einrichten

{{step-1-to-setup}}

1. Klicken Sie auf **[!UICONTROL Benutzerdefinierte Quartale]**.

1. Select **[!UICONTROL Benutzerdefinierte Quartale aktivieren]**.

1. Geben Sie einen Namen für das benutzerdefinierte Quartal ein. Beispiel: „Geschäftsjahr 1 2021“.
1. Start- und Enddatum von Select für das benutzerdefinierte Quartal.

1. (Optional) Mit der Option **wird eine neue benutzerdefinierte Wochenfolge gestartet**.

   Wenn diese Option ausgewählt ist, wird der Beginn des benutzerdefinierten Quartals als der Beginn der ersten benutzerdefinierten Woche des Quartals in der Ansicht „Planning-Zeitleiste“ festgelegt.
1. (Optional) Wählen Sie im Bereich **Benutzerdefiniertes Wochentitelformat** das **Format** für die benutzerdefinierten Wochentitel aus. Wählen Sie aus den folgenden Optionen:

   * **W1, W2, W3 …** . Dies ist das Standardformat.
   * **FW1, FW2, FW3 …**
   * **Woche1, Woche 2, Woche 3, …**
   * **Benutzerspezifisch**

1. (Bedingt) Wenn Sie **Benutzerdefiniert** für das Feld **Format** ausgewählt haben, geben Sie eine **benutzerdefinierte Beschriftung** ein, um die benutzerdefinierten Wochen anzugeben.

   Benutzerdefinierte Wochen werden in Zeitleisten-Ansichten für die Planung angezeigt.

   >[!TIP]
   >
   >Beim Hinzufügen einer benutzerdefinierten Beschriftung können Sie bis zu 100 Zeichen eingeben.
   >
   >Sie können den Namen der ersten Woche angeben, und in den folgenden Wochen wird dieselbe Bezeichnung gefolgt von einer fortlaufenden Nummer verwendet.
   >
   >Beispielsweise werden bei einer **benutzerdefinierten Beschriftung** von „Geschäftswoche“ die Beschriftungen „Geschäftswoche 1, Geschäftswoche 2, Geschäftswoche 3 …“ hinzugefügt. für den Rest der Wochen in der Sequenz.

1. (Optional) Klicken Sie auf **[!UICONTROL Benutzerdefiniertes Quartal hinzufügen]**, um dem System zusätzliche benutzerdefinierte Quartale hinzuzufügen.

1. (Optional und bedingt) Um benutzerdefinierte Quartale und Wochen in Workfront Planning anzuzeigen, gehen Sie zu einer Datensatztypseite und öffnen Sie eine Zeitleisten -Ansicht. Die Ansicht zeigt die neuen benutzerdefinierten Quartale und Wochen an.

   >[!TIP]
   >
   >Wenn Sie sie gerade konfiguriert haben, müssen Sie die Seite möglicherweise aktualisieren.


   Weitere Informationen finden Sie unter [Verwalten der Timeline-Ansicht](/help/quicksilver/planning/views/manage-the-timeline-view.md).

   >[!IMPORTANT]
   >
   > Benutzerdefinierte Quartale können nicht gespeichert werden, wenn es Lücken oder Überschneidungen zwischen den Quartalen gibt.
   >![Benutzerdefinierte Quartale mit Überschneidungswarnung](assets/custom-quarters-with-overlap-warning-red-outline.png)

   <!--
    1. (Optional and conditional) If your company purchased only [!DNL Workfront], without [!DNL Workfront Planning], create a reporting element that refers to the fiscal quarters.
    **Example:** Create a filter for a [!UICONTROL project] list and include the Planned Completion Date of a project referencing the custom quarters.
    ![Project filter with custom quarters](assets/example-of-project-filter-with-custom-quarters.png)
    The references to "This Quarter", "Next Quarter", and "Last Quarter" are replaced with new references to the custom quarters.
    For information about reporting elements, see [Reporting elements: filters, views, and groupings](../../../reports-and-dashboards/reports/reporting-elements/reporting-elements-filters-views-groupings.md).
    For information about creating filters, see [Create or edit filters in [!DNL Adobe Workfront]](../../../reports-and-dashboards/reports/reporting-elements/create-filters.md).
    -->

1. (Optional) Wechseln Sie zu einer Seite vom Typ Datensatz und öffnen Sie eine Zeitleisten -Ansicht. Die Ansicht zeigt die neuen benutzerdefinierten Quartale an.

   Weitere Informationen finden Sie unter [Verwalten der Timeline-Ansicht](/help/quicksilver/planning/views/manage-the-timeline-view.md).

   Informationen zum Anzeigen benutzerdefinierter Quartale in Workfront finden Sie unter [Benutzerdefinierte Quartale aktivieren](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-custom-quarters-projects.md).

<div class="preview">

### Benutzerdefinierte Quartale für Workfront Planning in der Vorschau-Umgebung einrichten

Zusätzlich zu benutzerdefinierten Quartalen und Wochen können Sie benutzerdefinierte Ereignisse und Feiertage zu Ihrer Ansicht „Planung - Zeitleiste“ hinzufügen.

{{step-1-to-setup}}

1. Klicken Sie auf **[!UICONTROL Daten und Ereignisse]**.
1. Klicken Sie auf eine der folgenden Optionen und führen Sie die Schritte in den folgenden Abschnitten aus:

   * [Benutzerdefinierte Quartale](#configure-custom-quarters)
   * [Regionale Feiertage](#configure-regional-holidays)
   * [Benutzerspezifische Ereignisse](#configure-custom-events)

#### Benutzerdefinierte Quartale konfigurieren

1. Konfigurieren Sie **Daten und Ereignisse** wie oben beschrieben und klicken Sie dann auf **Benutzerdefinierte Quartale**.

   ![Benutzerdefinierte Quartale für Planung](assets/custom-quarters-in-setup-dates-and-times-for-planning.png)

1. Geben Sie einen Namen für das benutzerdefinierte Quartal ein. Beispiel: „Geschäftsjahr 1 2021“.
1. Start- und Enddatum von Select für das benutzerdefinierte Quartal.

1. (Optional) Mit der Option **wird eine neue benutzerdefinierte Wochenfolge gestartet**.

   Wenn diese Option ausgewählt ist, wird der Beginn des benutzerdefinierten Quartals als der Beginn der ersten benutzerdefinierten Woche des Quartals in der Ansicht „Planning-Zeitleiste“ festgelegt.
1. (Optional) Wählen Sie im Bereich **Benutzerdefiniertes Wochentitelformat** das **Format** für die benutzerdefinierten Wochentitel aus. Wählen Sie aus den folgenden Optionen:

   * **W1, W2, W3 …** . Dies ist das Standardformat.
   * **FW1, FW2, FW3 …**
   * **Woche1, Woche 2, Woche 3, …**
   * **Benutzerspezifisch**

1. (Bedingt) Wenn Sie **Benutzerdefiniert** für das Feld **Format** ausgewählt haben, geben Sie eine **benutzerdefinierte Beschriftung** ein, um die benutzerdefinierten Wochen anzugeben.

   Benutzerdefinierte Wochen werden in Zeitleisten-Ansichten für die Planung angezeigt.

   >[!TIP]
   >
   >Beim Hinzufügen einer benutzerdefinierten Beschriftung können Sie bis zu 100 Zeichen eingeben.
   >
   >Sie können den Namen der ersten Woche angeben, und in den folgenden Wochen wird dieselbe Bezeichnung gefolgt von einer fortlaufenden Nummer verwendet.
   >
   >Beispielsweise werden bei einer **benutzerdefinierten Beschriftung** von „Geschäftswoche“ die Beschriftungen „Geschäftswoche 1, Geschäftswoche 2, Geschäftswoche 3 …“ hinzugefügt. für den Rest der Wochen in der Sequenz.

1. (Optional) Klicken Sie auf **[!UICONTROL Benutzerdefiniertes Quartal hinzufügen]**, um dem System zusätzliche benutzerdefinierte Quartale hinzuzufügen.

   >[!IMPORTANT]
   >
   > Wenn Ihr Unternehmen [!DNL Workfront Planning] gekauft hat, können Sie Ihre benutzerdefinierten Quartale nicht speichern, wenn es Lücken oder Überschneidungen zwischen den Quartalen gibt.
   >![Benutzerdefinierte Quartale mit Überschneidungswarnung](assets/custom-quarters-with-overlap-warning-red-outline.png)
   >Lücken und Überschneidungen zwischen den Quartalen sind nur für [!DNL Workfront] Kunden zulässig.

1. (Optional und bedingt) Um benutzerdefinierte Quartale und Wochen in Workfront Planning anzuzeigen, gehen Sie zu einer Datensatztypseite und öffnen Sie eine Zeitleisten -Ansicht. Die Ansicht zeigt die neuen benutzerdefinierten Quartale und Wochen an.

   Weitere Informationen finden Sie unter [Verwalten der Timeline-Ansicht](/help/quicksilver/planning/views/manage-the-timeline-view.md).

   Informationen zum Anzeigen benutzerdefinierter Quartale in Workfront finden Sie unter [Benutzerdefinierte Quartale aktivieren](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-custom-quarters-projects.md).


#### Konfigurieren von regionalen Feiertagen

1. Konfigurieren Sie **Daten und Ereignisse** wie oben beschrieben und klicken Sie dann auf **Regionale Feiertage**.

   ![Regionale Feiertage im Setup](assets/regional-holidays-in-setup.png)

1. Geben Sie den Namen eines Landes in das Suchfeld **Nicht ausgewählte Kalender** ein und klicken Sie dann auf das Symbol + , um es der Liste **Ausgewählte Kalender** hinzuzufügen, oder wählen Sie einzelne Feiertage aus, die dem Kalender hinzugefügt werden sollen.

   In der Kalendervorschau rechts sehen Sie erste Feiertage, die mit dem ausgewählten Kalender oder den ausgewählten Feiertagen verknüpft sind.

   Workfront konfiguriert die verfügbaren Kalender, sodass sie nicht bearbeitet werden können.
1. (Optional) Erweitern Sie einen der ausgewählten Kalender und heben Sie die Auswahl der Feiertage auf, die Sie nicht einbeziehen möchten.

   Der Kalender wird automatisch gespeichert.

1. Wechseln Sie zum **Hauptmenü** > **Planung** > einem Arbeitsbereich > einem Datensatztyp > einer Zeitleisten-Ansicht, um den Abschnitt **Feiertage und Ereignisse** oben in der Zeitleisten-Ansicht anzuzeigen. Sie müssen auswählen, um diesen Abschnitt in den **Einstellungen** Ihrer Ansicht anzuzeigen.

   Weitere Informationen finden Sie unter [Verwalten der Timeline-Ansicht](/help/quicksilver/planning/views/manage-the-timeline-view.md).

#### Konfigurieren benutzerdefinierter Ereignisse

1. Konfigurieren Sie **Daten und Ereignisse** wie oben beschrieben und klicken Sie dann auf **Benutzerspezifische Ereignisse**.

   ![Benutzerdefinierte Ereignisse in Setup](assets/custom-events-in-setup.png)

1. Führen Sie einen der folgenden Schritte aus:

   * Beginnen Sie mit der Eingabe des Namens eines Ereignisses im Standardkalender **Benutzerdefinierte Ereignisse** und fügen Sie ein **Startdatum** und ein **Enddatum** hinzu.

     >[!TIP]
     >
     >Der Kalender für benutzerdefinierte Ereignisse ist standardmäßig verfügbar, aber ein Administrator kann ihn umbenennen.
   * Wählen Sie aus dem Dropdown-Menü **1 einen anderen Kalender aus oder klicken Sie auf** Neuer Ereigniskalender **, um einen zu erstellen.** Fügen Sie einen **Namen** hinzu und klicken Sie dann auf **Erstellen**.
   * Klicken Sie auf **Datei hochladen**, um eine CSV-, Excel- oder iCalendar-Datei (.ics) hinzuzufügen, die Ihre Ereignisse enthält.
   * Doppelklicken Sie auf einen Tag im Kalender, um das Feld **Neues Ereignis** zu öffnen und ein benutzerdefiniertes Ereignis hinzuzufügen. Wählen Sie einen **Namen**, einen **Ereigniskalender**, eine **Farbe**, ein **Startdatum** und ein **Enddatum** aus, um es zu speichern.

   In der Kalendervorschau rechts sehen Sie Ereignisse aus Ihrem ausgewählten Kalender.

   Der Kalender wird automatisch gespeichert.
1. (Optional) Um ein Ereignis aus dem Kalender zu entfernen, bewegen Sie den Mauszeiger über den Namen des Ereignisses in der Liste links im Kalender und klicken Sie dann auf **Mehr** > **Löschen**. Das Ereignis wird sofort aus dem Kalender entfernt und kann nicht wiederhergestellt werden.

1. Wechseln Sie zum **Hauptmenü** > **Planung** > einem Arbeitsbereich > einem Datensatztyp > einer Zeitleisten-Ansicht, um den Abschnitt **Feiertage und Ereignisse** oben in der Zeitleisten-Ansicht anzuzeigen. Sie müssen auswählen, um diesen Abschnitt in den **Einstellungen** Ihrer Ansicht anzuzeigen.

   Weitere Informationen finden Sie unter [Verwalten der Timeline-Ansicht](/help/quicksilver/planning/views/manage-the-timeline-view.md).

</div>
