---
title: Verwalten der Listenansicht in Adobe Workfront Planning
description: In Adobe Workfront Planning können Sie Objekte und deren Felder in einer Listenansicht anzeigen, wenn Sie auf der Seite „Verbundene Datensätze“ eines Datensatzes darauf zugreifen. Dieser Artikel beschreibt, wie Sie eine Listenansicht auf der Seite „Verbundene Datensätze“ eines Datensatzes erstellen oder bearbeiten können.
feature: Workfront Planning
role: User
author: Alina
recommendations: noDisplay, noCatalog
exl-id: 1c7e6973-6e9e-4c93-9d3b-89ed90df9d14
last-update: 2026-04-01T18:23:03.000Z
git-commit-file: c04fc32836179ccbd80a7de3978493caf8ba8670
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
subfeature_v2:
  - id: eb361af2-3e4f-4a79-b5f3-7a344ac5794c
    internal-label: Workfront Planning
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 0fb59b076246dd328033f7e30c33249676749018
workflow-type: tm+mt
source-wordcount: '2189'
ht-degree: 1%
---

# Verwalten der Listenansicht in Adobe Workfront Planning

<!--
although list views in Planning are very similar to Workfront enhanced lists, keep this one separate with all the information, because of Planning standalone; some information here is also duplicated in this main Glist article: help/quicksilver/workfront-basics/navigate-workfront/use-lists/enhanced-lists.md
-->

<!--If the List view in Project connected pages and request forms stays the same after GTable rolls out - keep this as the List view and change the Table view to "Table redesigned view" for now; keep it "the table view" there for later-->

<span class="preview">Die auf dieser Seite hervorgehobenen Informationen beziehen sich auf Funktionen, die noch nicht allgemein verfügbar sind. Sie ist nur in der Vorschau -Umgebung für alle Kunden verfügbar. Nach der Veröffentlichung in der Vorschau sind dieselben Funktionen auch monatlich in der Produktionsumgebung für Kunden verfügbar, die schnelle Versionen aktiviert haben. </span>

<span class="preview">Informationen zu Schnellversionen finden Sie unter [Aktivieren oder Deaktivieren von Schnellversionen für Ihre Organisation](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>

{{planning-important-intro}}

In Adobe Workfront Planning können Sie Objekte in der Listenansicht in den folgenden Bereichen anzeigen:

* Eine Seite mit verbundenen Datensätzen für Projekte im Detailbereich eines Datensatzes

  ![Projekte auf der Seite „Verbundene Datensätze“ in der Listenansicht](assets/projects-on-connected-records-page-list-view.png)

* Eine Liste von Anfrageformularen auf der Ebene des Datensatztyps

  ![Anfrageformulare in der Listenansicht](assets/request-forms-in-list-view.png)

In diesem Artikel wird beschrieben, wie Sie in Workfront Planning eine Listenansicht navigieren, erstellen oder bearbeiten können.

Informationen zu allen anderen in Workfront Planning verfügbaren Ansichten finden Sie unter [Datensatzansichten verwalten](/help/quicksilver/planning/views/manage-record-views.md).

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
   </td> </tr>

<tr> 
   <td role="rowheader"><p>Adobe Workfront-Lizenz</p></td> 
   <td><p>Workflow Light oder höher</p>
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Adobe Planning-Lizenz</p></td> 
   <td><p> Planning Standard zum Erstellen und Löschen von Ansichten</p>
   <p>Planender oder höher zum Aktualisieren von Ansichtselementen</p>
   <p><b>NOTIZ</b><p>
   <p>Nicht alle Kunden verfügen über Lizenzen für Planning Contributor</p>
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Konfiguration der Zugriffsebene</p></td> 
   <td> <p>Sie müssen der Zugriffsebene sowohl einen Workflow- als auch einen Planning-Lizenztyp hinzufügen, wenn Sie sowohl einen Workflow als auch ein Planning-Paket haben</p>   
</td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Objektberechtigungen</p></td> 
   <td>   <p>Verwalten der Berechtigungen für eine Ansicht</p>  
   <p>Anzeigeberechtigungen für eine Ansicht, um die Anzeigeeinstellungen vorübergehend zu ändern oder zu duplizieren</p> </td> 
  </tr>

</tbody> 
</table>

Weitere Informationen zu Zugriffsanforderungen für Workfront finden Sie unter [Zugriffsanforderungen in der Dokumentation zu Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++ 

## Überlegungen zu Listenansichten

* Beachten Sie Folgendes für die Listenansicht der verbundenen Datensätze:

  * Sie können Projekte nur in der Listenansicht auf der Seite „Verbundene Datensätze“ eines Datensatzes anzeigen. Die Listenansicht ist für kein anderes Objekt oder keinen anderen Datensatztyp auf einer verbundenen Datensatzseite verfügbar.

  Informationen zum Erstellen einer verbundenen Datensatzseite finden Sie unter [Hinzufügen einer verbundenen Datensatzseite zu einem Datensatz](/help/quicksilver/planning/records/add-a-connected-records-page-to-a-record.md).
  * Bevor Sie eine Listenansicht auf einer verbundenen Datensatzseite eines Datensatzes anzeigen können, müssen Sie Workfront-Projekte mit Planungs-Datensatztypen verbinden. Weitere Informationen finden Sie unter [Verbinden von Datensatztypen](/help/quicksilver/planning/architecture/connect-record-types.md).
  * Sie können mehrere Listenansichten für Projekte auf der Seite „Verbundene Datensätze“ eines Datensatzes erstellen.

* Beachten Sie Folgendes für die Listenansicht der Anfrageformulare:

  * Sie können keine zusätzlichen Listenansichten für Planungsanfrageformulare erstellen oder bearbeiten. Workfront erstellt für Anfrageformulare eine Listenansicht. <!--this will change-->

    Weitere Informationen zu Anfrageformularen finden Sie unter [Erstellen und Verwalten eines Anfrageformulars in Adobe Workfront Planning](/help/quicksilver/planning/requests/create-request-form.md).
* Je nachdem, wo er angezeigt wird, enthält nicht jede Listenansicht alle in diesem Artikel beschriebenen Elemente.

## Verwalten einer Listenansicht {#manage-a-list-view}

>[!NOTE]
>
>Nicht alle Bereiche, die in einer Listenansicht angezeigt werden, weisen alle in diesem Abschnitt beschriebenen Elemente auf.

Workfront Planning-Listenansichten ähneln den erweiterten Listen von Workfront. Die meisten Elemente aus erweiterten Ansichten sind auch in Listenansichten in Workfront Planning vorhanden.

Weitere Informationen finden Sie unter [Erweiterte Listen verwenden](/help/quicksilver/workfront-basics/navigate-workfront/use-lists/enhanced-lists.md).

<!--
Removed - more direct steps below: 
{{step1-to-planning}}

1. (Conditional) To access a projects connected page, do the following: 

    1. Click a workspace card, then click a record type card. 
    1. From any view, click the name of a record to open the record's preview or details page. 
    1. Add a **Connected records page** for connected projects as described in the article [Add a Connected records page to a record](/help/quicksilver/planning/records/add-a-connected-records-page-to-a-record.md).

    The Connected records page displays projects connected to the record in the list view. 

    ![Projects on connected records page in list view](assets/projects-on-connected-records-page-list-view.png)

1. (Conditional) To access a list of request forms, do the following: 

    1. {{step1-to-planning}}

    1. (Conditional) To access a projects connected page, do the following: 

    1. Click a workspace card, then click a record type card.
    1. Click the **More** menu ![More menu](assets/more-menu.png) to the right of the record name in the header, then click **Manage request forms**.

        A list of request forms displays.

-->

1. Navigieren Sie zu einer Listenansicht in einem der folgenden Bereiche:

   * Eine Seite mit verbundenen Datensätzen für Projekte im Detailbereich eines Datensatzes
   * Die Seite mit den Anforderungsformularen eines Datensatztyps

   >[!TIP]
   >
   ><span class="preview">Die Anzahl der Elemente in der Liste wird links neben dem Feld „Schnellsuche“ oben rechts in der Liste angezeigt. Die Zahl entspricht der Anzahl der angezeigten Elemente mit Filtern, die auf die Liste angewendet wurden. Elemente, für die Sie keine Anzeigeberechtigung haben, werden nicht gezählt. </span>


1. (Bedingt) Führen Sie einen der folgenden Schritte aus, wenn verfügbar, um die Listenansicht zu ändern:

   1. Erweitern Sie das Dropdown-Menü „Ansichten“ in der linken oberen Ecke der Liste, um eine andere Ansicht auszuwählen, oder klicken Sie auf **Neue Ansicht** und erstellen Sie eine andere.

      Ansichten werden in einem der folgenden Abschnitte angezeigt:

      * **Systemansichten**, erstellt von Workfront.
      * **Freigegebene Ansichten**, für Sie von anderen freigegeben.
      * **Meine Ansichten**, von Ihnen erstellt.

      >[!TIP]
      >
      >Ansichten werden im gesamten System gemeinsam genutzt. Wenn Sie eine Projektansicht für einen Datensatztyp erstellen, können Sie sie für andere Datensatztypen anzeigen, die verbundene Projekte anzeigen.
      ><span class="preview">Sie können benutzerdefinierte Abschnitte für Ihre Ansichten erstellen. Weitere Informationen finden Sie unter [Datensatzansichten verwalten](/help/quicksilver/planning/views/manage-record-views.md). </span>

   1. Bewegen Sie den Mauszeiger über den Namen einer vorhandenen Ansicht und klicken Sie auf das Menü **Mehr** ![Mehr Menü](assets/more-menu.png). Klicken Sie dann je nach der Art der Ansichten, auf die Sie zugreifen, auf eine der folgenden Optionen:
      * **Umbenennen**, um der Ansicht einen neuen Namen zu geben. Dies ist nur für **Meine Ansichten** verfügbar.
      * **Freigeben**, um die Ansicht für andere freizugeben. Wenn jemand eine Ansicht für Sie freigibt, wird sie im Bereich **Freigegebene Ansichten** des Dropdown-Menüs „Ansichten“ angezeigt. Verfügbar für **Meine Ansichten** und **Freigegebene Ansichten**.
      * **Löschen**, um die Ansicht zu löschen. Nicht verfügbar für **Systemansichten**.
      * <span class="preview">**Kopieren**, um die Ansicht zu kopieren.</span>
      * **Mit Voreinstellungen kopieren** <span class="preview">oder **Mit meinen Änderungen kopieren**</span>, um die Ansicht mit den von Ihnen vorgenommenen Änderungen zu kopieren, anstatt die ursprüngliche Ansicht zu kopieren, die für Sie freigegeben wurde. Dies ist nur in **Systemansichten** und **Freigegebenen Ansichten** verfügbar.
      * <span class="preview">In Abschnitt verschieben, um die Ansicht in einen vorhandenen oder einen von Ihnen erstellten Abschnitt zu verschieben. Weitere Informationen finden Sie unter [Datensatzansichten verwalten](/help/quicksilver/planning/views/manage-record-views.md). </span>



      >[!NOTE]
      >
      >* Sie müssen über Verwaltungsberechtigungen für eine Ansicht verfügen, um sie bearbeiten, freigeben oder löschen zu können.
      >
      >* Sie können keine Systemansichten ändern.
      >
      >* Sie können eine Ansicht, die für Sie freigegeben wurde und für die Sie nur über die Berechtigung zum Anzeigen verfügen, zurücksetzen, nachdem Sie sie geändert haben, um ihre ursprünglichen Voreinstellungen wiederherzustellen. Alternativ können Sie sie mit Ihren Änderungen kopieren und die Kopie freigeben. Weitere Informationen finden Sie unter [Erweiterte Listen verwenden](/help/quicksilver/workfront-basics/navigate-workfront/use-lists/enhanced-lists.md).

   1. Klicken Sie auf das Symbol **Filter**![Filtersymbol](assets/filter-icon.png), um einen Filter zur Ansicht hinzuzufügen. Die Ergebnisse werden sofort in der Liste gefiltert. Filter können nicht gespeichert und benannt werden. Filter werden gespeichert, wenn Sie in Zukunft auf die Seite zugreifen, und sie sind Teil freigegebener Ansichten.

      >[!TIP]
      >
      >* Um einen personalisierten Filter anzuwenden, wählen Sie eine der folgenden Optionen für einen Feldwert aus:
      >
      >   * **Ich (angemeldeter Benutzer)**, um auf den angemeldeten Benutzer in Feldern zu verweisen, die auf Benutzer verweisen.
      >
      >   * **Meine Teams** oder **Mein Haupt-Team**, um auf Ihre Teams in Feldern zu verweisen, die auf Teams verweisen.
      >
      >   * **Meine Gruppen** oder **Meine Hauptgruppe**, um auf Ihre Gruppen in Feldern zu verweisen, die auf Gruppen verweisen.
      >
      >   * **Mein Unternehmen**, um auf Ihr Unternehmen in Feldern zu verweisen, die auf Unternehmen verweisen.
      > 
      >   * **Meine Rollen** oder **Meine primäre Rolle**, um auf Ihre Aufgabengebiete in Feldern zu verweisen, die auf Rollen verweisen.
      <!--
        >* <span class="preview">When you filter by date, you can apply relative dates to make the filter more flexible. The results update every time the view loads without having to modify the filter. Choose from the following relative dates: </span>
        >
        >    <div class="preview">
        >
        >   * **Is today**
        >   * **Is yesterday**
        >   * **Is tomorrow**
        >   * **Is this month**
        >   * **Is last month**
        >   * **Is next month**
        >
        >  </div>
        -->

   1. Klicken Sie auf das Symbol **Spalten** ![Spalten](assets/columns-icon.png), um auszuwählen, welche Spalten in der Ansicht angezeigt oder ausgeblendet werden sollen.
   1. Bewegen Sie den Mauszeiger über den Namen einer Spalte, klicken Sie dann links neben dem Spaltennamen auf den Abwärtspfeil und dann auf eine der folgenden Aktionen:
      * **Umbenennen**, um eine **benutzerdefinierte Kennzeichnung** für die Spalte hinzuzufügen. Der Name des Originalfelds in Workfront ändert sich nicht.
      * **Sortieren**, um die Liste nach dem ausgewählten Feld zu sortieren. Ein Sortiersymbol, das die Sortierrichtung angibt, wird der Spaltenüberschrift hinzugefügt.
   1. Klicken Sie auf die Kopfzeile einer Spalte und ziehen Sie sie per Drag-and-Drop an eine andere Position in der Liste.

      Die erste Spalte kann nicht verschoben werden.
   1. Klicken Sie auf das Symbol **+** in der oberen rechten Ecke der Liste, um Spalten zur Liste hinzuzufügen oder daraus zu entfernen, und klicken Sie dann auf **Speichern**.

      Der **Spalten-Manager** wird geöffnet.

      Sie können der Listenansicht nur vorhandene Felder hinzufügen.
      Sie können das primäre Feld in der Listenansicht, die in der ersten Spalte angezeigt wird, nicht entfernen.

   1. Klicken Sie auf das Symbol **Zellen formatieren** ![Symbol zum Formatieren von Zellen](assets/format-cells-icon.png). Das Feld **Format** wird geöffnet. <!--change the name of the box when they update it-->
      Gehen Sie folgendermaßen vor:

      1. Klicken Sie auf **Bedingung hinzufügen**.
      1. Wählen Sie in der Zeile **If** ein Feld aus, wählen Sie einen Feldwert aus und fügen Sie einen Modifikator hinzu. Die Modifikatoren ändern sich je nach ausgewähltem Feldtyp.

         >[!TIP]
         >
         >Für bedingte Formatierung sind nur in der Listenansicht sichtbare Felder verfügbar.

      1. (Optional) Anstatt einen Feldwert hinzuzufügen, klicken Sie auf das Symbol **Mit einem anderen Feld vergleichen**![Mit einem anderen Feld vergleichen](assets/compare-to-another-field-icon.png) und wählen Sie ein Feld aus, dessen Wert Sie mit dem Wert des ausgewählten Felds vergleichen möchten. Sie können beispielsweise die Felder Projektbesitzer und Projektsponsor vergleichen.

         >[!TIP]
         >
         >Für bedingte Formatierung sind nur in der Listenansicht sichtbare Felder verfügbar. Die verglichenen Felder müssen vom gleichen Typ sein.

      1. (Optional) Klicken Sie in der Zeile **If** auf **Bedingung hinzufügen**, um derselben Regel weitere Bedingungen hinzuzufügen.

         >[!TIP]
         >
         >Sie können einer Bedingungsregel bis zu 10 Bedingungen hinzufügen und Sie können bis zu 20 Regeln für ein Feld hinzufügen.

      1. Klicken Sie auf den **Or**-Connector zwischen den Bedingungen, um zu **And** zu wechseln und anzugeben, dass mehrere Bedingungen gleichzeitig erfüllt sein müssen. **Or** ist der Standard-Connector.
      1. Wählen Sie in der Zeile **Format** ein Feld aus, um anzugeben, welche Spalte formatiert werden soll. <!--edit this area, if it changes names??-->
      1. (Optional) Klicken Sie auf das Symbol **Farbkreis** ![Farbkreissymbol](assets/color-circle.png) neben dem ausgewählten Feld, um es zu erweitern und eine andere Farbe im Bereich **Zellfüllung** auszuwählen, um die Farbe des Hintergrunds in einer Zelle zu ändern, oder wählen Sie eine Farbe aus dem Bereich **Textfarbe** aus, um die Farbe des Textes in einer Zelle zu ändern.
      1. Klicken Sie auf das Symbol **Textformat** ![Textformatsymbol](assets/text-format-icon.png) und wählen Sie eine der folgenden Optionen aus, um den Text in einer Zelle zu formatieren:
         * Fett
         * Kursiv

      1. Aktivieren Sie die Einstellung **Auf Zeile anwenden**, um die Formatierung auf die gesamte Zeile des Felds anzuwenden, das die Bedingungen erfüllt.
      1. (Optional) Klicken Sie im Feld **Format** auf **Bedingung hinzufügen**, um eine weitere Regel für ein anderes Feld hinzuzufügen, und wiederholen Sie dann die obigen Schritte.
      1. (Optional) Klicken Sie auf **Alle löschen**, um alle Formatierungen zu entfernen.
      1. Klicken Sie außerhalb des Felds **Format**, um es zu schließen.

         Dadurch gelangen Sie zurück zur Listenansicht.
         Die Formatierung wird sofort auf die Listenansicht angewendet.
         Neben dem Symbol **Zellen formatieren** befindet sich ein blauer Punkt, um anzugeben, dass auf die Ansicht eine besondere Formatierung angewendet wurde.

   1. (Optional) Klicken Sie auf das Symbol **Gruppierung** ![Gruppierungssymbol](assets/grouping-icon.png), um Elemente in der Liste nach einem gemeinsamen Feld zu gruppieren. Wählen Sie eine der Optionen aus oder verwenden Sie die Suchleiste, um ein Feld zu finden.

      Das Feld muss eine Spalte in der Liste sein, bevor Sie es gruppieren können. Nicht alle Feldtypen können für Gruppierungen verwendet werden.

   1. Klicken Sie auf das Symbol **Zeilenhöhe** ![Zeilenhöhensymbol](assets/row-height-icon.png), um die vertikale Länge einer Zeile zu aktualisieren. Wählen Sie aus den folgenden Optionen:

      * Kurz
      * Standard. Dies ist die Standardauswahl.
      * Mittel
      * Groß

      <!--leave these here, although they duplicate for Enhanced lists in Workfront-->

1. (Optional) Fügen Sie ein Keyword in das Suchfeld in der oberen rechten Ecke der Liste ein, um nach einem Element zu suchen.

   Elemente, die mit Ihrem Suchbegriff übereinstimmen, werden in der Liste hervorgehoben.

   <span class="preview">Die Liste wird so gefiltert, dass nur die Elemente angezeigt werden, die der Suche entsprechen. </span>

1. (Optional und bedingt) Führen Sie einen der folgenden Schritte aus, um auf der Seite „Mit Projekten <!--change projects to items here when more items will display in the Glist--> verbunden“ weitere Elemente zur Liste hinzuzufügen und sie automatisch mit dem ausgewählten Datensatz zu verbinden:

   * Klicken Sie oben rechts in der Liste auf **Datensätze verbinden**, um vorhandene Elemente hinzuzufügen.
   * Klicken Sie unten in der Liste auf **Neue Zeile**, um neue Elemente hinzuzufügen.
1. Klicken Sie auf den Namen eines Elements in der Liste, um es in einer anderen Browser-Registerkarte zu öffnen.
1. Doppelklicken Sie in eine Zelle der Liste, um die Informationen eines Felds zu bearbeiten, und drücken Sie dann die Eingabetaste, um die Änderungen zu speichern.

   Einige Felder sind schreibgeschützt. Beispielsweise ist der Bereich Prozent abgeschlossen eines Projekts ein Feld, das vom System berechnet wird, und Sie können ihn nicht manuell bearbeiten.

1. (Bedingt) Verwenden Sie für Felder vom Typ „Auswählen“ Ihre Tastaturpfeile, um durch die Liste der Optionen zu navigieren, und drücken Sie dann die Leertaste, um die richtige Auswahl auszuwählen.

   Verwenden Sie die Zeile **Suchen** in „Feldtypen auswählen“, um die richtige Option zu finden.

   Wenn keine Ergebnisse gefunden werden, können Sie neue Optionen direkt aus der Feldzelle hinzufügen. Diese Funktion ist möglicherweise nicht in allen Listen verfügbar.

1. Bewegen Sie den Mauszeiger über den Namen eines Elements in der Liste und klicken Sie auf das Menü **Mehr** [Mehr Menü](assets/more-menu.png) und klicken Sie auf **Anzeigen**, um das Element in einer anderen Registerkarte zu öffnen

   ODER

   Select ein oder mehrere Elemente an. Beachten Sie die Aktionsleiste unten in der Liste und klicken Sie dann auf eine der folgenden Aktionen, sofern verfügbar.

   Klicken Sie je nachdem, aus welchem Bereich Sie auf die Listenansicht zugreifen, auf eine der folgenden Optionen:

   * **Löschen** zum Löschen des Elements. Durch das Löschen eines Projekts wird es vom Datensatz getrennt und in den Papierkorb von Workfront verschoben. Workfront-Administratoren können gelöschte Projekte bis zu 30 Tage nach dem Löschen wiederherstellen. Beim Löschen eines Formulars werden die Anfragen oder Datensätze, die beim Senden des Formulars erstellt wurden, nicht gelöscht.
   * **Verbindung trennen** auf der Seite „Verbundene Projekte“, um ein Projekt vom Datensatz zu trennen. Wenn Sie ein Projekt trennen, werden es und alle Werte seiner Suchfelder aus dem aktuellen Datensatz entfernt.

     ![Aktionsleiste in der Listenansicht der verbundenen Datensätze](assets/actions-bar-connected-records-page-list-view.png)

   * **Formular bearbeiten**: Öffnet ein Planungsanfrageformular und ermöglicht die Bearbeitung.
   * **Veröffentlichung aufheben**: Hebt die Veröffentlichung eines Anfrageformulars auf. Dadurch wird das Formular aus dem Bereich Anfragen entfernt, und Benutzende können diesem Datensatztyp keine Anfragen mehr hinzufügen.
   * **Freigeben**: Öffnet das Feld „Freigeben“ für ein Anfrageformular, in dem Sie Daten für andere freigeben können.
   * **Link kopieren**: Kopiert einen Link in ein Planungsanfrageformular, damit Sie ihn für andere Benutzer freigeben können. Wenn das Formular öffentlich freigegeben ist, können Sie den Link für Personen außerhalb von Workfront Planning freigeben.

     ![Aktionsleiste in der Liste der Planungsanfragen](assets/actions-bar-in-inake-forms-list.png)



