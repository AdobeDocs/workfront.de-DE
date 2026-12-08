---
title: Überblick über den Projektzustand
content-type: reference
description: Die Funktion „Projektdiagnose“ nutzt die Leistungsfähigkeit des KI-Assistenten, um Ihnen sofort einen Überblick über die Leistung Ihrer Projekte zu geben.
author: Jenny
feature: Get Started with Workfront
exl-id: e4d200c6-7f35-4919-96d3-2880a655ed62
TQID: 'https://experienceleague.adobe.com/JKswbVxwKRxGdUpn7GlLRNwu7lDLxGOL3l-ZD4SffKE'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: c042179c-157b-516d-b27c-e3bf303e8567
    internal-label: Get Started with Workfront
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 0de9444072216df04c81e0fe669a9ae2a19d6404
workflow-type: tm+mt
source-wordcount: '2102'
ht-degree: 4%
---
# Überblick über den Projektzustand

>[!IMPORTANT]
>
>* Ab September 2026 wechselt der KI-Assistent zu CX Enterprise Coworker, einer Gesprächsoberfläche zur Erledigung von Aufgaben. Der KI-Assistent ist nach dem 15. April 2027 nicht mehr verfügbar. Informationen zu Coworker finden Sie unter [Übersicht über CX Enterprise Coworker in Workfront](/help/quicksilver/workfront-basics/coworker-in-workfront/coworker-overview.md).
>* Die Funktion Projektdiagnose ist derzeit nur für Benutzer verfügbar, die an der Beta-Phase teilnehmen.

Die Funktion „Projektdiagnose“ von Adobe Workfront nutzt die Leistungsfähigkeit des KI-Assistenten, um Ihnen sofort eine Bewertung zu geben, wie Ihre Projekte funktionieren, welche Bereiche Ihre Aufmerksamkeit erfordern und wie Probleme vermieden werden können, die Sie Zeit und Geld kosten können.

Der KI-Assistent kann eine Bewertung des Projektzustands für die folgenden Objekte erstellen:

* Ein einzelnes Projekt
* Ein einzelnes Programm
* Mehrere Projekte

Weitere Informationen zum KI-Assistenten finden Sie unter [Übersicht über den KI-Assistenten](/help/quicksilver/workfront-basics/ai-assistant/ai-assistant-overview.md).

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
<p>Select oder höher </p> 
<p>Workflow-Select oder höher</p>
   </td> 
<tr> 
 <tr> 
   <td role="rowheader"><p>Adobe Workfront-Lizenz</p></td> 
   <td> 
<p>Standard</p> 
   </td> 
   </tr> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Konfigurationen der Zugriffsebene</p></td> 
   <td><p>Sie müssen Systemadministrator sein, um Projektzustandskonfigurationen verwalten zu können </p>
   <p>Zugriff auf Projekte bearbeiten, um Projektzustandskonfigurationen anzuwenden </p>
     <p>Anzeigen des Zugriffs auf Projekte zum Anzeigen von Projektzustandskonfigurationen </p>
     <p>Zugriff auf Programme anzeigen, um den Projektzustand für alle Projekte in einem Programm anzuzeigen</p>
  </td> 
  <tr> 
   <td role="rowheader"><p>Objektberechtigungen</p></td> 
   <td><p>Verwalten von Berechtigungen für Projekte zum Anwenden von Projektzustandskonfigurationen </p>
     <p>Anzeigen von Berechtigungen für Projekte zum Anzeigen von Projektzustandskonfigurationen </p>
  </td> 
  </tr> 
  </tr>  
    </tr>  
</tbody> 
</table>

Weitere Details zu den Informationen in dieser Tabelle finden Sie unter [Zugriffsanforderungen in der Dokumentation zu Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).
+++

## Für die Betaversion zur Projektdiagnose registrieren

Für Ihre Organisation muss der KI-Assistent aktiviert sein, damit sie die Projektdiagnose verwenden kann.

Um den KI-Assistenten und die Projektdiagnose für Ihre Organisation zu aktivieren, müssen alle folgenden Bedingungen erfüllt sein:

* Ihr Unternehmen muss über ein Workfront- oder Workflow-Select-, Prime- oder Ultimate-Paket verfügen.
* Das einheitliche Adobe-Erlebnis muss aktiviert sein.
* Adobe muss eine unterzeichnete Adobe Gen AI-Vereinbarung in der Datei haben.
* Der Workfront-Administrator muss den KI-Assistenten für Benutzende in Ihrer Organisation aktivieren. Der KI-Assistent wird über Zugriffsebenen aktiviert.
* Die Optionen KI aktivieren und Projektstatus aktivieren müssen im Abschnitt KI-Voreinstellungen des Bereichs Systemeinstellungen unter Setup ausgewählt werden.

  Abschnitt mit ![KI-Voreinstellungen](assets/ai-preferences.png)

Weitere Informationen finden Sie unter Übersicht über den [KI-Assistenten](/help/quicksilver/workfront-basics/ai-assistant/ai-assistant-overview.md) und [Systemeinstellungen konfigurieren](/help/quicksilver/administration-and-setup/manage-workfront/security/configure-security-preferences.md).

## Berechnen der Projektintegrität

Der KI-Assistent bietet Ihnen eine schnelle Bewertung der Gesamtbedingung eines Projekts, indem Sie ihm einen der verfügbaren Projektzustandsstatus zuweisen:

* Im Zielbereich
* Gefährdet
* In Schwierigkeiten

Dieser Status wird mithilfe von Projektkomponenten wie Projektfortschritt, unterschätzte Arbeit usw. berechnet. Eine vollständige Liste der Komponenten, die zur Messung des Projektzustands verwendet werden, finden Sie im Abschnitt [Liste der Projekt- und Programmstatus](#project-and-program-states-list).

Jeder Projektkomponente wird eine numerische Risikobewertung zugewiesen, die von (0-100) ausgeht und dann gemittelt wird, um den Gesamtzustand des Projekts zu erstellen:

* Am Ziel (75 oder höher): Die Projektleistung liegt innerhalb der erwarteten Schwellenwerte.
* Gefährdet (50-74): Es werden neue Probleme erkannt, die sich auf die Projektleistung auswirken können.
* In Schwierigkeiten (49 oder weniger): Die Projektleistung liegt unter den akzeptablen Schwellenwerten und erfordert sofortiges Eingreifen.

>[!NOTE]
>
>* Der KI-Assistent bewertet derzeit nur die Daten des ausgewählten Projekts.
>* Die projektübergreifende oder historische Analyse ist noch nicht in der Berechnung der Projektkonsistenz enthalten.

### Beispiele für die Berechnung des Projektzustands für ein Projekt

Im ersten Beispiel werden vier Projektkomponenten ausgewertet und ihre individuellen Risikobewertungen wie folgt berechnet:

* 2 On Target (90-Risiko-Score)
* 1 Risiko (45 Risikobewertung)
* 1 in Schwierigkeiten (20 Risikobewertung)

Wenn Sie diese Werte im Durchschnitt berechnen, ist das Ergebnis 61. Mithilfe der oben aufgeführten Kriterien für die Projektkonsistenz versetzt dies dieses Projekt in den Zustand „Gefährdet“.

Im nächsten Beispiel ist zu einem frühen Zeitpunkt in der Timeline des Projekts eine Zeitplanänderung von einem Tag erfolgt. In diesem Szenario bewertet der KI-Assistent sowohl den Zeitpunkt als auch die Auswirkungen der Änderung im Verhältnis zur Gesamtdauer des Projekts:

* Eine Verschiebung um einen Tag zu Beginn eines 60-tägigen Projektzeitplans ist geringfügig und wird in der Regel als „Am Ziel“ bewertet.
* Eine Verschiebung um einen Tag in der Nähe des Abschlussdatums eines Projekts wirkt sich stärker auf die Unterbrechungen aus und kann als Gefährdet oder In Schwierigkeiten bewertet werden.

Da es sich um eine geringfügige Änderung handelt, die zu einem frühen Zeitpunkt in der Projektzeitleiste stattfand, versetzt dies das Projekt in den Status „On Target“.

Wenn in der Zeitleiste eines Projekts mehrere Zeitplanänderungen auftreten, werden diese Änderungen bewertet und dann gemittelt, bevor sie auf die Projektkonsistenzberechnung angewendet werden.

## Unterschiede zwischen Projektbedingungen und Projektstatus

Projektbedingungen und Projektzustand sind in Workfront ähnliche Konzepte und haben dieselben Standardnamen zur Beschreibung der Projektbedingung oder des Projektzustands (On Target, At Risk und In Trouble), dienen jedoch unterschiedlichen Zwecken.

Die Projektbedingungen bieten eine grundlegende Momentaufnahme der aktuellen Leistung eines Projekts, die nur auf den geplanten, projizierten und geschätzten Terminen basiert. Sie kann manuell vom Projektbesitzer oder automatisch von Workfront auf Grundlage der Projektaufgaben festgelegt werden. Alternativ dazu ist Project Health umfassender und bewertet zusätzliche Faktoren, sodass Sie ein besseres Verständnis davon erhalten, wie es funktioniert.

Weitere Informationen zu Projektbedingungen finden Sie in den folgenden Artikeln:

* [Aktualisieren der Bedingung für ein Projekt](/help/quicksilver/manage-work/projects/updating-work-in-a-project/update-condition-on-project.md)
* [Benutzerdefinierte Bedingungen](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-conditions/custom-conditions.md).

## Liste der Projekt- und Programmzustand

Die nachstehende Tabelle enthält eine Aufschlüsselung der verfügbaren Status, die der KI-Assistent Ihrem Projekt oder Programm beim Generieren einer Projektzustandsbewertung zuweist.

<table>
    <tr>
        <td><b>Projektstatus</b></td>
        <td><b>Definition</b></td>
        <td><b>Faktoren</b></td>
    </tr>
    <tr>
        <td>Im Zielbereich</td>
        <td>Dies wird zugewiesen, wenn das durchschnittliche Risikoniveau für die folgenden Faktoren unter den gesunden Schwellenwert fällt.
        </td>
        <td> 
        <ul><li>Umfangsausweitung</li>
        <li>Fehlende Felder</li>
        <li>Planänderungen</li>
        <li>Unterschätzte Arbeit</li>
        <li>Projektfortschritt</li>
        <li>Überfällige Aufgaben</li>
        <li>Budget</li>
        </ul></td>
    </tr>
    <tr>
        <td>Gefährdet</td>
        <td>Dies wird zugewiesen, wenn das durchschnittliche Risikoniveau für die folgenden Faktoren knapp unter den gesunden Schwellenwert fällt.</td>
        <td>
        <ul><li>Umfangsausweitung</li>
        <li>Fehlende Felder</li>
        <li>Planänderungen</li>
        <li>Unterschätzte Arbeit</li>
        <li>Projektfortschritt</li>
        <li>Überfällige Aufgaben</li>
        <li>Budget</li>
        </ul></td>
    </tr>
    <tr>
        <td>In Schwierigkeiten</td>
        <td>Dies wird zugewiesen, wenn das durchschnittliche Risikoniveau für die folgenden Faktoren unter den gesunden Schwellenwert fällt.</td>
        <td>
        <ul><li>Umfangsausweitung</li>
        <li>Fehlende Felder</li>
        <li>Planänderungen</li>
        <li>Unterschätzte Arbeit</li>
        <li>Projektfortschritt</li>
        <li>Überfällige Aufgaben</li>
        <li>Budget</li>
        </ul></td>
    </tr>
    </tr>
   </table>

## Liste mit Eingabeaufforderungen des KI-Assistenten

Nachstehend finden Sie eine Liste von Eingabeaufforderungen, mit denen Sie den KI-Assistenten bitten können, eine Bewertung des Projektzustands für ein Projekt, ein Programm oder alle Projekte zu generieren, auf die Sie Zugriff haben.

<table>
    <tr>
        <td><b>Standort</b></td>
        <td><b>Eingabeaufforderung</b></td>
    </tr>
    <tr>
        <td>Eine bestimmte Seite mit Projektdetails</td>
        <td><em>Wie gesund ist dieses Projekt?</em></td>
    </tr>
    <tr>
        <td>Beliebige Seite in Workfront </td>
        <td><em>Wie ist der Zustand von Projekt [PROJEKTNAME]?</em></td>
    </tr>
    <tr>
        <td>Beliebige Seite in Workfront </td>
        <td><em>Wie gesund sind meine Projekte?</em></td>
    </tr>
       <tr>
        <td>Eine spezifische Seite mit Programmdetails</td>
        <td><em>Was ist der Gesundheitszustand dieses Programms?</em></td>
    </tr>
       <tr>
        <td>Beliebige Seite in Workfront </td>
        <td><em>Wie sieht der Zustand des Programms [PROGRAMMNAME] aus?</em></td>
    </tr>
   </table>

## Projektzustandskonfigurationen verwalten

Sie müssen Systemadministrator sein, um Projektzustandskonfigurationen verwalten zu können.

Eine Konfiguration für den Projektzustand enthält spezifische Kriterien, die bestimmen, wie der Projektzustand berechnet wird. Nachdem der Workfront-Administrator eine Konfiguration erstellt hat, können Sie sie auf ein Projekt anwenden.

Sie können mehrere Projektzustandskonfigurationen in Ihrem System haben.

{{step-1-to-setup}}

1. Klicken Sie im linken Bedienfeld auf **Projektvoreinstellungen** und wählen Sie dann **Projektdiagnose**.

1. Klicken Sie oben rechts auf der Seite auf **Neue Konfiguration**.

   Die Seite **KI-Einstellungen** wird geöffnet.

1. (Optional) Klicken Sie in den Titel **Nicht benannte Konfiguration**, um die Konfiguration umzubenennen.

1. Deaktivieren Sie im Abschnitt **Welche Faktoren möchten Sie in die Projektintegrität einbeziehen**, alle Faktoren, die Sie nicht in die Bestimmung Ihrer Projektintegritätskriterien einbeziehen möchten:
   * **Zeitüberschreitung des Projektumfangs**: Wie sehr sich der Projektumfang seit dem Start erweitert hat.

   * **Erforderliche Felder**: Wenn erforderliche Felder fehlen (z. B. Projektbeschreibung). Diese erforderlichen Felder bestimmen die Vollständigkeit des Projekts und sind in den **Feldern angegeben, deren Vollständigkeit Sie überprüfen möchten?** Konfigurationsabschnitt unten.


   * **Zeitplanänderungen**: Wie viele Zeitplanänderungen sind seit dem Start des Projekts aufgetreten.

   * **Aufgabenschätzung**: Wie genau die Aufgabenarbeit geschätzt wurde (z. B. keine überfälligen Aufgaben derzeit im Projekt).

   * **Aufgaben-Burndown**: Wie die Projektarbeit im Vergleich zur Projektzeitleiste voranschreitet.

   * **Überfällige Aufgaben**: Wie viele Aufgaben liegen derzeit nach ihrem Fälligkeitsdatum?

   * **Kosten**: Wenn das Projekt derzeit das Budget überschreitet.

1. In der **Wann beginnt Ihr Projekt offiziell?** Wählen Sie aus der Dropdown-Liste das Ereignis aus, das den Beginn Ihres Projekts signalisiert.

1. In der **Wie schätzen Sie den Arbeitsaufwand für ein Projekt ein?** auswählen, welcher Projektfaktor mit zunehmendem Projektumfang zunimmt.

1. In der **Welche Felder möchten Sie auf erforderliche Felder überprüfen?** ein oder mehrere Felder auswählen, die einen Wert für das Projekt enthalten müssen.

   ![Für das Projekt erforderliche Felder für den Projektzustand](assets/project-completeness-fields.png)

1. Klicken Sie auf **Hinzufügen**, um mehr native oder benutzerdefinierte Projekt- oder Aufgabenfelder hinzuzufügen.

1. Klicken Sie oben rechts auf **Speichern**.

## Anwenden von Projektzustandskonfigurationen

Nachdem der Workfront-Administrator eine Projektzustandskonfiguration erstellt hat, können Sie sie auf ein Projekt anwenden, wenn Sie über Verwaltungsberechtigungen für ein Projekt verfügen.

{{step1-to-projects}}

1. Wählen Sie auf der Seite **Projekte** ein Projekt aus.

1. Klicken Sie auf das Symbol **Mehr** ![Mehr Symbol](assets/more-icon.png) rechts neben dem Projektnamen und wählen Sie dann **Bearbeiten** aus. Das Feld **Projekt bearbeiten** wird geöffnet.

1. Klicken Sie im linken Bedienfeld auf **Projekteinstellungen**.

1. Wählen Sie im Feld **Konfiguration der Projektkonsistenz** die Konfiguration aus, die Sie auf dieses Projekt anwenden möchten.

   ![Konfigurationsfeld für die Projektintegrität](assets/project-health-configurations.png)

1. Klicken Sie unten links auf der Seite auf **Speichern**.

## Erstellen einer Projektzustandsbewertung für ein Projekt oder Programm

Sie können vom KI-Assistenten aus in den folgenden Bereichen eine Bewertung des Projektzustands erstellen:

* Für ein Projekt können Sie die Bewertung entweder auf der Projektseite oder durch Verweis auf den Projektnamen erstellen, wenn Sie den Assistenten nach der Leistung eines bestimmten Projekts fragen.

* Für ein Programm können Sie die Bewertung auf der Seite Details des Programms erstellen.

>[!NOTE]
>
>* Sie benötigen für das Projekt oder Programm Ansichtsberechtigungen, um eine Bewertung zu generieren.
>* Eine Bewertung des Projektzustands kann erst für ein Projekt generiert werden, nachdem das Projekt gestartet wurde. In den Projektvoreinstellungen können Sie konfigurieren, welche Ereignis-Trigger ein Projekt starten sollen

Weitere Informationen finden Sie im Abschnitt [Verwalten von Projektgesundheitskonfigurationen](#manage-project-health-configurations) in diesem Artikel.

So generieren Sie eine Bewertung des Projektzustands für ein Projekt oder Programm:

1. Navigieren Sie zu dem Projekt oder Programm, für das Sie eine Bewertung des Projektzustands generieren möchten.

1. Klicken Sie auf der Seite mit den Projekt-/Programmdetails in der oberen rechten Ecke des Bildschirms auf das Symbol **KI-Assistent** ![KI-Assistent](assets/ai-assistant-icon.png). KI-Assistent wird geöffnet.

1. Geben Sie Folgendes in das Feld **Zu Workfront fragen** ein: *Wie sieht der Zustand dieses Projekts aus?*

   ODER

   Geben Sie Folgendes in das Feld **Zu Workfront fragen** ein: *Wie sieht der Zustand dieses Programms aus?*

   >[!NOTE]
   >
   >Wenn Sie über eine andere Seite in Workfront auf den KI-Assistenten zugreifen, können Sie *Zustand des Projekts [PROJEKTNAME]?* eingeben oder *Wie sieht der Zustand des Programms [PROGRAMMNAME] aus?* <br>
   >Eine vollständige Liste der aktuellen Eingabeaufforderungen finden Sie im Abschnitt [Liste der Eingabeaufforderungen des KI-Assistenten](#ai-assistant-prompts-list) in diesem Artikel.

1. Klicken Sie auf das Symbol **Senden** ![Symbol senden](assets/send-icon.png). Die Projektdiagnose generiert und wird im Bedienfeld angezeigt. Oben bei jeder Bewertung des Projektzustands wird ein Badge angezeigt, das den aktuellen Zustand des Projekts wiedergibt.

   ![Bewertung des Projektzustands](assets/health-assessment.png)

   Wenn Sie eine Bewertung für ein Programm erstellen, werden mehrere Abzeichen aufgelistet, die den Zustand jedes Projekts im Programm anzeigen. Weitere Informationen zu den Badge-Kennzeichnungen finden Sie im Abschnitt [Liste der Projekt- und Programmstatus](#project-and-program-states-list) in diesem Artikel.

1. (Optional) Klicken Sie auf einen der Bewertungspunkte, um dessen Details zu erweitern.

1. (Optional) Klicken Sie im erweiterten Detailmodus auf den Projekt-Link, um die Projektdetails zu öffnen.

   ![Erweiterte Details](assets/expanded-details.png)

1. Klicken Sie nach der Überprüfung der Projektzustandsdetails auf das **Schließen**-Symbol ![Schließen-Symbol](assets/close-icon.png) in der oberen rechten Ecke des KI-Assistenten.

## Erstellen einer Projektdiagnose für mehrere Projekte

Sie können eine kombinierte Bewertung des Projektzustands für alle Projekte generieren, für die Sie derzeit über Anzeigeberechtigungen oder höher verfügen.

Ein Projekt wird nur dann in die kombinierte Bewertung des Projektzustands einbezogen, wenn es gestartet wurde. Sie können konfigurieren, welche Ereignis-Trigger ein Projekt in den Projekteinstellungen starten sollen. Weitere Informationen finden Sie im Abschnitt [Verwalten von Projektgesundheitskonfigurationen](#manage-project-health-configurations) in diesem Artikel.

1. Klicken Sie auf das Symbol **KI-Assistent** ![Symbol für KI-Assistent](assets/ai-assistant-icon.png) in der oberen rechten Ecke des Bildschirms. KI-Assistent wird geöffnet.

1. Geben Sie Folgendes in das Feld **Zu Workfront fragen** ein: *Wie sieht der Zustand meiner Projekte aus?*

   Eine vollständige Liste der aktuellen Eingabeaufforderungen finden Sie im folgenden Abschnitt in diesem Artikel: [Liste der Eingabeaufforderungen des KI-Assistenten](#ai-assistant-prompts-list).

1. Klicken Sie auf das Symbol **Senden** ![Symbol senden](assets/send-icon.png). Die Bewertung des Projektstatus wird generiert und im Bedienfeld angezeigt.

   ![Bewertung mehrerer Projekte](assets/multiple-projects-assessment.png)

   Beim Generieren einer Bewertung für mehrere Projekte gruppiert der KI-Assistent die Ergebnisse basierend auf der aktuellen Leistung der Projekte.

1. (Optional) Klicken Sie auf eines der Projektzustandsbedingungs-Badges, um die Projektliste zu erweitern, und wählen Sie dann einen Link für ein bestimmtes Projekt aus, um zur Detailseite dieses Projekts zu gehen.

1. Klicken Sie nach Überprüfung der Projektzustandsdetails auf das **Schließen**-Symbol ![Schließen-Symbol](assets/close-icon.png) in der oberen rechten Ecke des KI-Assistenten, um es zu schließen.

<!--

## Build a Project Health table report in a Canvas Dashboard

>[!IMPORTANT]
>
>The Canvas Dashboards feature is currently only available for users participating in the beta stage. For more information, see [Canvas Dashboards beta information](/help/quicksilver/product-announcements/betas/canvas-dashboards-beta/canvas-dashboards-beta-information.md). 

You can add a table report to a Canvas Dashboard in order to easily visualize your Project Health data in a table format.  

### Prerequisites 

You must create a dashboard before you can build a table report. 

For more, see [Create a Canvas Dashboard](/help/quicksilver/reports-and-dashboards/canvas-dashboards/create-dashboards/create-dashboards.md).

### Build a Project Health table report 

There are many configuration options available for building a Project Health table report. In this section, we'll walk you through the process of creating one that displays the following columns: 

* **Name**: Contains the project name. 
* **Project Health Analysis**: Contains a summary of the Project Health assessment. 
* **Project Health Created At**: Contains the date/time when the Project Health assessment was last generated. 
* **Project Health Label**: Contains the project's label (e.g. On Target, At Risk, or In Trouble).

{{step1-to-dashboards}}

1. In the left panel, click **Canvas Dashboards**. 
1. In the upper-right corner, click **New Dashboard**. 
1. In the **Create dashboard** box, enter the dashboard's **Name** and **Description**. 
1. Click **Create**. 
1. In the **Add report** box, select **Create report**. 
1. On the left side, select **Table**. 
1. In the upper-right corner, click **Create report**. 
1. (Optional) Follow the steps below to configure the **Details** ![Details icon](assets/details-icon.png) section: 
    1. Enter a report **Name**. 
    1. Enter a report **Description**. 
1. Follow the steps below to configure the **Build table** ![Build table icon](assets/drilldown-column.png) section: 
    1. In the left panel, click the **Table columns** icon. 
    1. Click **Add column**, then select **Project** > **Name**. 
    1. Click **Add column**, then select **Project** > **Project Health** > **Health Analysis**. 
    1. Click **Add column**, then select **Project** > **Project Health** > **Created At**. 
    1. Click **Add column**, then select **Project** > **Project Health** > **Health Label**. 

1. Follow the steps below to configure the **Filter** ![Filter icon](assets/filter-icon.png) section: 
    1. In the left panel, click the **Filter** icon. 
    1. Select **Edit filter**. 
    1. Click **Add condition** and then specify the field you want to filter by and the modifier that defines what kind of condition the field must meet. The column appears in the preview section on the right.
    1. (Optional) Click **Add filter group** to add another set of filtering criteria. The default operator between the sets is AND. Click the operator to change it to OR. 

1. Follow the steps below to configure the **Drilldown Group Settings** ![Group settings](assets/drilldown-group-icon.png) section: 
    1. In the left panel, click the **Group Settings** icon. 
    1. Click the **Add grouping** button and then select the field you want to create as a grouping. The grouping column appears in the preview section on the right. 

1. Click **Save** to create the report.

-->
