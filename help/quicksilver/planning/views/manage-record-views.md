---
title: Datensatzansichten verwalten
description: Bei Verwendung von Adobe Workfront Planning können Sie Datensätze in einer Tabellen-, Timeline- oder Kalenderansicht anzeigen. In diesem Artikel wird beschrieben, wie Sie eine Ansicht erstellen und eine vorhandene bearbeiten können.
author: Alina
feature: Workfront Planning
role: User, Admin
recommendations: noDisplay, noCatalog
exl-id: 77342724-0182-4134-903b-4428d54cdceb
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/Uq0-7VfCb4nKr2xCXKmtJgwh0q-0iwTfu8mP2DgVBSU'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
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
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 0fb59b076246dd328033f7e30c33249676749018
workflow-type: tm+mt
source-wordcount: '1653'
ht-degree: 5%
---
# Verwalten von Eintragsansichten

<span class="preview">Die hervorgehobenen Informationen auf dieser Seite beziehen sich auf Funktionen, die noch nicht allgemein verfügbar sind. Sie ist nur in der Vorschau -Umgebung für alle Kunden verfügbar. Nach der Veröffentlichung in der Vorschau sind dieselben Funktionen auch monatlich in der Produktionsumgebung für Kunden verfügbar, die schnelle Versionen aktiviert haben. </span>

<span class="preview">Informationen zu Schnellversionen finden Sie unter [Aktivieren oder Deaktivieren von Schnellversionen für Ihre Organisation](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>


{{planning-important-intro}}

Nachdem Sie im Adobe Workfront-Planungsbereich einen Datensatztyp ausgewählt haben, können Sie alle Datensätze dieses Typs auf verschiedene Arten anzeigen.

Sie können Datensätze in Ansichten verschiedener Formate anzeigen, sodass Sie Informationen so untersuchen und verstehen können, wie es für Sie am besten geeignet ist. Egal, ob Sie einen strukturierten Überblick, eine chronologische Geschichte, ein datumsbasiertes Layout oder eine einfache scrollbare Liste wünschen, jede Ansicht bietet eine einzigartige Perspektive.

Datensätze können in den folgenden Ansichten angezeigt werden:

* Tabelle

  Weitere Informationen finden Sie unter [Tabellenansicht verwalten](/help/quicksilver/planning/views/manage-the-table-view.md).

* Timeline

  Weitere Informationen finden Sie unter [Verwalten der Zeitleisten-Ansicht](/help/quicksilver/planning/views/manage-the-timeline-view.md).

* Kalender

  Weitere Informationen finden Sie unter [Kalenderansicht verwalten](/help/quicksilver/planning/views/manage-the-calendar-view.md).

* Liste

  Sie können Datensätze auf einer verbundenen Datensatzseite in einer Listenansicht anzeigen.

  >[!IMPORTANT]
  >
  >Sie können keine Listenansicht auf eine Liste von Datensätzen auf einer Datensatztypseite anwenden. Sie können eine Listenansicht nur auf einer Seite „Verbundener Datensatz“ eines Datensatzes auf eine Liste verbundener Projekte anwenden. <!--this will change-->

  Weitere Informationen finden Sie in den folgenden Artikeln:

  * [Hinzufügen einer Seite „Verbundene Einträge“ zu einem Eintrag](/help/quicksilver/planning/records/add-a-connected-records-page-to-a-record.md)
  * [Verwalten der Listenansicht](/help/quicksilver/planning/views/manage-the-list-view.md)

In diesem Artikel werden die folgenden Informationen zu Datensatzansichten beschrieben:

* [Ansicht erstellen und bearbeiten](#create-or-edit-record-views)
* [Echtzeit-Präsenzindikatoren in einer Ansicht aktivieren](#enable-the-real-time-presence-indicator-in-a-view)
  <!--* [Add a view as a favorite](#add-a-view-as-a-favorite) - not possible yet-->

Weitere Informationen zum Verwalten von Workfront Planning-Datensatzansichten finden Sie in den folgenden Artikeln:

* [Löschen von Eintragsansichten](/help/quicksilver/planning/views/delete-record-views.md)
* [Duplizieren von Eintragsansichten](/help/quicksilver/planning/views/duplicate-record-views.md)
* [Freigeben von Ansichten](/help/quicksilver/planning/access/share-views.md)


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
   <td><p> Standard to create and delete views</p>
   <p>Contributor or higher to update view elements</p>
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
   <td>   <p>Manage permissions to a view</p>  
   <p>View permissions to a view to temporarily change the view settings or to duplicate it</p> </td> 
  </tr> 
<tr>
   <td role="rowheader"><p>Layout template</p></td>
   <td> Users with a Light or Contributor license must be assigned a layout template that includes Planning.
   <p>Standard users and System Administrators have the Planning areas enabled by default.</p></div></li></ul>
</td>
  </tr>
</tbody> 
</table>
-->

## Überlegungen beim Arbeiten mit Datensatzansichten

* Die Ansichten in Workfront Planning sind vom Datensatztyp abhängig. Es ist nicht möglich, dieselbe Ansicht auf zwei verschiedene Datensatztypen anzuwenden.
* Ansichten, die Sie erstellen, sind nur für Sie und die Benutzer sichtbar, für die Sie die Ansichten freigeben.
* Wenn Sie eine Ansicht ändern oder löschen, wird sie für alle Benutzenden geändert und gelöscht, die über Berechtigungen für die Ansicht verfügen.
* Jeder Benutzer kann maximal 100 Ansichten erstellen. Sie können für einen Datensatztyp mehr als 100 Ansichten anzeigen, aber ein Benutzer kann nur 100 Ansichten erstellen.
* Obwohl einige Ansichtselemente auf mehrere Ansichten für denselben Datensatz angewendet werden können, sind sie für jede Datensatzansicht eindeutig:

  * Filter
  * Sortieren (für die Tabellenansicht)
  * Zeilenfarben (für die Tabellenansicht)
  * Felder (für die Tabellenansicht)
  * Aufschlüsselung (für die Zeitleisten-Ansicht)
  * Gruppierung (für die Tabellen- und Zeitleisten-Ansichten)
  * Darstellung der Leiste (für die Zeitleisten- und Kalenderansichten)
  * Zeilenhöhe (für die Tabelle und die monatliche Kalenderansicht)

  Wenn Sie beispielsweise einen Filter in einer Tabellenansicht erstellen, sind die Filterergebnisse nur in der ausgewählten Ansicht (der Tabellenansicht) sichtbar und nicht in allen Ansichten, die mit dem Datensatztyp verknüpft sind.

  >[!TIP]
  >
  >Einige Ansichtselemente sind nicht für alle Ansichten verfügbar.

<div class="preview">

* Datensatzansichten sind standardmäßig in die folgenden Abschnitte unterteilt:

  * **Meine Ansichten**: Von Ihnen erstellte Ansichten.
  * **Freigegebene Ansichten**: Ansichten, die von anderen für Sie freigegeben wurden.
  * **Systemansichten**: Vom System erstellte Ansichten. Systemansichten sind nur für Listenansichten verfügbar.

  Standardansichtsabschnitte können nicht umbenannt oder geändert werden.

* Sie können benutzerdefinierte Abschnitte für Ihre Ansichten erstellen und Ihre Ansichten oder die mit Ihnen geteilten Ansichten in die benutzerdefinierten Abschnitte verschieben. Sie können keine Systemansichten in eine benutzerdefinierte Ansicht verschieben.

</div>


## Ähnlichkeiten und Unterschiede zwischen Datensatzansichten

Die folgende Tabelle zeigt die Ähnlichkeiten und Unterschiede zwischen der Tabellen-, Timeline- und Kalenderansicht:

<!--some of these are NOT available right now; if you make this public, comment out the ones not there-->

| Funktion | Tabellenansicht | Timeline-Ansicht | Kalenderansicht | Listenansicht |
|-----------------------------------------------------------------------|------------|---------------|--------------|---------|
| Anzeigen von Datensätzen in einem Tabellenformat | ✓ |              | | ✓ |
| Alle Felder als Spalten in einer Tabelle oder Liste anzeigen | ✓ |              |    | ✓ |
| Felder (oder Spalten) ein- oder ausblenden | ✓ |               |    | ✓ |
| Feldwerte für jeden Datensatz bearbeiten | ✓ |               |             | ✓ |
| Datensätze als neue Zeilen in der Ansicht hinzufügen | ✓ |               |        | ✓ |
| Felder als neue Spalten in der Ansicht hinzufügen | ✓ |               |         | ✓ |
| Zeilen aus einer externen Liste kopieren und in eine Tabelle einfügen | ✓ |               |          | ✓ |
| Anzeigen von Datensätzen in einer Zeitleiste |            | ✓ |             |  |
| Datensätze filtern | ✓ | ✓ | ✓ | ✓ |
| Anzeigen von Datensätzen in einem Kalender |           |              | ✓ |  |
| Datensätze gruppieren | ✓ | ✓ |  |  |
| Einträge sortieren | ✓ |              |  | ✓ |
| Farbcode-Datensätze | ✓ | ✓ | ✓ |  |
| Farbgruppierungen |           | ✓ |  |  |
| Nach bestimmten Datensätzen suchen | ✓ | ✓ |  | ✓ |
| Ansicht für andere freigeben | ✓ | ✓ | ✓ | ✓ |
| Öffnet die Datensatzseite aus der Ansicht | ✓ | ✓ |    | ✓ |
| Anzeigen von Datensätzen nach Jahr und Quartal |           | ✓ |    |  |
| Datensätze nach Monat anzeigen |           | ✓ | ✓ |  |
| Datensätze nach Woche anzeigen |           |               | ✓ |  |
| Exportieren von Informationen aus einer Ansicht | ✓ |               |    |  |
| Im Vollbildmodus anzeigen | ✓ | ✓ | ✓ |  |
| Erstellen von Datensätzen in der Ansicht | ✓ | ✓ | ✓ | ✓ |
| Datensätze nach ihren Verbindungen aufschlüsseln |          | ✓ |    |  |
| Ansicht kopieren oder duplizieren | ✓ | ✓ | ✓ | ✓ |
| <span class="preview">Benutzerdefinierte Abschnitte anzeigen</span> | ✓ | ✓ | ✓ | ✓ |

## Ansichten erstellen oder bearbeiten {#create-or-edit-views}

Die Informationen in diesem Abschnitt gelten für die folgenden Ansichtstypen:

* Tabelle
* Timeline
* Kalender

Weitere Informationen zu Listenansichten finden Sie unter [Verwalten der Listenansicht](/help/quicksilver/planning/views/manage-the-list-view.md).

{{step1-to-planning}}


1. Klicken Sie auf die Karte eines Arbeitsbereichs.

   Der Arbeitsbereich wird geöffnet und die Datensatztypen werden als Karten angezeigt.

1. Klicken Sie auf eine Karte vom Typ Datensatz.

   Die Seite mit dem Datensatztyp wird geöffnet.

   Standardmäßig werden alle Datensätze des ausgewählten Typs in der Tabellenansicht angezeigt.

1. Klicken Sie auf das Dropdownsymbol ![Dropdown-Symbol](assets/drop-down-icon.png) neben dem Namen der aktuellen Ansicht und dann auf **+Neue Ansicht**.

1. Wählen Sie aus den folgenden Ansichtstypen:

   * Tabelle
   * Timeline
   * Kalender

1. Wählen Sie einen Ansichtstyp aus und klicken Sie dann auf **Erstellen**. Dem Dropdown-Menü <span class="preview"> im Abschnitt **Meine Ansichten**</span> wurde eine neue Ansicht hinzugefügt.

   <span class="preview">Freigegebene Ansichten werden im Abschnitt **Freigegebene Ansichten** aufgeführt. </span>

   >[!TIP]
   >
   >Beim Erstellen eines Datensatztyps wird standardmäßig auch die Tabellenansicht erstellt.
   >
   >Um eine Timeline- oder eine Kalenderansicht zu erstellen, muss der Datensatztyp, für den Sie die Ansicht erstellen, mindestens zwei Datumsfelder enthalten.
   >
   >Andernfalls sind die Optionen Timeline und Kalender abgeblendet.
   >  

   ![Ansichtsfeld erstellen](assets/create-view-box.png)


1. <span class="preview">(Optional) Bewegen Sie in einer Ansicht, die Sie erstellt haben oder die für Sie freigegeben ist, den Mauszeiger über den Namen der Ansicht und klicken Sie dann auf das Menü **Mehr** ![Menü](assets/more-menu.png) > **Zum Abschnitt wechseln** > Wählen Sie einen Abschnitt aus, um die Ansicht in einen anderen Abschnitt zu verschieben</span>

   <span class="preview">oder</span>

   <span class="preview">Klicken Sie auf **Neuer Abschnitt**, um einen Abschnitt zu erstellen.</span>

   <span class="preview">Das Feld **Neuer Abschnitt** wird geöffnet.</span>

1. <span class="preview">(Bedingt) Fügen Sie im Feld **Neuer Abschnitt** einen Namen für den Abschnitt hinzu und klicken Sie dann auf **Erstellen**.</span>

   <span class="preview">![Neues Abschnittsfeld für Ansichten](assets/new-section-box-with-create-button.png)</span>

   <span class="preview">Die ausgewählte Ansicht wird unter dem neuen Abschnitt platziert. Ansichten können jederzeit zwischen Abschnitten verschoben werden.</span>

   <span class="preview">Abschnitte, die Sie erstellen, sind nur für Sie sichtbar. Andere Benutzer können ihre eigenen Abschnitte erstellen.</span>

1. <span class="preview">(Optional) Bewegen Sie den Mauszeiger über den Namen eines Abschnitts und klicken Sie auf das Menü **Mehr** ![Mehr Menü](assets/more-menu.png). Klicken Sie dann auf **Umbenennen**, um einen Abschnitt umzubenennen.</span>

1. (Optional) Um eine vorhandene Ansicht zu bearbeiten, klicken Sie auf das Dropdown-Menü rechts neben dem Namen der aktuellen Ansicht, geben Sie dann den Namen einer Ansicht in das Feld **Suche** ein und drücken Sie die Eingabetaste auf der Tastatur.

   >[!TIP]
   >
   >Sie können die folgende Tastaturkombination verwenden, um das globale Suchfeld von einer beliebigen Workfront-Planungsseite aus zu öffnen und nach Ansichten zu suchen:
   >
   >* STRG+K für Windows
   >* ⌘+K für Mac
   >
   >![Globales Suchfeld](assets/global-search-box.png)

1. (Optional) Ziehen Sie aus dem Dropdown-Menü Ansicht die Ansichten per Drag-and-Drop in die gewünschte Reihenfolge.

   ![Dropdown-Liste mit Ansichtstypen in der Eintragstypliste](assets/view-types-drop-down-from-record-type-list.png)

1. (Bedingt) Klicken Sie beim Erstellen einer Zeitleisten- oder Kalenderansicht auf **Weiter**.

   Standardmäßig weist Workfront der Ansicht einen der folgenden Namen zu:

   * `Table < number >`
   * `Timeline < number >`
   * `Calendar < number >`

   Die Zahl ist ein automatisch generierter Inkrement.

1. (Bedingt) Wählen Sie das **Start-** und **Enddatum** für die Datensätze aus, die in der Zeitleisten- oder Kalenderansicht angezeigt werden.

   >[!NOTE]
   >
   >    Sie können aus Datensatzdatumsfeldern auswählen oder Datumsfelder aus verbundenen Datensatz- oder Objekttypen nachschlagen.
   >
   >Sie müssen Aggregatoren für Datumsfelder (MAX oder MIN) verwenden, wenn Sie beim Verbinden von Datensatztypen Suchfelder auswählen. Nur durch Hinzufügen der Aggregatoren können Sie die Daten der Verbindungen als Start- und Enddaten für die Timeline- und Kalenderansichten verwenden.
   >
   >Weitere Informationen finden Sie unter [Verbinden von Datensatztypen](/help/quicksilver/planning/architecture/connect-record-types.md).

1. Klicken Sie auf **Erstellen**.

   Die Ansicht wird als neue Registerkarte angezeigt. Ansichten werden in der chronologischen Reihenfolge ab dem Zeitpunkt angezeigt, zu dem sie erstellt oder für Sie freigegeben wurden.
1. (Optional) Klicken Sie auf das Menü **Mehr** ![Mehr Caret-Down-Symbol Ansichten](assets/more-caret-down-icon-views.png) neben der letzten Ansicht, um alle Ansichten für den ausgewählten Datensatztyp anzuzeigen.

1. (Optional) Um eine Ansicht nach ihrer Erstellung umzubenennen, klicken Sie auf das Dropdown-Menü „Ansicht“ und dann auf das Menü **Mehr** ![Menü &#x200B;](assets/more-menu.png) > **Umbenennen**, um den Ansichtsnamen zu aktualisieren

   ODER

   Doppelklicken Sie auf den Namen der Ansicht und geben Sie den neuen Namen ein.  <!--ensure there is not another saving step here?!-->

1. (Optional) Klicken Sie auf das Symbol **Vollbild** ![Vollbildsymbol öffnen](assets/open-full-screen-icon.png), um eine Ansicht im Vollbildmodus zu öffnen, und dann auf das Symbol **Vollbildmodus beenden** ![Vollbildsymbol beenden](assets/exit-full-screen-icon.png) oder auf der Tastatur auf „Esc“, um den Vollbildmodus zu verlassen.

1. (Optional) Informationen zum Verwalten eines bestimmten Ansichtstyps finden Sie in folgenden Artikeln:

   * [Verwalten der Tabellenansicht](/help/quicksilver/planning/views/manage-the-table-view.md)
   * [Verwalten der Timeline-Ansicht](/help/quicksilver/planning/views/manage-the-timeline-view.md)
   * [Verwalten der Kalenderansicht](/help/quicksilver/planning/views/manage-the-calendar-view.md)

## Aktivieren der Echtzeit-Anwesenheitsindikator in einer Ansicht

Sie können sehen, ob andere Benutzer gleichzeitig Datensätze bearbeiten, indem Sie den Echtzeit-Präsenzindikatoren in der Ansicht folgen.

>[!NOTE]
>
>Sie können keine Echtzeit-Präsenzindikatoren in einer Listenansicht anzeigen.

Die Avatare anderer Benutzer, die Datensatzinformationen gleichzeitig bearbeiten, wie Sie standardmäßig in der oberen rechten Ecke aller Datensatzansichten anzeigen.

Wenn Sie die Tabellenansicht anzeigen, können Sie auch anzeigen, welches Feld ein anderer Benutzer zum Zeitpunkt der Anzeige des Datensatzes bearbeitet.

Weitere Informationen finden Sie unter [Tabellenansicht verwalten](/help/quicksilver/planning/views/manage-the-table-view.md).



<!--## Add a view as a favorite - this is not possible yet-->
