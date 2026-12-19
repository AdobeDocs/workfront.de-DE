---
title: Übersicht über Auditprotokolle
user-type: administrator
product-area: system-administration;user-management
navigation-topic: create-and-manage-users
description: Als Adobe Workfront-Administrator können Sie vom Benutzer in den letzten 90 Tagen im System ausgelöste Änderungen mithilfe von Auditprotokollen verfolgen.
author: Alina
feature: System Setup and Administration
role: Admin
exl-id: 6adb4146-42fd-4eda-b46f-c61d7ff71df6
TQID: 'https://experienceleague.adobe.com/b8KE8bhRtjvjNMP7PITNODthh1ihA-RufLVZZFo427A'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: d5896d07-2812-5418-8b18-8957a0d7f0fb
    internal-label: System Setup and Administration
subfeature_v2:
  - id: d87de1f9-8e24-4c4d-aa4c-a403075091a1
    internal-label: Custom forms
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 4957f3f7f5c299a052244809ed80d805a24c2a99
workflow-type: tm+mt
source-wordcount: '1661'
ht-degree: 4%
---
# Überblick über Auditprotokolle

<!--Audited: 08/2025-->

Als Adobe Workfront-Admin können Sie anhand der unten beschriebenen Auditprotokolle benutzerseitig ausgelöste Änderungen verfolgen, die in den letzten 90 Tagen im System ausgelöst wurden.

Anweisungen zum Anzeigen und Filtern dessen, was Sie in diesen Audit-Protokollen sehen möchten, finden Sie unter [Anzeigen und Exportieren von Audit-Protokollen](../../../administration-and-setup/add-users/create-and-manage-users/view-and-export-audit-logs.md).

## Informationen, die Sie in einem Auditprotokoll finden

Die folgenden Felder werden in jedem Auditprotokolleintrag aufgezeichnet:

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Datum und Uhrzeit</td> 
   <td>Wann die Aktion stattgefunden hat.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Protokolltyp</td> 
   <td>Typ des Auditprotokolls, z. B. Zugriffsebene oder benutzerdefiniertes Formular.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Benutzername</td> 
   <td> <p>Name des Benutzers, der die Aktion ausgeführt hat.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Aktion</td> 
   <td> Vom Benutzer durchgeführte Aktionen, z. B. Ändern, Erstellen und Löschen. </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Objekt</td> 
   <td> Name des durch die Aktion betroffenen Objekts. </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Details</td> 
   <td>Weitere Details zur Aktion. Bewegen Sie den Mauszeiger über den Text, um die vollständige Nachricht zu lesen.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">IP-Adresse</td> 
   <td> <p>IP-Adresse des Benutzers, der die Aktion zum Zeitpunkt der Aktion ausgeführt hat.</p> <p>Die IP-Adresse ist für einige Systemaktionen nicht verfügbar.</p> </td> 
  </tr> 
 </tbody> 
</table>

## Prüfprotokolltypen und die Aktionen, durch die sie Trigger werden

* [Alle Protokolltypen](#all-log-types)
* [Zugriffsebene](#access-level)
* [Unternehmensprofile](#business-profiles)
* [Geschäftsregeln](#business-rules)
* [Unternehmen](#company)
* [Bedingung](#condition)
* [Benutzerdefiniertes Feld](#custom-field)
* [Benutzerdefiniertes Formular](#custom-forms)
* [Benutzerdefinierter Abschnitt](#custom-section)
* [Wechselkurs](#exchange-rate)
* [Gruppe](#group)
* [Aufgabengebiet](#job-role)
* [Portfolio-Konversion](#portfolio-conversion)
* [Primärer Ordner](#primary-folder)
* [Priorität](#priority)
* [Projektvoreinstellung](#project-preference)
* [Schweregrad](#severity)
* [Status](#status)
* [Sandbox-Aktualisierung](#sandbox-refresh)
* Voreinstellungen für [Aufgaben und Probleme](#tasks-issues-preferences)
* [Benutzer](#user)
  <!--* [Login Attempt](#login-attempt)-->

### Alle Protokolltypen

Die Auditprotokolle zeichnen Folgendes auf:

* Erfolgreiche Anmeldung
* Explizite Abmeldung
* Ein von Workfront verarbeitetes Ereignis mit fehlgeschlagener Anmeldung, einschließlich der Ereignisse, die nach dem Onboarding von Adobe Admin Console von seinem Authentifizierungsdienst empfangen wurden.

Die Abdeckung hängt vom Authentifizierungsfluss ab. Diese Protokolle sind keine vollständigen Aufzeichnungen über fehlgeschlagene Authentifizierungsversuche von Adobe IMS oder externen Identitätsanbietern, und nicht jeder Sitzungsablauf oder -abbruch wird notwendigerweise aufgezeichnet.

Einträge unterscheiden nicht zwischen Browser- und Mobilgeräteaktivität und stellen nicht unbedingt eine neue interaktive Anmeldung dar.

Wenn ein Workfront-Administrator Anmelden als verwendet, wird für den resultierenden Anmelde-Überwachungseintrag System im Feld Benutzername anstelle des Namens eines einzelnen Benutzers angezeigt. Die Systemzuordnung wird auch für andere Systemkontextereignisse verwendet und identifiziert für sich genommen keine „Anmelden als“-Aktion.

### Zugriffsebene {#access-level}

Das System generiert einen Zugriffsebenen-Protokolleintrag, wenn ein Benutzer eine der folgenden Aktionen ausführt:

* Erstellt eine Zugriffsebene
* Löscht eine Zugriffsebene
* Ändert eine Zugriffsebene:

  * Ändert den Lizenztyp
  * Ändert Berechtigungen für Projekte, Aufgaben, Probleme, Portfolios, Programme, Berichte, Dokumente, Benutzer oder Vorlagen

    >[!NOTE]
    >
    >Das System zeichnet keine Berechtigungsänderungen an Finanzdaten oder innerhalb der folgenden Zugriffstypen auf: Anzeigen und Bearbeiten.
    >
    >Wenn beispielsweise ein(e) Benutzende(r) den Zugriffstyp Planer von Ansicht in Bearbeiten ändert, zeigt das System keine Informationen an, die im Dropdown-Menü Einstellungen optimieren enthalten sind.

### Unternehmensprofile

Das System generiert einen Eintrag im Administratorprotokoll eines Geschäftsprofils, wenn ein Benutzer eine der folgenden Aktionen ausführt:

* Erstellt ein Geschäftsprofil
* Bearbeitet ein Geschäftsprofil:
* Löscht ein Geschäftsprofil

### Geschäftsregeln

Geschäftsregeln sind nur für Kunden verfügbar, die ein Ultimate Workfront-Paket erworben haben. Weitere Informationen finden Sie unter [Erstellen und Bearbeiten von Geschäftsregeln](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/business-rules.md).

Das System generiert einen Eintrag im Auditprotokoll für Geschäftsregeln, wenn ein Benutzer eine der folgenden Aktionen ausführt:

* Erstellt eine Geschäftsregel
* Bearbeitet eine Geschäftsregel:

  * Benennt sie um
  * Fügt Ausdrücke hinzu oder entfernt sie
  * Ändert einen Trigger

* Löscht eine Geschäftsregel

### Firma {#company}

Das System generiert einen Eintrag im Administratorprotokoll eines Unternehmens, wenn ein Benutzer eine der folgenden Aktionen ausführt:

* Erstellt eine Firma
* Ändert eine Firma:

  * Benennt sie um
  * Fügt Mitglieder hinzu oder entfernt sie
  * Fügt den Wert im Gruppenfeld hinzu, bearbeitet oder löscht ihn.
  * Fügt einen Firmen-Abrechnungssatz für ein Aufgabengebiet hinzu oder bearbeitet ihn.
  * Entfernt einen Abrechnungssatz des Unternehmens für ein Aufgabengebiet
  * Legt sie als primäre Firma für die Organisation fest
  * Hängt ein benutzerdefiniertes Formular an oder entfernt es

* Löscht eine Firma

Weitere Informationen zu Status finden Sie unter [Status - Übersicht](../../../administration-and-setup/customize-workfront/creating-custom-status-and-priority-labels/statuses-overview.md).

### Bedingung {#condition}

Das System generiert einen Eintrag im Protokoll „Conditioncodeverwaltung“, wenn ein Benutzer eine der folgenden Aktionen ausführt:

* Erstellt eine Bedingung
* Ändert eine Bedingung:

  * Ändert den Namen
  * Ändert die Farbe
  * Legt sie als Standard fest
  * Ändert oder entfernt die Beschreibung der Bedingung
  * Blendet die Bedingung aus oder ein

* Löscht eine Bedingung

Weitere Informationen zum Konfigurieren von Aufgabengebieten finden Sie unter [Erstellen oder Bearbeiten einer benutzerdefinierten Bedingung](../../../administration-and-setup/customize-workfront/create-manage-custom-conditions/create-edit-custom-conditions.md).

### Benutzerdefiniertes Feld {#custom-field}

Das System generiert einen Audit-Protokolleintrag für ein benutzerdefiniertes Feld, wenn ein Benutzer eine der folgenden Aktionen ausführt:

* Erstellt ein benutzerdefiniertes Feld
* Ändert ein benutzerdefiniertes Feld:

  * Ändert den API-Namen, die Bezeichnung, die Anweisungen oder das Format
  * Ändert den Anzeigetyp

    Dies ist nur verfügbar, wenn es sich bei dem Feld um einen der folgenden Typen handelt: Einzelzeile, Absatz, Dropdown, Kontrollkästchen, Optionsfeld

  * Ändert die Feldgröße

    Dies ist nur verfügbar, wenn es sich bei dem Feld um einen der folgenden Typen handelt: Einzelzeile, Absatz, Rich-Text

  * Fügt Auswahlfelder hinzu, entfernt sie oder blendet sie aus
  * Bearbeitet eine Feldauswahl für Beschriftung oder Wert
  * Konfiguriert die Feldauswahl, die standardmäßig ausgewählt oder nicht ausgewählt werden soll
  * Konfiguriert ein Dropdown-Feld, um mehrere Auswahlmöglichkeiten oder eine einzelne Auswahl zuzulassen.
  * Konfiguriert ein Datumsfeld, in dem die Tageszeit angezeigt oder nicht angezeigt wird
  * Bearbeitet den Hyperlink oder ändert den Wert in einem beschreibenden Textfeld

* Löscht ein benutzerdefiniertes Feld
* Gibt ein benutzerdefiniertes Feld frei

### Benutzerdefiniertes Formular {#custom-form}

Das System generiert einen benutzerdefinierten Forms-Administratorprotokolleintrag, wenn ein Benutzer eine der folgenden Aktionen ausführt:

* Erstellt ein benutzerdefiniertes Formular
* Ändert ein benutzerdefiniertes Formular:

  * Ändert den Namen oder die Beschreibung
  * Aktiviert oder deaktiviert ist aktiv
  * Fügt ein Feld oder einen Abschnitt hinzu oder entfernt es.
  * Für einen benutzerdefinierten Abschnitt ändert eine Einstellung unter „Zusätzliche Einstellungen“
  * Ändert ein Feld in „erforderlich“ oder „nicht erforderlich“
  * Ändert eine Berechnung in einem benutzerdefinierten Feld
  * Blendet die Formel aus oder ein, die einem berechneten Feld im Hover-Text der Anweisungen zugeordnet ist
  * Aktiviert oder deaktiviert vorherige Berechnungen aktualisieren
  * Fügt Feldlogik hinzu oder ändert sie

    <!--   
     <li data-mc-conditions="QuicksilverOrClassic.Draft mode"><p>Adds or changes a filter for a typeahead field</p></li>   
     -->

* Löscht ein benutzerdefiniertes Formular
* Freigeben eines benutzerdefinierten Formulars

### Benutzerdefinierter Abschnitt {#custom-section}

Das System generiert einen Eintrag im Administratorprotokoll für einen benutzerdefinierten Abschnitt, wenn ein Benutzer eine der folgenden Aktionen in einem benutzerdefinierten Formular ausführt:

* Erstellt einen benutzerdefinierten Abschnitt
* Ändert den Namen oder die Beschreibung eines benutzerdefinierten Abschnitts
* Löscht einen benutzerdefinierten Abschnitt

Informationen zu benutzerdefinierten Abschnitten in benutzerdefinierten Formularen finden Sie unter [Erstellen eines benutzerdefinierten Formulars](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/design-a-form.md).

### Wechselkurs {#exchange-rate}

Das System generiert einen Wechselkurs-Auditprotokolleintrag, wenn ein Benutzer eine der folgenden Aktionen ausführt:

* Erstellt einen Wechselkurs
* Wechselkursänderungen:

  * Fügt eine Währung hinzu
  * Ändert den Kurs der Währung
  * Legt die Währung als Basiswährung (Standard) für alle Projekte und Berichte im System fest

* Löscht einen Wechselkurs

Weitere Informationen zum Konfigurieren von Wechselkursen finden Sie unter [Wechselkurse einrichten](../../../administration-and-setup/manage-workfront/exchange-rates/set-up-exchange-rates.md).

### Gruppe {#group}

Das System generiert einen Eintrag im Administratorprotokoll für eine Gruppe, wenn ein Benutzer eine der folgenden Aktionen ausführt:

* Erstellt eine Gruppe
* Löscht eine Gruppe
* Ändert eine Gruppe:

  * Fügt Benutzer hinzu oder entfernt sie
  * Fügt Untergruppen hinzu oder entfernt sie

### Aufgabengebiete {#job-role}

Das System generiert einen Eintrag im Administratorprotokoll für Aufgabengebiete, wenn ein Benutzer eine der folgenden Aktionen ausführt:

* Erstellt ein Aufgabengebiet
* Ändert ein Aufgabengebiet:

  * Ändert den Namen
  * Fügt die Beschreibung hinzu, ändert sie oder entfernt sie
  * Fügt die Kosten pro Stunde (Kosten/Stunde) hinzu, ändert sie oder entfernt sie.
  * Fügt den Abrechnungssatz (Rechnung/Std.) hinzu, ändert ihn oder entfernt ihn.

* Löscht ein Aufgabengebiet

Weitere Informationen zum Konfigurieren von Aufgabengebieten finden Sie unter [Erstellen und Verwalten von Aufgabengebieten](../../../administration-and-setup/set-up-workfront/organizational-setup/create-manage-job-roles.md).

### Portfolio-Konvertierung

Zeichnet auf, wenn ein Portfolio für die Verwendung von Unternehmensspeicher konvertiert wird.

Weitere Informationen finden Sie unter [Übersicht über den Adobe-Cloud-Speicher](/help/quicksilver/review-and-approve-work/esm-overview.md).

### Primärer Ordner

Datensatzerstellung, -umbenennung, -verschiebung, -löschung und -freigabe für den mit einer Aufgabe verbundenen Hauptdokumentordner, ein Problemprojekt, in dem Adobe Cloud-Speicherdokumente gespeichert sind.


<!--

### Login Attempt {#login-attempt}

this filter was removed, no longer visible in the UI; however this information is still visible if you choose "All Log Types", so I moved what Garnik Nersisyan told me to update here to that section instead - see slack - https://workfront.slack.com/archives/CK10D8X53/p1795437469739109?thread_ts=1795162441.606009&cid=CK10D8X53
-->

<!--
Old note for this section:
Delete me October 2026
-->

<!--
Old text, Garnik asked me to replace it with the below text instead:

The system generates a Login Attempt audit log entry when a user does one of the following actions:

* Logs in, logs out, or fails a login attempt in Workfront (in a browser and in the mobile app)
* Logs in, logs out, or fails a login attempt in any Workfront integration (such as Workfront for Slack)
* Logs in or logs out of the Workfront API

Login Attempt Logs do not record when a Workfront administrator uses the Log In As feature.
-->

<!--

I got a slack from Miyuki Hazeyama and Garnik Nersisyan on Dec 2 that said this is still working, so I made the note available again (above) and I hid this note because they said this is inaccurate: 

>[!NOTE]
>
>Because all organizations have been onboarded to the Adobe Admin Console, this feature is no longer available.See your network or IT administrator if you need more information.
-->

<!-- 
this info is valid, per Garnik, but needs to be under All Log Types; I moved it there: 

The audit logs record the following: 

* A successful login
* An explicit logout
* A failed-login event processed by Workfront, including events received from its authentication service after Adobe Admin Console onboarding.

Coverage depends on the authentication flow. These logs are not a complete record of failed Adobe IMS or external identity-provider authentication attempts, and not every session expiration or termination is necessarily recorded. 

Entries do not distinguish browser from mobile activity and do not necessarily represent a fresh interactive login.

When a Workfront administrator uses Log In As, the resulting login audit entry displays System in the User Name field rather than an individual user's name. System attribution is also used for other system-context events and does not, by itself, identify a Log In As action.
-->


### Priorität {#priority}

Das System generiert einen Eintrag im Auditprotokoll „Priorität“, wenn ein Benutzer eine der folgenden Aktionen ausführt:

* Erstellt eine Priorität
* Ändert eine Priorität:

  * Ändert den Namen
  * Ändert die Farbe
  * Legt sie als Standard fest
  * Fügt die Beschreibung der Priorität hinzu, ändert sie oder entfernt sie
  * Blendet die Priorität aus oder ein

* Löscht eine Priorität

Weitere Informationen zum Konfigurieren von Prioritäten finden Sie unter [Prioritäten erstellen und anpassen](../../../administration-and-setup/customize-workfront/creating-custom-status-and-priority-labels/create-customize-priorities.md).

### Projektpräferenz {#project-preference}

Das System generiert einen Projektvoreinstellungs-Auditprotokolleintrag, wenn ein Benutzer eine der folgenden Aktionen ausführt:

* Erstellt ein benutzerdefiniertes Quartal
* Ändert eine Projektvoreinstellung:

  * Sperrt oder entsperrt sie
  * Ändert eine der Einstellungen
  * Aktiviert, deaktiviert oder bearbeitet es
  * Bearbeitet eine Zeitleistenberechnung

* Löscht ein benutzerdefiniertes Quartal

Weitere Informationen zu Projektvoreinstellungen finden Sie unter [Systemweite Projektvoreinstellungen konfigurieren](../../../administration-and-setup/set-up-workfront/configure-system-defaults/set-project-preferences.md).

### Schweregrad {#severity}

Das System generiert einen Protokolleintrag für den Schweregrad , wenn ein Benutzer eine der folgenden Aktionen ausführt:

* Erstellt einen Problemschweregrad
* Ändert einen Problemschweregrad:

  * Ändert den Namen
  * Ändert die Farbe
  * Legt sie als Standard fest
  * Ändert oder entfernt die Beschreibung des Schweregrads.
  * Blendet den Schweregrad aus oder ein

* Löscht einen Problemschweregrad

Weitere Informationen zum Konfigurieren von Aufgabengebieten finden Sie unter [Problemschweregrade erstellen oder anpassen](../../../administration-and-setup/customize-workfront/creating-custom-status-and-priority-labels/create-customize-issue-severities.md).

### Sandbox-Aktualisierung

Zeichnet die Planung und den Abbruch einer Sandbox-Aktualisierung auf. Der Abschluss der Aktualisierung wird nicht aufgezeichnet.

### Status {#status}

Das System generiert einen Status-Audit-Protokolleintrag, wenn ein Benutzer eine der folgenden Aktionen ausführt:

* Erstellt einen Status auf System- oder Gruppenebene
* Ändert einen Status auf System- oder Gruppenebene:

  * Benennt sie um
  * Legt den Status als Standard fest
  * Sperrt oder entsperrt sie
  * Blendet es aus oder ein
  * Ändert die Farbe oder Beschreibung

* Löscht einen Status auf System- oder Gruppenebene

Weitere Informationen zu Status finden Sie unter [Status - Übersicht](../../../administration-and-setup/customize-workfront/creating-custom-status-and-priority-labels/statuses-overview.md).

### Voreinstellungen für Aufgaben und Probleme {#tasks-issues-preferences}

Das System generiert einen Auditprotokolleintrag mit Einstellungen für Aufgaben und Probleme , wenn ein(e) Benutzende(r) eine Voreinstellung für Aufgaben und Probleme auf eine der folgenden Arten ändert:

* Sperrt oder entsperrt eine Voreinstellung
* Ändert die Einstellung für eine Voreinstellung
* Ändern der Zugriffseinstellung für Aufgaben, Probleme oder Anfragen

Weitere Informationen zu den Voreinstellungen für Aufgaben und Probleme finden Sie unter [Systemweite Voreinstellungen für Aufgaben und Probleme konfigurieren](../../../administration-and-setup/set-up-workfront/configure-system-defaults/set-task-issue-preferences.md).

### Benutzerin oder Benutzer {#user}

Das System generiert einen Benutzerüberwachungsprotokolleintrag, wenn ein Benutzer eine der folgenden Aktionen ausführt:

* Erstellt einen Benutzer

  <!--
  DRAFTED IN FLARE:
  Gevorg checking with Jonah on whether this note should be here:
  
  -->

  >[!NOTE]
  >
  >Da alle Unternehmen in die Adobe Admin Console integriert wurden, ist diese Funktion nicht mehr verfügbar.Wenden Sie sich an Ihren Netzwerk- oder IT-Administrator, wenn Sie weitere Informationen benötigen.

* Löscht einen Benutzer
* Ändert Zugriffsebene, Unternehmen, Team oder Gruppe eines Benutzers
* Aktiviert einen Benutzer
* Deaktiviert einen Benutzer
