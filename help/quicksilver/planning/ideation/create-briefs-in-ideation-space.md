---
title: Erstellen von Briefs im Ideationsbereich
description: In diesem Artikel wird beschrieben, wie Sie im Ideationsbereich Ideen diskutieren und Strategien entwickeln können, um Briefs zu erstellen. Sie können fertige Ideenbeschreibungen in eine Datei oder in Workfront Planning exportieren, um Datensätze zu erstellen oder zu aktualisieren.
feature: Workfront Planning
role: User, Admin
author: Alina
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
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 794654629c4ae17208182ce05ff7a1211bf9ec64
workflow-type: tm+mt
source-wordcount: '2414'
ht-degree: 1%
---

# Erstellen von Briefs im Ideationsbereich

<!--add to TOC and miniTOC-->

<span class="preview">Die Informationen auf dieser Seite beziehen sich auf Funktionen, die noch nicht allgemein verfügbar sind. Sie ist nur im Rahmen des Programms **Ideation Space Beta** verfügbar. </span>

<span class="preview">Weitere Informationen finden Sie unter [Erste Schritte mit Ideationsraum für Adobe Workfront Planning](/help/quicksilver/planning/ideation/get-started-with-planning-ideation.md).</span>


>[!IMPORTANT]
>
>Die Informationen in diesem Artikel beziehen sich auf Funktionen, die nur für Workfront-Kunden verfügbar sind, die auch über Adobe Workfront Planning verfügen. Ihr Unternehmen muss ein zusätzliches Planungspaket erwerben.
>
>Die hier beschriebene Funktion ist nicht verfügbar, wenn Ihr Unternehmen Workfront Planning als eigenständiges Produkt erworben hat.
>
>Allgemeine Informationen zu Workfront Planning finden Sie unter [Erste Schritte mit Adobe Workfront Planning](/help/quicksilver/planning/general/planning-overview.md).
> 
>

<!--
Future - when they make it available in Planning: replace the above with this OR ... insert the snippet:

>[!IMPORTANT]
>
>The information in this article refers to Adobe Workfront Planning which your organization can purchase either as an Adobe Workfront package or a standalone product. 
>
>Not all capabilities included in the Planning package are available to Workfront Planning when it is purchased as a standalone product. 
>
>For general information about Workfront Planning, see [Get started with Adobe Workfront Planning](/help/quicksilver/planning/general/planning-overview.md).
> 
>For information about Workfront Planning as a standalone product, see [Get started with Adobe Workfront Planning as a standalone product](/help/quicksilver/planning/planning-sta/planning-sta-overview.md). 
>
-->

Mit der Ideation Space, einer neuen Funktion von Adobe Workfront Planning, können Sie Briefs in Planungsdatensätze umwandeln oder als externe Datei speichern. Exportierte Briefs erstellen neue Datensätze oder aktualisieren vorhandene.

In diesem Artikel wird beschrieben, wie Sie im Ideationsbereich Ideen diskutieren und Strategien entwickeln können, um Briefs zu erstellen.

Sie können Folgendes tun:

* Um Datensätze zu erstellen oder zu aktualisieren, exportieren Sie fertige Ideenbeschreibungen in Workfront Planning.

* Um die Kurzinformationen in einem anderen Programm zu verwenden, exportieren Sie sie in einen der folgenden Dateitypen:

  * PDF
  * Wort
  * PowerPoint
  * PowerPoint-Vorlage

## Zugriffsanforderungen

+++ Erweitern Sie , um die Zugriffsanforderungen für die Funktion in diesem Artikel anzuzeigen. 

<!--
are there additional license restrictions or packages to be purchased to have access to Ideation space?? If yes, update the table below
-->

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
   <td role="rowheader"><p>Cloud-Anbieteranforderungen</p></td> 
   <td><p>Amazon Web Services (AWS)</p>
   <p><b>HINWEIS:</b></p>
   <p>Wir unterstützen keine anderen Cloud-Anbieter.</p>
   </td> 
  </tr>
<tr> 
   <td role="rowheader"><p>Adobe Workfront-Paket</p></td> 
   <td> 
<ul> 
<li><p>Beliebiger Workflow mit einem Planungspaket</p></li>
<!--
Add this at GA - not available in beta:
Or
<li><p>Any Planning package when purchased as a standalone product</p></li>
-->
</ul>
   </td> 
<!--
<tr> 
<td role="rowheader"><p>Additional products</p></td> 
<td><ul>
<li><p>Adobe GenStudio for Performance Marketing</p></li>
<li><p>Adobe Customer Journey Analytics</p></li>
</ul>
</td> 
</tr> 
-->
<tr> 
   <td role="rowheader"><p>Systemanforderungen</p></td> 
   <td><p>Die Einstellungen für Kollegen und MCP in Ihren Systemeinstellungen im Bereich Setup müssen aktiviert sein.</p>
   </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Adobe Workflow-Lizenz</p></td> 
   <td><p>Standard</p>
   </td> 
  </tr> 
<tr> 
   <td role="rowheader"><p>Adobe Planning-Lizenz</p></td> 
   <td><p>Standard</p>
   </td> 
  </tr>  
<tr> 
   <td role="rowheader"><p>Konfiguration der Zugriffsebene</p></td> 
   <td> 
   <ul>
   <li><p>Sie müssen der Zugriffsebene sowohl einen Workflow- als auch einen Planning-Lizenztyp hinzufügen <!--when you have both a Workflow and a Planning package--></p>   </li>
   <li><p>Die Einstellung Ideenraum deaktivieren in Ihrer Zugriffsebene muss deaktiviert sein</p></li>
   <li><p>Die Einstellung CX Coworker-Bedienfeld in Workfront deaktivieren in Ihrer Zugriffsebene muss deaktiviert sein</p></li></ul>
</td> 
  </tr>  
   <tr> 
   <td role="rowheader"><p>Objektberechtigungen</p></td> 
   <td> <p>Tragen Sie Berechtigungen oder höhere Berechtigungen zum Arbeitsbereich und Datensatztyp bei, dem Sie Datensätze hinzufügen möchten </p>
      <p>Systemadministratoren haben Berechtigungen für alle Arbeitsbereiche, einschließlich der nicht erstellten</p>
      <!--
      not available right now:
      <p>View permissions to Workfront objects to add them to briefs </p>
      -->
      <p>Editor-Berechtigungen für den Ideenraum zum Erstellen von Briefs</p>
   </td> 
  </tr>  
    <!--
    <tr> 
    <td role="rowheader"><p>Adobe GenStudio for Performance Marketing user roles</p></td> 
    <td><p><ul><li>Any GenStudio user role to access Campaigns, Products, and Personas</li>
    <li>GenStudio System Manager to access Activations and Events</li></ul>
    For information, see <a href="https://experienceleague.adobe.com/de/docs/genstudio-for-performance-marketing/user-guide/intro/user-roles">User roles and permissions</a>. 
    </p>
    </td> 
    </tr> 
    -->
</tbody> 
</table>

Weitere Informationen zu Zugriffsanforderungen für Workfront finden Sie unter [Zugriffsanforderungen in der Dokumentation zu Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++  

## Erstellen von Ideen-Space-Briefs

Sie können Briefs erstellen, um Planungsdatensätze zu erstellen oder zu bearbeiten oder um Dateien zu erstellen, die Sie in andere Programme exportieren können.

1. Melden Sie sich bei Workfront mit Planning an, wo der -Mitarbeiter aktiviert wurde, und führen Sie einen der folgenden Schritte aus, um den Ideationsbereich zum ersten Mal zu öffnen und Briefs zu erstellen:

   * Wechseln Sie zum **Hauptmenü** ![Hauptmenü](assets/main-menu-lines.png) > klicken Sie auf **Ideationsraum**

     Der Hauptbereich **Ideationsraum** wird geöffnet.

     ![Ideenraum im Hauptmenü](assets/ideation-space-area-icon-in-main-menu.png)

   * Wechseln Sie zum **Hauptmenü** ![Hauptmenü](assets/main-menu-lines.png) > **Planung** > Klicken Sie auf einen Arbeitsbereich > Klicken Sie auf einen Datensatztyp > Klicken Sie auf **Neuen Datensatz** > Klicken Sie auf **Ideationsbereich starten**

     Eine neue Arbeitsfläche, die sofort mit einem neuen Datensatz verbunden ist, wird geöffnet.

     ![Ideenraum in neuem Datensatz](assets/ideation-space-in-planning-new-record.png)

   * Wechseln Sie zum **Hauptmenü** ![Hauptmenü](assets/main-menu-lines.png) > **Planung** > Klicken Sie auf einen Arbeitsbereich > Klicken Sie auf einen Datensatztyp > Klicken Sie auf einen vorhandenen Datensatz > Klicken Sie auf **In Ideation Space öffnen**

     Die mit dem ausgewählten Datensatz verbundene Arbeitsfläche wird geöffnet.

     ![Ideenraum in Datensatzdetails](assets/ideation-space-button-in-details-page.png)

     Weitere Informationen zum Erstellen von Planungsdatensätzen mithilfe von Ideation Space finden Sie unter [Erstellen von Planungsdatensätzen aus Ideation Space-Briefs](/help/quicksilver/planning/ideation/create-records-in-ideation-space-for-planning.md).

     >[!IMPORTANT]
     >
     >Der Punkt, von dem aus Sie den Ideenraum starten, bestimmt, wie die kurze Struktur aussehen wird. Die folgenden Szenarien sind vorhanden:
     >
     >* Wenn Sie ihn in Planning über die Schaltfläche Neuer Datensatz starten, enthält die Zusammenfassung dieselben Felder wie der Datensatztyp, mit dem Sie beginnen.
     >
     >* Wenn Sie es über einen vorhandenen Planungsdatensatz starten, enthält die Zusammenfassung dieselben Felder mit denselben Werten wie der Datensatz.
     >
     >* Wenn Sie sie über das Hauptmenü von Workfront starten, enthält die Zusammenfassung Felder und Informationen aus den Dateien, die Sie auf die Arbeitsfläche hochladen.

1. Lesen Sie die Beta-Vereinbarung und klicken Sie auf **Zustimmen**. Sie müssen die Vereinbarung unterzeichnen, um Ideation Space zu nutzen.
1. (Bedingt) Wenn Sie Ideationsraum über das **Hauptmenü** aufgerufen haben, führen Sie einen der folgenden Schritte aus, um eine Ideationsfläche zu öffnen:

   * Klicken Sie auf eine kürzlich geöffnete Arbeitsfläche.
   * Klicken Sie auf **Neue Arbeitsfläche erstellen**, um eine neue Arbeitsfläche zu öffnen und mit der Erstellung einer Ideenbeschreibung zu beginnen.

     Die Arbeitsfläche „Ideationsraum“ wird geöffnet und die neue Idee wird nach dem folgenden Format automatisch benannt:

     `Untitled ideation - Month date, year at time`

     ![Leere Ideenarbeitsfläche mit minimiertem Brief und Kollegen](assets/empty-ideation-space-with-brief-minimized.png)
   * Suchen Sie vorhandene Arbeitsflächen in der oberen rechten Ecke der Liste **Alle Arbeitsflächen** und klicken Sie darauf, wenn sie in der Liste angezeigt wird

     ![Startseite für den Ideenraum](assets/ideation-space-home-area.png)

     >[!TIP]
     >
     >Nicht alle Arbeitsflächen im Ideationsraum-Startbereich sind mit Planungsunterlagen verbunden.

1. (Optional) Führen Sie im Bereich **Alle Arbeitsflächen** einen der folgenden Schritte aus:

   * Klicken Sie auf das Symbol **Filter**![Filtersymbol](assets/filter-icon.png), um einen Filter auf die Liste der Arbeitsflächen anzuwenden. Sie können nach den folgenden Kriterien filtern:

     * Datensatztypen, die mit einer Ideenraum-Arbeitsfläche verbunden sind
     * Datum der letzten Änderung oder Erstellung für die letzte Änderung oder Erstellung der Arbeitsfläche.
   * Klicken Sie auf **Aktualisieren** ![Aktualisierungssymbol](assets/refresh-icon.png), um die Liste aller verfügbaren Arbeitsflächen zu verlängern.
   * Klicken Sie auf das **Kartensymbol** ![Kartensymbol](assets/card-icon.png), um die verfügbaren Arbeitsflächen als Karten anzuzeigen.
   * Klicken Sie auf das **Listen-Symbol** ![Listen-Symbol](assets/list-icon.png), um die verfügbaren Arbeitsflächen in einer Listenansicht anzuzeigen.
1. (Optional) Klicken Sie auf einer geöffneten Arbeitsfläche auf das Symbol **Startseite** ![Ideation Space Startsymbol](assets/ideation-space-home-icon.png) im linken oberen Bereich des Bildschirms, um zum Hauptbereich **Ideation Space** zurückzukehren.

   >[!TIP]
   >
   >Das Ideation Space Home-Symbol ![Ideation Space Home-Symbol](assets/ideation-space-home-icon.png) ist auf jeder Arbeitsfläche verfügbar, selbst wenn Sie es über Workfront Planning geöffnet haben.

1. (Empfohlen) Klicken Sie auf den Namen der Idee, um den Namen zu ändern, wenn Sie sie zum ersten Mal geöffnet haben.

1. (Bedingt und optional) Um eine andere vorhandene Arbeitsfläche zu öffnen, klicken Sie auf das Dropdown-Menü rechts neben dem Ideennamen, suchen Sie nach dem Namen und klicken Sie dann auf die Idee, wenn sie in der Liste angezeigt wird.

1. Verwenden Sie die Eingabeaufforderung des Mitarbeiters, um die Art der Zusammenfassung zu beschreiben, die Sie erstellen möchten.

   Geben Sie zum Beispiel „Erstellen Sie eine Kampagne „Zurück zur Schule“ für Schüler der Klasse K-12, die durch den Monat August läuft, für Eltern und Lehrer in den USA ein“.  Um die Zusammenfassung so vollständig wie möglich zu gestalten, geben Sie so viele Informationen an, wie Sie für welche Art von Kampagne verfügbar haben, den Zeitplan, die Stakeholder, Validierungs-Checkpoints und andere Details.
1. (Optional) Klicken Sie auf das Symbol **+** im Feld „Coworker prompt“ und fügen Sie Informationen wie folgt hinzu:

   * **Befehle**: Verwenden Sie einen Befehl aus der Liste, um einen Kollegen nach Inhalten zu fragen.
   * **Datei anhängen**: Hängen Sie eine Datei an das Eingabeaufforderungsfeld an, um sie oder ihre Informationen zur Ideenarbeitsfläche hinzuzufügen. Sie müssen Ihren Kollegen bitten, Karten basierend auf der Datei zu erstellen, um die Karten später an den Brief zu senden.
   * **Objekt referenzieren**: Select ein Objekt aus der Liste, um in Ihrer Idee darauf zu verweisen. Das Objekt muss in Workfront vorhanden sein.

1. Drücken Sie die Eingabetaste.

1. Beantworten Sie die Fragen des Kollegen, um die Idee fortzusetzen, und klicken Sie dann auf **Senden**

   ODER

   Klicken Sie auf **Fragebogen überspringen**, um zusätzliche Fragen zu überspringen.

1. (Bedingt) Wenn ein Mitarbeiter anbietet, Karten für die Idee zu erstellen, antworte **Ja**.

   Karten werden der Ideenarbeitsfläche hinzugefügt, und Sie können die Quellen für jede Karte anzeigen und entscheiden, welche Karte zu Ihrem Briefing hinzugefügt werden soll.

   >[!TIP]
   >
   >Sie können Dateien nicht direkt zur Zusammenfassung hinzufügen. Sie müssen die Dateiinformationen zuerst auf die Karten übertragen, die Sie an den Brief senden können.

1. (Optional) Klicken Sie auf das Symbol **Chats** ![Chats-Symbol](assets/chats-icon-coworker.png) in der oberen rechten Ecke des Bedienfelds „Mitarbeiter“ und dann auf **Neuer Chat**, um eine neue Eingabeaufforderung zu öffnen, oder klicken Sie auf einen der vorherigen Chats in der Liste, um zu einem älteren Chat zurückzukehren.

   Weitere Informationen zu Chats finden Sie unter [Verwalten Ihrer Chats](https://experienceleague.adobe.com/de/docs/cx-enterprise-ai/experience-cloud-ai/coworker/chat/ui-guide#manage-your-chats) in der Dokumentation zu Adobe CX Enterprise Coworker.

1. Klicken Sie auf das **Suchen**-Symbol ![Suchen](assets/search-icon.png), um auf der Ideenarbeitsfläche nach Elementen zu suchen, und klicken Sie dann auf die in der Liste angezeigte Seite, um dorthin zu navigieren.

1. (Optional) Klicken Sie unten auf jeder Karte auf **Quellen**, um zu verstehen, wo die Informationen erfasst wurden.

   Informationen können entweder aus Workfront Planning oder dem Web importiert werden.

   Sie können auch auf das Symbol **Quellen** ![Quellen-Symbol](assets/sources-icon.png) in der oberen rechten Ecke des Bereichs klicken, um eine Liste der Quellen für alle Karten im Bereich anzuzeigen.
1. (Optional) Klicken Sie auf **Kommentare** ![Kommentarsymbol](assets/comments-icon.png) in der oberen rechten Ecke der Arbeitsfläche und **@** markieren Sie andere, um innerhalb des Bereichs mit dem Brainstorming zu beginnen.

   Benutzer erhalten eine E-Mail-Benachrichtigung über das Tag.

   >[!TIP]
   >
   >Sie können Kommentare für eine Karte oder eine Gruppe von Karten hinzufügen.

1. (Optional) Klicken Sie auf das **Filter**-Symbol ![Filtersymbol](assets/filter-comments-icon.png) in der Kommentarkarte, um Kommentare nach folgenden Kriterien zu filtern:


   * Prüfer
   * Zeitpunkt, zu dem der Kommentar hinzugefügt wurde
   * Status (wo der Kommentar aufgelöst wurde oder noch aussteht)
   * Ungelesen (zeigt nur ungelesene Kommentare an)
1. (Optional) Verwenden Sie die Symbole **Daumen hoch** oder **Daumen runter** auf einer Karte ![Daumen hoch oder runter](assets/thumbs-up-and-down-icons.png), um Feedback zur Genauigkeit der Informationen auf der Karte zu geben.
1. Klicken Sie auf eine Karte oder auf den Rahmen mit allen Karten und dann auf **Zu Zusammenfassung hinzufügen**, um ihre Informationen der Zusammenfassung hinzuzufügen.

   Workfront ordnet jedem Informationselement das Feld zu, in dem es am wahrscheinlichsten gespeichert wird.

   Beispielsweise werden Zeitleisten zu Datumsfeldern und Beschreibungen zu Absatzfeldern hinzugefügt.

1. (Bedingt) Klicken Sie auf eine Karte und dann auf **Bitten Sie KI um …**, um Ideen für den nächsten Schritt zu erhalten, bevor Sie die Informationen zur Zusammenfassung hinzufügen. Die Antworten werden im Kontext der Informationen der einzelnen Karten angezeigt.
1. Klicken Sie auf das Symbol **Dokumente hinzufügen** ![Symbol zum Hinzufügen von Dokumenten](assets/add-documents-in-ideation-space.png) in der linken oberen Ecke der Ideenarbeitsfläche, um Dokumente in den Bereich hochzuladen. Sie können neue Dokumente oder Dokumente hinzufügen, die Sie bereits zu dem zuvor eingefügten Bereich hinzugefügt haben.

   >[!TIP]
   >
   >Die Einstellung Dokumente muss aktiviert sein, damit auf Dokumente zugegriffen und sie in den Bereich hochgeladen werden können.
   >Weitere Informationen finden Sie im Abschnitt [Konfigurieren der Arbeitsfläche für Ideationsräume](#configure-the-ideation-space-canvas) in diesem Artikel.
   > 
1. Klicken Sie auf das Symbol **Workfront Connected Planning-Datensätze hinzufügen**![Workfront Connected Planning-Datensätze hinzufügen](assets/add-from-wf-planning-on-ideations-space.png) und wählen Sie einen verbundenen Datensatztyp und dann einen Datensatz aus jedem Typ aus, um die Informationen dieses Datensatztyps zum ausgewählten Datensatztyp hinzuzufügen.

   Es wird eine Karte für den Datensatz erstellt, den Sie der Platzierung hinzufügen möchten. Der Datensatztyp wird in der oberen linken Ecke der Datensatzkarte angezeigt.

   >[!TIP]
   >
   >* Das Symbol **Workfront Connected Planning Records hinzufügen** ist nicht verfügbar, wenn Sie über das Hauptmenü auf den Ideationsbereich zugreifen, und die Zusammenfassung ist nicht mit einem Planning-Datensatz verbunden.
   >
   >* Es stehen nur verbundene Planungsdatensätze zur Verfügung, die der Arbeitsfläche des Ideationsraums als Kontext für Ihre Idee hinzugefügt werden können. Jede verbundene Datensatzkarte, die der Arbeitsfläche hinzugefügt wird, beeinflusst den Typ des erstellten Inhalts und verwendet diesen Kontext, sofern er bei Ihrer Idee verwendet wird.
   >
   >   Wenn Sie beispielsweise eine Kampagne erstellen möchten, die vorhandene Datensatztypen nutzen muss, fügen Sie diese Datensätze zu Ihrer Arbeitsfläche hinzu.

1. (Optional) Klicken Sie auf das Menü **Mehr** ![Mehr](assets/more-menu.png) auf der verbundenen Eintragskarte und klicken Sie auf **In Workfront anzeigen**.

   Die Detailseite des Datensatzes wird in Workfront Planning auf einer anderen Browser-Registerkarte geöffnet.
1. (Optional) Klicken Sie in Select auf den Ideenrahmen oder eine Karte, auf das Symbol **Löschen** und dann zur Bestätigung auf **Löschen**. Die Karte wird aus der Arbeitsfläche „Ideationsraum“ entfernt.

   Wenn Sie Karten löschen, die einem gespeicherten Dokument oder Datensatz entsprechen, werden die Elemente aus der Arbeitsfläche entfernt, bleiben jedoch in ihren jeweiligen Anwendungen.

1. (Optional) Verwenden Sie das Kästchen **Mitarbeiter um etwas bitten** in der rechten unteren Ecke jederzeit, um Ihre Idee zu verfeinern.

   Geben Sie beispielsweise `regenerate` für eine bestimmte Karte ein, damit die KI diese Karte unter Verwendung des aktualisierten Kontexts wiederholen kann. Der Ideenraum führt seine logischen Schritte (Suchen, Synthetisieren, Zitieren) erneut aus und aktualisiert die betroffenen Karten.

1. (Optional) Klicken Sie auf einen der lilafarbenen Connectoren aus beliebigen Ideenkartensätzen und klicken Sie dann auf das Symbol **Vollständige Eingabeaufforderung kopieren**, um die Eingabeaufforderung, die die Karte generiert hat, in die Zwischenablage zu kopieren, und fügen Sie sie dann in das Feld „Eingabeaufforderung für Mitarbeiter“ ein.

   ![Symbol „In Eingabeaufforderungsleiste kopieren“](assets/copy-to-prompt-bar-icon-highlighted.png)

1. (Optional) Klicken Sie auf die **Symbole zum Rückgängigmachen** oder **Wiederholen** ![Symbole zum Rückgängigmachen und Wiederholen](assets/undo-redo-icons.png) oben auf der Arbeitsfläche, um eine Aktion abzubrechen oder rückgängig zu machen.
1. Zoomen Sie heran, um das vollständige Bild zu sehen: Ihr ursprüngliches Kampagnenziel, alle KI-generierten Konzeptkarten mit Zitaten, zusätzliche Dokumente, die echten Workfront-Planungsdatensätze, die Sie eingezogen haben (Produkte, Personas usw.). Die Zusammenfassungskarte **Brief** in der linken unteren Ecke zieht alles zusammen.

1. Klicken Sie auf das Bild für die Kurzvorschau in der linken unteren Ecke, prüfen Sie die Kurzvorschau und klicken Sie dann auf eine der folgenden Optionen:

   * **In Datei exportieren**. Sie können die Zusammenfassung in die folgenden Dateitypen exportieren:

     * PDF
     * Wort
     * PowerPoint (mit oder ohne Vorlage)
   * **In Workfront Planning exportieren**. Der Export überschreibt alle vorhandenen Felddaten im Planungsdatensatz entsprechend der Idee.

   >[!TIP]
   >
   >**Der Export in Workfront Planning** ist abgeblendet, wenn Sie über das Hauptmenü auf den Ideationsbereich zugreifen, und die Zusammenfassung ist nicht mit einem Planungsdatensatz verbunden.

   Damit ist die Erstellung des Datensatzes oder der Datei mit den Zusatzinformationen abgeschlossen. Wenn Sie von einem vorhandenen Datensatz aus beginnen, werden die Informationen aus der Zusammenfassung zum Datensatz hinzugefügt. Wenn Sie mit einem neuen Datensatz beginnen, wird der Datensatz mit den Informationen in der Zusammenfassung erstellt.

   Weitere Informationen zum Aktualisieren von Planungsdatensätzen mithilfe von Briefs finden Sie im Abschnitt „Überlegungen zur Verwendung des Ideationsraums für die Erstellung von Datensätzen“ im Artikel [Erstellen von Planungsdatensätzen aus Ideationsraum-Briefs](/help/quicksilver/planning/ideation/create-records-in-ideation-space-for-planning.md).
1. (Optional) Klicken Sie auf **Freigeben**, um die Ideen-Arbeitsfläche für andere freizugeben.

   Weitere Informationen finden Sie unter [Ideen für andere freigeben](/help/quicksilver/planning/ideation/share-the-ideation-space.md).

## Konfigurieren der Arbeitsfläche für Ideationsraum

Es gibt Steuerelemente für den Ideationsbereich, mit denen Sie konfigurieren können, was Sie auf dem Bildschirm sehen, und Sie bei der Navigation auf der Arbeitsfläche unterstützen.

1. Klicken Sie auf das Symbol **Einstellungen** ![Einstellungen](assets/setting-icon.png), um zu steuern, woher KI Informationen abruft, und wählen Sie dann einen der folgenden **Source-Typen** aus:

   * **Dokumente** — Dokumente, die in den ausgewählten Bereich hochgeladen wurden
   * **Web-Suche** — externe Web-Forschung
   <!--
     **CJA** — Adobe Customer Journey Analytics
    -->
1. Klicken Sie auf **Speichern**.

1. Klicken Sie auf das Dropdown-Menü **Zoom-Ebene** links neben dem Symbol **Hilfe** ![Hilfe-Symbol](assets/more-information-icon.png), um eine Option auszuwählen.

   Wählen Sie aus den folgenden Optionen:

   * **An Fenstergröße anpassen**
   * **Vergrößern**
   * **Verkleinern**
   * Zoom auf **50**, **100**, **150** oder **200%**
   * **Punktraster anzeigen**: Aktivieren Sie die Auswahl, um das Punktraster anzuzeigen.
   * **Produkttour**: Deaktivieren Sie die Auswahl, um sich von Leitungshinweisen abzumelden, während Sie Ideation Space verwenden.

1. Klicken Sie auf das **Hilfe**-Symbol ![Hilfe-Symbol](assets/more-information-icon.png), um die Tastaturbefehle anzuzeigen, mit denen Sie auf der Arbeitsfläche navigieren oder einen anderen Zoom-Wert auswählen können:

| Aktion | Tastenkombination |
| --- | --- |
| Vergrößern/Verkleinern | Strg/⌘ + / − |
| Auf 100 % zoomen / | Strg/⌘ 1 / 1 |
| Auf 200 % zoomen / | Strg/⌘ 2 / 2 |
| An Fenstergröße anpassen | Strg/⌘ 0 / 0 |
| An Auswahl anpassen | Alt-Strg 0 |
| Zum Cursor zoomen | Strg/⌘ Bildlauf |
| Schwenk | Leertaste gedrückt halten |
| Punktraster ein-/ausblenden | GB |

<!--

    Once opened, the Ideation space agent goes through the following steps:

    1. **Data ingestion and synthesis**:  Pulls relevant information from connected sources. For example: 
    
        * Existing record types or the existing record type that you started from. 
        * Recent documents you might have uploaded in the ideation space. 
        * Web information that matches your prompt criteria.

            >[!TIP]
            >
            >The Web search setting must be turned on for AI to be able to look for information on the web.  
            >For information, see the section [Configure the Ideation space](#configure-the-ideation-space)in this article.
            >
    1. **Audience definition**: Identifies or recommends target audience parameters based on historical patterns
    1. **Strategy framing**: Structures the strategic narrative for the campaign
    1. **Messaging and concept ideation**: Generates initial message options and creative concept directions
    1. **Brief generation and planning handoff**: Produces a structured brief that feeds back into the Workfront Planning workspace

        When the Ideation agent finishes the process of collecting all the information, the following things occur: 
    
        * Five cards are created and are organized by relevant and like-information. 

            The cards are titled using various steps in the creation of the requested record, for easy recognition. 
    
            For example, they could be named:

            * Plan
            * Timeline
            * Segments
            * Mechanics  
            * Messaging 

        The cards titles are custom to each card in the ideation. 

        * The cards are placed inside the same frame indicating this is the result of one ideation. 

        * A brief is created and displays in a preview image in the lower-left corner of the Ideation space. <!
    
        The brief contains suggested fields that the system considers pertinent to the ideas you are exploring. 
-->






