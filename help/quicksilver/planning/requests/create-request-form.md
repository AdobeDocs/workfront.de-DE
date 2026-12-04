---
title: Erstellen und Verwalten eines Anfrageformulars in Adobe Workfront Planning
description: Nachdem Sie im Bereich Adobe Workfront-Planung einen Datensatztyp ausgewählt haben, können Sie ein Anforderungsformular erstellen und es mit diesem Datensatztyp verknüpfen. Sie können dann einen Link dazu für andere interne oder externe Benutzer freigeben. Benutzer mit einem Link zum Formular können die Feldwerte darin ausfüllen und durch Senden einen neuen Datensatz für den damit verknüpften Datensatztyp hinzufügen.
feature: Workfront Planning
role: User, Admin
author: Alina
recommendations: noDisplay, noCatalog
exl-id: 49f25b03-90bb-4317-9e48-289fd61df791
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/j4ZFzyPot9XkML8u1-kmO6x4lRR3X2SGBwfthepmir0'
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
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 0fb59b076246dd328033f7e30c33249676749018
workflow-type: tm+mt
source-wordcount: '3468'
ht-degree: 2%
---
# Erstellen und Verwalten eines Anfrageformulars in Adobe Workfront-Planung

<!--update the metadata with real information when making this available in TOC and in the left nav-->

<!--this article needs to be re-built - the structure is odd; some of the information needs to move to other articles - like the approval information - there is a standalone approval article - move there-->

<!--take Preview and Production references at Production time-->


<span class="preview">Die hervorgehobenen Informationen auf dieser Seite beziehen sich auf Funktionen, die noch nicht allgemein verfügbar sind. Sie ist nur in der Vorschau -Umgebung für alle Kunden verfügbar. Nach der Veröffentlichung in der Vorschau sind dieselben Funktionen auch monatlich in der Produktionsumgebung für Kunden verfügbar, die schnelle Versionen aktiviert haben. </span>

<span class="preview">Informationen zu Schnellversionen finden Sie unter [Aktivieren oder Deaktivieren von Schnellversionen für Ihre Organisation](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>


{{planning-important-intro}}

Sie können ein Anfrageformular erstellen und es mit einem Datensatztyp in Adobe Workfront Planning verknüpfen. Sie können das Formular dann für andere freigeben und diese können Anfragen zum Erstellen von Datensätzen dieses Typs senden.

In diesem Artikel wird beschrieben, wie ein Workspace-Manager ein Anfrageformular erstellen kann, das mit einem Datensatztyp verknüpft ist.

Informationen zum Senden einer Anfrage an einen Datensatztyp zum Erstellen eines Datensatzes finden Sie unter [Senden von Adobe Workfront Planning-Anfragen zum Erstellen von Datensätzen](/help/quicksilver/planning/requests/submit-requests.md).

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
<ul> 
<li><p>Beliebige Workfront oder Workflows mit einem Planungspaket</p></li>
   ODER
<li><p>Jedes Planungspaket, wenn es als eigenständiges Produkt gekauft wird</p></li></ul>
   </td> </tr>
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
   <td>   <p>Verwalten von Berechtigungen für einen Arbeitsbereich oder Datensatztyp</p>  
   <p>Systemadministratoren haben Berechtigungen für alle Arbeitsbereiche, einschließlich der nicht erstellten</p>  </td> 
  </tr>  
</tbody> 
</table>

Weitere Informationen zu Zugriffsanforderungen für Workfront finden Sie unter [Zugriffsanforderungen in der Dokumentation zu Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Einschränkungen bei der Anzeige von Feldern und Werten in Anfrageformularen

Es gibt Einschränkungen darin, wie bestimmte Felder im Anfrageformular angezeigt werden und wie ihre Werte später auf der Seite Datensätze oder Anfragedetails angezeigt werden, nachdem Sie eine Anfrage senden.

Informationen zum Senden von Workfront-Planungsanfragen finden Sie unter [Senden von Adobe Workfront-Planungsanfragen zum Erstellen von Datensätzen](/help/quicksilver/planning/requests/submit-requests.md).

* Im Folgenden finden Sie Einschränkungen für die Anzeige bestimmter Felder in Anfrageformularen, in Datensätzen, die von einem Anfrageformular erstellt wurden, oder auf der Seite mit den Anfragedetails:

  * Sie können keine Felder der folgenden Typen zu einem Anfrageformular hinzufügen:

    * Erstellt von, Zuletzt geändert von, Genehmigt von
    * Erstellungsdatum, Datum der letzten Änderung, Genehmigungsdatum
    * Eintrags-ID
    * Suchfelder der Workfront-Objekte
    * Suchfelder für verknüpfte Datensätze in Workfront

* Im Folgenden werden die Unterschiede zwischen der Anzeige von Feldformaten im Formular-Builder für Anfragen und der Formatierung der Werte der Felder im Datensatz oder auf der Seite mit den Anfragedetails beschrieben:

  * Die Felder Währung, Zahl und Prozentsatz werden im Formular-Builder als einzeiliges Textfeld angezeigt.

    Das Feldformat wird jedoch beibehalten und die Feldwerte werden nach dem Senden der Anfrage als Währung, Zahlen und Prozentsätze auf dem Datensatztyp und auf der Seite mit den Anfragedetails angezeigt.

* Im Folgenden wird beschrieben, wie einige Feldwerte auf Anfrageformularen und den Anfragedetailseiten angezeigt werden:

  * Die spezielle Formatierung für die Felder Währung, Zahl und Prozentsatz wird nicht beibehalten. Beispielsweise bleibt die Dezimalgenauigkeit für die Werte dieser Felder in diesen Bereichen nicht erhalten.
  * Personenfeldwerte werden als IDs angezeigt.
  * Formelfelder, die nicht auf andere Felder oder Berechnungen verweisen, zeigen keine Werte an. Beispiel: Ein Feld mit einer `STRING`-Formel zeigt den Wert „K. A.“ an.
  * Formelfelder, die auf Währungsfelder verweisen, zeigen die Werte ohne Berücksichtigung von Wechselkursen an.
  * Die Werte der Absatzfelder zeigen auf dem Anfrageformular den Wert „K. A.“ an und auf der Seite mit den Anfragedetails werden HTML-Tags anstelle des formatierten Texts angezeigt.

* Sie können keine Anfrageformulare zu globalen Datensatztypen in ihrem sekundären Arbeitsbereich hinzufügen.

  Weitere Informationen finden Sie unter [Übersicht über Workspace-übergreifende Datensatztypen](/help/quicksilver/planning/architecture/cross-workspace-record-types-overview.md).

## Anfrageformular erstellen

Um ein Anfrageformular zu erstellen, müssen Sie Folgendes ausfüllen:

* Hinzufügen eines neuen Formulars und Konfigurieren seiner Felder und Inhaltselemente
* Konfigurieren Sie die Einstellungen des Formulars, um Validierungen und Abschlussoptionen für zukünftige Anfragen hinzuzufügen
* Formular veröffentlichen

### Hinzufügen eines neuen Formulars

{{step1-to-planning}}

1. Klicken Sie auf den Arbeitsbereich, in dem Sie Datensätze hinzufügen möchten.

   Der Arbeitsbereich wird geöffnet und die Datensatztypen werden als Karten angezeigt.

1. Klicken Sie auf eine Karte vom Typ Datensatz. Informationen zum Erstellen eines Datensatztyps finden Sie unter [Erstellen von Datensatztypen](/help/quicksilver/planning/architecture/create-record-types.md).

   Die Seite Datensatztyp wird in der Ansicht geöffnet, auf die Sie zuletzt zugegriffen haben. Standardmäßig wird eine Seite mit dem Datensatztyp in der Listenansicht geöffnet.

1. Klicken Sie auf das Menü **Mehr** ![Mehr Menü](assets/more-menu.png) rechts neben dem Namen des Datensatztyps in der Seitenkopfzeile und dann auf **Anfrageformular erstellen**, wenn Sie das Formular zum ersten Mal erstellen. Klicken Sie auf **Formulare anfordern**.

   Die Seite **Anfrageformulare** wird geöffnet, und die Anfragen werden in der Listenansicht angezeigt.

   ![Seite mit Anfrageformularen](assets/request-forms-in-list-view.png)

1. Klicken Sie auf **Neues Anfrageformular**, um ein neues Formular hinzuzufügen.

   Das Feld **Anforderungsformular erstellen** wird geöffnet.

1. Aktualisieren Sie im Feld **Anfrageformular erstellen** den Namen des Anfrageformulars. Standardmäßig lautet der Name des Formulars **Unbenanntes Formular**. <!--check this; you logged a bug to rename it to 'Untitled request form' but was it fixed?-->
1. (Empfohlen) Klicken Sie auf das Menü **Mehr** neben dem Namen des Anfrageformulars und dann auf **Umbenennen**, um den Namen zu aktualisieren

   ODER

   <span class="preview">Klicken Sie in der Vorschau-Umgebung im Anfrageformular in das Feld für den Formularnamen, um den Namen zu aktualisieren.</span>
1. (Optional) Fügen Sie eine **Beschreibung** für das Anfrageformular hinzu.

   <!--Not possible yet: The Description is visible when you access the request form from the Requests area of Workfront.-->

1. Klicken Sie auf **Erstellen**.

   Der Builder für Anfragen für den ausgewählten Datensatztyp wird auf der Registerkarte **Formular** geöffnet.

   ![Bearbeitungsmodus für Kampagnenanfragen](assets/campaigns-request-form-edit-mode.png)

   Das Anfrageformular enthält standardmäßig die folgenden Informationen:

   * Verfügbare Datensatzfelder in der Tabellenansicht des ausgewählten Datensatztyps.

     Die im Anfrageformular enthaltenen Felder sind für alle sichtbar, die eine Anfrage an diesen Datensatztyp senden.

   * **Standardabschnitt**: Dies ist der standardmäßige Abschnittsumbruch, den Workfront auf das Anfrageformular anwendet. Alle Datensatzfelder werden im Bereich **Standardabschnitt** angezeigt.
   * Feld **Betreff**: Das Feld, das die Anfrage in Workfront identifiziert. Die Konfiguration und der Wert des Felds **Betreff** können nicht bearbeitet werden.

     >[!NOTE]
     >
     >* Für das Feld **Betreff** ist ein Wert erforderlich, wenn er im Anfrageformular sichtbar ist. Sie können jedoch bei Bedarf das Feld **Betreff** entfernen. Anfordernde sehen es nicht im Formular, wenn sie die Anfrage senden.
     >* Wenn in einem Anfrageformular das Feld **Betreff** fehlt, aber ein Namensfeld für den Namen des zukünftigen Datensatzes vorhanden ist, wird dem Namen der Anfrage automatisch derselbe Name zugewiesen wie dem erstellten Datensatz.
     >* Wenn sowohl das Feld **Betreff** als auch das Feld **Name** im Anfrageformular fehlen, wird die Anfrage nach dem folgenden Muster benannt: `< Request form name > < Entry date of the request >`. Der Datensatz heißt **Nicht benannt**.
     >* Um die Informationen des Felds **Betreff** in Workfront Planning anzuzeigen, können Sie das Verbindungsfeld **Ursprüngliche Anfrage** zu dem Datensatztyp hinzufügen, der mit dem Anfrageformular verknüpft ist. Weitere Informationen finden Sie unter [Verbinden von Datensatztypen](/help/quicksilver/planning/architecture/connect-record-types.md).


1. (Optional) Bewegen Sie den Mauszeiger über alle Felder im Formular, die Sie entfernen möchten, und klicken Sie dann auf das Symbol **x**, um sie zu entfernen. Sie werden der Registerkarte **Felder** links neben dem Formular hinzugefügt.

1. (Optional) Gehen Sie wie folgt vor, um den **Standardabschnitt** aus dem Formular zu entfernen:

   1. Entfernen Sie alle Felder aus dem **Standardabschnitt**.
   1. Klicken Sie auf die Registerkarte **Inhaltselemente** und fügen Sie einen neuen Abschnitt und dann einen Namen für den Abschnitt hinzu.
   1. Fügen Sie Felder zum neuen Abschnitt hinzu.
   1. Klicken Sie auf das Symbol **x**, um den **Standardabschnitt** zu entfernen.
1. Klicken Sie auf ein beliebiges Feld und verwenden Sie dann die Steuerelemente im rechten Bereich im Formular, um ihre Größe oder eine der folgenden Informationen zu definieren:

   * **Größe**: Steuert den Platz, den das Feld im Formular einnimmt. Nicht für alle Feldtypen verfügbar.
   * **Beschriftung**: Dies ist der Name des Felds, wie er im Anfrageformular angezeigt wird. Der Name des Datensatzfelds wird dadurch nicht geändert.
   * **Anweisungen**: Fügen Sie weitere Informationen über das Feld hinzu.

   * **Wahlen**: Dies ist nur für ausgewählte Felder verfügbar. Führen Sie einen der folgenden Schritte aus:

     * Klicken Sie auf **Auswahl A-Z sortieren**, um sie automatisch zu sortieren.
     * Auswahl per Drag-and-Drop ziehen oder manuell sortieren.
     * Klicken Sie auf das Symbol **Einstellungen** ![Einstellungssymbol](assets/settings-icon.png), dann auf **Select by Default**, um anzugeben, welche Option die Standardoption ist, oder auf **Auswahl ausblenden**, um sie auszublenden.

   >[!TIP]
   >
   >Sie können Optionen in einem Planungsanfrageformular nicht umbenennen oder entfernen. Sie müssen die Feldoptionen in der Tabellenansicht des Datensatztyps bearbeiten.

1. Wählen Sie im Bereich **Erweiterte Einstellungen** eine der unten aufgeführten Optionen aus. Nicht alle Optionen stehen für alle Feldtypen zur Verfügung.

   * **Pflichtfeld festlegen**: Wenn diese Option aktiviert ist, muss das Feld einen Wert enthalten. Andernfalls kann das Formular nicht gesendet werden.
   * **Logik hinzufügen**: Definieren Sie, welche Bedingungen erfüllt sein müssen, damit das Feld angezeigt oder ausgeblendet wird. Logik hinzufügen ist nur verfügbar, wenn Felder Einzel- und Mehrfachauswahlfelder sind oder diesen vorangestellt sind. Die Regeln Validierung und Standardwert sind nicht für alle Feldtypen verfügbar.

   Wählen Sie aus den folgenden Optionen aus:

   * **Anzeige**
   * **Überspringen**
   * **Standardwert**
   * **Validierung**
   * **Formatierung**
   * **Bearbeitbarkeit**

   Weitere Informationen finden Sie unter [Logikregeln zu benutzerdefinierten Formularen und Feldern hinzufügen](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/display-skip-logic-form-designer.md).

   >[!TIP]
   >
   >Der Feldtyp der einzelnen Felder wird oben im rechten Bereich angezeigt, nachdem Sie das Feld im Formular ausgewählt haben.

1. (Optional) Klicken Sie mit der rechten Maustaste auf ein Feld und ziehen Sie es per Drag-and-Drop an eine andere Position im Formular.
1. (Optional) Klicken Sie auf die Registerkarte **Inhaltselemente** auf der linken Seite des Formulars und fügen Sie eines der folgenden Elemente hinzu:

   * **Beschreibender Text**: Fügen Sie beispielsweise Anweisungen für einen neuen Abschnitt hinzu.
   * **Abschnittsumbruch**: Dies ist ein Bereich im Formular, der mehrere Felder enthält.

     >[!TIP]
     >
     >Das Erstellen eines Planungsanfrageformulars ähnelt dem Erstellen eines benutzerdefinierten Workfront-Formulars. Weitere Informationen finden Sie unter [Erstellen eines benutzerdefinierten Formulars](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/design-a-form.md).

1. (Optional) Klicken Sie auf **Vorschau**, um anzuzeigen, wie das Formular für andere Benutzer angezeigt wird, wenn diese es zum Senden einer Anfrage verwenden.
1. Fahren Sie mit einer der folgenden Aktionen fort:

   * [Formulareinstellungen konfigurieren](#configure-form-settings), wenn Sie weitere Details für das Formular konfigurieren möchten
   * [Formular veröffentlichen](#publish-form), um das Formular zu veröffentlichen, damit Benutzer Anfragen an es senden können
   * [Anfrageformular freigeben](#share-a-request-form), um das Formular für andere freizugeben oder öffentlich zu machen

### Konfigurieren von Formulareinstellungen

Auf der Registerkarte Einstellungen können Sie Genehmigungsregeln festlegen, konfigurieren, wann eine in diesem Formular erstellte Anfrage als abgeschlossen markiert wird, und Benutzern Standardberechtigungen zuweisen, die mit zukünftigen, über das Formular gesendeten Anfragen interagieren.

Genehmigungsregeln definieren den Genehmigungsprozess basierend auf den Feldwerten in den gesendeten Anfragen.

Wenn beispielsweise ein Anfrageformular das Feld „Kampagnentyp“ aufweist, kann eine Regel erstellt werden, die die Anfrage an eine Person sendet, wenn das Feld den Wert „Digital“ hat, und an eine andere Person, wenn es den Wert „Drucken“ hat.

Im Genehmigungsprozess werden mehrere Phasen unterstützt. Wenn alle erforderlichen Entscheidungen in einem Schritt getroffen wurden, beginnt der nächste Schritt, und die genehmigenden Personen des neuen Schritts erhalten eine E-Mail-Benachrichtigung.

Weitere Informationen zum Hinzufügen von Genehmigungen finden Sie unter [Hinzufügen einer Genehmigung zu einem Anfrageformular](/help/quicksilver/planning/requests/add-approval-to-request-form.md).

Mit Abschlussoptionen können Sie festlegen, ob eine Anfrage beim Erstellen des angeforderten Objekts als „abgeschlossen“ markiert wird oder wann das erstellte Objekt abgeschlossen ist. Sie definieren, wann das Objekt basierend auf einer angegebenen Bedingung abgeschlossen sein soll.

Verwenden Sie den Abschnitt Berechtigungen im Bereich Einstellungen eines Anfrageformulars, um die Standardberechtigungen von Anfragenden <span class="preview"> und Nicht-Anfragenden</span> für die mit dem Formular erstellten Anfragen zu definieren.

So konfigurieren Sie Formulareinstellungen:

1. Beginnen Sie mit der Erstellung oder Bearbeitung eines Anfrageformulars, wie im Abschnitt [Erstellen eines Anfrageformulars](#begin-creating-a-request-form) beschrieben.

   Das Anfrageformular für den ausgewählten Datensatztyp wird auf der Registerkarte Formular geöffnet.
1. (Optional) Richten Sie alle Formulardetails ein, wie in [Einrichten von Formulardetails](#set-up-form-details) beschrieben.

1. Um mit der Konfiguration von Genehmigungsregeln zu beginnen, klicken Sie im linken Navigationsbereich auf das Symbol **Genehmigungen** ![Genehmigungen](assets/approvals-icon-on-form.png).

   Sie können ein- oder mehrstufige Genehmigungsregeln erstellen und einer Genehmigung Benutzer oder Teams zuweisen.

   Weitere Informationen zum Hinzufügen von Genehmigungen finden Sie unter [Hinzufügen einer Genehmigung zu einem Anfrageformular](/help/quicksilver/planning/requests/add-approval-to-request-form.md).

1. Klicken Sie im linken Bedienfeld auf **Optionen für das Abschließen von Anfragen**.
1. Wählen Sie aus den folgenden Optionen aus:

   * **Die Anfrage wird abgeschlossen, wenn das angeforderte Objekt erstellt wird**: Dadurch wird die Anfrage abgeschlossen, wenn der Datensatz erstellt wird.
   * **Die Anfrage wird abgeschlossen, wenn das angeforderte Objekt abgeschlossen ist**: Dadurch wird die Anfrage abgeschlossen, wenn der Datensatz als abgeschlossen markiert ist.

1. (Bedingt) Wenn Sie ausgewählt haben, dass die Anfrage als abgeschlossen markiert werden soll, wenn das angeforderte Objekt abgeschlossen ist, wählen Sie das Feld und den Wert aus, der angibt, wann das Objekt abgeschlossen ist. Sie können beispielsweise das Feld Status und den Wert Abgeschlossen auswählen, um die Anfrage abzuschließen, wenn der Status des erstellten Objekts auf Abgeschlossen gesetzt ist.

1. Klicken Sie im linken Bedienfeld auf **Berechtigungen**, um die Berechtigungen zu konfigurieren, die Benutzende standardmäßig für Anfragen haben, die mit diesem Formular gesendet werden. Die hier erteilten Berechtigungen werden für zukünftige Anfragen sofort wirksam und wirken sich nicht auf bestehende Anfragen aus.
1. <span class="preview">Im Abschnitt **Anfordererzugriff**</span> Select die Berechtigungsstufe für die an dieses Formular gesendeten Anfragen für die Benutzer, die Anfragen mithilfe dieses Formulars senden:

   * **Anzeigen**: Alle Antragsteller können das Formular kommentieren und freigeben.
   * **Mitwirken**: Alle Anfragenden können Kommentare abgeben, das Formular freigeben und bearbeiten.
   * **Verwalten**: Alle Anfragenden können das Formular kommentieren, freigeben, bearbeiten und löschen. Dies ist die Standardberechtigung.

1. (Optional) <span class="preview">Deaktivieren Sie im Abschnitt **Anfordererzugriff**</span> für jede Berechtigungsstufe die granularen Berechtigungen, um zu verhindern, dass **jeder, der diese Anfrage sendet**, die folgenden Aktionen ausführt:

   * Kommentar
   * Freigeben
   * Bearbeiten. Nicht für Ansicht verfügbar.
   * Löschen. Nicht verfügbar für Contribute und Ansicht.

     >[!TIP]
     >
     >Die granulare Berechtigung, deren Auswahl Sie hier aufheben, wird abgeblendet, wenn Sie die Anfrage für diese Benutzer auf der Anfrageseite freigeben.

1. <span class="preview">Im Abschnitt **Zugriff anderer Benutzer** wählen Sie die Berechtigungsstufe für die an dieses Formular gesendeten Anfragen für **Alle in diesem Arbeitsbereich**: </span>

   <div class="preview">

   * **Kein Zugriff**: Kein Benutzer im Arbeitsbereich kann auf Anfragen zugreifen, die mit diesem Formular gesendet wurden.
   * **Anzeigen**: Workspace-Benutzer können das Formular kommentieren und freigeben. Dies ist die Standardberechtigung.
   * **Mitwirken**: Workspace-Benutzer können das Formular kommentieren, freigeben und bearbeiten.
   * **Verwalten**: Workspace-Benutzer können das Formular kommentieren, freigeben, bearbeiten und löschen.

   </div>

1. <span class="preview">(Optional) Deaktivieren Sie in der Liste der möglichen Berechtigungen eine der granularen Berechtigungen für jede Berechtigungsstufe, um zu verhindern, dass Workspace-Benutzer die folgenden Aktionen ausführen:</span>

   <div class="preview">

   * Kommentar
   * Freigeben
   * Bearbeiten. Nicht für Ansicht verfügbar.
   * Löschen. Nicht verfügbar für Contribute und Ansicht.

   </div>

1. <span class="preview"> Fügen Sie in dem im unteren Teil dieses Abschnitts angegebenen Feld Personen, Gruppen, Teams und Rollen von Unternehmen hinzu, um anzugeben, welche Benutzenden, die die Anfrage nicht gesendet haben, über die angegebenen Berechtigungen verfügen. </span>

1. <span class="preview"> Beginnen Sie im Feld **Nach Personen, Gruppen, Teams, Rollen und Unternehmen suchen** mit dem Hinzufügen von Entitäten und gewähren Sie ihnen Berechtigungen zum Anzeigen, Mitwirken oder Verwalten.</span>
   >[!TIP]
   >
   ><span class="preview">Die granulare Berechtigung, deren Auswahl Sie hier aufheben, wird bei der Freigabe der Anfrage für diese Benutzer auf der Anfrageseite abgeblendet.</span>

1. <span class="preview">Klicken Sie auf **Ausfüllen eines KI-Formulars**, um eine benutzerdefinierte Eingabeaufforderung zu konfigurieren, wenn die Funktion **Formular ausfüllen** beim Senden von Anfragen verwendet wird. </span>

   >[!TIP]
   >
   ><span class="preview">Sie müssen eine Datei anhängen, wenn Sie KI verwenden, um das Anfrageformular auszufüllen, damit die Aufforderung wirksam wird. </span>

1. <span class="preview">Aktivieren Sie die Einstellung **Standardaufforderung aktivieren** und fügen Sie dann eine Standardaufforderung hinzu. </span>

   <span class="preview">Machen Sie die Eingabeaufforderung so detailliert wie möglich. Wenn Sie beispielsweise bei Verwendung des Formulars zum Ausfüllen immer Dateien mit Datumsangaben verwenden, können Sie der Eingabeaufforderung „Datumsangaben immer im europäischen Format speichern“ hinzufügen. </span>

   <span class="preview">Wenn Sie die Funktion **Formular ausfüllen** verwenden und beim Senden einer Anfrage mit diesem Formular eine Datei anhängen, führt AI bei der neuen Anfrage die Änderungen durch, die Sie an dieser Standardaufforderung vornehmen. Sie haben die Möglichkeit, die Änderungen zu überprüfen, bevor Sie sie übermitteln. </span>

   Beispiel für eine ![Standardaufforderung zum Ausfüllen eines KI-Formulars](assets/ai-form-fill-with-default-prompt-example.png)

1. Weiter zu [Formular veröffentlichen](#publish-form).

1. Klicken Sie auf **Speichern**.

### Formular veröffentlichen

1. Nachdem Sie das Formular erstellt und gespeichert haben, klicken Sie auf **Veröffentlichen**, um das Formular zu veröffentlichen und einen eindeutigen Link für es zu erhalten.

   Folgendes geschieht:

   * Die Schaltfläche **Veröffentlichen** wurde entfernt.

     Das Formular wird im Bereich Anfragen des Hauptmenüs in Workfront verfügbar.
   * Die Schaltfläche **Veröffentlichung aufheben** ersetzt die Schaltfläche **Veröffentlichen**. Wenn Sie darauf klicken, ist der Zugriff auf das Formular nicht möglich.
   * Dem Formular wird eine Schaltfläche **Freigeben** hinzugefügt.

1. Klicken Sie auf **Freigeben**, um das Formular für andere freizugeben.

   Informationen zum Freigeben eines Anfrageformulars finden Sie im Abschnitt [Freigeben eines Anfrageformulars](#share-a-request-form) in diesem Artikel
1. Klicken Sie auf den nach links zeigenden Pfeil links neben dem Namen des Formulars in der Kopfzeile, um das Formular zu schließen.

   Die Liste **Anfrageformulare** wird geöffnet, und das Formular wird in der Liste angezeigt.

## Anforderungsformular freigeben

1. Navigieren Sie zu einer Liste von Anfrageformularen und führen Sie einen der folgenden Schritte aus:

   * Klicken Sie auf der Seite des Datensatztyps rechts neben dem Namen des Anfrageformulars auf das Menü **Mehr** ![Menü](assets/more-menu.png).
   * Klicken Sie auf den Namen eines Anfrageformulars in der Liste, um es zu öffnen.

1. Klicken Sie auf **Freigeben**, um das Formular für andere freizugeben.

1. Um das Formular intern freizugeben, wählen Sie die Registerkarte **Interne Freigabe** aus, suchen Sie im Feld **Zugriff gewähren zum Senden dieses Formulars** nach dem Namen eines Benutzers, Teams, Aufgabengebiets, einer Gruppe oder eines Unternehmens und wählen Sie es aus, wenn es in der Liste angezeigt wird. Die Berechtigung **Senden** ist für jede Entität standardmäßig ausgewählt.

1. (Optional) Klicken Sie auf das Dropdown-Menü nach dem Namen einer Entität und dann auf **Entfernen**, um diese aus der Liste zu entfernen und die Freigabe des Formulars für sie aufzuheben.

   >[!NOTE]
   >
   >Zusätzlich zu Teams, Gruppen, Unternehmen und Aufgabengebieten können Sie nur für Benutzende freigeben, die der Adobe Admin Console hinzugefügt wurden. Benutzende, die nur Workfront unterstützen, können nicht hinzugefügt werden. Weitere Informationen finden Sie unter [Verwalten von Benutzern in der Adobe Admin Console](/help/quicksilver/administration-and-setup/add-users/create-and-manage-users/admin-console.md).

1. Wählen Sie im Abschnitt **Wer Anfragen über dieses Formular senden kann** eine der folgenden Optionen, um anzugeben, welche Benutzertypen auf dieses Formular zugreifen können:

   * Nur eingeladene Personen haben Zugriff
   * Jede Person mit Zugriff auf den Arbeitsbereich (Ansicht oder höher)
   * Jede Person mit Zugriff auf den Arbeitsbereich (Beitrag oder höher)

   ![Feld für Anfrage freigeben](assets/share-box-for-request-form.png)

1. (Optional) Klicken Sie auf **Link kopieren**, um den Link zum Formular für Personen freizugeben, die Zugriff auf das Formular haben und Anfragen senden können. Der Link wird in die Zwischenablage kopiert und kann für andere freigegeben werden.
1. Um das Formular öffentlich freizugeben, wählen Sie die Registerkarte **Öffentliche Freigabe** aus und aktivieren Sie dann die Einstellung **Öffentlichen Link erstellen**. Er ist standardmäßig deaktiviert.

   ![Öffentliche Freigabe für Anfrageformular](assets/share-request-form-publicly-tab.png)

   >[!WARNING]
   >
   >* Wenn Sie die Einstellung **Öffentlichen Link erstellen** aktivieren, kann jeder auf das Formular zugreifen und einen neuen Datensatz senden, auch Personen außerhalb Ihres Unternehmens, die kein Workfront-Konto haben.
   >
   >* Ein Formular, das die folgenden Feldtypen enthält, kann nicht öffentlich freigegeben werden:
   >
   >     * Workfront- oder Adobe Experience Manager-Verbindungen
   >     * Personen
   >

1. Wählen Sie ein Ablaufdatum für **Links** aus.

   Sie können zukünftige Termine innerhalb von 180 Tagen ab dem aktuellen Datum auswählen.

   >[!TIP]
   >
   >Nach Ablauf des Freigabedatums ist das Anfrageformular nicht mehr im Bereich Anfragen von Workfront verfügbar und die Links, die für andere Benutzende freigegeben sind, sind nicht mehr zugänglich.

   Personen erhalten nach Ablauf des Links einen Fehler, und Sie müssen das Link-Datum aktualisieren und einen neuen Link zur Freigabe generieren, bevor Personen erneut auf das Formular zugreifen können.

1. (Optional und bedingt) Klicken Sie auf **Speichern**, um die Freigabedetails für das Formular zu speichern.
1. (Bedingt) Wenn das Formular zuvor gespeichert wurde, klicken Sie auf **Link kopieren**.

   Die Formularfreigabeoptionen werden gespeichert und der Link wird in die Zwischenablage kopiert. Sie können sie jetzt für andere freigeben.

   Informationen zum Erstellen von Datensätzen mithilfe eines Links zu einem Anfrageformular finden Sie unter [Senden von Adobe Workfront-Planungsanfragen](/help/quicksilver/planning/requests/submit-requests.md).

1. (Bedingt) Wenn Sie das Formular geöffnet haben, klicken Sie auf **Speichern** in der rechten unteren Ecke der Registerkarte **Formular**, um das Formular zu speichern.

## Verwalten vorhandener Anfrageformulare

1. Klicken Sie auf den Arbeitsbereich, in dem Sie Anfrageformulare verwalten möchten.

   Der Arbeitsbereich wird geöffnet und die Datensatztypen werden als Karten angezeigt.

1. Klicken Sie auf eine Karte vom Typ Datensatz. Informationen zum Erstellen eines Datensatztyps finden Sie unter [Erstellen von Datensatztypen](/help/quicksilver/planning/architecture/create-record-types.md).

1. Klicken Sie auf das Menü **Mehr** ![Mehr Menü](assets/more-menu.png) rechts neben dem Namen des Datensatztyps in der Seitenkopfzeile und dann auf **Formulare anfordern**.

   Die Seite **Anforderungsformulare** wird geöffnet, und alle mit dem Datensatztyp verknüpften Anforderungsformulare werden in einer Listenansicht angezeigt.
1. (Optional) Aktualisieren Sie die folgenden Ansichtselemente auf der Seite **Anfrageformulare**, um die Anzeige von Informationen in der Tabelle zu ändern:

   * Spalten
   * Gruppierung
   * Zeilenhöhe

   Weitere Informationen finden Sie unter [Listenansicht verwalten](/help/quicksilver/planning/views/manage-the-list-view.md).

1. (Optional) Bewegen Sie den Mauszeiger über den Namen eines Anfrageformulars in der Listenansicht, klicken Sie dann auf das Menü **Mehr** ![Mehr Menü](assets/more-menu.png) rechts neben dem Formularnamen und klicken Sie auf eine der folgenden Optionen:

   * **Formular bearbeiten**: Klicken Sie hier, um weitere Informationen über das Formular zu bearbeiten.
   * **Veröffentlichung aufheben**: Klicken Sie auf diese Option, um die Veröffentlichung des Formulars aufzuheben, wodurch es aus dem Bereich „Anfragen“ in Workfront entfernt wird.
   * **Freigeben**: Klicken Sie hier, um zu ändern, wer Zugriff auf das Formular hat.
   * **Link kopieren**: Klicken Sie hier, um den Link des Anfrageformulars schnell zu kopieren, ohne das Formular zu öffnen.
   * **Löschen**: Klicken Sie hierauf, um das Formular zu löschen. Alle über das Formular hinzugefügten Anfragen und Datensätze werden nicht gelöscht. Das Formular kann nicht wiederhergestellt werden.

   ![Menü „Mehr“ auf dem Anfrageformular aus der Liste der Anfrageformulare](assets/more-menu-on-request-form-from-request-forms-list.png)

1. Klicken Sie in der Kopfzeile auf den nach links zeigenden Pfeil links neben **Anfrageformulare**, um die Liste der Anfrageformulare zu schließen.

   <!--
   Not possible anymore: 
      The record type page opens. 
   1. (Optional and conditional) Click the **More** menu ![More menu](assets/more-menu.png) to the right of the record type name in the header, then do one of the following: 
      
      1. Click **Update request form** to make any changes to the request form, then click a request form to open and edit it.
      1. Click **Copy link to request form**  to share the link to the form with others. 
   -->

1. (Optional) Wechseln Sie zum Bereich **Anfragen** in Workfront und suchen Sie das freigegebene Formular, um eine Anfrage zu senden. Weitere Informationen finden Sie unter [Adobe Workfront-Planungsanfragen zum Erstellen von Datensätzen einreichen](/help/quicksilver/planning/requests/submit-requests.md).

<!--

This information is for unified intake process: 

<div class="preview">

#### Create a request form from the Requests area of Workfront

1. Click the **[!UICONTROL Main Menu]** icon ![Main Menu](/help/_includes/assets/main-menu-icon.png) in the upper-right corner of Adobe Workfront, or (if available), click the **[!UICONTROL Main Menu]** icon ![Main Menu](/help/_includes/assets/main-menu-icon-left-nav.png) in the upper-left corner, then click **Requests**.
1. In the upper-right corner of the screen, click **Request forms**.
1. (Conditional) If you are editing an existing request form, select it from the list, then continue to [Configure the form](#confgure-the-form).
1. If you are creating a new request form, in the upper-right corner of the screen, click **New request form**.

   The Create request form box opens

1. In the Create request form box, update the name of the request form. By default, the name of the form is **Untitled form**. 
1. In the Object types field, select the record type that the request form will be associated with. Record types are grouped into the workspace that they exist within.
1. (Optional) Add a **Description** for the request form. 

1. Click **Create**. 

   The request form for the selected record type opens in the Form tab.
1. Continue to [Set up details for the request form](#set-up-details-for-the-request-form).

</div>

-->

<!--
#### Set up Configuration details

>[!NOTE]
>
>This tab is available only in the Production environment.

On the Configuration tab, you can set the approval process and configure when a request created from this form will be marked as Completed.

1. Begin creating or editing a request form, as described in the section [Begin creating a request form](#begin-creating-a-request-form).
   
    The request form for the selected record type opens in the Form tab. 
1. (Optional) Set up any form details, as described in [Set up Form details](#set-up-form-details).    

1. (Optional) If you want to add approvers, click the **Configuration** tab, then add at least one user or team to the **Approvers** field to approve new requests for this record form. 

   ![Configuration tab](assets/configuration-tab.png)

   (******)-below bullet list is duplicated in the Add approval to a request form article(****)

   * You can add one or several approvers to a request form.
   * If at least one approver rejects the request, the request is rejected and the record is not created. The request remains in the Requests area of Workfront.
   * If you add more than one approver, and the Only one decision is required option is not enabled, all approvers must make a decision before a request is either approved or rejected.
   * If a team is set as an approver, only one decision is required from the team.

   For more information about adding approvals to request forms, see [Add approval to a request form](/help/quicksilver/planning/requests/add-approval-to-request-form.md). 

1. (Conditional) If you want the record to be created after any one of the approvers has approved it, check the **Only one decision is required** checkbox.

1. Select whether you want a request created from this form to be marked complete when the requested object is created, or when the requested object is completed.
1. (Conditional) If you have selected for the request to be marked complete when the requested object is completed, select the field and value that indicate when the object is complete. For example, you could select the field Status and the value Complete to complete the request when the created object's status is set to Complete.
1. Continue to [Set up Automations details](#set-up-configuration-details) if you want to configure more details for the form, or go to [Complete request form creation](#complete-request-form-creation).

-->

<!--
 
<div class="preview">

#### Set up Automations

You can configure automations in Adobe Workfront Planning that, when activated, create objects in Workfront or records in Workfront Planning when triggered from a Planning record. 

For information on creating automations in other areas of Workfront Planning, see [Configure Adobe Workfront Planning automations](/help/quicksilver/planning/records/configure-automations-to-create-records.md).

1. On the automation's details page, update the following fields in the **Triggers** section: 

   * **Trigger**: Select the action that will trigger the automation. Currently, the only available trigger for request form automation is `When request object status equals pending creation`.

1. Update the following fields in the **Actions** section: 

   * **Actions**: Select the action that you want Workfront to perform when triggering the automation. This is a required field. 
   Currently, the only available Action for request form automation is `Create record`.

     >[!TIP]
     >
     >After you saved the automation, you can no longer change the action selected in this field.
1. Continue to  [Complete request form creation](#complete-request-form-creation).


</div>

-->




