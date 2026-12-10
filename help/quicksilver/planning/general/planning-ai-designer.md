---
title: Erste Schritte mit Adobe Workfront Planning Designer
description: Sie können den Adobe Planning Designer powered by AI verwenden, um Ihre Arbeitsbereiche und Datenstrukturen einfach zu konfigurieren. Die Planning Designer unterstützt das Erstellen und Konfigurieren von Arbeitsbereichen, das Definieren von Feldern und Formeln, das Verwalten von Datensätzen, das Überprüfen des Änderungsverlaufs und das Erstellen benutzerdefinierter Ansichten. Unabhängig davon, ob es direkt oder über den KI-Assistenten oder CX Enterprise Coworker verwendet wird, bietet Planning Designer eine flexible, leistungsstarke Umgebung für das Erstellen und Verwalten strukturierter, vernetzter Informationen.
recommendations: noDisplay, noCatalog
author: Alina, Becky
feature: Workfront Planning
role: User, Admin
exl-id: ba7a4b04-5faa-41b6-86d0-4d0ce946ad1e
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/YZRzcl8ymUo85jplCgKOx-qI83Gqa4CUI6saxfijtec'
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
source-git-commit: 189336e0527f37073aecb00b07df5708974a7d46
workflow-type: tm+mt
source-wordcount: '1690'
ht-degree: 5%
---
# Erste Schritte mit Adobe Workfront Planning Designer

<!--remove the Beta tags in the screen shots on this page when this is released to GA - maybe March 2, 2026-->

<!--
<span class="preview">The highlighted information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>
-->

>[!IMPORTANT]
>
>Die Planning Designer ist derzeit für alle Kunden in Beta verfügbar.
>
>Die Informationen in diesem Artikel beziehen sich auf Adobe Workfront-Planung, eine zusätzliche Funktion von Adobe Workfront.
>
>Eine Liste der Anforderungen für den Zugriff auf Workfront-Planung finden Sie unter [Überblick über den Zugriff auf Adobe Workfront-Planung](/help/quicksilver/planning/access/access-overview.md).
> 
>Allgemeine Informationen zu Workfront Planning finden Sie unter [Erste Schritte mit Adobe Workfront Planning](/help/quicksilver/planning/general/planning-overview.md).

Sie können den Adobe Planning Designer powered by AI verwenden, um Ihre Arbeitsbereiche und Datenstrukturen einfach zu konfigurieren.

Mit Planning Designer können Sie Arbeitsbereiche erstellen und konfigurieren, Felder und Formeln definieren, Datensätze verwalten, den Änderungsverlauf überprüfen und benutzerdefinierte Ansichten erstellen.

Unabhängig davon, ob es direkt verwendet wird oder ob Sie über den KI-Assistenten oder CX Enterprise Coworker auf seine Funktionen zugreifen möchten, bietet Planning Designer in Workfront Planning eine flexible, leistungsstarke Umgebung zum Erstellen und Verwalten strukturierter, vernetzter Informationen.

Weitere Informationen zu Workfront Planning finden Sie in den folgenden Artikeln:

* [Allgemeine Informationen und Artikelindex für Adobe Workfront Planning](/help/quicksilver/planning/planning-information.md)
* [Erste Schritte mit Adobe Workfront-Planung](/help/quicksilver/planning/general/planning-overview.md)
* [Überblick über den Zugriff auf Adobe Workfront-Planung](/help/quicksilver/planning/access/access-overview.md)

Informationen zu KI-Assistent und -Mitarbeiterin bei der Planung finden Sie in den folgenden Artikeln:

* [Überblick über den KI-Assistenten von Adobe Workfront-Planung](/help/quicksilver/planning/general/planning-ai-assistant-overview.md)
* [Übersicht über Adobe Workfront Planning CX Enterprise Coworker](/help/quicksilver/planning/general/planning-cx-coworker-overview.md)

>[!IMPORTANT]
>
>Ab September 2026 wechselt der KI-Assistent zu CX Enterprise Coworker, einer Gesprächsoberfläche zur Erledigung von Aufgaben.
>
>Der KI-Assistent ist nach dem 15. April 2027 nicht mehr verfügbar.
>Informationen zu Coworker finden Sie unter [Übersicht über CX Enterprise Coworker in Workfront](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md).


## Zugriffsanforderungen

+++ Erweitern, um die Zugriffsanforderungen für die in diesem Artikel beschriebene Funktionalität anzuzeigen. 

<table style="table-layout:auto"> 
<col> 
</col> 
<col> 
</col> 
<tbody> 
<tr> 
   <td role="rowheader"><p>Adobe Workfront-Pakete</p></td> 
   <td> 
<p>Jedes Workfront- oder Workflow-Paket mit einem Planungspaket</p>
<p>Jede Planung beim Kauf als eigenständiges Produkt</p>
   </td> </tr>
  </tr> 
  <tr> 
   <td role="rowheader"><p>Adobe Workfront-Lizenz</p></td> 
   <td><p>Workflow-Standard</p> 
   <p>Workfront-Administratoren müssen die Planning Designer für Ihr Unternehmen aktivieren</p>
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Planungsgenehmigung</p></td> 
   <td><p>Planungsstandard</p> 
   <p>Workfront-Administratoren müssen die Planning Designer für Ihr Unternehmen aktivieren</p>
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Konfiguration der Zugriffsebene</p></td> 
   <td> <p>Sie müssen der Zugriffsebene sowohl einen Workflow- als auch einen Planning-Lizenztyp hinzufügen, wenn Sie sowohl einen Workflow als auch ein Planning-Paket haben</p>   
</td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Objektberechtigungen</p></td> 
   <td>   <p>Berechtigungen für einen Arbeitsbereich verwalten</a> </p>  
   <p>Systemadministratoren haben Berechtigungen für alle Arbeitsbereiche, einschließlich der nicht erstellten</p>  
   </td> 
  </tr>

<tr> 
   <td role="rowheader"><p>Zusätzliche Anforderungen</p></td> 
   <td>   <p>Ein unterzeichnetes Beta-Abkommen für Planning Designer </p>

<!--
take this line out when this is removed from beta
-->
</td> 
  </tr> 
</tbody> 
</table>

Weitere Informationen zu Zugriffsanforderungen für Workfront finden Sie unter [Zugriffsanforderungen in der Dokumentation zu Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Aktivieren der Planning Designer für Ihr Unternehmen

Als Systemadministrator können Sie die Planning Designer Beta für Ihr Unternehmen aktivieren. Wenn diese Einstellung aktiviert ist, können alle Personen in Ihrer Workfront-Instanz die Funktionen von Planning Designer in ihrem Planning-Bereich anzeigen.

1. Melden Sie sich als Workfront-Administrator an.
1. Klicken Sie auf das **Hauptmenü** ![Hauptmenüsymbol](assets/main-menu-shell.png) und dann auf **Setup**.
1. (Optional) Gehen Sie zu **System** > **Voreinstellungen** > **KI-Voreinstellungen**.
1. (Optional) Aktivieren Sie **KI aktivieren**.
1. (Erforderlich) Aktivieren Sie die Einstellung **Opt-in für KI-Beta**, wenn sie nicht aktiviert ist.
1. (Erforderlich) Schalten Sie die Einstellung **Planning Designer** ein, wenn sie nicht aktiviert ist.

   >[!NOTE]
   >
   >Die Akzeptanz der KI-Vereinbarung ist für die Verwendung der Planning Designer in der Beta-Version nicht erforderlich.
   >
   >Die Optionen **Opt-in für KI-Betas** und **Planning Designer** sind standardmäßig aktiviert. Sie müssen jedoch die Beta-Vereinbarung akzeptieren, um Planning Designer verwenden zu können.

   ![Einstellung für Planning Designer in den Systemeinstellungen](assets/ai-preferences-with-planning-designer-accepted-agreement.png).

1. (Bedingt und obligatorisch) Wenn Sie die Beta-Vereinbarung nicht akzeptiert haben, klicken Sie auf **Beta-Vereinbarung überprüfen** und lesen Sie die Vereinbarung. Klicken Sie dann auf **Akzeptieren**.

1. Klicken Sie auf **Speichern**.

   Die Planning Designer-Funktionen zum Erstellen oder Bearbeiten von Arbeitsbereichen stehen jetzt allen Benutzenden in Ihrem Unternehmen zur Verfügung, die auf Planning zugreifen können.

<!--

## Turn off the Planing Designer for your organization

After your Workfront administrator accepts the AI Assistant agreement, the Planning Designer is turned on for everyone in your organization, by default. 

To turn it off: 

1. Log in to Workfront as a System Administrator. 
1. Click **Main Menu** ![Main menu icon](assets/main-menu-shell.png) in the upper-left corner of the screen, then click **Setup**.
1. Click **System** >  in the left panel, then go to the **AI preferences** area.
1. Turn off the **Planning Onboarding** setting.
1. Click **Save**.

    This removes the Planning Designer for all users in the system.

-->

<!--

## Enroll in the Closed Beta program for the Planning Designer

Currently, you can request to participate in the Closed Beta program for the Planning Designer by sending us an email to sargism@adobe.com.

After we receive the email, our Engineering team will turn on the Planning Designer in your Workfront instance. 

>[!IMPORTANT]
>
>Your company must first accept the AI Assistant agreement before the Planning Designer is available in your system. 

-->

## Feedback zur Planning Designer senden

Sie können während des Beta-Programms Feedback zur Planning Designer senden.

1. Melden Sie sich bei Workfront an und klicken Sie dann links oben auf das Symbol **Hauptmenü** ![Zeilen-Hauptmenü](assets/lines-main-menu.png) und dann auf **Planung**.

   Der Bereich **Planung** wird geöffnet.

1. Klicken Sie auf **Erstellen mit KI**. <!--update this tag name when they change it-->

   Das Fenster **Planning Designer** wird geöffnet.

1. Klicken Sie unten auf der Seite auf **Feedback hier senden**.
1. Fügen Sie Ihr Feedback in dem vorgesehenen Bereich hinzu und klicken Sie dann auf **Senden**.
Ihr Feedback wird an die Entwicklungs- und Produkt-Teams gesendet.

## Überlegungen zum Planning Designer

* Sie müssen die KI-Vereinbarung nicht aktivieren, bevor Sie auf die Planning-Designer zugreifen können.

* Sie müssen die Beta-Vereinbarung unterzeichnen, um auf die Planning Designer zugreifen zu können.

<!--
Sargis and Ashot  said these are not required: 

* To use the Planning Designer, you first need to enable AI for your organization. The following must be in place for the AI features to be available to everyone in your organization:

    * Workfront must make the AI features available for your organization.

        For details, see [Prerequisites to AI Assistant](/help/quicksilver/ai-in-workfront/ai-assistant/ai-assistant-overview.md#prerequisites-to-ai-assistant).
    * After Workfront makes the AI features available for your organization, the main Workfront administrator can access it. 

        For information, see [Configure basic information for your system](/help/quicksilver/administration-and-setup/get-started-wf-administration/configure-basic-info.md). 
    * The Workfront administrator must accept the Gen AI agreement, and then turn on AI and the Planning Designer for your organization. 

        For more information, see [Enable or disable AI Assistant](/help/quicksilver/ai-in-workfront/ai-assistant/enable-or-disable-assistant.md). 

-->

* Ihr Workfront-Administrator muss die Planning-Designer für Ihr Unternehmen aktivieren. Danach ist die Planning-Designer standardmäßig für alle Benutzer verfügbar.
* Wenn Ihr Unternehmen eine KI-Vereinbarung unterzeichnet hat, können die von Planning Designer ausgeführten Aktionen auch vom KI-Assistenten ausgeführt werden, wenn Sie ihn im Planungsbereich verwenden.
* Sie können die CX Enterprise Coworker auch verwenden, um auf ähnliche Funktionen zuzugreifen.
* Die Aktionen, die vom KI-Assistenten oder -Mitarbeiter im Bereich Planung oder vom Planning-Designer ausgeführt werden, stehen im Kontext Ihrer Workfront-Planungsberechtigungen und Ihrer Workfront-Zugriffsebene.

  Weitere Informationen finden Sie in den folgenden Artikeln:

  * [Überblick über das Freigeben von Berechtigungen in Adobe Workfront-Planung](/help/quicksilver/planning/access/sharing-permissions-overview.md)
  * [Überblick über die Lizenztypen bei Verwendung von Adobe Workfront-Planung](/help/quicksilver/planning/access/license-type-overview.md)

* Änderungen, die vom KI-Assistenten, -Mitarbeiter oder der Planning Designer im Auftrag des Benutzers vorgenommen werden, werden im Verlaufsfenster des Datensatzes erfasst.

* Die von Planning Designer durchgeführten Aktionen sind dauerhaft und könnten unumkehrbar sein. Das Löschen eines Felds kann beispielsweise nicht rückgängig gemacht werden. Überprüfen Sie alle von Designer vorgeschlagenen Aktionen, bevor Sie sie akzeptieren.

  >[!IMPORTANT]
  >
  >Beim Erstellen, Aktualisieren oder Löschen eines Objekts über die Planning-Designer werden Sie in der Eingabeaufforderung nur für die Aktionen zur Bestätigung aufgefordert, die irreversibel sind. Das Löschen eines Datensatztyps oder eines Arbeitsbereichs kann beispielsweise nicht rückgängig gemacht werden. Löschen eines Datensatzes ist nicht möglich. Die Planning Designer fordert nur dann zur Bestätigung auf, wenn versucht wird, einen Datensatztyp oder einen Arbeitsbereich zu löschen.

* Beim Erstellen von Arbeitsbereichen und Datensatztypen mit der Planning-Designer werden auch Ansichten und Felder automatisch erstellt.

## Derzeit verfügbare Funktionen für Planning Designer

Sie können entweder die Planning-Designer oder den KI-Assistenten oder -Kollegen verwenden, um eine der folgenden Aktionen durchzuführen:

* Erstellen und Konfigurieren von Arbeitsbereichen

* Bearbeiten von Arbeitsbereichen

* Erstellen von Datensatztypen, einschließlich Definieren und Hinzufügen globaler Datensatztypen zu Arbeitsbereichen

* Design-Felder oder Formelfelder

* Erstellen, Löschen, Duplizieren und Wiederherstellen von Datensätzen

* Bearbeiten, Aktualisieren und Anhängen eines Felds in einem Datensatz

* Datensätze mit anderen Datensätzen verknüpfen

* Zugriff auf den Änderungsverlauf des Datensatzes

* Erstellen benutzerdefinierter Ansichten

* Erstellen von Datensätzen durch Importieren eines Dokuments

  Sie können beispielsweise ein Bild eines Organigramms in Ihr Unternehmen hochladen, und die Planning Designer kann auf dieser Grundlage einen Arbeitsbereich erstellen.

  Das Erstellen von Objekten aus einem importierten Dokument ist nur in der Planning-Designer und nicht im KI-Assistenten verfügbar.

  >[!IMPORTANT]
  >
  >Obwohl wir .XLSX-Dateitypen unterstützen, können sie nicht für den groß angelegten Datensatzimport über die Planning Designer verwendet werden.
  >Wenn Sie derzeit eine erhebliche Anzahl von Datensätzen importieren müssen, empfehlen wir, hierzu die in Planning verfügbaren manuellen Funktionen zu verwenden.
  >
  >Weitere Informationen finden Sie unter [Erstellen von Datensätzen durch Importieren von Informationen aus einer CSV- oder Excel-Datei](/help/quicksilver/planning/records/import-file-to-create-records.md).
  >Einschränkungen bezüglich Dateitypen finden Sie im Abschnitt „Abrufen von Vorschlägen basierend auf einem Dokument, das Sie hochladen“ im [Verwenden von Formularausfüllen mit KI, um eine Anfrage mithilfe von Eingabeaufforderungen oder Dokumenten auszufüllen](/help/quicksilver/manage-work/requests/create-requests/autofill-from-prompt-document.md).


  <!--* Generate thumbnail and over image for a record (not available yet, maybe Q2) -->

## Erstellen oder Aktualisieren von Objekten mit der Planning-Designer

Sie können Objekte in Workfront Planning entweder mithilfe der Planning-Designer, des KI-Assistenten oder eines Kollegen erstellen oder aktualisieren, sofern nichts anderes angegeben ist.

>[!TIP]
>
>Es wird empfohlen, nach einem vorhandenen Arbeitsbereich zu suchen, bevor Sie mit der Erstellung desselben beginnen. Die Planning-Designer zeigt möglicherweise eine Fehlermeldung an, wenn bereits ein Arbeitsbereich vorhanden ist.


1. Melden Sie sich bei Workfront an und klicken Sie dann links oben auf das Symbol **Hauptmenü** ![Zeilen-Hauptmenü](assets/lines-main-menu.png) und dann auf **Planung**.

   Der Bereich **Planung** wird geöffnet. <!--update screen shot when they change the name of the button-->

   ![Mit KI-Schaltfläche erstellen auf der Seite „Arbeitsbereiche“](assets/design-with-ai-button-on-workspaces-page.png)

1. Klicken Sie auf **Erstellen mit KI** oder klicken Sie auf **Arbeitsbereich erstellen**. Verwenden Sie dann das Eingabeaufforderungsfenster oben, um anzugeben, welche Art von Arbeitsbereich Sie erstellen möchten. <!--update this when they change it to Generate with AI-->

   Das Fenster **Planning Designer** wird geöffnet. <!--remove the Beta tag here when this removes from Beta-->

   ![Designer-Planungsfenster](assets/planning-designer-window.png)

1. Beginnen Sie in dem dafür vorgesehenen Feld mit der Eingabe von Eingabeaufforderungen für den Planning Designer AI-Assistenten und klicken Sie dann auf die Eingabetaste , wenn Sie fertig sind.

   <!--add screen shot-->

   Sie können beispielsweise Eingabeaufforderungen ähnlich den folgenden eingeben:

   * Erstellen und konfigurieren Sie einen Arbeitsbereich mit fünf Datensatztypen zur Verwaltung von Kampagnen

   * Marketing-Kampagnen für jeden Monat des aktuellen Jahres erstellen

   * Hinzufügen eines Kampagnenfelds für den Status des Arbeitsbereichs Marketing-Design

   * Löschen Sie alle Datensätze mit dem Status Veraltet

   * Alle Planning-Kampagnen auf den Status „Aktiv“ aktualisieren

   * Verbinden von Kampagnen mit Personas im Arbeitsbereich Marketing-Design

   * Änderungshistorie der Kampagne „Valentinstag“ anzeigen

   * Erstellen einer Zeitleisten -Ansicht für Kampagnen im Arbeitsbereich Marketing-Design

   * Erstellen Sie Datensätze durch Importieren eines Dokuments. Das Erstellen von Datensätzen aus einem importierten Dokument ist nur in der Planning-Designer verfügbar und nicht im KI-Assistenten.

   <!--* Generate thumbnail and over image for a record (not available yet, maybe Q2) -->

1. Folgen Sie nach Erhalt einer erfolgreichen Antwort den Links im Eingabeaufforderungsbereich, um das Objekt Ihrer Anfrage zu erstellen, zu aktualisieren oder zu überprüfen.

   Wenn Sie mit der Erstellung Ihrer Objekte einverstanden sind, werden Ihre Änderungen rechts neben dem Eingabeaufforderungsbereich angezeigt.

   Rechts neben der Eingabeaufforderung können Sie Workspaces, Datensatztypen, Felder, Ansichten und Datensätze im Vorschaubereich anzeigen.

   >[!TIP]
   >
   >Einige Objekte werden sofort erstellt, ohne dass eine Bestätigung erforderlich ist.

1. (Optional) Geben Sie zusätzliche Eingabeaufforderungen ein, um Ihre Objekte weiter zu bearbeiten.
1. (Optional) Klicken Sie auf das Symbol **Vorschaufenster ein- oder ausblenden**![Symbol für ein- oder ausblenden](assets/hide-show-preview-screen-in-planning-designer.png), um den Vorschaufenster auf der rechten Seite zu öffnen oder zu schließen.
1. Klicken Sie auf das Symbol **Arbeitsbereich in neuer Registerkarte öffnen** ![Arbeitsbereich in neuer Registerkarte öffnen](assets/open-workspace-on-new-tab-icon.png), um den Arbeitsbereich, den Sie aktualisieren, in einer neuen Registerkarte zu öffnen.
1. Klicken Sie auf das Symbol **Schließen** **X**, um Planning Designer zu schließen und den Arbeitsbereich zu öffnen.
1. (Optional) Führen Sie einen der folgenden Schritte aus, um einen Arbeitsbereich zu bearbeiten:

   * Öffnen Sie den Arbeitsbereich und nehmen Sie manuell Änderungen daran vor. Weitere Informationen finden Sie unter [Bearbeiten von Arbeitsbereichen](/help/quicksilver/planning/architecture/edit-workspaces.md).
   * Öffnen Sie den Arbeitsbereich und klicken Sie auf **Mit KI bearbeiten**. Dadurch wird die Planning-Designer geöffnet. Wiederholen Sie die obigen Schritte, um AI zu verwenden, und nehmen Sie weitere Änderungen am Arbeitsbereich vor.


