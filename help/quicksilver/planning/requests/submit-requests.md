---
title: Adobe Workfront-Planungsanfragen senden
description: Nachdem in Adobe Workfront Planning von einer Datensatztypseite aus ein Link zu einem Anforderungsformular für Sie freigegeben wurde, können Sie eine Anforderung hinzufügen, um Datensätze für den Datensatztyp zu erstellen, der mit dem Anforderungsformular verknüpft ist.
feature: Workfront Planning
role: User, Admin
author: Alina
recommendations: noDisplay, noCatalog
exl-id: 635045c5-17e6-483e-912b-4e9617571137
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/-ksnbkmFi7s42lp3Fnb6uVaO3JCseU48W9VSacVY-GI'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
subfeature_v2:
  - id: b04e3dc0-3a59-45b1-aa02-b0b6d5f87eff
    internal-label: Approvals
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
source-wordcount: '3300'
ht-degree: 1%
---
# Senden von Anfragen zum Erstellen von Einträgen in Adobe Workfront-Planung

<!--update title when there will be more functionality added to the Planning requests, besides creating records-->


<span class="preview">Die hervorgehobenen Informationen auf dieser Seite beziehen sich auf Funktionen, die noch nicht allgemein verfügbar sind. Sie ist nur in der Vorschau -Umgebung für alle Kunden verfügbar. Nach der Veröffentlichung in der Vorschau sind dieselben Funktionen auch monatlich in der Produktionsumgebung für Kunden verfügbar, die schnelle Versionen aktiviert haben. </span>

<span class="preview">Informationen zu Schnellversionen finden Sie unter [Aktivieren oder Deaktivieren von Schnellversionen für Ihre Organisation](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>


{{planning-important-intro}}

Nachdem ein Workspace-Manager ein Anfrageformular für einen Datensatztyp in Adobe Workfront Planning erstellt hat, können Sie das Formular zum Senden von Anfragen verwenden, die Datensätze für den mit dem Formular verknüpften Datensatztyp erstellen.

Sie können eine Workfront-Planungsanfrage aus den folgenden Bereichen senden:

* Vom Bereich Anfragen in Workfront oder vom Widget Meine Anfragen auf der Startseite.
* Von einem direkten Link zum freigegebenen Anfrageformular.
* Auf der Seite „Datensatztyp“, wenn Sie einen neuen Datensatz hinzufügen, indem Sie eine Anfrage senden. Weitere Informationen finden Sie unter [Einträge erstellen](/help/quicksilver/planning/records/create-records.md).

In diesem Artikel wird beschrieben, wie Sie eine Anfrage zum Hinzufügen neuer Datensätze zu einem Datensatztyp über den Bereich Anfragen in Workfront oder über einen freigegebenen Link senden können.

Workspace-Manager können Anfrageformulare erstellen, mit denen Sie als Benutzer oder externe Person Anfragen an Datensatztypen in Planning senden können. Die Anfragen erstellen Datensätze für den Datensatztyp, der mit dem Anfrageformular verknüpft ist.

Informationen dazu, wie ein Workspace-Manager ein Anfrageformular erstellen und es mit einem Datensatztyp verknüpfen kann, finden Sie unter [Erstellen und Verwalten eines Anfrageformulars in Adobe Workfront Planning](/help/quicksilver/planning/requests/create-request-form.md).

## Zugriffsanforderungen

+++ Erweitern, um die Zugriffsanforderungen für die in diesem Artikel beschriebene Funktionalität anzuzeigen. 

<table style="table-layout:auto"> 
<col> 
</col> 
<col> 
</col> 
<tbody> 
<tr> 
   <td role="rowheader"><p>Adobe Workfront-Paket</p></td> 
   <td> 
<p>Beliebige Workfront oder Workflows mit einem Planungspaket</p> 
ODER
<p>Beliebige Workfront-Planung beim Kauf als eigenständiges Produkt</p> 
 </tr> 
  <tr> 
   <td role="rowheader"><p>Adobe Workfront-Lizenz</p></td> 
   <td><p>Beliebig</p> 
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Adobe Planning-Lizenz</p></td> 
   <td><p>Beliebig</p> 
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Konfiguration der Zugriffsebene</p></td> 
   <td> <p>Sie müssen der Zugriffsebene sowohl einen Workflow- als auch einen Planning-Lizenztyp hinzufügen, wenn Sie sowohl einen Workflow als auch ein Planning-Paket haben</p>   
</td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Objektberechtigungen</p></td> 
   <td>   <p>Anzeigen oder Erweitern der Berechtigungen für einen Arbeitsbereich und einen Datensatztyp, wenn Sie Workfront-Benutzer sind</p>  </td> 
  </tr>  
</tbody> 
</table>

Weitere Informationen zu Zugriffsanforderungen für Workfront finden Sie unter [Zugriffsanforderungen in der Dokumentation zu Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Voraussetzungen

Folgendes muss vorhanden sein, bevor Sie eine Anfrage an ein Workfront Planning-Anfrageformular senden können:

* In Workfront Planning muss Folgendes vorhanden sein:

  * Ein Arbeitsbereich
  * Ein Datensatztyp
  * Ein mit einem Datensatztyp verknüpftes Anforderungsformular.

    Weitere Informationen finden Sie unter [Anforderungsformular in Adobe Workfront Planning erstellen](/help/quicksilver/planning/requests/create-request-form.md).

* Das Anfrageformular muss so freigegeben werden, dass Sie darauf zugreifen können. Die folgenden Szenarien sind vorhanden:

  * Intern muss das Formular für Benutzende freigegeben werden, die über die Berechtigung zum Anzeigen oder eine höhere Berechtigung für den Arbeitsbereich verfügen.

    Workfront-Benutzer können entweder über einen Link auf das Formular zugreifen oder das Anfrageformular im Bereich Anfragen von Workfront suchen.

  * Extern, indem Sie einen Link zum Datensatzformular für externe Personen freigeben, die kein Workfront-Konto haben.

    Benutzende von Workfront können auch auf den Link zugreifen, der für externe Personen freigegeben wurde.

* Bei Freigabe über einen Link darf der Link zum Formular nicht abgelaufen sein.

## Überlegungen zum Senden von Anfragen an Workfront Planning

* Eine gesendete Anfrage kann nur bearbeitet werden, bevor ein Datensatz daraus erstellt wird. Nachdem der Datensatz erstellt wurde, können Sie die gesendete Anfrage nicht mehr bearbeiten.
* Jede gesendete Anfrage erstellt einen Datensatz für den Datensatztyp, der mit dem von Ihnen verwendeten Formular verknüpft ist, wenn das Formular nicht mit einer Genehmigung verknüpft ist oder wenn die Genehmigung von allen genehmigenden Personen erteilt wurde.
* Durch das Übermitteln von Anfrageformularen erstellte Datensätze sind mit den Datensätzen identisch, die über eine andere Methode in Workfront Planning hinzugefügt wurden.

  Weitere Informationen finden Sie unter [Einträge erstellen](/help/quicksilver/planning/records/create-records.md).
* Durch das Übermitteln von Anfrageformularen erstellte Datensätze sind mit der ursprünglichen Anfrage verbunden. Diese Verbindung kann nicht entfernt werden.
* Sie können sowohl die erstellten Einträge als auch die zu ihrer Erstellung verwendeten Anfragen in den folgenden Bereichen anzeigen:
  * Bereich „Anfragen“ in Workfront.
  * In einem verbundenen Feld eines Datensatztyps in Workfront Planning, wenn Sie die Anfrage als verbundenen Datensatz hinzufügen.
  * Wenn Sie die Anfrage als verbundenen Datensatz hinzufügen, wird in Workfront Planning im Bereich „Details“ eines Datensatzes ein verknüpftes Feld angezeigt.

  >[!TIP]
  >
  >Sie können den Namen der Anfrage im Feld „Betreff“ im Bereich „Anfragen“ von Workfront oder im Feld „Ausgangsanfrageverbindung“ in Workfront Planning anzeigen.

* Gesendete Planungsanfragen sind nur in der neuen anfordernden -Version sichtbar. In der Legacy-Anfrageerfahrung werden keine Planungsanfragen angezeigt.

  Weitere Informationen finden Sie unter [Erstellen und Senden von Anfragen](/help/quicksilver/manage-work/requests/create-requests/create-submit-requests.md).
* Die Anzeige bestimmter Feldtypen in einem Anfrageformular oder auf der Seite mit den Anfragedetails nach dem Senden eines Formulars ist eingeschränkt.

  Weitere Informationen finden Sie unter [Anforderungsformular erstellen und verwalten in Adobe Workfront Planning](/help/quicksilver/planning/requests/create-request-form.md).

* Wenn Sie ein Anfrageformular übermitteln, um Datensätze aus einem globalen Datensatztyp zu erstellen, werden die neuen Datensätze je nachdem, von wo aus Sie sie übermitteln, entweder im primären oder im sekundären Datensatztyp gespeichert.

  <!--
   Depending on which environment you use to submit requests and create records,
   -->
  Die folgenden Szenarien bestehen, wenn Sie Formulare für Anfrageformulare senden, die mit globalen Datensatztypen verknüpft sind:

  * Wenn Sie ein Anforderungsformular von der Seite eines sekundären globalen Datensatztyps senden, wird der Datensatz auf der Seite des sekundären Datensatztyps angezeigt. Benutzer sehen den neuen Datensatz auch auf der Seite des primären Datensatztyps, wenn sie Zugriff zum Anzeigen des sekundären Arbeitsbereichs haben.
  * Wenn Sie ein Anfrageformular von der Seite „Primärer Datensatztyp“ aus senden oder eine andere in diesem Artikel beschriebene Methode verwenden, werden die Datensätze auf der Seite „Primärer Datensatztyp“ angezeigt.
  * Wenn das Feld **Workspace** im Anfrageformular verfügbar ist und der/die Benutzende manuell einen bestimmten Arbeitsbereich auswählt, dem der Datensatz hinzugefügt werden soll, wird der Datensatz an diesem Ort gespeichert, unabhängig davon, ob das Formular auf der primären oder der sekundären Datensatztypseite ausgewählt wurde.

  <!--
   * In the Production environment:
        * If you submit a request form associated with a global record type using any method described in this article, the records display in the primary record type's page. 
   -->

  Weitere Informationen finden Sie unter [Übersicht über Workspace-übergreifende Datensatztypen](/help/quicksilver/planning/architecture/cross-workspace-record-types-overview.md).

* Sie können eine Anfrage für andere freigeben, nachdem sie übermittelt wurde.

  Weitere Informationen finden Sie unter [Planungsanfragen freigeben](/help/quicksilver/planning/requests/share-requests.md).


<!--
Not sure how to change the request status, but dev also said: Changing the names of the statuses might lead to some inconsistency between unified-approvals-service and intake-approvals-flow.
-->

## Senden einer Anfrage an Workfront Planning im Bereich „Anfragen“ von Workfront

{{step1-to-requests}}

1. Aktivieren Sie oben rechts im Bildschirm die Einstellung **Neues Erlebnis verwenden**.
Wenn Sie diese Einstellung aktivieren, sind die Workfront Planning-Anfrageformulare im Bereich **Anfragen** von Workfront verfügbar.

   >[!TIP]
   >
   >
   >Um Workfront-Planungsanfragen in diesem Bereich senden zu können, müssen Sie die folgenden Bedingungen erfüllen:
   >
   >* Ihr Unternehmen hat eine Workfront Planning-Lizenz erworben.
   >
   >* Sie haben Zugriff, um mindestens einen Arbeitsbereich anzuzeigen.

1. Klicken Sie in **Welche Anfrage möchten Sie senden?** Dialogfeld „Konversation“ zum Öffnen einer Liste von Anfrageformularen

   ODER

   <span class="preview">Klicken Sie in der Vorschau-Umgebung im Feld „Konversation“ auf **Anfrage**. </span>
1. Select ein Anfrageformular aus der Liste oder beginnen Sie mit der Eingabe des Anfrageformularnamens und wählen Sie es aus, wenn es in der Liste angezeigt wird.

   Ein Fenster mit dem Namen des Anforderungsformulars wird oben geöffnet.

   >[!TIP]
   >
   >Workfront-Anfrage-Warteschlangen enthalten den Namen der Warteschlange und den Namen des Formulars in der Liste der Anfragen. In den Formularen für Planungsanfragen wird nur der Formularname in der Anfrageliste angezeigt.

1. Feld **Betreff** aktualisieren. Dies ist der Name der Anfrage. Dies ist ein Pflichtfeld.
1. Feld **Name** aktualisieren. Dies ist der Name des zukünftigen Datensatzes.

   >[!TIP]
   >
   >Das Feld **Name** ist für Ihr Unternehmen eindeutig und zeigt möglicherweise in Ihrer Workfront-Instanz eine andere Bezeichnung an. Das Feld ist das primäre Feld des Datensatzes.

1. Aktualisieren Sie die verbleibenden Felder im Anfrageformular. Felder mit einem roten Sternchen sind Pflichtfelder.

   >[!TIP]
   >
   >Die Werte für abhängige verbundene Datensatzfelder werden durch die Abhängigkeitsregeln zwischen den Datensätzen beschränkt. Weitere Informationen finden Sie unter [Abhängige Verbindungen verwalten](/help/quicksilver/planning/architecture/manage-dependent-connections.md).
   >
   ><span class="preview">Wenn es einen Konflikt in den ausgewählten Werten eines abhängigen Felds im Anfrageformular gibt, müssen Sie den Konflikt lösen, bevor Sie das Formular speichern können.</span>

1. (Optional und bedingt) Klicken Sie auf **Formular ausfüllen**, um eine Datei anzuhängen und das Formular von KI mit Informationen innerhalb der Datei für Sie ausfüllen zu lassen. <!--Workfront fills in the fields on the form based on information from previous requests.-->

   >[!TIP]
   >
   >* Ihr Unternehmen muss das Ausfüllen des **KI-Formulars** im Bereich „Systemeinstellungen“ zulassen, um die Funktion zum Ausfüllen des Formulars verwenden zu können.
   >
   >     Anweisungen finden Sie unter [Verwenden von Form Fill powered by AI zum Ausfüllen einer Anfrage mithilfe von Eingabeaufforderungen oder Dokumenten](/help/quicksilver/manage-work/requests/create-requests/autofill-from-prompt-document.md).
   >
   >* <span class="preview">Wenn der Workspace-Manager dem Anfrageformular eine Standardaufforderung hinzugefügt hat, füllt AI das Formular mit Informationen, die auf den in der Standardaufforderung festgelegten Regeln basieren.
   >
   >     Weitere Informationen finden Sie unter [Anforderungsformular erstellen und verwalten in Adobe Workfront Planning](/help/quicksilver/planning/requests/create-request-form.md).



1. (Bedingt) Wenn Ihr Unternehmen das Ausfüllen des **KI-Formulars** zulässt, können Sie Dokumente bei Aufforderung hochladen. KI verwendet diese Dokumente, um das Formular auszufüllen, und Sie können die KI-Vorschläge akzeptieren oder ablehnen, bevor Sie die Anfrage senden.


   Anweisungen finden Sie unter [Verwenden von Form Fill powered by AI zum Ausfüllen einer Anfrage mithilfe von Eingabeaufforderungen oder Dokumenten](/help/quicksilver/manage-work/requests/create-requests/autofill-from-prompt-document.md).
1. Klicken Sie auf **Senden**.

   Das Anfrageformular wird geschlossen und Sie kehren zum Bereich **Anfragen** zurück.

   Ihr Formular wird übermittelt und Folgendes geschieht:

   * Wenn das Anfrageformular nicht mit einer Genehmigung verknüpft war, wird die Anfrage der Liste Anfragen im Bereich Workfront-Anfragen und im Widget Meine Anfragen auf der Startseite hinzugefügt und ein neuer Datensatz wird zu dem mit dem Formular verknüpften Datensatztyp hinzugefügt.

     In den folgenden Feldern werden Anfrage- und Datensatzinformationen im Bereich Anfragen und im Widget Meine Anfragen auf der Startseite angezeigt:

     * **Betreff**: Der Name der ursprünglichen Anfrage, wie im Bereich „Anfragen“ hinzugefügt. Das Feld **Betreff** kann nicht aus der Anfrageliste ausgeblendet oder entfernt werden. Der Name enthält einen Link, der die Anfrageseite in Planning öffnet.
     * **Erstelltes Objekt**: Der Name des Datensatzes, der aus der Anforderung erstellt wurde, wie er in Planning angezeigt wird. Der erstellte Objektname enthält einen Link, der den aus der Anfrage erstellten Datensatz öffnet.
     * **Objekttyp**: Der Name des Arbeitsbereichs und der Datensatzart, in denen Datensätze aus der Anforderung in Planning erstellt wurden.
     * **Status**: Der Status des Anfrageobjekts. Weitere Informationen zum Anfragestatus finden Sie unter [Gesendete Anfragen anzeigen](/help/quicksilver/manage-work/requests/create-requests/locate-submitted-requests.md).
     * **Anfrageformular**: Der Name des Anfrageformulars, das mit dem Datensatztyp in Planning verknüpft ist.
     * **Status des erstellten Objekts**: Der Status des erstellten Datensatzes.

   * Wenn das Anfrageformular mit einer Genehmigung verknüpft war, wird die Anfrage der Anfragenliste im Bereich &quot;Workfront-Anfragen“ und dem Widget „Meine Anfragen“ mit dem Status **Überprüfung ausstehend** hinzugefügt. Ein neuer Datensatz wird der Seite „Datensatztyp“ erst hinzugefügt, nachdem ihn die genehmigenden Personen genehmigt haben.

     Weitere Informationen finden Sie unter [Hinzufügen einer Genehmigung zu einem Anfrageformular](/help/quicksilver/planning/requests/add-approval-to-request-form.md).

   * Sie können das Verbindungsfeld **Ursprüngliche Anfrage** zu einem Datensatztyp in Planning hinzufügen, um den Namen der ursprünglichen Anfrage anzuzeigen, die einen Datensatz erstellt hat. Weitere Informationen finden Sie unter [Verbinden von Datensatztypen](/help/quicksilver/planning/architecture/connect-record-types.md).
   * Die Anfrage ist nur für den Eigentümer, die genehmigende Person und die Personen sichtbar, die zumindest über Anzeigeberechtigungen für den Arbeitsbereich verfügen. Workfront-Admins können alle Anfragen anzeigen, die an einen beliebigen Arbeitsbereich im System gesendet wurden.
   * Sie erhalten eine In-App- und eine E-Mail-Benachrichtigung, dass die Anfrage entweder erfolgreich übermittelt wurde oder zur Überprüfung gesendet wurde.
   * Wenn das Anfrageformular mit einer Genehmigung verknüpft war, erhalten die genehmigenden Personen eine In-App- und eine E-Mail-Benachrichtigung, um die Anfrage zu überprüfen und zu genehmigen.

     In der Bestätigungs- oder Validierungsbenachrichtigung per E-Mail ist ein Link zur Anfrage vorhanden.

1. (Optional) Klicken Sie auf **Ihre Anfrage anzeigen** in der Bestätigungsnachricht oder den Namen der Anfrage in der Liste, um die Anfrage zu öffnen, oder klicken Sie auf das Symbol **X**, um die Bestätigung zu schließen.
1. (Optional) Um zu verwalten, wie die Informationen in der Anfragenliste angezeigt werden, aktualisieren Sie die folgenden Ansichtselemente für die Liste:

   * Ansicht
   * Filter
   * Spalten
   * Gruppierung
   * Zellen formatieren
   * Zeilenhöhe

   Weitere Informationen finden Sie unter [Erweiterte Listen verwenden](/help/quicksilver/workfront-basics/navigate-workfront/use-lists/enhanced-lists.md).

1. Klicken Sie auf den Namen einer Anfrage in der Liste.

   Die Seite mit den Anfragedetails wird geöffnet.

   ![Seite mit Kommentar anfordern](assets/new-request-page-with-comment.png)

1. (Optional) Geben Sie einen Kommentar im Bereich **Kommentare** ein.
1. (Optional und bedingt) Wenn die Anfrage darauf wartet, genehmigt zu werden, und Sie die Anfrage geöffnet haben, klicken Sie entweder auf das Symbol **Mehr** ![Menü](assets/more-menu.png) rechts neben dem Anfragenamen und dann auf **Bearbeiten** oder doppelklicken Sie auf die Felder in der Anfrage, um sie zu bearbeiten.

   >[!NOTE]
   >
   >
   >* Das Bearbeiten einer Anfrage ist nur möglich, wenn ein Datensatz noch nicht erstellt wurde und die Anfrage auf Genehmigung wartet.
   >* Einige Felder sind schreibgeschützt und können nicht bearbeitet werden.
   >* Sie können eine Anfrage nicht mehr bearbeiten, nachdem ein Datensatz daraus erstellt wurde.
   >* <span class="preview">Wenn es einen Konflikt in den ausgewählten Werten eines abhängigen Felds von der Anfrage gibt, müssen Sie den Konflikt lösen, bevor Sie die Anfrage speichern können.</span>

1. (Optional) Klicken Sie nach der Bearbeitung der Anfrage auf **Änderungen übermitteln**.
1. (Bedingt) Wenn das Anfrageformular nicht mit einer Genehmigung verknüpft ist oder die Anfrage genehmigt wurde, klicken Sie auf den Namen der Anfrage und dann auf den Namen des Datensatzes im Feld **Erstelltes Objekt**.

   Die Seite des Datensatzes wird in Workfront Planning geöffnet.

   >[!TIP]
   >
   >* Wenn das Primärfeld des Datensatzes im Anfrageformular nicht aktualisiert wurde, wird der Name des Datensatzes im Datensatzfeld der Anfrage als **Ohne Titel** angezeigt.
   >
   >* Wenn das Anfrageformular mit einer Genehmigung verknüpft ist, muss die Genehmigung erteilt werden, bevor Sie auf den Datensatz auf der Anfrageseite zugreifen können. Der Datensatz wird erst erstellt, wenn die Genehmigung erteilt wurde.
   >  Informationen zum Genehmigen von Anfragen finden Sie unter [Genehmigen einer Anfrage in Adobe Workfront Planning](/help/quicksilver/planning/requests/approve-request.md).

1. (Optional) Klicken Sie auf den Namen des Datensatztyps **1.**

   Die Seite „Datensatztyp“ wird in Workfront Planning geöffnet.

<!-- 
Moved from line 223, just after the "For information, see [Use enhanced lists]..." This is due to rendering bug.
Removing this as this is covered at a higher level in the Use enhanced lists article: 
1. (Optional) From the requests list, do any of the following:
   * Click **Filters** and start adding conditions for what requests you want to view in the Requests list. 
      ![Editing filters in the Requests area](assets/filters-editing-box-in-requests-planning-tab.png)
      You can filter by the following fields:  
      * **Workspace**: The workspace the request form is associated with.
      * **Object type**: The record type the request form is associated with.
      * **Entry date**: The date when the request was submitted.
      * **Request form**: The name of the request form used to submit the request.
      * **Status**: The status of the request.
      * **Entered by**: The name of the user who added the request. If the request was added by someone outside of Workfront, the **Entered by** field shows `N/A`.
      You can have multiple filters joined by either **And** or **Or**.
      The request list is filtered automatically, as you add the filter conditions.  
   * Click **Columns** to open the **Fields visibility and order** box, then hide, show, or rearrange the columns in the request list. 
      >[!TIP]
      >
      >You cannot add any more columns. 
      ![Columns editing box in Requests area](assets/columns-editing-box-in-requests-planning-tab.png)
   * Click the **+** icon in the upper-right corner of the request list to open the **Column manager** and add or remove columns in the requests list. 
-->

## Planungsanfrage von einer Datensatztypseite aus senden

Sie können eine Anfrage senden, wenn Sie neue Datensätze von einer Datensatztypseite hinzufügen.

{{step1-to-planning}}

1. Klicken Sie auf die Karte für einen Arbeitsbereich und dann auf die Karte für einen Datensatztyp, über den Sie Zugriff zum Erstellen von Datensätzen haben.
1. Klicken Sie in einer beliebigen Ansicht auf der Seite „Datensatztyp“ auf „Neuer Datensatz“ und dann auf **Anforderung senden**.

   >[!TIP]
   >
   >Anfrageformulare müssen erstellt und veröffentlicht werden, bevor die Option **Anfrage senden** zur Funktion **Neuer Datensatz** hinzugefügt wird.

1. Klicken Sie auf **Fortfahren**.

1. (Bedingt) Wenn der Datensatztyp über mehr als ein Anfrageformular verfügt, klicken Sie im Feld **Neue Anfrage** auf das Anfrageformular, das Sie verwenden möchten.

   Das Anfrageformular wird geöffnet.
1. Eingabe aller Informationen in alle verfügbaren Felder starten

   Oder klicken Sie auf **Formular ausfüllen**, damit KI das Formular für Sie ausfüllt. Workfront füllt die Formularfelder basierend auf Informationen aus früheren Anfragen aus.

   >[!TIP]
   >
   >Wenn Ihr Unternehmen das Ausfüllen des **KI-Formulars** im Bereich „Systemvoreinstellungen“ zulässt, können Sie Dokumente als Eingabeaufforderungen hochladen. KI verwendet diese Dokumente, um das Formular auszufüllen, und Sie können die KI-Vorschläge akzeptieren oder ablehnen, bevor Sie die Anfrage senden.
   >
   >Anweisungen finden Sie unter [Verwenden von Form Fill powered by AI zum Ausfüllen einer Anfrage mithilfe von Eingabeaufforderungen oder Dokumenten](/help/quicksilver/manage-work/requests/create-requests/autofill-from-prompt-document.md).


1. Klicken Sie auf **Anfrage senden**.

   Die Anfrage wird gesendet.

1. (Optional) Klicken Sie auf eine der folgenden Optionen:

   * **Senden Sie eine weitere Anfrage**, um ein neues Formular zu öffnen.
   * **Ihre Anfrage anzeigen**, um Ihre neue Anfrage zu öffnen.
   * Das Symbol **X** in der rechten oberen Ecke des Felds, um zur Seite „Datensatztyp“ zurückzukehren.

   Wenn mit Ihrer Anfrage keine Genehmigung verbunden ist, wurde dem in Schritt 2 ausgewählten Datensatztyp ein Datensatz hinzugefügt. <!--accurate??-->


## Senden einer Anfrage an Workfront Planning über einen freigegebenen Link in ein Anfrageformular

Die Informationen in diesem Abschnitt gelten nur für Personen, die eine Anfrage über einen freigegebenen Link senden und möglicherweise kein Workfront-Konto haben.

Externe Personen können nicht auf interne Bereiche in Workfront zugreifen, z. B. **Anfragen** oder **Home**.

1. Navigieren Sie zu dem Link, der von einem Workfront Planning-Datensatztyp für Sie freigegeben wurde.

1. Aktualisieren Sie die im Formular verfügbaren Felder. Felder mit einem Sternchen sind Pflichtfelder.

   >[!TIP]
   >
   >   Wenn das Feld **Betreff** verfügbar ist, wird es nach dem Senden der Anfrage in Workfront Planning nicht mehr angezeigt.
   >
   >Es wird empfohlen, so viele Felder wie möglich in Ihrer Anfrage zu aktualisieren, damit der neue Datensatz identifizierbar wird, wenn er zum Datensatztyp in Workfront Planning hinzugefügt wird.

1. Klicken Sie auf **Senden**.

   Ihr Formular wird gesendet und Sie erhalten eine Bestätigung.

   Wenn das Formular mit einer Genehmigung verknüpft ist, muss es genehmigt werden, bevor ein Datensatz erstellt werden kann.

1. (Optional) Klicken Sie auf **Eine weitere Anfrage einreichen**, um über denselben freigegebenen Link eine weitere Anfrage hinzuzufügen.

   * Wenn das Anfrageformular nicht mit einer Genehmigung verknüpft war, wird die Anfrage der Liste Anfragen im Bereich Workfront-Anfragen und im Widget Meine Anfragen auf der Startseite hinzugefügt und ein neuer Datensatz wird zu dem mit dem Formular verknüpften Datensatztyp hinzugefügt. Dies ist nur verfügbar, wenn Sie sich bei Workfront anmelden.

   * Wenn das Anfrageformular mit einer Genehmigung verknüpft war, wird die Anfrage zur Anfragenliste im Bereich &quot;Workfront-Anfragen“ hinzugefügt und verfügt über das Widget „Meine Anfragen“ mit dem Status „Prüfung ausstehend“. Ein neuer Datensatz wird der Seite „Datensatztyp“ erst hinzugefügt, nachdem alle genehmigenden Personen ihn genehmigt haben. Dies ist nur verfügbar, wenn Sie sich bei Workfront anmelden.

     Weitere Informationen finden Sie unter [Hinzufügen einer Genehmigung zu einem Anfrageformular](/help/quicksilver/planning/requests/add-approval-to-request-form.md).

     >[!IMPORTANT]
     >
     >Sie können nur die Anfragen anzeigen, die von Ihnen oder einer anderen Person an die Arbeitsbereiche gesendet wurden, für die Sie zumindest über die Berechtigung zum Anzeigen verfügen. Workfront-Admins können alle Anfragen anzeigen, die an einen beliebigen Arbeitsbereich im System gesendet wurden.

   * Sie erhalten eine In-App- und eine E-Mail-Benachrichtigung, dass die Anfrage entweder erfolgreich übermittelt wurde oder zur Überprüfung gesendet wurde.
   * Wenn das Anfrageformular mit einer Genehmigung verknüpft war, erhalten die genehmigenden Personen eine In-App- und eine E-Mail-Benachrichtigung, um die Anfrage zu überprüfen und zu genehmigen.

     Nachdem die Anfrage genehmigt und der Datensatz erstellt wurde, zeigen die Felder Genehmigt von und Genehmigt Datum Informationen zur Genehmigung des Datensatzes an.

1. (Optional) Klicken Sie auf **Ihre Anfrage anzeigen**, um die Anfrage in Workfront zu öffnen.

   ODER

   Klicken Sie auf [Weitere Anfrage einreichen](https://pulsar.devtest.workfront-dev.com/intake/6740a1ff44bf3a5600cf4481/request), um das Anfrageformular zu öffnen und eine neue Anfrage hinzuzufügen.

   Die Seite mit den Anfragedetails wird geöffnet.

   ![Seite mit Kommentar anfordern](assets/new-request-page-with-comment.png)

1. (Optional) Geben Sie einen Kommentar im Bereich **Kommentare** ein.
1. (Bedingt) Wenn das Anfrageformular nicht mit einer Genehmigung verknüpft ist oder die Anfrage genehmigt wurde, klicken Sie auf den Namen der Anfrage und dann auf den Namen des Datensatzes im Feld **Erstelltes Objekt**.

   Die Seite des Datensatzes wird in Workfront Planning geöffnet.

   >[!TIP]
   >
   >* Wenn der Datensatzname nicht zum Anfrageformular hinzugefügt wurde, wird der Name des Datensatzes im Datensatzfeld der Anfrage als **Nicht benannt** angezeigt.
   >
   >* Wenn das Anfrageformular mit einer Genehmigung verknüpft ist, muss die Genehmigung erteilt werden, bevor Sie auf den Datensatz auf der Anfrageseite zugreifen können.

1. (Optional) Klicken Sie auf den Namen des **Objekttyps**.

   Die Seite „Datensatztyp“ wird in Workfront Planning geöffnet.

## Erstellen einer Anfrage durch Kopieren einer vorhandenen Anfrage

Sie können eine Anfrage in der Anfragenliste in Workfront kopieren, dann die Details bearbeiten und als neue Anfrage senden.

Dies ist nur in der neuen anfragenden -Version verfügbar.

Das Kopieren einer bestehenden Planungsanfrage und das Senden als neue Anfrage ähnelt dem Kopieren einer bestehenden Workfront-Anfrage.

Weitere Informationen finden Sie unter [Kopieren und Senden von Anfragen](/help/quicksilver/manage-work/requests/create-requests/copy-and-submit-requests.md).

## Entwürfe und Anfragen aus vorhandenen Entwürfen erstellen

Sie können einen Entwurf einer Anfrage erstellen, dann zum Entwurf zurückkehren und ihn später als Anfrage übermitteln.

Dies ist nur in der neuen anfragenden -Version verfügbar. Das Erstellen von Entwürfen und Anfragen aus bestehenden Entwürfen in Workfront Planning ist identisch mit dem Erstellen aus Adobe Workfront.

Weitere Informationen finden Sie unter [Erstellen von Anfragen aus Entwürfen](/help/quicksilver/manage-work/requests/create-requests/create-requests-from-drafts.md).

## Entwürfe oder gesendete Anfragen löschen

Sie können gesendete Anfragen oder deren Entwürfe löschen, wenn Sie das neue Anfrageerlebnis verwenden.

Wenn Sie eine Planungsanfrage löschen, treten folgende Dinge auf:

* Die Anfrage kann nicht wiederhergestellt werden.
* Der aus der Anfrage erstellte Datensatz wird nicht gelöscht.
* Gelöschte Entwürfe können nicht wiederhergestellt werden. Es sind keine Datensätze mit Entwürfen verknüpft.

Das Löschen von Planungsanfragen aus einer Liste ähnelt dem Löschen von Workfront-Anfragen.

Weitere Informationen finden Sie unter [Gesendete Anfrage oder Anfrageentwurf löschen](/help/quicksilver/manage-work/requests/create-requests/delete-request-draft.md).

So löschen Sie eine Planungsanfrage nach dem Öffnen der Anfrage:

1. Öffnen Sie eine Planungsanfrage, indem Sie in der Anfragenliste auf den entsprechenden Namen klicken.
1. Klicken Sie auf das Symbol **Mehr** ![Menü erweitern](assets/more-menu.png) rechts neben dem Namen der Anfrage und dann auf **Löschen**.
1. Klicken Sie zur Bestätigung im Feld **Dauerhaftes Löschen** auf **Löschen**.

   Die Anfrage wurde gelöscht und kann nicht wiederhergestellt werden.







