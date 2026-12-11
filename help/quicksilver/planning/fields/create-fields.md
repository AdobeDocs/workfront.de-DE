---
title: Erstellen von Feldern
description: In Adobe Workfront Planning können Sie benutzerdefinierte Felder für jede Art von Datensatztyp erstellen. Anschließend können Sie das Feld mit Workfront Planning-Datensätzen verknüpfen.
feature: Workfront Planning
role: User, Admin
author: Alina
recommendations: noDisplay, noCatalog
exl-id: 7e2bb0ee-5f25-4307-9fec-876590c0ae1a
last-update: '2026-04-01T18:23:03.000Z'
git-commit-file: c04fc32836179ccbd80a7de3978493caf8ba8670
TQID: 'https://experienceleague.adobe.com/S5Cb-wdfeCKuogJgIlfVZ-J3rUn0ca0NG1-SSD2SPJA'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: f48b5020-b9cd-4d99-bc6e-42c35e90c1f8
    internal-label: Integrations
subfeature_v2:
  - id: e147ce9d-7675-49bd-8a32-44f27d865560
    internal-label: Get started
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: aaad328c8406796392e77f8434f3b85f55bfbe2c
workflow-type: tm+mt
source-wordcount: '6351'
ht-degree: 1%
---
<!--
Should the structure of this article be like this other one: https://experienceleague.adobe.com/docs/workfront/using/administration-and-setup/customize/custom-forms/custom-form-builder/use-the-custom-form-builder/add-a-custom-field-to-a-custom-form.html?lang=en ??
-->

<!--
will they add a way to create fields elsewhere than in a table?! - how will that change the structure of this article? 
-->

<!--
Do we need this for FORMULAS: when we release permissions to RECORDS and we release referring lookup fields in a formula field, update considerations to say that lookup fields from linked records depends on the permissions to the record; if they have no permissions to view a linked record, they won't be able to use that records's lookup fields in a formula - not sure is needed??
-->

# Erstellen von Feldern


<span class="preview">Die hervorgehobenen Informationen auf dieser Seite beziehen sich auf Funktionen, die noch nicht allgemein verfügbar sind. Sie ist nur in der Vorschau -Umgebung für alle Kunden verfügbar. Nach der Veröffentlichung in der Vorschau sind dieselben Funktionen auch monatlich in der Produktionsumgebung für Kunden verfügbar, die schnelle Versionen aktiviert haben. </span>

<span class="preview">Informationen zu Schnellversionen finden Sie unter [Aktivieren oder Deaktivieren von Schnellversionen für Ihre Organisation](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>


{{planning-important-intro}}

In Adobe Workfront Planning können Sie benutzerdefinierte Felder für Datensatztypen erstellen. Anschließend können Sie die Felder mit Workfront Planning-Datensätzen verknüpfen, um die Datensatzinformationen zu verbessern.

Sie müssen Datensatztypen erstellen, bevor Sie Felder erstellen können, die mit ihnen verknüpft werden sollen. Weitere Informationen finden Sie unter [Erstellen von Eintragstypen](/help/quicksilver/planning/architecture/create-record-types.md).

Sie können Felder in Workfront Planning auf folgende Weise erstellen:

* [Neu](#create-fields-from-scratch)
* [Durch Verbinden von Datensatztypen](#create-fields-by-connecting-record-types)
* [Durch Erstellen eines Datensatztyps](#create-fields-by-creating-a-record-type)
* [Durch Erstellen eines Arbeitsbereichs aus einer Vorlage](#create-fields-by-creating-a-workspace-from-a-template)
* [Durch Importieren von Datensatztypen mithilfe einer Excel- oder CSV-Datei](#create-fields-when-importing-record-types-from-a-csv-or-excel-file)
* [Durch Importieren von Kopien bestehender Workfront-Felder](#create-fields-by-importing-them-from-workfront)

Weitere Informationen zu Workfront-Planungsfeldern finden Sie unter [Übersicht über Workfront-Planungsfelder](/help/quicksilver/planning/fields/fields-overview.md).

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
   <td role="rowheader"><p>Konfiguration der Zugriffsebene</p></td> 
   <td> <p>Sie müssen der Zugriffsebene sowohl einen Workflow- als auch einen Planning-Lizenztyp hinzufügen, wenn Sie sowohl einen Workflow als auch ein Planning-Paket haben</p>   
</td> 
  </tr>
  <tr> 
   <td role="rowheader"><p>Objektberechtigungen</p></td> 
   <td>   <p>Verwalten von Berechtigungen für einen Arbeitsbereich</p>  
   <p>Systemadministratoren haben Berechtigungen für alle Arbeitsbereiche, einschließlich der nicht erstellten</p>  </td> 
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
   <td><p> Standard </p>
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
   <td>   <p>Manage permissions to a workspace and record type</a> </p>  
   <p>System Administrators have permissions to all workspaces, including the ones they did not create.</p> </td> 
  </tr> 
</tbody> 
</table>
-->


## Überlegungen zu Datensatzfeldern

* Felder können nur in der Tabellenansicht erstellt werden.
* In der Produktionsumgebung werden neu hinzugefügte Felder hinzugefügt, die in allen Tabellenansichten sichtbar sind.

  <span class="preview">In der Vorschau-Umgebung werden neu hinzugefügte Felder in allen Tabellenansichten, die sie enthalten, als ausgeblendete Felder hinzugefügt. Die neuen Felder sind in der Ansicht sichtbar, die Sie zum Hinzufügen verwenden. </span>
* Eine vollständige Liste der Überlegungen zu Datensatzfeldern finden Sie unter [Übersicht über Workfront Planning Fields](/help/quicksilver/planning/fields/fields-overview.md).

## Erstellen von Feldern durch Verbinden von Datensatztypen

Sie können verknüpfte Datensatzfelder erstellen, wenn Sie eine neue Verbindung zwischen zwei Datensatztypen oder einem Datensatztyp und einem Objekttyp aus anderen Anwendungen hinzufügen.

Informationen zum Verbinden von Workfront Planning-Datensatztypen finden Sie unter [Verbinden von Datensatztypen](/help/quicksilver/planning/architecture/connect-record-types.md).

<!--

## Create fields by importing record types using an Excel or CSV file
For more information, see [Create record types](/help/quicksilver/planning/architecture/create-record-types.md).
-->

## Erstellen von Feldern durch Erstellen eines Datensatztyps

Beim Erstellen eines Datensatztyps werden standardmäßig auch mehrere mit dem neuen Datensatztyp verknüpfte Felder erstellt. Weitere Informationen finden Sie unter [Datensatztypen erstellen](/help/quicksilver/planning/architecture/create-record-types.md).

## Erstellen von Feldern durch Erstellen eines Arbeitsbereichs aus einer Vorlage

Adobe Workfront Planning erstellt Felder für Datensatztypen, wenn Sie einen Arbeitsbereich aus einer Vorlage erstellen.

Weitere Informationen finden Sie unter [Erstellen von Arbeitsbereichen](/help/quicksilver/planning/architecture/create-workspaces.md).



## Erstellen von Feldern beim Importieren von Datensatztypen aus einer CSV- oder Excel-Datei

Sie können Felder importieren, wenn Sie Datensatztypen mithilfe einer CSV- oder Excel-Datei importieren.

Weitere Informationen finden Sie unter [Erstellen von Eintragstypen](/help/quicksilver/planning/architecture/create-record-types.md).

## Erstellen von Feldern durch Importieren aus Workfront

>[!IMPORTANT]
>
>Das Erstellen von Feldern durch Importieren aus Workfront ist nicht für Kunden verfügbar, die Planning als eigenständiges Produkt erworben haben.

Sie können Kopien bestehender Workfront-Felder importieren.

Beim Importieren von Feldern aus Workfront wird von jedem Feld eine Kopie für einen Workfront Planning-Datensatztyp erstellt.

Nachdem Sie die Felder kopiert haben, sind sie voneinander unabhängig und tauschen keine Informationen aus.

Weitere Informationen finden Sie unter [Felder aus Workfront importieren](/help/quicksilver/planning/fields/import-fields-from-workfront.md).


## Erstellen neuer Felder {#create-fields-from-scratch}

<!--in a table (not sure if this can be done elsewhere?!-->

<!--the first 3 steps are the same as in Import fields from Workfront-->

{{step1-to-planning}}

1. Klicken Sie auf den Arbeitsbereich, für dessen Datensätze Sie Felder erstellen möchten.

   Der Arbeitsbereich wird geöffnet und die Datensatztypen werden angezeigt.

   >[!TIP]
   >
   >Felder für globale Datensatztypen in ihren sekundären Arbeitsbereichen in der Produktionsumgebung können nicht erstellt werden.
   >
   ><span class="preview">Sie können im sekundären Arbeitsbereich der Vorschau-Umgebung Felder für einen globalen Datensatztyp erstellen. Felder, die sich lokal in einem sekundären Arbeitsbereich befinden, sind nur in diesem Arbeitsbereich sichtbar. </span>


1. Klicken Sie auf die Karte eines Datensatztyps.

   Alle vorhandenen Datensätze, die mit dem Datensatztyp verknüpft sind, werden in den Zeilen der Tabellenansicht angezeigt.

   >[!TIP]
   >
   >    Wenn keine Datensätze angezeigt werden, haben Sie möglicherweise noch keine Datensätze, oder Sie haben einen Filter angewendet, der begrenzt, was Sie auf dem Bildschirm sehen.

   Alle vorhandenen Felder, die mit dem Datensatztyp verknüpft sind, werden in den Spalten der Tabellenansicht angezeigt.

   >[!TIP]
   >
   >    Einige Felder sind möglicherweise ausgeblendet. Klicken Sie auf Felder und aktivieren Sie den Umschalter der Felder, die als Spalten in der Tabellenansicht angezeigt werden sollen.

1. Klicken Sie oben rechts in der Tabellenansicht auf das Symbol **+**

   ODER

   Bewegen Sie den Mauszeiger über die Kopfzeile einer Spalte, klicken Sie auf den nach unten zeigenden Pfeil nach dem Feldnamen und klicken Sie dann auf **Einfügen nach links** oder **Einfügen nach rechts**, um das neue Feld hinzuzufügen.
1. Suchen Sie auf der Registerkarte **Neues Feld** im Feld **Feldtyp** nach einem Feldtyp oder wählen Sie einen der folgenden Feldtypen aus:

   Suchen Sie auf der Registerkarte **Neues Feld** im Feld **Feldtyp** nach einem Feldtyp, indem Sie ein beliebiges Keyword verwenden, oder wählen Sie einen der unten aufgeführten Feldtypen aus.

   >[!TIP]
   >
   >    Sie können „Budget“ eingeben und die Feldtypen „Zahl“ und „Währung“ werden in einer Auswahlliste angezeigt.



   * [Einzeiliger Text](#single-line-text)
   * [Absatz](#paragraph)
   * [Mehrfachauswahl](#multi-select)
   * [Einzelauswahl](#single-select)
   * [Datum](#date)
   * [Zahl](#number)
   * [Prozentsatz](#percentage)
   * [Währung](#currency)
   * [Kontrollkästchen](#checkbox)
   * [Formel](#formula)
   * [Personen](#people)
   * [Erstellt von](#created-by)
   * [Erstellungsdatum](#created-date)
   * [Zuletzt geändert von](#last-modified-by)
   * [Zuletzt geändert am](#last-modified-date)
   * [Eintrags-ID](#record-id)
   <!--
    * [Approved date](#approved-date)
    * [Approved by](#approved-by)
    -->
   <!--
    * [Object](#object-field-type)
    
    <div class="preview">

    * [Document](#document)

    </div>
    -->

   >[!IMPORTANT]
   >
   >* Feldnamen müssen pro Datensatztyp eindeutig sein.
   >
   ><!--* <span class="preview">Field names cannot contain brackets, parentheses, colons, braces, or formula expressions.</span>-->
   >
   >* Sie können den Feldtyp nach dem Speichern des Felds nicht mehr ändern.
   >
   >* Sie können jedes Keyword verwenden, das mit einem der Feldtypnamen verbunden sein könnte. Wenn Sie beispielsweise nach „Budget“ suchen, wird der Feldtyp Zahl oder Währung angezeigt.

1. Fahren Sie mit dem Hinzufügen jedes Felds fort, wie in den folgenden Abschnitten beschrieben.
1. (Optional und bedingt) Nachdem Sie ein Feld hinzugefügt haben, bewegen Sie den Mauszeiger über den Feldnamen in der Spaltenüberschrift der Tabellenansicht und klicken Sie auf das Dropdown-Menü **Mehr** und dann auf **Feld bearbeiten**, um das Feld zu bearbeiten.

   Weitere Informationen finden Sie unter [Felder bearbeiten](/help/quicksilver/planning/fields/edit-fields.md).
1. (Optional und bedingt) Nachdem Sie ein Feld hinzugefügt haben, bewegen Sie den Mauszeiger über den Feldnamen in der Spaltenüberschrift der Tabellenansicht und klicken Sie auf das Dropdown-Menü **Mehr** und dann auf **Löschen**, um das Feld zu löschen.

   Weitere Informationen finden Sie unter [Felder löschen](/help/quicksilver/planning/fields/delete-fields.md).

1. (Optional und bedingt) Nachdem Sie ein Feld hinzugefügt haben, bewegen Sie den Mauszeiger über den Feldnamen in der Spaltenüberschrift der Tabellenansicht und klicken Sie auf das Dropdown-Menü **Mehr** und dann auf **Feld freigeben**, um das Feld freizugeben.

   Weitere Informationen finden Sie unter [Freigeben von Feldern](/help/quicksilver/planning/access/share-fields.md).

### Einzeiliger Text {#single-line-text}

Einzeilige Textfelder erfassen begrenzte alphanumerische Informationen. Sie können beispielsweise die Informationen zu Verantwortlichen, Verantwortlichen, Teams oder Organisationseinheiten in einem einzeiligen Textfeld erfassen. Der Inhalt eines einzeiligen Textfelds kann bis zu 1.000 Zeichen lang sein. <!-- used to be 250 but just tested with 1000 and it allowed this as a maximum. -->

1. Beginnen Sie mit der Erstellung eines Felds, wie im Abschnitt [Felder von Grund auf neu erstellen](#create-fields-from-scratch) in diesem Artikel beschrieben, und wählen Sie dann den Feldtyp **Einzeiliger Text** aus.

   ![Einzeiliges Textfeld](assets/single-line-text-field-type.png)

1. Fügen Sie in die Registerkarte **Neues Feld** folgende Informationen ein:
   * **Name**: Der Name des Felds, wie er in einer Tabelle oder auf der Detailseite des Datensatzes angezeigt wird. <!--ensure they updated this; and update the screen shot: it used to be "Label"-->
   * **Beschreibung**: Zusätzliche Informationen zum Feld. Die Beschreibung eines Felds wird angezeigt, wenn Sie den Mauszeiger über die Spaltenüberschrift des Felds in einer Tabelle bewegen oder auf das Informationssymbol neben dem Feldnamen auf der Detailseite des Datensatzes klicken.

   * <span class="preview">**Die Werte dieses Felds für alle Datensätze eindeutig machen**: Aktivieren Sie diese Einstellung, wenn alle Feldwerte für alle Datensätze dieses Typs eindeutig sein sollen. Wenn dieses Feld beispielsweise eine eindeutige Textkennung wie Seriencode speichert, muss der Code für jeden Datensatz eindeutig sein. Wenn das Feld in einen sekundären Datensatzbereich eines globalen Datensatztyps importiert wird, gilt die Feldbeschränkung auch im sekundären Arbeitsbereich. Die Werte sind jedoch nur auf Datensätze beschränkt, die zum selben Arbeitsbereich gehören. Beim Erstellen oder Bearbeiten von Datensätzen werden alle doppelten Werte mit einer Warnung hervorgehoben. Die Warnung gilt für alle Datensätze, unabhängig davon, wie Sie sie erstellen oder bearbeiten (manuell, durch Importieren, mithilfe eines Anfrageformulars oder mithilfe des Workfront MCP-Servers). </span>

   * **Feldzugriff**: Geben Sie die Berechtigungen an, die andere Benutzer für dieses Feld haben sollen.
1. Klicken Sie auf **Erstellen**.

   Das neue einzeilige Feld wird dem Datensatztyp als Spalte hinzugefügt und seine Werte können Datensätzen zugeordnet werden.


### Absatz {#paragraph}

Absatzfelder erfassen zusätzliche alphanumerische Informationen über einen Datensatz, ähnlich dem Feld Beschreibung .

>[!TIP]
>
>* Sie können maximal 20 Absatzfelder für einen Datensatztyp haben.
>
>* Der Inhalt eines Absatzfelds kann bis zu 10.000 Zeichen lang sein.
>* Sie können die Rich-Text-Formatierung verwenden, um den Inhalt von Absatzfeldern zu verbessern, wenn sie in der Tabellenansicht oder auf der Detailseite eines Datensatzes angezeigt werden. Weitere Informationen finden Sie unter [Datensätze bearbeiten](/help/quicksilver/planning/records/edit-records.md).
>


1. Beginnen Sie mit der Erstellung eines Felds, wie im Abschnitt [Felder von Grund auf neu erstellen](#create-fields-from-scratch) in diesem Artikel beschrieben, und wählen Sie dann den Feldtyp **Absatz** aus.

   ![Absatzfeldtyp](assets/paragraph-field-type.png)


1. Fügen Sie in die Registerkarte **Neues Feld** folgende Informationen ein:
   * **Name**: Der Name des Felds, wie er in einer Tabelle oder auf der Detailseite des Datensatzes angezeigt wird. <!--ensure they updated this; and update the screen shot: it used to be "Label"-->
   * **Beschreibung**: Zusätzliche Informationen zum Feld. Die Beschreibung eines Felds wird angezeigt, wenn Sie den Mauszeiger über die Spalte des Felds in einer Tabelle bewegen oder auf das Informationssymbol neben dem Feldnamen auf der Detailseite des Datensatzes klicken.
   * **Feldzugriff**: Geben Sie die Berechtigungen an, die andere Benutzer für dieses Feld haben sollen.
1. Klicken Sie auf **Erstellen**.

   Das neue Absatzfeld wird dem Datensatztyp als Spalte hinzugefügt und seine Werte können Datensätzen zugeordnet werden.


### Mehrfachauswahl {#multi-select}

Sie können ein Feld mit Mehrfachauswahl verwenden, um zusätzliche Informationen in einem beliebigen Format zu erfassen, indem Sie mehr als eine Option aus einem Dropdown-Menü auswählen.

>[!NOTE]
>
>Zusätzlich zu den in diesem Abschnitt beschriebenen Funktionen können Sie neue Optionen hinzufügen, wenn Sie den Mehrfachauswahl-Feldwert eines Datensatzes inline in der Tabellenansicht bearbeiten. Weitere Informationen finden Sie im Abschnitt „Informationen zu Einzel- oder Mehrfachauswahlfeldern bearbeiten“ im Artikel [Datensätze bearbeiten](/help/quicksilver/planning/records/edit-records.md).
>

1. Beginnen Sie mit der Erstellung eines Felds, wie im Abschnitt [Felder von Grund auf neu erstellen](#create-fields-from-scratch) in diesem Artikel beschrieben, und wählen Sie dann den Feldtyp **Mehrfachauswahl** aus.

   ![Feldtyp mit Mehrfachauswahl](assets/multi-select-field-type.png)


1. Fügen Sie in die Registerkarte **Neues Feld** folgende Informationen ein:
   * **Name**: Der Name des Felds, wie er in einer Tabelle oder auf der Detailseite des Datensatzes angezeigt wird. <!--ensure they updated this; and update the screen shot: it used to be "Label"-->
   * **Beschreibung**: Zusätzliche Informationen zum Feld. Die Beschreibung eines Felds wird angezeigt, wenn Sie den Mauszeiger über die Spalte des Felds in einer Tabelle bewegen oder auf das Informationssymbol neben dem Feldnamen auf der Detailseite des Datensatzes klicken.
   * **Wahlen**: Die Optionen, die Benutzerinnen und Benutzer beim Aktualisieren dieses Felds auswählen können. Sie können sowohl Zahlen als auch Buchstaben für den Namen jeder Auswahl verwenden.
1. Klicken Sie auf **Auswahl hinzufügen**, um weitere Auswahlmöglichkeiten hinzuzufügen. Es gibt keine Begrenzung dafür, wie viele Auswahlmöglichkeiten Sie einem Mehrfachauswahlfeld hinzufügen können.
1. (Optional) Ziehen Sie jede Auswahl manuell in die gewünschte Reihenfolge oder wählen Sie sie aus.
   **Sortieren Sie die Optionen A-Z**, wenn Sie möchten, dass die Auswahlmöglichkeiten automatisch in alphabetischer Reihenfolge aufgelistet werden. <!--Add this if they added this functionality: You cannot edit this option after you save the field.-->
1. (Optional) Um eine Auswahl zu entfernen, klicken Sie auf das Symbol **x** rechts neben ihr.
1. Klicken Sie links neben einer Auswahl auf das Farbfeld, um die Farbauswahl zu erweitern und die Farbe der einzelnen Optionen anzupassen.

1. Klicken Sie auf **Farbfelder**, um eine vordefinierte Farbe auszuwählen

   ODER

   Klicken Sie auf **Benutzerdefiniert**, um eine benutzerdefinierte Farbe mithilfe einer Farbauswahl oder eines Hexadezimalcodes auszuwählen.
1. Klicken Sie auf eine Stelle außerhalb des Farbfelds, um es zu schließen.

1. Wählen Sie im Feld **Standardoptionen** die Optionen aus, die Sie standardmäßig in diesem Feld anzeigen möchten. Sie können mehrere Optionen auswählen. Benutzer können die Standardoptionen bei der Aktualisierung dieses Felds entfernen.

1. Klicken Sie auf **Erstellen**.

   Das neue Mehrfachauswahlfeld wird als Spalte zum Datensatztyp hinzugefügt und seine Werte können Datensätzen zugeordnet werden.

1. (Optional) Bewegen Sie den Mauszeiger über den Feldnamen in der Tabellenansicht, klicken Sie auf das Dropdown-Menü rechts neben dem Feldnamen und dann auf **Feld bearbeiten**.
1. Aktivieren Sie die Einstellung **Werte anzeigen**, um die Werte für jede Auswahl anzuzeigen. Die Werte sind die Namen der einzelnen Auswahlmöglichkeiten, wie sie in der Workfront-Datenbank angezeigt werden.

   >[!NOTE]
   >
   >* Workfront weist jeder Auswahl eindeutige Werte zu.
   >
   >* Die Werte entsprechen dem Auswahlnamen im Kleinbuchstabenformat. Mehrere Wörter werden durch einen Unterstrich getrennt.
   >
   >* Werte können zwischen mehreren Feldern wiederholt werden, müssen aber für ein Feld eindeutig sein.
   >
   > ![Umschalter für Wert anzeigen](assets/show-values-toggle-and-choices-with-values.png)

1. (Optional) Verwenden Sie die Auswahlwerte in Ihren API-Aufrufen und anderen Integrationen.
1. Aktualisieren Sie das Feld **Feldzugriff**, um die Berechtigungen anzugeben, die andere Benutzer für dieses Feld haben sollen.

### Einzelauswahl {#single-select}

Mit Einzelauswahlfeldern können Sie zusätzliche Informationen in jedem beliebigen Format erfassen, indem Sie eine Option aus einem Dropdown-Menü auswählen.

>[!NOTE]
>
>Zusätzlich zu den in diesem Abschnitt beschriebenen Funktionen können Sie neue Optionen hinzufügen, wenn Sie den Einzelauswahlfeldwert eines Datensatzes inline in der Tabellenansicht bearbeiten. Weitere Informationen finden Sie im Abschnitt „Informationen zu Einzel- oder Mehrfachauswahlfeldern bearbeiten“ im Artikel [Datensätze bearbeiten](/help/quicksilver/planning/records/edit-records.md).
>

1. Beginnen Sie mit der Erstellung eines Felds, wie im Abschnitt [Felder von Grund auf neu erstellen](#create-fields-from-scratch) in diesem Artikel beschrieben, und wählen Sie dann den Feldtyp **Einmalauswahl** aus.

   ![Feldtyp mit Einzelauswahl](assets/single-select-field-type.png)

1. Fügen Sie in die Registerkarte **Neues Feld** folgende Informationen ein:
   * **Name**: Der Name des Felds, wie er in einer Tabelle oder auf der Detailseite des Datensatzes angezeigt wird. <!--ensure they updated this; and update the screen shot: it used to be "Label"-->
   * **Beschreibung**: Zusätzliche Informationen zum Feld. Die Beschreibung eines Felds wird angezeigt, wenn Sie den Mauszeiger über die Spalte des Felds in einer Tabelle bewegen oder auf das Informationssymbol neben dem Feldnamen auf der Detailseite des Datensatzes klicken.
   * **Wahlen**: Die verfügbaren Optionen, die nach dem Speichern des Felds aus dem Dropdown-Menü ausgewählt werden können. Sie können sowohl Zahlen als auch Buchstaben für den Namen jeder Auswahl haben.

1. Klicken Sie auf **Auswahl hinzufügen**, um weitere Auswahlmöglichkeiten hinzuzufügen. Es gibt keine Begrenzung dafür, wie viele Auswahlmöglichkeiten Sie einem Feld mit nur einer Auswahl hinzufügen können.
1. (Optional) Ziehen Sie die einzelnen Auswahlmöglichkeiten manuell in die gewünschte Reihenfolge, oder wählen Sie die Option **Auswahl sortieren A-Z** aus, wenn die Auswahlmöglichkeiten automatisch in alphabetischer Reihenfolge aufgeführt werden sollen. <!--Add this if they added this functionality: You cannot edit this option after you save the field.-->
1. (Optional) Um eine Auswahl zu entfernen, klicken Sie auf das Symbol **x** rechts neben ihr.
1. Klicken Sie links neben einer Auswahl auf das Farbfeld, um die Farbauswahl zu erweitern und die Farbe der einzelnen Optionen anzupassen.
1. Klicken Sie auf **Farbfelder**, um eine vordefinierte Farbe auszuwählen

   ODER

   Klicken Sie auf **Benutzerdefiniert**, um eine benutzerdefinierte Farbe mithilfe einer Farbauswahl oder eines Hexadezimalcodes auszuwählen.

1. Wählen Sie im Feld **Standardauswahl** die Auswahl aus, die Sie standardmäßig in diesem Feld anzeigen möchten. Sie können nur eine Option auswählen. Benutzer können die Standardauswahl entfernen, während sie dieses Feld aktualisieren.

1. Klicken Sie auf eine Stelle außerhalb des Farbfelds, um es zu schließen.
1. Klicken Sie auf **Erstellen**.

   Das neue Einzelauswahlfeld wird als Spalte zum Datensatztyp hinzugefügt und seine Werte können Datensätzen zugeordnet werden.

1. (Optional) Bewegen Sie den Mauszeiger über den Feldnamen in der Tabellenansicht, klicken Sie auf das Dropdown-Menü rechts neben dem Feldnamen und dann auf **Feld bearbeiten**.
1. Aktivieren Sie die Einstellung **Werte anzeigen**, um die Werte für jede Auswahl anzuzeigen. Die Werte sind die Namen der einzelnen Auswahlmöglichkeiten, wie sie in der Workfront-Datenbank angezeigt werden.

   >[!NOTE]
   >
   >* Workfront weist jeder Auswahl eindeutige Werte zu.
   >
   >* Die Werte entsprechen dem Auswahlnamen im Kleinbuchstabenformat. Mehrere Wörter werden durch einen Unterstrich getrennt.
   >
   >* Werte können zwischen mehreren Feldern wiederholt werden, müssen aber für ein Feld eindeutig sein.
   >
   > ![Umschalter für Wert anzeigen](assets/show-values-toggle-and-choices-with-values.png)

1. (Optional) Verwenden Sie die Auswahlwerte in Ihren API-Aufrufen und anderen Integrationen.
1. Aktualisieren Sie den **Feldzugriff**, um die Berechtigungen anzugeben, die andere Benutzer für dieses Feld haben sollen.

### Datum {#date}

Sie können ein Datumsfeld verwenden, um zusätzliche Informationen im Datums- und Uhrzeitformat zu erfassen.

1. Beginnen Sie mit der Erstellung eines Felds, wie im Abschnitt [Felder von Grund auf neu erstellen](#create-fields-from-scratch) in diesem Artikel beschrieben, und wählen Sie dann den Feldtyp **Datum** aus.

   ![Datumsfeldtyp](assets/date-field-type.png)


1. Fügen Sie in die Registerkarte **Neues Feld** folgende Informationen ein:

   * **Name**: Der Name des Felds, wie er in einer Tabelle oder auf der Datensatzseite angezeigt wird. <!--ensure they updated this; and update the screen shot: it used to be "Label"-->
   * **Beschreibung**: Zusätzliche Informationen zum Feld. Die Beschreibung eines Felds wird angezeigt, wenn Sie den Mauszeiger über die Spalte des Felds in einer Tabelle bewegen oder auf das Informationssymbol neben dem Feldnamen auf der Detailseite des Datensatzes klicken.
   * **Datumsformat**: Der Typ des Datumsformats, das Sie in diesem Feld anzeigen möchten. <!--update this casing - submitted bug for it-->
   * Select in den folgenden Formaten:
     * **Kurz**: 6/9/26
     * **Medium**: 9. Juni 2026
     * **Lang** 9. Juni 2026
     * **Uhrzeit einbeziehen**: Select verwendet diese Option, wenn Sie einen Zeitstempel einbeziehen möchten. Diese Option ist standardmäßig deaktiviert. Nach dem Speichern des Felds kann keine Zeit eingeschlossen werden.

   * Wählen Sie aus den folgenden Optionen aus:

     * **24hr**: Beispiel: 18:00
     * **12hr**: Beispiel: 18:00 Uhr
     * **Allen Benutzern dieselbe Zeitzone anzeigen**, und dann eine **Zeitzone auswählen**: Select Dies ist möglich, wenn Sie allen Benutzern, die das Feld ansehen, denselben Zeitstempel anzeigen möchten, unabhängig von der Zeitzone ihrer Benutzer. Die ausgewählte Zeitzone wird der Spaltenüberschrift für dieses Feld hinzugefügt.
   * **Feldzugriff**: Geben Sie die Berechtigungen an, die andere Benutzer für dieses Feld haben sollen.

1. Klicken Sie auf **Erstellen**.

   Das neue Datumsfeld wird dem Datensatztyp als Spalte hinzugefügt und seine Werte können Datensätzen zugeordnet werden.

### Zahl {#number}

Zahlenfeldtypen erfassen Informationen in einem Zahlenformat.

>[!TIP]
>
>Zahlenfelder werden in einem Formular-Builder für Anfragen als einzeiliger Textfeldtyp angezeigt.
>
>Das Feldformat wird jedoch beibehalten, und die Werte dieser Felder werden nach dem Senden der Anfrage auf der Seite mit den Datensatztypen und Anfragedetails als Zahlen angezeigt.
>Weitere Informationen finden Sie unter [Anforderungsformular erstellen und verwalten in Adobe Workfront Planning](/help/quicksilver/planning/requests/create-request-form.md).


1. Beginnen Sie mit der Erstellung eines Felds, wie im Abschnitt [Felder von Grund auf neu erstellen](#create-fields-from-scratch) in diesem Artikel beschrieben, und wählen Sie dann den Feldtyp **Zahl** aus.

   ![Feldtyp &#x200B;](assets/number-field-type.png)
1. Fügen Sie in die Registerkarte **Neues Feld** folgende Informationen ein:

   * **Name**: Der Name des Felds, wie er in einer Tabelle oder auf der Datensatzseite angezeigt wird.
   * **Beschreibung**: Zusätzliche Informationen zum Feld. Die Beschreibung eines Felds wird angezeigt, wenn Sie den Mauszeiger über die Spalte des Felds in einer Tabelle bewegen oder auf das Informationssymbol neben dem Feldnamen auf der Detailseite des Datensatzes klicken.

   * <span class="preview">**Die Werte dieses Felds für alle Datensätze eindeutig machen**: Aktivieren Sie diese Einstellung, wenn alle Feldwerte für alle Datensätze dieses Typs eindeutig sein sollen. Wenn dieses Feld beispielsweise eine eindeutige Zahlenkennung wie Seriennummer speichert, muss die Nummer für jeden Datensatz eindeutig sein. Wenn das Feld in einen sekundären Datensatzbereich eines globalen Datensatztyps importiert wird, gilt die Feldbeschränkung auch im sekundären Arbeitsbereich. Die Werte sind jedoch nur auf Datensätze beschränkt, die zum selben Arbeitsbereich gehören. Beim Erstellen oder Bearbeiten von Datensätzen werden alle doppelten Werte mit einer Warnung hervorgehoben. Die Warnung gilt für alle Datensätze, unabhängig davon, wie Sie sie erstellen oder bearbeiten (manuell, durch Importieren, mithilfe eines Anfrageformulars oder mithilfe des Workfront MCP-Servers). </span>

   * **Genauigkeit**: Die Anzahl der Dezimalstellen, die Sie für das Feld aufzeichnen möchten. Sie können bis zu 6 Dezimalstellen anzeigen.
   * **Negative Zahlen zulassen**: Verwenden Sie diese Option, wenn Sie negative Zahlen in diesem Feld zulassen möchten. Diese Option ist standardmäßig deaktiviert.
   * **Feldzugriff**: Geben Sie die Berechtigungen an, die andere Benutzer für dieses Feld haben sollen.

   >[!NOTE]
   >
   >    Wenn Sie Negative Zahlen zulassen auswählen und negative Werte in den Datensätzen gespeichert werden, mit denen das Feld verknüpft ist, können Sie die Auswahl der Einstellung in Zukunft nicht mehr aufheben.

1. Klicken Sie auf **Erstellen**.

   Das neue Zahlenfeld wird dem Datensatztyp als Spalte hinzugefügt und seine Werte können Datensätzen zugeordnet werden.

### Prozentsatz {#percentage}

Prozentuale Feldtypen erfassen Informationen in einem Zahlenformat, gefolgt von einem Prozentzeichen.

>[!TIP]
>
>Prozentuale Felder werden in einem Formular-Builder für Anfragen als einzeiliger Textfeldtyp angezeigt.
>
>Das Feldformat wird jedoch beibehalten und die Werte dieser Felder werden nach dem Senden der Anfrage als Prozentwerte für den Datensatztyp und auf der Seite mit den Anfragedetails angezeigt.
>Weitere Informationen finden Sie unter [Anforderungsformular erstellen und verwalten in Adobe Workfront Planning](/help/quicksilver/planning/requests/create-request-form.md).


1. Beginnen Sie mit der Erstellung eines Felds, wie im Abschnitt [Felder von Grund auf neu erstellen](#create-fields-from-scratch) in diesem Artikel beschrieben, und wählen Sie dann den Feldtyp **Prozentsatz** aus.

   ![Feldtyp in Prozent](assets/percentage-field-type.png)

1. Fügen Sie in die Registerkarte **Neues Feld** folgende Informationen ein:
   * **Name**: Der Name des Felds, wie er in einer Tabelle oder auf der Datensatzseite angezeigt wird.
   * **Beschreibung**: Zusätzliche Informationen zum Feld. Die Beschreibung eines Felds wird angezeigt, wenn Sie den Mauszeiger über die Spalte des Felds in einer Tabelle bewegen oder auf das Informationssymbol neben dem Feldnamen auf der Detailseite des Datensatzes klicken.
   * **Genauigkeit**: Die Anzahl der Dezimalstellen, die Sie für das Feld aufzeichnen möchten. Sie können bis zu 6 Dezimalstellen anzeigen.
   * **Negative Zahlen zulassen**: Wählen Sie diese Option aus, wenn Sie negative Prozentwerte in diesem Feld zulassen möchten. Diese Option ist standardmäßig deaktiviert.

     >[!NOTE]
     >
     >Wenn Sie Negative Zahlen zulassen auswählen und negative Werte in den Datensätzen gespeichert werden, mit denen das Feld verknüpft ist, können Sie die Auswahl der Einstellung in Zukunft nicht mehr aufheben.

   * **Anzeigen als**: Wählen Sie im Dropdown-Menü aus, wie die Prozentwerte in der Tabellenansicht angezeigt werden sollen. Wählen Sie aus den folgenden Optionen aus:
     * **Zahl**: Der Prozentwert wird als Zahl angezeigt, gefolgt vom Prozentzeichen.
     * **Balken**: Der Prozentwert wird als Balken neben der Prozentzahl angezeigt. Die Füllfarbe des Balkens gibt den Prozentwert an. Dies ist die Standardauswahl.
     * **Kreis**: Der Prozentwert wird als Umriss eines Kreises neben der Prozentzahl angezeigt. Die Füllfarbe des Umrisses des Kreises gibt den Prozentwert an.
   * **Feldzugriff**: Geben Sie die Berechtigungen an, die andere Benutzer für dieses Feld haben sollen.

   >[!NOTE]
   >
   >* Die Auswahl, die Sie im Feld Anzeigen als treffen, gilt nur für den in der Tabellenansicht sichtbaren Prozentwert. Der Prozentwert des Felds wird als Zahl angezeigt, gefolgt vom Prozentzeichen überall sonst in Workfront Planning. Dies gilt auch für das Feld des Typs Prozentsatz, wenn es in den Tabellenansichten anderer Datensätze als Suchfeld angezeigt wird.
   >* Sie können die Auswahl Anzeigen als ändern, wenn Sie das Feld später bearbeiten.

1. Klicken Sie auf **Erstellen**.

   Das neue Prozentfeld wird als Spalte zum Datensatztyp hinzugefügt und seine Werte können Datensätzen zugeordnet werden.

### Währung {#currency}

Währungs -Feldtypen erfassen Informationen in einem Zahlenformat mit vorangestelltem Währungssymbol.

>[!TIP]
>
>Währungsfelder werden in einem Formular-Builder für Anfragen als einzeilige Textfelder angezeigt.
>
>Das Feldformat wird jedoch beibehalten, und die Werte dieser Felder werden nach dem Senden der Anfrage auf der Seite mit den Datensatztypen und Anfragedetails als Währung angezeigt.
>Weitere Informationen finden Sie unter [Anforderungsformular erstellen und verwalten in Adobe Workfront Planning](/help/quicksilver/planning/requests/create-request-form.md).

1. Beginnen Sie mit der Erstellung eines Felds, wie im Abschnitt [Felder von Grund auf neu erstellen](#create-fields-from-scratch) in diesem Artikel beschrieben, und wählen Sie dann den Feldtyp **Währung** aus.

   ![Währungsfeldtyp](assets/currency-field-type.png)

1. Fügen Sie in die Registerkarte **Neues Feld** folgende Informationen ein:
   * **Name**: Der Name des Felds, wie er in einer Tabelle oder auf der Datensatzseite angezeigt wird. <!--ensure they updated this; and update the screen shot: it used to be "Label"-->
   * **Beschreibung**: Zusätzliche Informationen zum Feld. Die Beschreibung eines Felds wird angezeigt, wenn Sie den Mauszeiger über die Spalte des Felds in einer Tabelle bewegen oder auf das Informationssymbol neben dem Feldnamen auf der Detailseite des Datensatzes klicken.
   * **Währung**: Der Währungstyp, den Sie in diesem Feld anzeigen möchten. Dies ist eine Liste der Währungen nach der Internationalen Organisation für Normung (ISO).
   * **Genauigkeit**: Die Anzahl der Dezimalstellen, die Sie für das Feld aufzeichnen möchten. Es können bis zu 6 Dezimalstellen angezeigt werden.

   <div class="preview">

   * **Zugriffsart für Finanzdaten**: Select bietet die Option für den Zugriffsdatentyp auf Finanzdaten, den Benutzer auf ihrer Zugriffsebene haben müssen, bevor sie dieses Feld anzeigen oder bearbeiten können. Select aus den folgenden Optionen:

     * **Keine Berechtigungen erforderlich**: Sie benötigen keinen Zugriff auf Finanzdaten, um auf dieses Feld zugreifen zu können.
     * **Allgemein**: Wenn sie über **Finanzen anzeigen** verfügen, können sie das Feld anzeigen. Wenn sie über **Finanzen bearbeiten** verfügen, können sie die Feldwerte bearbeiten.
     * **Abrechnung**: Wenn sie **Abrechnungssätze anzeigen**, können sie das Feld anzeigen. Wenn sie **Abrechnungssätze bearbeiten** haben, können sie die Feldwerte bearbeiten.
     * **Kosten**: Wenn sie **Kostensätze anzeigen**, können sie das Feld anzeigen. Wenn sie **Kostensätze bearbeiten** haben, können sie die Feldwerte bearbeiten.

   </div>

   >[!NOTE]
   >
   ><span class="preview">Nur Felder vom Typ „Währung“ erfordern Berechtigungen für Finanzdaten. Weitere Informationen finden Sie unter [Zugriff auf Finanzdaten gewähren](/help/quicksilver/administration-and-setup/add-users/configure-and-grant-access/grant-access-financial.md).</span>


   * **Negative Zahlen zulassen**: Verwenden Sie diese Option, wenn Sie negative Währungswerte in diesem Feld zulassen möchten. Diese Option ist standardmäßig deaktiviert.
   * **Feldzugriff**: Geben Sie die Berechtigungen an, die andere Benutzer für dieses Feld haben sollen.

   >[!NOTE]
   >
   >    Wenn Sie Negative Zahlen zulassen auswählen und negative Werte in den Datensätzen gespeichert werden, mit denen das Feld verknüpft ist, können Sie die Auswahl der Einstellung in Zukunft nicht mehr aufheben.

1. Klicken Sie auf **Erstellen**.

   Das neue Währungsfeld wird dem Datensatztyp als Spalte hinzugefügt und seine Werte können Datensätzen zugeordnet werden.

### Kontrollkästchen

Sie können den Feldtyp Kontrollkästchen verwenden, um einem Datensatz eine einzelne Kontrollkästchen-Option hinzuzufügen. Sie können dieses Feld verwenden, um ein bestimmtes Attribut oder einen bestimmten Status für diesen Datensatz anzugeben. Sie können sie beispielsweise als Markierung für das Tracking von Fertigstellung, Genehmigung oder anderen binären Attributen für jeden Datensatz verwenden.

1. Beginnen Sie mit der Erstellung eines Felds, wie im Abschnitt [Felder von Grund auf neu erstellen](#create-fields-from-scratch) in diesem Artikel beschrieben, und wählen Sie dann den Feldtyp **Kontrollkästchen** aus.

   ![Checkbox-Feldtyp](assets/checkbox-field-type.png)

1. Fügen Sie in die Registerkarte **Neues Feld** folgende Informationen ein:
   * **Name**: Der Name des Felds, wie er in einer Tabelle oder auf der Datensatzseite angezeigt wird. <!--ensure they updated this; and update the screen shot: it used to be "Label"-->
   * **Beschreibung**: Zusätzliche Informationen zum Feld. Die Beschreibung eines Felds wird angezeigt, wenn Sie den Mauszeiger über die Spalte des Felds in einer Tabelle bewegen oder auf das Informationssymbol neben dem Feldnamen auf der Detailseite des Datensatzes klicken.
   * **Feldzugriff**: Geben Sie die Berechtigungen an, die andere Benutzer für dieses Feld haben sollen.
1. Klicken Sie auf **Erstellen**.

   Das neue Kontrollkästchen-Feld wird dem Datensatztyp als Spalte hinzugefügt und seine Werte können Datensätzen zugeordnet werden.

### Formel

Formelfelder generieren einen neuen Wert anhand vorhandener Werte aus anderen Feldern in einem Datensatztyp und einer Funktion, die angibt, wie die vorhandenen Werte berechnet werden sollen.

Weitere Informationen finden Sie unter Übersicht über [Formelfelder](/help/quicksilver/planning/fields/formula-fields.md).

1. Beginnen Sie mit der Erstellung eines Felds, wie im Abschnitt [Felder von Grund auf neu erstellen](#create-fields-from-scratch) in diesem Artikel beschrieben, und wählen Sie dann den Feldtyp **Formel** aus.

   ![Neues Formelfeld mit Ausdrucksliste](assets/new-formula-field-with-list-of-expressions.png)

1. Fügen Sie in die Registerkarte **Neues Feld** folgende Informationen ein:

   * **Name**: Geben Sie einen Namen für das neue Feld ein.
   * **Beschreibung**: Fügen Sie Informationen über das neue Feld hinzu. Die Beschreibung eines Felds wird angezeigt, wenn Sie den Mauszeiger über die Spalte des Felds in einer Tabelle bewegen oder auf das Informationssymbol neben dem Feldnamen auf der Detailseite des Datensatzes klicken.
   * **Formel**: Beginnen Sie mit der Eingabe mindestens eines Zeichens, um auf einen Ausdruck zuzugreifen, und wählen Sie diesen aus, wenn er in der Liste angezeigt wird.
   * **Feldzugriff**: Geben Sie die Berechtigungen an, die andere Benutzer für dieses Feld haben sollen.

1. Klicken Sie auf den ausgewählten Ausdruck, um die Definition anzuzeigen und ihre Formatierung anzuzeigen.

   ![Beschreibung des Formelausdrucks](assets/description-of-formula-expression.png)

   Weitere Informationen dazu, welche Ausdrücke unterstützt werden, finden Sie unter Übersicht über [Formelfelder](/help/quicksilver/planning/fields/formula-fields.md).


   >[!TIP]
   >
   >Beim Bearbeiten oder Erstellen eines Formelfelds erhalten Sie eine Warnmeldung. Dies kann zu einem Zirkelbezug auf sich selbst oder auf freigegebene Felder führen. Sie können kein Formelfeld speichern, das entweder auf sich selbst oder auf Elemente verweist, auf die in seiner Berechnung verwiesen wird.


1. Fügen Sie Feldnamen so hinzu, wie sie in Workfront Planning angezeigt werden, um in einer Formel darauf zu verweisen.

   >[!NOTE]
   >
   >* Sie können keine Felder vom Typ Mehrfachauswahl zu einer Formel hinzufügen.
   >
   >
   >* Die Felder, die Sie in die Formeln aufnehmen, müssen wie in Workfront Planning angegeben buchstabiert werden. Textmodussyntax und Platzhalter von Workfront werden in Workfront Planning-Formeln nicht unterstützt.
   >
   >* Sie können auf ein Feld verweisen, das bis zu vier Felder (und Objekte) vom aktuellen Datensatztyp entfernt ist. Wenn Sie z. B. ein Formelfeld für eine Aktivitätsdatensatzart (1) erstellen und die Aktivität mit der Kampagnendatensatzart (2) verknüpft ist, die mit einem Workfront-Projekt (3) verbunden ist, können Sie in der Formel, die Sie für die Aktivitätsdatensatzart erstellen, auf das Budgetfeld (4) des Projekts verweisen.
   >
   >![Beispiel für ein Formelprojekt: Vier Felder für Budget entfernt &#x200B;](assets/formula-example-project-budget-four-fields-removed.png)
   >

1. (Optional) Klicken Sie auf **Maximieren**, um das Feld Formel in einem größeren Bereich zu öffnen.

   Das Feld Formel wird in einem größeren Fenster geöffnet.
1. (Optional und bedingt) Wenn Sie das Feld Formel in einem größeren Bereich geöffnet haben, klicken Sie auf **Minimieren**, um zum ursprünglichen Feld Formel zurückzukehren.

1. Wählen Sie im Feld **Format** eine der folgenden Optionen, um das Format des im Feld vom Typ Formel angezeigten Ergebnisses zu ermitteln:

   * **Text**: Das Ergebnis des Formelfelds wird als einfacher Text angezeigt.
   * **Zahl**: Das Ergebnis des Formelfelds wird als Zahl angezeigt.
   * **Prozent**: Das Ergebnis des Formelfelds wird als Zahl angezeigt, gefolgt von einem Prozentsymbol.
   * **Währung**: Das Ergebnis des Formelfelds wird als Zahl angezeigt, der ein Währungssymbol vorangestellt ist oder der ein solches folgt.
   * **Tags**: Das Ergebnis des Formelfelds wird als Tag mit dem Namen des Objekts angezeigt.

     >[!TIP]
     >
     >Wir empfehlen Tags für Felder, die Arrays anzeigen. In diesem Fall wird jedes Array-Element als separates Tag angezeigt.

     Liste der ![Formelfeldformate mit ausgewähltem Tag](assets/formula-field-formats-list-with-tag-selected-highlighted.png)

   * **Datum**: Das Ergebnis des Formelfelds wird als Datum angezeigt.

     Unter dem Feld **Format** wird eine Vorschau des Ergebnisses angezeigt.

     >[!WARNING]
     >
     >Wenn das Ergebnis der Formel nicht mit dem ausgewählten Format übereinstimmt, wird im Feld an der Stelle, an der es angezeigt wird, eine Fehlermeldung angezeigt.

1. &#x200B;
   * Aktualisieren Sie das Feld **Feldzugriff**, um die Berechtigungen anzugeben, die andere Benutzer für dieses Feld haben sollen.

1. Klicken Sie auf **Erstellen**.

   Das neue Formelfeld wird dem Datensatztyp als Spalte hinzugefügt und seine Werte können Datensätzen zugeordnet werden.

### Personen

Mit dem Feldtyp Personen können Sie einen Benutzer zu einem Datensatz hinzufügen. Dies ist ein Feld mit automatischer Textvervollständigung, in dem Sie nur Benutzer<!--, roles, or teams--> hinzufügen können, die bereits in Ihrer Workfront-Instanz vorhanden sind.

>[!TIP]
>
>* Wenn Sie den Namen eines Benutzers in einem Feld „Personen“ hinzufügen, werden sein primäres Aufgabengebiet und seine E-Mail-Adresse ebenfalls im Feld angezeigt. Damit Sie die E-Mail-Adresse des Benutzers anzeigen können, muss für das Benutzerobjekt in Ihrer Zugriffsebene die Einstellung „Kontaktinformationen anzeigen“ aktiviert sein.
>
>* Nur Benutzer, die der Adobe Admin Console hinzugefügt wurden, werden in den Feldern Personen angezeigt. Workfront-Benutzende werden nicht angezeigt, wenn sie versuchen, sie einem Personen -Feld hinzuzufügen.
>
>* Personenfelder werden in einem Formular-Builder als Referenz- (oder Verbindungs-) Feldtyp angezeigt.
>
>Weitere Informationen finden Sie unter [Anforderungsformular erstellen und verwalten in Adobe Workfront Planning](/help/quicksilver/planning/requests/create-request-form.md).

1. Beginnen Sie mit der Erstellung eines Felds, wie im Abschnitt [Felder von Grund auf neu erstellen](#create-fields-from-scratch) in diesem Artikel beschrieben, und wählen Sie dann den Feldtyp **Personen** aus.

   Feldtyp ![Personen](assets/people-field-type.png)

1. Fügen Sie in die Registerkarte **Neues Feld** folgende Informationen ein:
   * **Name**: Der Name des Felds, wie er in einer Tabelle oder auf der Datensatzseite angezeigt wird.
   * **Beschreibung**: Zusätzliche Informationen zum Feld. Die Beschreibung eines Felds wird angezeigt, wenn Sie den Mauszeiger über die Spalte des Felds in einer Tabelle bewegen oder auf das Informationssymbol neben dem Feldnamen auf der Detailseite des Datensatzes klicken.
   * **Mehrere Werte zulassen**: Wählen Sie diese Option aus, wenn Sie Benutzern das Hinzufügen mehrerer Benutzer zu diesem Feld ermöglichen möchten. Diese Option ist standardmäßig deaktiviert.

   >[!NOTE]
   >
   >    Wenn Sie Mehrere Werte zulassen auswählen und mehrere Benutzende in den Datensätzen gespeichert werden, mit denen das Feld verbunden ist, können Sie die Auswahl der Einstellung in Zukunft nicht mehr aufheben, wenn Sie dieses Feld bearbeiten.

1. Wählen Sie im Feld **Standardbenutzer** oder **Standardbenutzer** die Benutzer aus, die Sie standardmäßig in diesem Feld anzeigen möchten.

   Sie können mehr als einen Benutzer auswählen, wenn Sie auch die Einstellung **Mehrere Werte zulassen** ausgewählt haben.

   Benutzer können die Standardbenutzer entfernen, während sie dieses Feld aktualisieren.

   >[!TIP]
   >
   >Wenn Sie in dieser Einstellung Benutzer deaktivieren, die als Standardbenutzer ausgewählt wurden, werden die Namen der Benutzer als Standard beibehalten. Der deaktivierte Benutzer wird nicht aus dem Feldwert entfernt, und es gibt für andere keinen Hinweis darauf, dass der Benutzer deaktiviert wurde.

1. Aktualisieren Sie das Feld **Feldzugriff**, um die Berechtigungen anzugeben, die andere Benutzer für dieses Feld haben sollen.

1. Klicken Sie auf **Erstellen**.

   Das neue Feld vom Typ „Personen“ wird dem Datensatztyp als Spalte hinzugefügt und seine Werte können Datensätzen zugeordnet werden.

### Erstellt von

Mit dem Feldtyp Erstellt von können Sie den Benutzer, der den Datensatz erstellt hat, zu einem Datensatz hinzufügen. Dies ist ein schreibgeschütztes Feld, das automatisch mit dem Namen des Benutzers ausgefüllt wird, der beim Erstellen des Datensatzes angemeldet war.

1. Beginnen Sie mit der Erstellung eines Felds, wie im Abschnitt [Felder von Grund auf neu erstellen](#create-fields-from-scratch) in diesem Artikel beschrieben, und wählen Sie dann den Feldtyp **Erstellt von** aus.

   ![Erstellt nach Feldtyp](assets/created-by-field-type.png)

1. Fügen Sie in die Registerkarte **Neues Feld** folgende Informationen ein:

   * **Name**: Der Name des Felds, wie er in einer Tabelle oder auf der Datensatzseite angezeigt wird. <!--this might change and they might prepopulate it with "Created by"-->
   * **Beschreibung**: Zusätzliche Informationen zum Feld. Die Beschreibung eines Felds wird angezeigt, wenn Sie den Mauszeiger über die Spalte des Felds in einer Tabelle bewegen oder auf das Informationssymbol neben dem Feldnamen auf der Detailseite des Datensatzes klicken.

1. Klicken Sie auf **Erstellen**.

   Das neue Feld Erstellt nach Typ wird dem Datensatztyp als Spalte hinzugefügt und seine Werte werden mit dem Namen des Benutzers vorausgefüllt, der jeden Datensatz erstellt hat.


### Erstellungsdatum

Mit dem Feldtyp Erstellungsdatum können Sie das Datum, an dem der Datensatz erstellt wurde, zu einem Datensatz hinzufügen. Dies ist ein schreibgeschütztes Feld, das automatisch mit dem Datum (und optional mit der Uhrzeit) gefüllt wird, an dem der Datensatz erstellt wurde.

1. Beginnen Sie mit der Erstellung eines Felds, wie im Abschnitt [Felder von Grund auf neu erstellen](#create-fields-from-scratch) in diesem Artikel beschrieben, und wählen Sie dann den Feldtyp **Erstellungsdatum** aus.

   ![Feldtyp für Erstellungsdatum](assets/created-date-field-type.png)

   <!--check the image above - added bug fix for UI text changes-->

1. Fügen Sie in die Registerkarte **Neues Feld** folgende Informationen ein:

   * **Name**: Der Name des Felds, wie er in einer Tabelle oder auf der Datensatzseite angezeigt wird. <!--this might change and they might prepopulate it with "Created date"-->
   * **Beschreibung**: Zusätzliche Informationen zum Feld. Die Beschreibung eines Felds wird angezeigt, wenn Sie den Mauszeiger über die Spalte des Felds in einer Tabelle bewegen oder auf das Informationssymbol neben dem Feldnamen auf der Detailseite des Datensatzes klicken.
   * **Datumsformat**: Wählen Sie aus den folgenden Formaten:

     * **Gebietsschema**: Entspricht dem Gebietsschema Ihres Browsers.
     * **Standard**: 05/16/2023
     * **Lang**: 16. Mai 2023
     * **Europäisch**: 16/05/2023
     * **ISO**: 16.05.2023
   * **Uhrzeit einschließen**: Wählen Sie diese Option aus, wenn Sie einen Zeitstempel einbeziehen möchten. Diese Option ist standardmäßig deaktiviert. Nach dem Speichern des Felds kann keine Zeit eingeschlossen werden.

     Wählen Sie aus den folgenden Optionen aus:

     * **24hr**: Beispiel: 18:00
     * **12hr**: Beispiel: 18:00 Uhr

1. Klicken Sie auf **Erstellen**.

   Das neue Feld vom Typ Erstelltes Datum wird dem Datensatztyp als Spalte hinzugefügt und seine Werte werden mit dem Datum (oder Datum und Uhrzeit) vorausgefüllt, an dem der Datensatz erstellt wurde.

### Zuletzt geändert von

Mit dem Feldtyp Zuletzt geändert von können Sie den Benutzer, der den Datensatz zuletzt geändert hat, zu einem Datensatz hinzufügen. Dies ist ein schreibgeschütztes Feld, das automatisch mit dem Namen des Benutzers ausgefüllt wird, der beim letzten Aktualisieren des Datensatzes angemeldet war.

1. Beginnen Sie mit der Erstellung eines Felds, wie im Abschnitt [Felder von Grund auf neu erstellen](#create-fields-from-scratch) in diesem Artikel beschrieben, und wählen Sie dann den Feldtyp **Zuletzt geändert von** aus.

   ![Zuletzt geändert von Feldtyp](assets/last-modified-by-field-type.png)

1. Fügen Sie in die Registerkarte **Neues Feld** folgende Informationen ein:

   * **Name**: Der Name des Felds, wie er in einer Tabelle oder auf der Datensatzseite angezeigt wird. <!--this might change and they might prepopulate it with "Created by"-->
   * **Beschreibung**: Zusätzliche Informationen zum Feld. Die Beschreibung eines Felds wird angezeigt, wenn Sie den Mauszeiger über die Spalte des Felds in einer Tabelle bewegen oder auf das Informationssymbol neben dem Feldnamen auf der Detailseite des Datensatzes klicken.

1. Klicken Sie auf **Erstellen**.

   Das neue Feld Letzte Änderung nach Typ wird als Spalte zum Datensatztyp hinzugefügt und seine Werte werden mit dem Namen des Benutzers vorausgefüllt, der jeden Datensatz zuletzt geändert hat.

### Zuletzt geändert am

Mit dem Feldtyp Datum der letzten Änderung können Sie einem Datensatz das Datum der letzten Änderung eines Datensatzes hinzufügen. Dies ist ein schreibgeschütztes Feld, das automatisch mit dem Datum (und optional mit der Uhrzeit) der letzten Änderung des Datensatzes ausgefüllt wird.

1. Beginnen Sie mit der Erstellung eines Felds, wie im Abschnitt [Felder von Grund auf neu erstellen](#create-fields-from-scratch) in diesem Artikel beschrieben, und wählen Sie dann den Feldtyp **Erstellungsdatum** aus.

   ![Feldtyp für das Datum der letzten Änderung](assets/last-modified-date-field-type.png)

   <!--check the image above - added bug fix for UI text changes-->

1. Fügen Sie in die Registerkarte **Neues Feld** folgende Informationen ein:

   * **Name**: Der Name des Felds, wie er in einer Tabelle oder auf der Datensatzseite angezeigt wird. <!--this might change and they might prepopulate it with "Created date"-->
   * **Beschreibung**: Zusätzliche Informationen zum Feld. Die Beschreibung eines Felds wird angezeigt, wenn Sie den Mauszeiger über die Spalte des Felds in einer Tabelle bewegen oder auf das Informationssymbol neben dem Feldnamen auf der Detailseite des Datensatzes klicken.
   * **Datumsformat**: Select in den folgenden Formaten:

     * **Gebietsschema**: Entspricht dem Gebietsschema Ihres Browsers.
     * **Standard**: 05/16/2023
     * **Lang**: 16. Mai 2023
     * **Europäisch**: 16/05/2023
     * **ISO**: 16.05.2023
   * **Uhrzeit einschließen**: Wählen Sie diese Option aus, wenn Sie einen Zeitstempel einbeziehen möchten. Diese Option ist standardmäßig deaktiviert. Nach dem Speichern des Felds kann keine Zeit eingeschlossen werden.

     Wählen Sie aus den folgenden Optionen aus:

     * **24hr**: Beispiel: 18:00
     * **12hr**: Beispiel: 18:00 Uhr

1. Klicken Sie auf **Erstellen**.

   Das neue Feld vom Typ „Zuletzt geändert“ wird als Spalte zum Datensatztyp hinzugefügt und seine Werte werden mit dem Datum (oder Datum und Uhrzeit) vorausgefüllt, an dem der Datensatz zuletzt geändert wurde.
<!--

### Approved date

You can use the Approved date field type to add the date when a request was approved and it resulted in the creation of the record. This is a read-only field, and it automatically populates with the date (and optionally with the time) when the request was approved by the last approver. In this case, the approval date should coincide with the date the record was created. 

>[!TIP]
>
>The Approved date field populates with information only for records that were created by submitting a request form associated with approvers. 
>
>If the form is associated with more than one approver, only the date of the last approval decision is recorded in the Approved date field.

1. Start creating a field as described in the section [Create fields from scratch](#create-fields-from-scratch) in this article, then select the **Created date** field type.
 
   ![Approved date field type](assets/approved-date-field-type.png)

   1. Add the following information in the **New field** tab:

     * **Name**: The name of the field, as it will appear in a table or the record page. 
     * **Description**: Additional information about the field. The description of a field displays when you hover over the field's column in a table, or when you click the information icon next to the field name in the record's details page.
     * **Date Format**: Select from the following formats:

        * **Locale**: Matches the locale of your browser.
        * **Standard**: 05/16/2023
        * **Long**: May 16, 2023
        * **European**: 16/05/2023
        * **ISO**: 2023-05-16
     
     * **Include time**: Select this option if you want to include a time stamp. This is unselected by default. You cannot include a time after you save the field.  
    
        Select from the following options:
        
        * **24hr**: For example: 18:00
        * **12hr**: For example: 6:00 PM 
    
1. Click **Create**.

    The new Approved date-type field is added as a column to the record type and its values are prefilled with the date (or date and time) when the record request was approved, if the record was created by submitting a request associated with approvers. 

### Approved by

You can use the Approved by field type to add the user who last approved the request to create a record. This is a read-only field, and it automatically populates with the name of the user who approved the request to create the record.

>[!TIP]
>
>The Approved by field populates with information only for records that were created by submitting a request form associated with approvers.
>
>If the form is associated with more than one approver, the name of all approvers are recorded in the Approved date field, separated by commas.
 
1. Start creating a field as described in the section [Create fields from scratch](#create-fields-from-scratch) in this article, then select the **Approved by** field type.
 
   ![Approved by field type](assets/approved-by-field-type.png)

1. Add the following information in the **New field** tab:

     * **Name**: The name of the field, as it will appear in a table or the record page. 
     * **Description**: Additional information about the field. The description of a field displays when you hover over the field's column in a table, or when you click the information icon next to the field name in the record's details page.
    
1. Click **Create**.

    The new Approved by-type field is added as a column to the record type and its values are prefilled with the name of the user who last modified each record.  

-->

## Eintrags-ID

Sie können den Feldtyp Datensatz-ID verwenden, um für jeden Datensatz eine systemgenerierte, schreibgeschützte Kennung anzuzeigen.

Nach der Erstellung wird das Feld für die Datensatz-ID automatisch mit einem alphanumerischen Wert ausgefüllt. Sie können ihn in Formelfeldern und in API-Integrationen verwenden, um jeden Datensatz eindeutig zu identifizieren.

Der Wert eines Datensatz-ID-Feldes kann nicht manuell geändert werden.

1. Beginnen Sie mit der Erstellung eines Felds, wie im Abschnitt [Felder von Grund auf neu erstellen](#create-fields-from-scratch) in diesem Artikel beschrieben, und wählen Sie dann den Feldtyp **Datensatz-ID** aus.

   Feldtyp ![Datensatz-ID](assets/record-id-field-type.png)

1. Fügen Sie in die Registerkarte **Neues Feld** folgende Informationen ein:

   * **Name**: Der Name des Felds, wie er in einer Tabelle oder auf der Datensatzseite angezeigt wird.
   * **Beschreibung**: Zusätzliche Informationen zum Feld. Die Beschreibung eines Felds wird angezeigt, wenn Sie den Mauszeiger über die Spalte des Felds in einer Tabelle bewegen oder auf das Informationssymbol neben dem Feldnamen auf der Detailseite des Datensatzes klicken.

1. Klicken Sie auf **Erstellen**.

   Das neue Feld vom Typ Datensatz-ID wird als Spalte zum Datensatztyp hinzugefügt und seine Werte werden mit einem alphanumerischen Wert vorausgefüllt.

<!--
<div class="preview">

## Document

You can use the Document field type to store and attach documents to records. 

(************add something about the limits - how many documents, what kind/ format are allowed*************)
 
1. Start creating a field as described in the section [Create fields from scratch](#create-fields-from-scratch) in this article, then select the **Document** field type.
 
(************add screen shot************ )

1. Add the following information in the **New field** tab:

     * **Name**: The name of the field, as it will appear in a table or the record page. 
     * **Description**: Additional information about the field. The description of a field displays when you hover over the field's column in a table, or when you click the information icon next to the field name in the record's details page.
     * **Field access**: Indicate the permissions you want other users to have to this field.
    
1. Click **Create**.

    The new Record ID-type field is added as a column to the record type and its values are prefilled with an alpha-numeric value. 

</div>
-->
<!--

## Object field type

You can use the Object field type when you need to store several fields that might include several pieces of information. For example, you can store the source, code, error message, or details of an object in one field. In this case, instead of having several separate single-line text fields for that, you can use an Object field to store all information in one place. 

For example, when using an Object-type field, you can store the following type of information: 

```
"{
""source"": ""string"",
""code"": ""string"",
""subCode"": ""string"",
""message"": ""string"",
""details"": ""string""
}"

```

You can also store an array of values in one field and you would rather rely on user input for each element of the array, instead of using a multi-select field type for the same purpose. For example, you can store information in the following format: 

`["EMEA", "APAC"] `

Consider the following when using Object-type fields:

* In addition to strings and arrays, you can store other value formats like HTML.
* There is no format validation for this field. 
* Object-type fields have a limit of 10,000 characters.

Create an Object field: 

1. Start creating a field as described in the section [Create fields from scratch](#create-fields-from-scratch) in this article, then select the **Created date** field type.

    ![Object field type](assets/object-field-type.png)

1. Add the following information in the **New field** tab:

     * **Name**: The name of the field, as it will appear in a table or the record page. (***********this might change and they might prepopulate it with "Created date"********)
     * **Description**: Additional information about the field. The description of a field displays when you hover over the field's column in a table, or when you click the information icon next to the field name in the record's details page.

1. Click **Create**.

    The new Object-type field is added as a column to the record type.

-->




