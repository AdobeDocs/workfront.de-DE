---
title: Ansichten freigeben
description: Sie können eine Ansicht für andere freigeben, um die Zusammenarbeit bei der Verwendung von Adobe Workfront Planning sicherzustellen.
author: Alina
feature: Workfront Planning
role: User, Admin
recommendations: noDisplay, noCatalog
exl-id: 673dd888-3135-48b0-8198-c8d6d6706ddf
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/PTCSU18oqb-nFiNWaJB57FgtBkNOpeN5yuLP3Rrp-08'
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
source-git-commit: fa658b5cb085e16da5c92763a0b5d5dcc778ea13
workflow-type: tm+mt
source-wordcount: '2111'
ht-degree: 1%
---
# Freigeben von Ansichten

<!--
there are several mentions on how to share public links for global record types in secondary workspaces in this articel; you have to update all of these mentions when something changes
-->


<span class="preview">Die hervorgehobenen Informationen auf dieser Seite beziehen sich auf Funktionen, die noch nicht allgemein verfügbar sind. Sie ist nur in der Vorschau -Umgebung für alle Kunden verfügbar. Nach der Veröffentlichung in der Vorschau sind dieselben Funktionen auch monatlich in der Produktionsumgebung für Kunden verfügbar, die schnelle Versionen aktiviert haben. </span>

<span class="preview">Informationen zu Schnellversionen finden Sie unter [Aktivieren oder Deaktivieren von Schnellversionen für Ihre Organisation](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>


{{planning-important-intro}}

Sie können eine Ansicht für andere freigeben, um die Zusammenarbeit beim Arbeiten mit Datensätzen in Adobe Workfront Planning sicherzustellen.

>[!IMPORTANT]
>
>* Durch das Gewähren von Berechtigungen für einen Arbeitsbereich erhalten andere Benutzer keine Berechtigungen für die Ansichten auf den Datensatztypseiten. Sie müssen einzelnen Ansichten auf einer Datensatztypseite Berechtigungen erteilen, um sie für andere Benutzer freigeben zu können.
>
>* Durch das Gewähren von Berechtigungen für eine Ansicht werden die Berechtigungen zum Anzeigen der Datensätze nicht geändert. Datensatzberechtigungen werden durch die Freigabe von Arbeitsbereichen gewährt.
>
>* Wenn Sie eine Ansicht freigeben, erteilen Sie anderen Berechtigungen für den Zugriff auf alle Elemente der Ansicht. Wenn Sie beispielsweise Berechtigungen zum Verwalten für eine Ansicht erteilen, können diese das Erscheinungsbild von Gruppierung, Filtern, Sortieren oder Balken ändern.


<!--
This article describes how you can share a view with others. For information about requesting, granting, or denying permissions to a view, see [Request permissions to a view or a workspace](/help/quicksilver/planning/access/request-permissions.md).
-->

## Zugriffsanforderungen

+++ Erweitern, um die Zugriffsanforderungen für die in diesem Artikel beschriebene Funktionalität anzuzeigen. 

<!--at GA, check that the Workfront plans article linked below has Planning info-->

<table style="table-layout:auto"> 
<col> 
</col> 
<col> 
</col> 
<tbody> 
    <tr> 
<tr> 
   <td role="rowheader"><p>Adobe Workfront-Paket</p></td> 
   <td> 
<p>Beliebige Workfront oder Workflows mit einem Planungspaket</p> 
ODER
<p>Beliebige Workfront-Planung als eigenständiges Produktpaket</p> 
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
   <td>  <p>Verwalten der Berechtigungen für eine Ansicht</p> 
   <p><b>WICHTIG</b></p> 
   <p>Nur Benutzer mit der Berechtigung Verwalten für einen Arbeitsbereich können eine Ansicht öffentlich freigeben.</p></td> 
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
<p>Your organization must be onboarded to the Adobe Unified Experience for users to be able to request and grant permissions to a view from a permission request. </p>
<p>Users must be added to the Adobe Admin Console in order to gain permissions to Workfront Planning views.</p>
<p>For more information, see <a href="/help/quicksilver/workfront-basics/navigate-workfront/workfront-navigation/adobe-unified-experience.md">Adobe Unified Experience for Workfront</a>. </p> 
   </td> 
   </tr> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Adobe Workfront license*</p></td> 
   <td><p> Standard</p>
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
   <td>  <p>Manage permissions to a view</p>  
   <p>Only users with Manage permissions to a workspace can share a view publicly.</p></td> 
  </tr> 

</tbody> 
</table>
-->

## Überlegungen zur Freigabe von Ansichten

* Sie können eine Ansicht wie folgt freigeben:

  * Intern mit Workfront-Benutzern, -Gruppen, -Teams, -Unternehmen und -Aufgabengebieten
  * Öffentlich, mit Benutzern außerhalb von Workfront
  * Durch Kopieren und anschließendes Freigeben eines Links zu einer Ansicht
  * Durch Exportieren in eine Excel- oder CSV-Datei. Sie können nur die Tabellenansicht in eine Datei exportieren. Weitere Informationen finden Sie unter [Tabellenansicht verwalten](/help/quicksilver/planning/views/manage-the-table-view.md).

* Allgemeine Informationen zum Freigeben von Objekten in Workfront Planning finden Sie auch unter [Übersicht über Freigabeberechtigungen in Adobe Workfront Planning](/help/quicksilver/planning/access/sharing-permissions-overview.md).
* Sie können internen Workfront-Benutzern Berechtigungen zum Anzeigen oder Verwalten für eine Ansicht erteilen.

* Benutzer mit der Berechtigung Verwalten können die Anzeigeeinstellungen ändern, freigeben, duplizieren oder löschen.

* Sie können mit Personen außerhalb Ihrer Organisation über einen öffentlichen Link Ansichten austauschen.

* Wenn Sie eine Ansicht öffentlich freigeben, ist der Link für einen begrenzten Zeitraum für alle Personen außerhalb Ihres Unternehmens zugänglich, angegeben durch das Ablaufdatum. Es ist keine Anmeldung erforderlich, um die freigegebene Ansicht anzuzeigen.

  >[!NOTE]
  >
  >Sie können eine Ansicht nicht öffentlich über einen globalen Datensatztyp in einem sekundären Arbeitsbereich freigeben. Weitere Informationen finden Sie unter [Hinzufügen vorhandener Datensatztypen aus einem anderen Arbeitsbereich](/help/quicksilver/planning/architecture/add-existing-record-types-from-another-workspace.md).


* Personen außerhalb Ihrer Organisation, die Zugriff auf eine Ansicht haben, können in der Ansicht keine anderen Ansichten erstellen, die freigegebene Ansicht bearbeiten oder Datensatzinformationen hinzufügen, löschen oder bearbeiten.
* In keinem anderen Arbeitsbereich kann auf <span class="preview"> Ansichten zugegriffen werden, die lokale Felder aus dem sekundären Arbeitsbereich eines globalen Datensatztyps enthalten. Lokale globale Datensatzfelder sind nur in dem Arbeitsbereich sichtbar, in dem sie erstellt wurden.</span>

## Berechtigungen für eine Ansicht intern freigeben

Sie können von Ihnen erstellte Ansichten oder Ansichten, für die Sie über Verwaltungsberechtigungen verfügen, für Benutzende, Gruppen, Teams, Unternehmen und Aufgabengebiete in Workfront Planning freigeben.

>[!NOTE]
>
>Systemadministratoren können Ansichten, die sie nicht selbst erstellt haben, nicht anzeigen oder freigeben. Sie können nur auf Ansichten zugreifen oder diese freigeben, die für sie freigegeben sind.
>
>Systemadministratoren können nur Verwaltungsberechtigungen für eine Ansicht haben.

{{step1-to-planning}}

1. Öffnen Sie den Arbeitsbereich, dessen Ansicht Sie freigeben möchten, und klicken Sie dann auf eine Karte vom Typ Datensatz .

   Dadurch wird die Seite „Datensatztyp“ geöffnet.

1. Führen Sie auf der Registerkarte der Ansicht eine der folgenden Aktionen aus:

   * Klicken Sie auf die Registerkarte der Ansicht, bewegen Sie den Mauszeiger über die Ansicht im Dropdown-Menü, klicken Sie auf das Menü **Mehr** ![Mehr Menü](assets/more-menu.png) und klicken Sie dann auf **Freigeben**.

     ![Menü „Mehr“ für eine Ansicht](assets/more-menu-for-views-expanded-with-share-option.png)

   * Klicken Sie oben rechts im Bildschirm auf **Freigeben** und dann auf **Aktuelle Ansicht freigeben**.

     ![Freigabeschaltfläche mit Datensatztyp und Freigabeoptionen für die Ansicht](assets/share-button-with-record-type-and-view-sharing-options.png)

   Das Feld **Ansicht freigeben** wird geöffnet und die Registerkarte **Interne Freigabe** sollte standardmäßig ausgewählt sein.

1. (Optional) Wählen Sie im Bereich **Wer Zugriff hat** eine der folgenden Optionen aus:

   * **Nur eingeladene Personen können zugreifen**: Sie müssen Benutzer, Gruppen, Teams, Unternehmen oder Aufgabengebiete angeben, für die Sie die Ansicht freigeben möchten. Dies ist die Standardoption.

   >[!NOTE]
   >
   >* Zusätzlich zu Teams, Gruppen, Unternehmen und Aufgabengebieten können Sie nur für Benutzende freigeben, die der Adobe Admin Console hinzugefügt wurden. Benutzende, die nur Workfront unterstützen, können nicht hinzugefügt werden. Weitere Informationen finden Sie unter [Verwalten von Benutzern in der Adobe Admin Console](/help/quicksilver/administration-and-setup/add-users/create-and-manage-users/admin-console.md).
   >
   >* Wenn Sie eine Ansicht für einen Benutzer freigeben, werden dessen primäres Aufgabengebiet und dessen E-Mail-Adresse ebenfalls im Feld angezeigt. Damit Sie die E-Mail-Adresse des Benutzers anzeigen können, muss für das Benutzerobjekt in Ihrer Zugriffsebene die Einstellung „Kontaktinformationen anzeigen“ aktiviert sein.

   * **Jeder Benutzer im Arbeitsbereich kann** anzeigen: Alle Benutzer mit Ansichts- oder höheren Berechtigungen für Arbeitsbereiche können auf die Ansicht zugreifen.

1. Beginnen Sie im Feld **Zugriff auf diese Ansicht gewähren** mit der Eingabe des Namens eines Benutzers, einer Gruppe, eines Teams, einer Firma oder eines Aufgabengebiets und klicken Sie auf den Namen, wenn er in der Liste angezeigt wird.

   ![Ansicht für Gruppen freigeben](assets/sharing-a-view-ui-with-groups.png)

1. (Optional) Wenn Sie eine Freigabe für eine Gruppe, ein Team, eine Rolle oder ein Unternehmen durchführen, bewegen Sie den Mauszeiger über den Namen der Entität und klicken Sie auf den Pfeil nach rechts, um eine Liste der Benutzer zu erweitern, die die Berechtigungen erhalten.

   ![Ansicht für Team freigeben](assets/share-view-with-team-expanding-arrow-highlighted.png)

1. Select verfügt über eine der folgenden Berechtigungsebenen aus dem Dropdown-Menü:
   * Ansicht
   * Verwalten

     Informationen zu Berechtigungsebenen und den Aktionen, die Benutzende für die einzelnen Ebenen ausführen können, finden Sie unter [Übersicht über Freigabeberechtigungen in Adobe Workfront Planning](/help/quicksilver/planning/access/sharing-permissions-overview.md).

     Systemadministratoren erhalten immer Verwaltungsberechtigungen für Ansichten, die für sie freigegeben wurden.

1. Klicken Sie auf **Speichern**.

   Die Benutzenden, für die Sie die Ansicht freigegeben haben, erhalten sowohl eine In-App- als auch eine E-Mail-Benachrichtigung über die entsprechenden Berechtigungen. <!--<span class="preview">Shared views display in users' **Shared views** section. </span>-->

1. Geben Sie den kopierten Link für andere frei. Benutzer, die den Link erhalten, müssen aktive Benutzer sein und sich bei Workfront anmelden, um auf die Seite für den Datensatztyp zugreifen und sie in der ausgewählten Ansicht anzeigen zu können.

1. (Optional) Bewegen Sie den Mauszeiger über den Namen einer Ansicht, um den Namen des Ansichtseigentümers zu erfahren und um zu erfahren, ob die Ansicht privat oder öffentlich freigegeben wird.

   Die folgenden Bezeichnungen sind vorhanden:

   * **Öffentlich**: Die Ansicht wird öffentlich freigegeben. Weitere Informationen finden Sie im Abschnitt [Freigabeberechtigungen für eine öffentliche Ansicht](#share-permissions-to-a-view-publicly) in diesem Artikel.
   * **In Ihrem Besitz**: Die Ansicht wird von Ihnen erstellt.
   * **Für Sie freigegeben**: Die Ansicht wird von anderen erstellt und für Sie freigegeben. Der Name des Inhabers wird ebenfalls angezeigt.
   * **Privat**: Sie haben die Ansicht erstellt oder andere haben sie erstellt, sie wird jedoch nicht öffentlich freigegeben.

   ![Privat freigegebene Ansicht: Bewegen Sie den Mauszeiger über Bezeichnung](assets/privately-shared-view-hover-over-label.png)

## Berechtigungen für eine Ansicht öffentlich freigeben

Sie können von Ihnen erstellte Ansichten oder Ansichten, für die Sie Verwaltungsberechtigungen haben, für Personen freigeben, die keine Workfront-Lizenz haben und die möglicherweise nicht zu Ihrem Unternehmen gehören.

Es ist nicht möglich, eine Ansicht eines globalen Datensatztyps in seinem sekundären Arbeitsbereich öffentlich freizugeben.

>[!IMPORTANT]
>
>Nur Benutzer mit der Berechtigung Verwalten für einen Arbeitsbereich können die Ansichten des Arbeitsbereichs öffentlich freigeben.


So geben Sie eine Ansicht in Workfront Planning öffentlich frei:

{{step1-to-planning}}

1. Öffnen Sie den Arbeitsbereich, dessen Ansicht Sie freigeben möchten, und klicken Sie dann auf eine Karte vom Typ Datensatz .

   Dadurch wird die Seite „Datensatztyp“ geöffnet.

1. Führen Sie auf der Registerkarte Ansicht eine der folgenden Aktionen aus:

   * Bewegen Sie den Mauszeiger über den Registerkartennamen der Ansicht, die Sie freigeben möchten, und klicken Sie auf das Menü **Mehr** ![Mehr Menü](assets/more-menu.png) rechts neben dem Ansichtsnamen. Klicken Sie dann auf **Freigeben**.

   ![Mehr Menü für Ansichten mit Freigabeoption erweitert](assets/more-menu-for-views-expanded-with-share-option.png)
   * Klicken Sie auf **Freigeben** > **Aktuelle Ansicht freigeben**

   Das Feld **Ansicht freigeben** wird geöffnet.

1. Klicken Sie auf **Öffentliche Freigabe**.

   ![Registerkarte „Öffentliche Freigabe“ für Ansichten](assets/public-sharing-tab-for-views.png)

1. Aktivieren Sie die Einstellung **Öffentlichen Link erstellen**.

   Ein Link wird verfügbar. Dies ist ein öffentlicher Link. Bei der Freigabe kann jeder Benutzer mit dem Link, einschließlich Personen von außerhalb Ihres Unternehmens, auf die Seite „Datensatztyp“ zugreifen und Datensätze und Felder auf der Seite anzeigen.

   >[!TIP]
   >
   >Die Registerkarte **Öffentliche Freigabe** wurde für einen globalen Datensatztyp im sekundären Arbeitsbereich entfernt.


1. Klicken Sie auf das Symbol **Link kopieren**![Link-Ansicht kopieren](assets/copy-link-view.png), um den Link in die Zwischenablage zu kopieren.

1. Geben Sie manuell ein Datum ein, oder verwenden Sie den Kalender im Feld **Ablaufdatum des Links**, um ein Ablaufdatum für den öffentlichen Link auszuwählen. Die Datensatz-Seitenansicht ist nach dem ausgewählten Datum nicht mehr zugänglich.

1. Klicken Sie auf **Speichern**.

1. (Optional) Bewegen Sie den Mauszeiger über den Namen der Ansicht in der Liste der Ansichten, und beachten Sie, dass die Ansicht anzeigt, dass sie jetzt öffentlich freigegeben ist.

   ![Öffentlich freigegebene Ansicht: Bewegen Sie den Mauszeiger über Bezeichnung](assets/publicly-shared-view-hover-over-label.png)

1. (Optional) Fügen Sie den Link ein, den Sie in eine E-Mail, eine Chat-Nachricht, ein Dokument oder einen Workfront-Kommentar kopiert haben, um ihn für andere freizugeben.

   Wenn andere Benutzer eine öffentliche Ansicht öffnen, sehen sie die folgenden Informationen zur Ansicht in der Kopfzeile:

   * Name und Symbol der Ansicht. Das Symbol gibt den Typ der Ansicht an: eine Tabelle, eine Zeitleiste oder einen Kalender.
   * Der Name des Datensatztyps, den die Ansicht anzeigt

## Kopieren eines Links in eine Ansicht

Sie können einen Link zu einer Ansicht in die Zwischenablage kopieren und in andere Anwendungen einfügen oder für andere freigeben.

Informationen zum Kopieren eines Links in eine öffentlich freigegebene Ansicht finden Sie im Abschnitt [Freigeben von Berechtigungen für eine öffentlich freigegebene Ansicht](#share-permissions-to-a-view-publicly) in diesem Artikel.

In diesem Abschnitt wird beschrieben, wie Sie eine Ansicht intern freigeben.

>[!IMPORTANT]
>
>Zunächst müssen Sie die Ansicht für Benutzer freigeben, bevor Sie den Link zur Ansicht freigeben, damit sie sie anzeigen können.


{{step1-to-planning}}

1. Öffnen Sie den Arbeitsbereich, in dessen Ansicht Sie den Link kopieren und freigeben möchten, und klicken Sie dann auf eine Karte vom Typ Datensatz .

   Dadurch wird die Seite „Datensatztyp“ geöffnet.

1. Führen Sie auf der Registerkarte einer Ansicht einen der folgenden Schritte aus:

   * Bewegen Sie den Mauszeiger über die Registerkarte der Ansicht, die Sie freigeben möchten, und klicken Sie auf das Menü **Mehr** ![Mehr Menü](assets/more-menu.png) rechts neben dem Ansichtsnamen. Klicken Sie dann auf **Freigeben** > **Link kopieren** im Feld **Ansicht freigeben**.
   * Klicken Sie auf **Freigeben** > **Link anzeigen** von der Seite „Datensatztyp“ kopieren.

   Ein Link zur Ansicht wird in die Zwischenablage kopiert und Sie erhalten eine Bestätigung am unteren Bildschirmrand.

   Sie können den Link jetzt in ein anderes Programm einfügen oder an andere senden.

## Erteilen von Berechtigungen für eine Ansicht über eine Berechtigungsanfrage

Benutzende, die auf einen Link zu einer Ansicht zugreifen, für die sie keine Berechtigungen haben, können Berechtigungen für die Ansicht anfordern. Alle Benutzenden mit der Berechtigung Verwalten für die Ansicht erhalten die Berechtigungsanfrage und können die Berechtigungen erteilen oder verweigern.

1. (Bedingt) Wenn Sie der Manager einer Ansicht sind, erhalten Sie möglicherweise eine Anfrage eines anderen Benutzers, in den folgenden Bereichen auf die Ansicht zuzugreifen:

   * In-App-Benachrichtigung
     ![In-App-Benachrichtigung über Zugriffsanfrage für Ansicht](assets/in-app-notification-for-access-request-for-view.png)
   * Eine E-Mail-Benachrichtigung
     ![In-App-Benachrichtigung über Zugriffsanfrage für Ansicht](assets/in-app-notification-for-access-request-for-view.png)
1. (Bedingt) Klicken Sie im Benachrichtigungsbereich in Workfront auf die In-App-Benachrichtigung
ODER
Klicken Sie in der E-Mail-Benachrichtigung auf **Alle Benachrichtigungen anzeigen** und klicken Sie dann auf die Benachrichtigung in der Liste.

   Das Feld **Ausstehende Zugriffsanfragen** wird angezeigt.

   ![Genehmigungsbox für Benachrichtigungsliste](assets/notifications-list-approval-box.png)
1. (Optional) Wählen Sie für den Benutzer, dessen Berechtigungen Sie genehmigen möchten, eine der folgenden Optionen aus dem Dropdown-Menü rechts neben dem Namen des Benutzers aus:
   * **Anzeigen**
   * **Verwalten**
1. Select : Der Benutzer, für den Sie die Berechtigung genehmigen oder verweigern möchten, und klicken Sie dann auf **Alle genehmigen** oder **Alle ablehnen**.
1. Klicken Sie links neben **Ausstehende Zugriffsanfragen** auf den nach links zeigenden Pfeil und dann auf **Speichern**.

   Wenn Sie die Anfrage genehmigt haben, werden die Benutzer zum Freigabefeld der Ansicht hinzugefügt. Der Benutzer, der die Berechtigung anfordert, erhält eine E-Mail-Bestätigung, dass seine Anforderung genehmigt wurde. <!--will they also get an in-app notification??-->

## Entfernen von Berechtigungen für eine Ansicht

{{step1-to-planning}}

1. Öffnen Sie den Arbeitsbereich, dessen Ansicht Sie nicht mehr freigeben möchten, und klicken Sie dann auf eine Karte vom Typ Datensatz . Dadurch wird die Seite „Datensatztyp“ geöffnet.
1. Führen Sie auf der Registerkarte Ansicht eine der folgenden Aktionen aus:

   * Bewegen Sie den Mauszeiger über den Registerkartennamen der Ansicht, die Sie freigeben möchten, und klicken Sie auf das Menü **Mehr** ![Mehr Menü](assets/more-menu.png) rechts neben dem Ansichtsnamen. Klicken Sie dann auf **Freigeben**.

   * Klicken Sie auf **Freigeben** > **Aktuelle Ansicht freigeben**

   Das Feld **Ansicht freigeben** wird geöffnet.
1. Gehen Sie wie folgt vor, um die interne Freigabe einer Ansicht zu entfernen:

   1. Stellen Sie sicher, dass die Registerkarte **Interne Freigabe** ausgewählt ist.
   1. Suchen Sie den/die Benutzende(n), die/die Gruppe, das Team, das Unternehmen oder das Aufgabengebiet, das/die Sie entfernen möchten, erweitern Sie das Dropdown-Menü Berechtigungen rechts neben dem Namen der Entität, für die Sie die Ansicht freigeben, und klicken Sie dann auf **Entfernen**.

1. Gehen Sie wie folgt vor, um die öffentliche Freigabe einer Ansicht zu entfernen:

   1. Klicken Sie auf die Registerkarte **Öffentliche Freigabe**.
   1. Deaktivieren Sie die Option **Öffentlichen Link erstellen**.

1. Klicken Sie auf **Speichern**.

   Die Personen haben keinen Zugriff mehr auf die Ansicht. Es gibt keine Benachrichtigung für die Benutzer, die vom Zugriff auf entfernt wurden, dass sie diesen Zugriff nicht mehr haben.
