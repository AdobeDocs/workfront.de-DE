---
title: Bearbeiten von Einträgen
description: Datensatzinformationen können in Adobe Workfront Planning bearbeitet werden. Sie müssen Datensatztypen erstellen, bevor Sie Datensätze erstellen und bearbeiten können.
feature: Workfront Planning
role: User
author: Alina
recommendations: noDisplay, noCatalog
exl-id: 981b8e44-b548-4f94-bf89-5f5dec3a6166
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/yrm4kF5GdUGyOaR1AraNwLk3HHpEm1lEkT6r9HQsd4Q'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: f48b5020-b9cd-4d99-bc6e-42c35e90c1f8
    internal-label: Integrations
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
subfeature_v2:
  - id: e147ce9d-7675-49bd-8a32-44f27d865560
    internal-label: Get started
  - id: eb361af2-3e4f-4a79-b5f3-7a344ac5794c
    internal-label: Workfront Planning
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 0fb59b076246dd328033f7e30c33249676749018
workflow-type: tm+mt
source-wordcount: '3314'
ht-degree: 1%
---
# Bearbeiten von Einträgen


<span class="preview">Die hervorgehobenen Informationen auf dieser Seite beziehen sich auf Funktionen, die noch nicht allgemein verfügbar sind. Sie ist nur in der Vorschau -Umgebung für alle Kunden verfügbar. Nach der Veröffentlichung in der Vorschau sind dieselben Funktionen auch monatlich in der Produktionsumgebung für Kunden verfügbar, die schnelle Versionen aktiviert haben. </span>

<span class="preview">Informationen zu Schnellversionen finden Sie unter [Aktivieren oder Deaktivieren von Schnellversionen für Ihre Organisation](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>


{{planning-important-intro}}

Datensatzinformationen können in Adobe Workfront Planning bearbeitet werden, indem die Werte der Felder bearbeitet werden, die mit den Datensätzen verknüpft sind.

Sie müssen Datensatztypen erstellen, bevor Sie Datensätze erstellen und bearbeiten können.

Weitere Informationen finden Sie unter [Erstellen von Eintragstypen](/help/quicksilver/planning/architecture/create-record-types.md).

Weitere Informationen zum Erstellen von Einträgen finden Sie unter [Erstellen von Einträgen](/help/quicksilver/planning/records/create-records.md).

&lt;!— Erwähnen Sie hier, dass die Felder in der Detailansicht mit denen in der Tabellenansicht übereinstimmen. Dieser Artikel ist von der Seite Datensatzansichten verwalten verlinkt, um auf diese Informationen zu verweisen.>

## Zugriffsanforderungen

+++ Erweitern Sie , um die Zugriffsanforderungen für die Funktion in diesem Artikel anzuzeigen. 

<table style="table-layout:auto"> 
<col> 
</col> 
<col> 
</col> 
<tbody> 
    <tr> 
<tr> 
</tr>   
<tr> 
   <td role="rowheader"><p>Adobe Workfront-Paket</p></td> 
   <td> 
<ul> 
<li><p>Beliebige Workfront oder Workflows mit einem Planungspaket</p></li>
ODER
<li><p>Jedes Planungspaket, wenn es als eigenständiges Produkt gekauft wird</p></li></ul>
   </td> 
  <tr> 
   <td role="rowheader"><p>Adobe Workfront-Lizenz</p></td> 
   <td><p>Workflow-Standard</p>
   </td> 
  </tr> 
<tr> 
   <td role="rowheader"><p>Adobe Planning-Lizenz</p></td> 
   <td><p>Planungsstandard</p>
   </td> 
  </tr>

<tr> 
   <td role="rowheader"><p>Adobe Workfront-Lizenzkonfiguration</p></td> 
   <td><p><span class="preview">Sie müssen Bearbeitungszugriff auf Finanzdaten haben, um Felder vom Typ Währung bearbeiten zu können</span></p>
   </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Objektberechtigungen</p></td> 
   <td>   <p>Mitwirken an oder höhere Berechtigungen für einen Arbeitsbereich, Datensatztyp und Verwalten von Berechtigungen für einen Datensatz</p>  
   <p>Systemadministratoren haben Berechtigungen für alle Arbeitsbereiche, einschließlich der nicht erstellten</p> </td> 
  </tr>   
</tbody> 
</table>

Weitere Informationen zu Zugriffsanforderungen für Workfront finden Sie unter [Zugriffsanforderungen in der Dokumentation zu Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++   

<!--
Old:
<table style="table-layout:auto"> 
<col> 
</col> 
<col> 
</col> 
<tbody> 
    <tr> 
<tr> 
<td> 
   <p> Products</p> </td> 
   <td> 
   <ul><li><p> Adobe Workfront</p></li> 
   <li><p> Adobe Workfront Planning<p></li></ul></td> 
  </tr>   
<tr> 
   <td role="rowheader"><p>Adobe Workfront plan*</p></td> 
   <td> 
<p>Any of the following Workfront plans:</p> 
<ul><li>Select</li> 
<li>Prime</li> 
<li>Ultimate</li></ul> 
<p>Workfront Planning is not available for legacy Workfront plans</p> 
   </td> 
<tr> 
   <td role="rowheader"><p>Adobe Workfront Planning package*</p></td> 
   <td> 
<p>Any </p> 
<p>For more information about what is included in each Workfront Planning plan, contact your Workfront account manager. </p> 
   </td> 
 <tr> 
   <td role="rowheader"><p>Adobe Workfront platform</p></td> 
   <td> 
<p>Your organization's instance of Workfront must be onboarded to the Adobe Unified Experience to be able to access Workfront Planning.</p> 
<p>For more information, see <a href="/help/quicksilver/workfront-basics/navigate-workfront/workfront-navigation/adobe-unified-experience.md">Adobe Unified Experience for Workfront</a>. </p> 
   </td> 
   </tr> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Adobe Workfront license*</p></td> 
   <td> <p>Standard</p> 
   <p>Workfront Planning is not available for legacy Workfront licenses</p> 
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Access level configuration</p></td> 
   <td> <p>You must add both a Workflow and a Planning license type to the access level when you have both a Workflow and a Planning package</p>   
</td> 
  </tr> 
<tr> 
   <td role="rowheader"><p>Object permissions</p></td> 
   <td>  <p>Contribute or higher permissions to a workspace and record type </a> </p>  
   <p>System Administrators have permissions to all workspaces, including the ones they did not create</p>  </td> 
  </tr>
  -->

## Überlegungen zum Bearbeiten von Datensätzen

* Sie können von Ihnen erstellte oder von anderen erstellte Datensätze bearbeiten, wenn Sie über Berechtigungen für den Arbeitsbereich verfügen.
* Datensatzfelder können aus den folgenden Bereichen bearbeitet werden:

  * Vorschau des Datensatzes in einer Datensatzansicht
  * Die Detailseite des Datensatzes
  * Inline, in einer Tabellenansicht.
  * Die Kalender- und Zeitleisten-Ansicht beim Ändern der Größe oder Ziehen und Ablegen der Datensätze. Dadurch werden die Daten der Datensätze aktualisiert.

* Wenn ein(e) Benutzende(r) einen Datensatz in einer Ansicht bearbeitet, sind die Änderungen sofort in allen Ansichten und auf den Datensatzseiten für alle anderen Benutzenden sichtbar.

* Die folgenden Feldtypen werden automatisch aktualisiert und Sie können ihre Werte nicht manuell bearbeiten:
  * Verknüpfte Felder aus anderen Datensätzen
  * Felder vom Typ Formel
  * Systemfelder (Erstellt von, Erstellungsdatum, Zuletzt geändert von, Zuletzt geändert Datum, Genehmigt von , Datensatz-ID)
* Wenn die angezeigten Datensätze mit anderen Datensätzen verknüpft sind, spiegeln die neuen Informationen der Datensätze, die Sie bearbeiten, die verknüpften Datensätze in allen Arbeitsbereichen wider, in denen dieser Datensatz verknüpft ist.
* Einträge können nicht stapelweise bearbeitet werden. <!--this will probably change-->
* URLs werden nur dann als Links in einzeiligen Textfeldtypen erkannt, wenn sie mit dem Folgenden beginnen: http://, https://, ftp:// oder <www>. .
* Sie können jedem Datensatz ein Cover-Bild hinzufügen. Das Bild ist für jeden Datensatz eindeutig und gilt nicht für alle Datensätze gleichzeitig. Weitere Informationen finden Sie unter [Hinzufügen eines Cover-Bildes zu einem Datensatz](/help/quicksilver/planning/records/add-a-cover-image-to-a-record.md).
* Sie können die Reihenfolge der Felder auf der Detailseite eines Datensatzes bearbeiten. Weitere Informationen finden Sie unter [Seiten-Layout für Datensätze verwalten](/help/quicksilver/planning/records/manage-the-record-page.md).
* Sie können das Start- und Enddatum eines Datensatzes bearbeiten, indem Sie die Größe der Datensätze in der Zeitleiste und in den Kalenderansichten ändern oder sie neu positionieren.

  Sie können die Größe von Datensätzen nicht ändern oder sie neu positionieren, wenn das von Ihnen für den Datensatz gewählte Start- und Enddatum schreibgeschützt sind. Sie können beispielsweise die Größe oder Position des Datensatzes in einer Zeitleisten- und Kalenderansicht nicht ändern, wenn Sie Such- oder Formelfelder für das Start- und Enddatum eines Datensatzes verwenden. <!--this also repeats below, for the timeline and the calendar views; also update there, if this changes-->

  Informationen zum Bearbeiten der Daten der Datensätze finden Sie in einem der folgenden Abschnitte in diesem Artikel:

  * [Bearbeiten eines Datensatzes in der Kalenderansicht eines Datensatztyps](#edit-a-record-in-the-calendar-view-of-a-record-type)
  * [Bearbeiten eines Datensatzes in der Zeitleisten-Ansicht eines Datensatztyps](#edit-a-record-in-the-timeline-view-of-a-record-type)

<div class="preview">

* Einzeilige Text- und Zahlenfelder können so eingestellt werden, dass sie eindeutige Werte aufweisen. Doppelte Werte werden mit einer Warnung hervorgehoben und nicht gespeichert.

  Leere Werte werden ignoriert.

  Duplikate werden auf der Detailseite des Datensatzes nicht hervorgehoben.

  Weitere Informationen finden Sie unter [Felder erstellen](/help/quicksilver/planning/fields/create-fields.md).

</div>

## Bearbeiten von Einträgen

Sie können einen Datensatz aus den folgenden Bereichen bearbeiten:

* [Die Tabellenansicht](#edit-a-record-inline-in-the-table-view-of-a-record-type)
* [Die Zeitleisten -Ansicht](#edit-a-record-in-the-timeline-view-of-a-record-type)
* [Die Kalenderansicht](#edit-a-record-in-the-calendar-view-of-a-record-type)
* [Vorschau des Datensatzes in einer Ansicht](#edit-a-record-from-the-records-preview-in-a-view)
* [Die Seite des Datensatzes](#edit-a-record-from-the-records-page)
* [Ein Workfront-Objekt im Planungsabschnitt](#edit-a-record-from-a-workfront-object-in-the-planning-section)

### Bearbeiten eines Datensatzes inline in der Tabellenansicht eines Datensatztyps

Wenn Sie Datensätze in der Tabellenansicht bearbeiten, gibt es einen Hinweis darauf, welches Feld von anderen Benutzern zum Zeitpunkt der Anzeige des Datensatzes bearbeitet wird.

Weitere Informationen finden Sie unter [Verwalten von Eintragsansichten](/help/quicksilver/planning/views/manage-record-views.md).

Wenn Sie in einer Gruppierung oder Untergruppierung nach dem letzten Datensatz einen neuen Datensatz hinzufügen, aktualisiert Workfront automatisch die in den Gruppierungen enthaltenen Felder für die neuen Datensätze. Sie können diese Felder bei Bedarf manuell bearbeiten, und die Datensätze können aus der Gruppierung entfernt werden.

Weitere Informationen finden Sie unter [Einträge erstellen](/help/quicksilver/planning/records/create-records.md).

{{step1-to-planning}}

1. Klicken Sie auf den Arbeitsbereich, dessen Datensätze Sie bearbeiten möchten

   Der Arbeitsbereich wird geöffnet und die Datensatztypen werden als Karten angezeigt.
1. Klicken Sie auf eine Karte vom Typ Datensatz.

   Die Seite mit dem Datensatztyp wird geöffnet.
1. (Bedingt) Klicken Sie auf die Registerkarte einer Tabellenansicht oder klicken Sie auf **+ Ansicht**, um eine Tabellenansicht zu erstellen. Die Tabellenansicht sollte die Standardansicht sein, es sei denn, Sie haben den Datensatztyp beim letzten Zugriff in einer anderen Ansicht angezeigt.

   Die mit dem ausgewählten Datensatztyp verknüpften Datensätze werden in der Tabellenansicht angezeigt.

1. (Optional) Klicken Sie auf das Suchfeld und fügen Sie ein Keyword hinzu, um einen Datensatz zu finden, den Sie bearbeiten möchten.

   <!--
    >[!TIP]
    >
    >You can use the following keyboard combination to open the global search box from any Workfront Planning page and search for records:
    >
    >* CTRL+K for Windows
    >* ⌘+K for Mac
    >
    >![Global search box](assets/global-search-box.png)
    -->

   <!--update the screen shot above-->

1. Klicken Sie in die Zeile eines Datensatzes, um Informationen über den Datensatz inline zu bearbeiten.

   >[!TIP]
   >
   >  Informationen für die folgenden Felder können nicht bearbeitet werden, da sie schreibgeschützt sind und von Workfront automatisch aktualisiert werden:
   >  
   >  * Suchfelder für Verbindungen, die durch Verbinden von Datensatztypen und hinzugefügten Suchfeldern erstellt werden. Weitere Informationen finden Sie unter [Verbinden von Datensatztypen](/help/quicksilver/planning/architecture/connect-record-types.md).
   >  * Felder der folgenden Typen: Erstellt von, Erstellt am, Zuletzt geändert von, Zuletzt geändert am, Formelfelder.

1. (Optional und bedingt) Wenn Sie ein Feld vom Typ Absatz bearbeiten, verwenden Sie die folgenden **Rich-Text**-Formatierungsoptionen:

   * Fett
   * Kursiv
   * Unterstreichen
   * Link hinzufügen
   * Aufzählungsliste hinzufügen
   * Nummerierte Liste hinzufügen

   ![Rich-Text-Symbolleiste im Absatzfeld](assets/rich-text-toolbar-on-paragraph-field.png)


1. <span class="preview">(Optional) Klicken Sie auf das Symbol **Editor erweitern** ![Symbol erweitern](assets/expand-icon.png) in der oberen rechten Ecke des Bearbeitungsfelds für Rich-Text, um es zu vergrößern, fügen Sie Ihre Änderungen hinzu und klicken Sie dann auf **Speichern**.</span>


1. (Optional) Doppelklicken Sie auf ein Feld Verbundener Datensatz , um einem anderen Datensatz verbundene Datensätze oder Objekte hinzuzufügen. Weitere Informationen finden Sie unter [Datensätze verbinden](/help/quicksilver/planning/records/connect-records.md).
1. Drücken Sie die **Eingabetaste** auf der Tastatur oder klicken Sie auf eine Stelle außerhalb einer Zeile, um Ihre Änderungen zu speichern. Die Änderungen werden automatisch gespeichert. Ein Indikator **Gespeichert** wird kurz in der oberen rechten Ecke der Tabellenansicht angezeigt, um anzuzeigen, dass die Änderungen gespeichert wurden.

1. (Optional) Führen Sie einen der folgenden Schritte aus, um Informationen von einem Feld in ein anderes zu kopieren und einzufügen:

   * Kopieren Sie einen oder mehrere vorhandene Werte eines Felds und fügen Sie sie dann in ein Feld desselben Typs in einem anderen Datensatz ein.
   * Klicken Sie auf die Spaltenüberschrift einer Spalte, um sie auszuwählen, und kopieren Sie sie. Klicken Sie dann auf die Spaltenüberschrift einer anderen Spalte, und fügen Sie den Inhalt der kopierten Spalte ein. Die Spalten müssen ähnliche Feldtypen enthalten.
   * Klicken Sie bei gedrückter Umschalttaste auf mehrere Zeilen in einer Tabelle, kopieren Sie die Informationen in die ausgewählten Zeilen, klicken Sie dann auf eine andere Zeile und fügen Sie die ausgewählten Informationen in die neue Zeile und die folgenden Zeilen ein. Dies ist in der Vorschau-Umgebung nicht möglich.
   * Kopieren Sie die Informationen aus einer Zelle, wählen Sie dann mehrere Zellen aus und fügen Sie dieselben Informationen in mehrere Zellen ein. Sie können mehrere Zellen auswählen und dieselben Informationen in mehrere Zellen aus benachbarten Zeilen und Spalten einfügen.
   * Select Die untere rechte Ecke einer bestehenden Zelle, die die Informationen enthält, die Sie kopieren möchten, und dann ziehen Sie sie per Drag-and-Drop über die angrenzenden Zellen, in die Sie dieselben Informationen einfügen möchten. Alle Zellen müssen dieselbe Art von Informationen enthalten.

     ![Ziehbare untere rechte Ecke zum Kopieren und Einfügen in die Tabellenansicht](assets/dragable-lower-right-corner-for-copy-paste-in-table-view.png)

   * Kopieren Sie eine oder mehrere Zellen aus einer externen Quelle (z. B. einer Excel-Datei) und fügen Sie sie dann in einen der folgenden Feldtypen ein:

     * Personenfelder. Es werden nur Felder mit einem Wert unterstützt.
     * Textfelder
     * Select-Felder.
     * Zahlen-, Prozentsatz- und Währungsfelder.

   Es ist nicht möglich, Informationen aus einer externen Quelle zu kopieren und in andere Feldtypen einzufügen, einschließlich der Verbindungsfelder von Workfront oder anderen Anwendungen.

   <!--
    * Workfront Planning connection fields.  
        This is not possible in the Preview environment.
    -->


   >[!NOTE]
   >
   >Beachten Sie Folgendes:
   >
   >* Verwenden Sie die folgenden Tastaturbefehle zum Kopieren und Einfügen von Informationen:
   >   * Kopieren: STRG + C (⌘ + C für Mac)
   >   * Einfügen: STRG + V (⌘ + V für Mac)
   >
   >* Feldwerte können nicht auf der Seite mit den Datensatzdetails kopiert und eingefügt werden. Diese Funktion wird nur in der Tabellenansicht eines Datensatztyps unterstützt.
   >* Feldwerte für die folgenden Feldtypen können nicht kopiert und eingefügt werden:
   >
   >    * Suchfelder, die beim Verbinden von Datensatztypen erstellt werden. Sie können verknüpfte Datensatzfelder kopieren und einfügen. Weitere Informationen finden Sie unter [Verbinden von Datensatztypen](/help/quicksilver/planning/architecture/connect-record-types.md).
   >    * Felder der folgenden Typen: Erstellt von, Erstellt am, Zuletzt geändert von, Zuletzt geändert am
   >* Wenn Sie Verbindungsfelder kopieren und einfügen oder Feldwerte auswählen, müssen die kopierten Werte zuerst in Workfront Planning vorhanden sein.

1. (Optional) Verwenden Sie die folgenden Tastaturbefehle, um das Bearbeiten oder Kopieren und Einfügen von Datensatzinformationen rückgängig zu machen oder wiederherzustellen:

   * STRG + Z (⌘ + Z für Mac), um eine Änderung rückgängig zu machen
   * Strg + Umsch + Z (⌘ + Umsch + Z für Mac), um eine Änderung wiederherzustellen

   >[!TIP]
   >
   >Sie können die Tastaturbefehle mehrmals hintereinander verwenden, um mehrere Änderungen rückgängig zu machen.

1. (Optional) Klicken Sie auf das Menü **Mehr** ![Mehr Menü](assets/more-menu.png) rechts neben dem Datensatznamen und wählen Sie aus den folgenden Optionen:

   * **Anzeigen** oder **In neuer Registerkarte öffnen**: Dadurch wird die Datensatzseite geöffnet.
   * **Link kopieren**: Um einen Link auf die Seite des Datensatzes zu kopieren.
   * **Miniaturansicht bearbeiten**: Zum Hinzufügen einer Miniaturansicht zu einem Datensatz.
     Weitere Informationen finden Sie unter [Hinzufügen einer Miniaturansicht zu einem Datensatz](/help/quicksilver/planning/records/add-thumbnails-to-records.md).
   * **Duplizieren**: Dadurch wird ein identisches Duplikat des Datensatzes erstellt.
   * **Datensatz oberhalb einfügen/Datensatz unterhalb einfügen**: Fügt eine neue Zeile hinzu, damit Sie einen neuen Datensatz hinzufügen können. Dies ist in der Vorschau-Umgebung nicht möglich.
   * **Löschen**: Zum Löschen des Datensatzes. Gelöschte Datensätze werden im Feld „Zuletzt gelöscht“ bis zu 30 Tage lang gespeichert.


### Bearbeiten eines Datensatzes in der Zeitleisten-Ansicht eines Datensatztyps

<!--add another step about drag and drop here when that is available-->

1. Öffnen Sie die Seite „Datensatztyp“ in einer Zeitleisten -Ansicht. Weitere Informationen finden Sie unter [Verwalten der Timeline-Ansicht](/help/quicksilver/planning/views/manage-the-timeline-view.md).

1. Bewegen Sie den Mauszeiger über die Enden der Leiste eines Datensatzes, klicken Sie, ziehen Sie den Rand per Drag-and-Drop zu einem anderen Datum. Dadurch wird automatisch das Start- oder Enddatum des Datensatzes aktualisiert.

   ![Größe ändern in der linken Leiste der Zeitleisten-Ansicht](assets/left-end-bar-handle-to-resize-timeline-view.png)

1. Klicken Sie auf eine Datensatzleiste, halten Sie sie gedrückt und legen Sie sie dann an einer anderen Position ab, um ihre Zeitleiste und Daten zu aktualisieren. Das Start- und Enddatum des Datensatzes werden automatisch aktualisiert.

   >[!IMPORTANT]
   >
   >Wenn das von Ihnen für den Datensatz ausgewählte Start- und Enddatum schreibgeschützt sind, können Sie die Enden einer Datensatzleiste nicht per Drag-and-Drop auf ein anderes Datum ziehen. Sie können beispielsweise die Größe oder Position des Datensatzes in einer Zeitleisten -Ansicht nicht ändern, wenn Sie Such- oder Formelfelder für das Start- und Enddatum eines Datensatzes verwenden. <!--this also repeats in Considerations and in editing in the calendar view; also update there, if this changes-->

1. Klicken Sie auf die Leiste eines Datensatzes, um seinen Detailbereich zu öffnen und alle Felder zu bearbeiten.

   Weitere Informationen finden Sie im Abschnitt [Bearbeiten eines Datensatzes aus der Vorschau des Datensatzes in einer Ansicht](#edit-a-record-from-the-records-preview-in-a-view) in diesem Artikel.

### Bearbeiten eines Datensatzes in der Kalenderansicht eines Datensatztyps

1. Öffnen Sie die Seite „Datensatztyp“ in einer Kalenderansicht. Weitere Informationen finden Sie unter [Kalenderansicht verwalten](/help/quicksilver/planning/views/manage-the-calendar-view.md).
1. (Bedingt) Bewegen Sie den Mauszeiger in der Kalenderansicht über die Enden der Leiste eines Datensatzes und klicken Sie dann auf das gewünschte Datum. Ziehen Sie die Ränder des Datensatzes per Drag-and-Drop an ein anderes Datum. Dadurch wird automatisch das Start- oder Enddatum des Datensatzes aktualisiert.

   ![Leiste am linken Ende der Kalenderansicht, um die Größe zu ändern](assets/left-end-bar-handle-to-resize-calendar-monthly-view.png)

1. Klicken Sie auf eine Datensatzleiste, halten Sie sie gedrückt und legen Sie sie dann an einer anderen Position ab, um ihre Zeitleiste und Daten zu aktualisieren. Das Start- und Enddatum des Datensatzes werden automatisch aktualisiert.

   >[!IMPORTANT]
   >
   >Wenn das von Ihnen für den Datensatz ausgewählte Start- und Enddatum schreibgeschützt sind, können Sie die Enden einer Datensatzleiste nicht per Drag-and-Drop auf ein anderes Datum ziehen. Sie können beispielsweise die Größe des Datensatzes in einer Kalenderansicht nicht ändern oder neu positionieren, wenn Sie Such- oder Formelfelder für das Start- und Enddatum eines Datensatzes verwenden. <!--this also repeats in Considerations and in editing in the timeline view; also update there, if this changes-->

1. Klicken Sie auf die Leiste eines Datensatzes, um seinen Detailbereich zu öffnen und alle Felder zu bearbeiten.

   Weitere Informationen finden Sie im Abschnitt [Bearbeiten eines Datensatzes aus der Vorschau des Datensatzes in einer Ansicht](#edit-a-record-from-the-records-preview-in-a-view) in diesem Artikel.

### Bearbeiten eines Datensatzes aus der Datensatzvorschau in einer Ansicht

{{step1-to-planning}}

1. Klicken Sie auf den Arbeitsbereich, dessen Datensätze Sie bearbeiten möchten

   Der Arbeitsbereich wird geöffnet und die Datensatztypen werden als Karten angezeigt.

1. Klicken Sie auf eine Karte vom Typ Datensatz.

   Die Seite mit dem Datensatztyp wird geöffnet.

1. Klicken Sie in einer beliebigen Ansicht auf den Datensatz

   ODER

   Klicken Sie in der Tabellenansicht auf das Symbol **Details öffnen** ![Detailsymbol öffnen im Feld „Tabellenname“](assets/open-details-icon-in-table-name-field.png) in der ersten Spalte. Die Vorschau des Datensatzes wird in der Ansicht geöffnet.

   ![Detailfeld](assets/details-box.png)

1. (Optional) Klicken Sie auf das Menü **Mehr** rechts neben dem Titel des Datensatzes und dann auf **Umbenennen**. Dadurch wird das Feld aktualisiert, das als Datensatztitel angezeigt wird.

   Der Titel des Datensatzes ist das primäre Feld des Datensatzes, wenn er in einer Tabellenansicht angezeigt wird. Weitere Informationen finden Sie unter [Übersicht über Primäre Felder](/help/quicksilver/planning/fields/primary-field-overview.md).

1. Beginnen Sie mit der Bearbeitung der Feldinformationen in der Vorschau des Datensatzes.

   >[!TIP]
   >
   >  Informationen für die folgenden Felder können nicht bearbeitet werden, da sie schreibgeschützt sind und von Workfront automatisch aktualisiert werden:
   >  
   >  * Nachschlagen von Feldern aus anderen Datensätzen, die durch Verbinden von Datensatztypen erstellt werden. Weitere Informationen finden Sie unter [Verbinden von Datensatztypen](/help/quicksilver/planning/architecture/connect-record-types.md).
   >  * Felder der folgenden Typen: Erstellt von, Erstellt am, Zuletzt geändert von, Zuletzt geändert am, Formelfelder.

1. (Optional) Klicken Sie auf den Farbkreis links neben dem Datensatznamen, um die Datensatzfarbe zu ändern.
Datensätzen werden bei ihrer Erstellung automatisch Farben zugewiesen. Klicken Sie auf **Farbfelder** oder **Benutzerdefiniert**, um eine neue Farbe auszuwählen.

1. (Optional) Klicken Sie auf **Cover hinzufügen**, um dem Datensatz ein Cover-Bild hinzuzufügen. Weitere Informationen finden Sie unter [Hinzufügen eines Titelbilds zu einem Datensatz](/help/quicksilver/planning/records/add-a-cover-image-to-a-record.md).

1. (Optional) Bewegen Sie den Mauszeiger über das Miniaturansichtssymbol und klicken Sie dann auf **Mehr** ![Menü Mehr](assets/more-menu.png) > **Miniaturansicht bearbeiten**, um ein Miniaturbild hinzuzufügen. Weitere Informationen finden Sie unter [Hinzufügen einer Miniaturansicht zu einem Datensatz](/help/quicksilver/planning/records/add-thumbnails-to-records.md).

   Workfront speichert Ihre Änderungen automatisch.

1. (Optional) Klicken Sie auf das Symbol **Echtzeitindikator** ![Echtzeitindikator](assets/real-time-indicator-icon.png) in der oberen rechten Ecke des Vorschaufelds des Datensatzes und aktivieren Sie dann die Einstellung **Mitarbeiter anzeigen**, um die Felder, die von anderen in Echtzeit bearbeitet werden, hervorzuheben.

   In diesem Bereich werden die Namen und Avatare aller Benutzer angezeigt, die gleichzeitig auf den Datensatz zugreifen.

   Wenn die Einstellung deaktiviert ist, werden die Avatare und Namen im Bereich der Echtzeitanzeige aufgelistet und die Felder, die bearbeitet werden, werden nicht hervorgehoben.

   ![Echtzeit-Anzeige - Erweitertes Feld für die Datensatzvorschau](assets/real-time-indicator-expanded-record-preview-box.png)

1. (Optional) Klicken Sie auf das Symbol **Export**-Menü ![Export auf der Seite mit den Datensatzdetails](assets/export-icon-in-record-details-page.png), um die Details des Datensatzes zu exportieren. Weitere Informationen finden Sie unter [Details eines Datensatzes exportieren](/help/quicksilver/planning/records/export-the-record-page.md).

1. (Optional) Klicken Sie auf das Symbol **In neuer Registerkarte öffnen** ![Details in einer neuen Registerkarte öffnen](assets/open-details-in-a-new-tab-icon.png) <!--check the icon; they are changing it--> in der oberen rechten Ecke der Datensatzvorschau, um die Seite des Datensatzes in einer neuen Registerkarte zu öffnen. Fahren Sie mit der Bearbeitung des Datensatzes fort, wie in [Bearbeiten eines Datensatzes auf der Seite des Datensatzes](#edit-a-record-from-the-records-page) in diesem Artikel beschrieben.

### Bearbeiten eines Datensatzes auf der Datensatzseite

{{step1-to-planning}}

1. Klicken Sie auf den Arbeitsbereich, dessen Datensätze Sie bearbeiten möchten

   Der Arbeitsbereich wird geöffnet und die Datensatztypen werden als Karten angezeigt.

1. Klicken Sie auf eine Karte vom Typ Datensatz.

   Die Seite mit dem Datensatztyp wird geöffnet.

1. Führen Sie einen der folgenden Schritte aus:

   * Greifen Sie in jeder Ansicht auf die Vorschau des Datensatzes zu, wie im Abschnitt [Bearbeiten eines Datensatzes aus der Vorschau des Datensatzes in einer Ansicht](#edit-a-record-from-the-records-preview-in-a-view) in diesem Artikel beschrieben, und klicken Sie dann auf das Symbol **In neuer Registerkarte öffnen**![Details in einer neuen Registerkarte öffnen](assets/open-details-in-a-new-tab-icon.png) <!--check the icon; they are changing it--> in der oberen rechten Ecke der Datensatzvorschau, um die Seite des Datensatzes in einer neuen Registerkarte zu öffnen.

   * Bewegen Sie in der Ansicht **Tabelle** den Mauszeiger über den Namen eines Datensatzes und klicken Sie dann auf das Menü **Mehr** ![Mehr Menü](assets/more-menu.png). Klicken Sie dann auf **Ansicht**

     ![Kontextmenü für Datensatzzeile](assets/contextual-menu-for-record-row.png)

     Die Datensatzseite wird geöffnet.

     ![Detailseite](assets/details-page.png)

1. (Optional) Klicken Sie auf das Menü **Mehr** rechts neben dem Titel des Datensatzes und dann auf **Umbenennen**. Dadurch wird das Feld aktualisiert, das als Datensatztitel angezeigt wird.

   Der Titel des Datensatzes ist das primäre Feld des Datensatzes, wenn er in einer Tabellenansicht angezeigt wird. Weitere Informationen finden Sie unter [Tabellenansicht verwalten](/help/quicksilver/planning/views/manage-the-table-view.md).

1. Klicken Sie auf ein bearbeitbares Feld auf der Datensatzseite, um es zu bearbeiten.

   >[!TIP]
   >
   >  Informationen für die folgenden Felder können nicht bearbeitet werden, da sie schreibgeschützt sind und von Workfront automatisch aktualisiert werden:
   >  
   >  * Verknüpfte Felder, die durch Verbinden von Datensatztypen erstellt werden. Weitere Informationen finden Sie unter [Verbinden von Datensatztypen](/help/quicksilver/planning/architecture/connect-record-types.md).
   >  * Felder der folgenden Typen: Erstellt von, Erstellt am, Zuletzt geändert von, Zuletzt geändert am, Formelfelder.

1. (Optional) Klicken Sie auf das Informationssymbol rechts neben einem Feld, in dem es angezeigt wird, um die Beschreibung eines Felds anzuzeigen.
1. (Optional) Klicken Sie auf den Farbkreis links neben dem Datensatznamen, um die Datensatzfarbe zu ändern.
Datensätzen werden bei ihrer Erstellung automatisch Farben zugewiesen. Klicken Sie auf **Farbfelder** oder **Benutzerdefiniert**, um eine neue Farbe auszuwählen.

   ![Farbauswahlfeld für das Feld mit den Datensatzdetails](assets/color-picker-box-for-record-color-in-details-page.png)

1. (Optional) Klicken Sie auf **Cover hinzufügen**, um dem Datensatz ein Cover-Bild hinzuzufügen

   ODER

   Bewegen Sie den Mauszeiger über das vorhandene Titelbild und klicken Sie dann auf das Menü **Mehr** ![Mehr Menü](assets/more-menu.png) > **Hochladen**, um ein neues Titelbild für den Datensatz hinzuzufügen.

   Weitere Informationen finden Sie unter [Hinzufügen eines Titelbilds zu einem Datensatz](/help/quicksilver/planning/records/add-a-cover-image-to-a-record.md).

1. (Optional) Bewegen Sie den Mauszeiger über eine vorhandene Miniaturansicht oder das **Miniaturansichtssymbol** ![Miniaturansichtssymbol aufzeichnen auf der Detailseite](assets/record-thumbnail-icon-on-details-page.png) und klicken Sie dann auf das **Mehr** Menü ![Mehr Menü](assets/more-menu.png) > **Miniaturansicht bearbeiten**, um eine Miniaturansicht für den Datensatz hinzuzufügen.

   Weitere Informationen finden Sie unter [Hinzufügen einer Miniaturansicht zu einem Datensatz](/help/quicksilver/planning/records/add-thumbnails-to-records.md).

   Workfront speichert Ihre Änderungen automatisch.

1. (Optional) Klicken Sie auf das Symbol **Echtzeitindikator** ![Echtzeitindikator](assets/real-time-indicator-icon.png) in der oberen rechten Ecke der Datensatzseite und aktivieren Sie dann die Einstellung **Mitarbeiter anzeigen**, um die Felder hervorzuheben, die von anderen in Echtzeit bearbeitet werden.

   In diesem Bereich werden die Namen und Avatare aller Benutzer angezeigt, die gleichzeitig auf den Datensatz zugreifen.

   Wenn die Einstellung deaktiviert ist, werden die Avatare und Namen im Bereich der Echtzeitanzeige aufgelistet und die Felder, die bearbeitet werden, werden nicht hervorgehoben.

   ![Echtzeit-Anzeige - Erweitertes Feld für die Datensatzvorschau](assets/real-time-indicator-expanded-record-preview-box.png)

1. (Optional) Klicken Sie auf das Symbol **Export**-Menü ![Export auf der Seite mit den Datensatzdetails](assets/export-icon-in-record-details-page.png), um die Details des Datensatzes zu exportieren. Weitere Informationen finden Sie unter [Details eines Datensatzes exportieren](/help/quicksilver/planning/records/export-the-record-page.md).


## Bearbeiten eines Datensatzes aus einem Workfront-Objekt im Planungsabschnitt

Nachdem Sie Datensätze mit Workfront-Objekten verbunden haben, können Sie Workfront-Planungsdatensätze in Workfront im Planungsabschnitt des Objekts bearbeiten.

Weitere Informationen finden Sie unter [Verwalten von Datensatzverbindungen von Workfront-Objekten](/help/quicksilver/planning/records/manage-records-in-planning-section.md).

## Bearbeiten von Einfach- oder Mehrfachauswahl-Feldeinstellungen beim Aktualisieren ihrer Werte

<!--some of this information is also available in Edit fields article - update both when necessary-->

Wenn Sie Informationen in einem Ein- oder Mehrfachauswahlfeld aktualisieren, können Sie dem Feld neue Auswahlmöglichkeiten hinzufügen, ohne das Feld bearbeiten zu müssen.

>[!IMPORTANT]
>
>Die in diesem Abschnitt beschriebene Funktion ist nur in der Tabellenansicht verfügbar. Sie ist nicht in anderen Bereichen verfügbar, in denen Einzel- oder Mehrfachauswahlfelder angezeigt werden.

**BEISPIEL**

Möglicherweise verfügen Sie über ein Feld mit einer einzigen Auswahl namens Status , in dem die Optionen Neu und Geschlossen verfügbar sind, und Sie möchten eine Auswahl für einen Status In Bearbeitung hinzufügen. Sie können die Auswahl hinzufügen, indem Sie einen der folgenden Schritte ausführen:

* Bearbeiten des Felds. Weitere Informationen finden Sie unter [Felder bearbeiten](/help/quicksilver/planning/fields/edit-fields.md)
* Hinzufügen einer neuen Option beim Bearbeiten des Datensatzes in der Tabellenansicht, wie unten beschrieben.

So fügen Sie beim Bearbeiten eines Datensatzes einem vorhandenen Auswahlfeld eine neue Auswahl hinzu:

1. Wechseln Sie zu einer Seite vom Typ Datensatz und öffnen Sie die Tabellenansicht.
1. Fügen Sie das Einzel- oder Mehrfachauswahlfeld, dem Sie eine Auswahl hinzufügen möchten, in der Tabellenansicht als neue Spalte hinzu. Weitere Informationen finden Sie unter [Felder erstellen](/help/quicksilver/planning/fields/create-fields.md).
1. Beginnen Sie mit der Inline-Bearbeitung des Felds, indem Sie auf die Zelle für das Feld doppelklicken.
1. Geben Sie den Namen der Auswahl ein, die Sie hinzufügen möchten, und klicken Sie dann auf **Auswahl hinzufügen**.

   ![Auswahl im Einzelauswahlfeld in der Tabellenansicht hinzufügen](assets/add-choice-in-table-view-for-single-select-field.png)

   Die neue Auswahl wird sofort zum Feld für die Einzelauswahl hinzugefügt.

   Jeder Auswahl wird außerdem ein neuer Auswahlwert hinzugefügt. Sie können die Auswahlwerte in API-Aufrufen oder anderen Integrationen verwenden. Weitere Informationen finden Sie unter [Felder erstellen](/help/quicksilver/planning/fields/create-fields.md).


