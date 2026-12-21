---
title: Adobe Workfront Planning Unified Request Forms erstellen
description: Einheitliche Anforderungen sind in Workfront Planning ein zentrales Anforderungsformular. Sie können damit Arbeitsaufträge erfassen, an den richtigen Ort weiterleiten und steuern, wer jede Anforderung sehen, freigeben und bearbeiten kann.
author: Alina
feature: Workfront Planning
role: User
recommendations: noDisplay, noCatalog
autotag-review: '2026-12-09T16:16:12.330Z'
TQID: 'https://experienceleague.adobe.com/NIO9f8e9U7PgCBZ-jItYK-mo4LtyJLM-voXD8tKyTDs'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: 9e23143e-3f4f-5cbb-821d-095a63bee200
    internal-label: Strategic Planning
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 4cf202e9fcb76213cce2c7d3bc1f2db38149ac92
workflow-type: tm+mt
source-wordcount: '977'
ht-degree: 5%
---

# Erstellen einheitlicher Adobe Workfront Planning-Anfrageformulare

<!--add to minitoc for parent folder-->
<!--add to TOC-->

<span class="preview">Die Informationen auf dieser Seite beziehen sich auf Funktionen, die noch nicht allgemein verfügbar sind. Sie ist nur in der Vorschau -Umgebung für alle Kunden verfügbar. Nach der Veröffentlichung in der Vorschau sind dieselben Funktionen auch monatlich in der Produktionsumgebung für Kunden verfügbar, die schnelle Versionen aktiviert haben. </span>

<span class="preview">Informationen zu Schnellversionen finden Sie unter [Aktivieren oder Deaktivieren von Schnellversionen für Ihre Organisation](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>

{{planning-important-intro}}

Erstellen Sie ein Anfrageformular, das Anfragen erfasst und basierend auf Ihren Routing-Einstellungen ein Projekt, eine Aufgabe oder ein Problem erstellt. Hintergrundinformationen finden Sie unter [Übersicht über einheitliche Adobe Workfront-Planungsanfragen](/help/quicksilver/planning/requests/planning-unified-requests/planning-unified-requests-overview.md).

## Zugriffsanforderungen

Sie benötigen eine der folgenden Möglichkeiten:

- Systemadministratorzugriff
- Eine Standardlizenz mit der Berechtigung zum Erstellen von Formularen (für Planung, Zugriff auf den Datensatztyp verwalten)

Benutzer von Light/Team und Free können keine Formulare erstellen.

## Voraussetzungen

- Entscheiden Sie, für welches Modul das Formular verwendet werden soll: Workflow oder Planung.
- Entscheiden Sie, was eine gesendete Anfrage erstellen soll: ein Projekt, eine Aufgabe oder ein Problem.
- Wenn das Formular eine Aufgabe oder ein Problem erstellt, identifizieren Sie das Zielprojekt.
- Wenn Sie beabsichtigen, das Formular öffentlich freizugeben, verwenden Sie keine berechneten Felder, Suchvorgänge, nativen Feldverweise, Verbindungsfelder oder privaten Felder. Siehe Freigeben des Formulars (#4-share-the-form).

## &#x200B;1. Formular erstellen

1. Beginnen Sie ein neues Anfrageformular.
2. Select: **Workflow** oder **Planung**.

   Hier wählen Sie das Modul, nicht den Objekttyp. Sie wählen den Objekttyp in den Routing-Einstellungen.
3. Benennen Sie das Formular.

## &#x200B;2. Hinzufügen und Konfigurieren von Feldern

1. Fügen Sie im Formular-Builder Felder zum Formular hinzu. Um ein neues Feld zu erstellen, verwenden Sie die Option Felderstellung im Builder. Neue Felder werden auch der Feldbibliothek im benutzerdefinierten Formular-Builder hinzugefügt.
2. Öffnen Sie die Einstellungen jedes Felds, um es zu konfigurieren, z. B. Beschriftungen und den erforderlichen Status.
3. Vermeiden Sie diese nicht unterstützten Feldtypen: Planning-Verbindung, Rollup, Single Line Rollup und Dokumente.

### Logik hinzufügen (optional)

Verwenden Sie den Logik-Builder, um Bedingungen hinzuzufügen, ohne Ausdrücke zu schreiben.

| Logiktyp | Einrichtung |
| --- | --- |
| Validierung | Bedingungen definieren und Fehlermeldung eingeben, wenn sie nicht erfüllt sind |
| Bearbeitbarkeit | Wählen Sie **Bearbeitbar** oder **Schreibgeschützt**, wenn die Bedingungen erfüllt sind |
| Standardwert | Select aus den Standardwertoptionen für den Feldtyp |
| Formatierung | Wählen Sie einen Farbstatus (negativ, positiv, informativ, Hinweis) und Textstile (fett, kursiv, unterstreichen) |
| Anzeigen/Überspringen | Bedingungen definieren, unter denen das Feld angezeigt oder übersprungen wird |

Logik wird in Auswahl-, Datums- und Typeahead-Feldern unterstützt.

## &#x200B;3. Festlegen der Objekterstellung und des Routing

1. Navigieren Sie zu **Einstellungen → Objekterstellung und Routing**.
2. Wählen Sie im Dropdown-Menü **Aktion** eine der folgenden Optionen aus. Die folgenden Einstellungen hängen von Ihrer Wahl ab.

### Einzelnes Projekt erstellen

| Einstellung | Anmerkungen |
| --- | --- |
| Projektvorlage | Zum Erstellen des Projekts verwendete Vorlage |
| Benutzerdefinierte Formulare | Anzuhängende benutzerdefinierte Formulare |
| Projektbesitzer bzw. -besitzerin | Inhaber des neuen Projekts |
| Modulauswahl | Select Workflow oder Planung |

- Wenn Sie in der Modulauswahl **Workflow** auswählen, können Sie optional ein **Portfolio**- und **Programm** festlegen.
- Wenn Sie **Planung** auswählen, müssen Sie die Felder **Workspace**, **Datensatztyp**, **Datensatz** und **Projektverbindung** festlegen.

### Einzelne Aufgabe erstellen

| Einstellung | Anmerkungen |
| --- | --- |
| Zielprojekt | Erforderlich |
| Zugewiesene Person | |
| Benutzerdefinierte Formulare | |
| Priorität | |
| Übergeordnete Aufgabe | |

### Einzelnes Problem erstellen

| Einstellung | Anmerkungen |
| --- | --- |
| Zielprojekt | Erforderlich |
| Anfragetyp | |
| Zugewiesene Person | |
| Benutzerdefinierte Formulare | |
| Priorität | |

> **Hinweis:** Beim Wechseln zwischen „Einzelne Aufgabe erstellen“ und „Einzelnes Problem erstellen“ werden absichtlich kompatible gemeinsame Felder (übergeordnetes Projekt, Beauftragter, Priorität) beibehalten und nur Felder gelöscht, die für den Zielobjekttyp ungültig sind. <!--from Clint G in slack: https://workfront.slack.com/archives/C0CSDVBLXV3/p1797287893591089-->

<!--
Old, not accurate: 
Changing the **Action** clears any fields you already configured and shows only the fields for the new selection. Choose the action before you fill in the other settings.
-->

## &#x200B;4. Formular freigeben

Entscheiden Sie, wer das Formular senden darf.

- **Interne Freigabe:** Freigabe für bestimmte Benutzer, Teams, Rollen, Gruppen oder Unternehmen. Dies ist immer verfügbar.
- **Öffentlicher Link (Workflow-Formulare):** Aktivieren Sie im Dialogfeld „Freigeben“ die Option „Öffentlich“ („Jeder mit dem Link„) und speichern Sie dann. Wenn die Option Öffentlich nicht angezeigt wird, ist sie für Ihre Umgebung nicht aktiviert.

### Fehlerbehebung für eine Meldung „Kann nicht freigegeben werden“ oder „Kann nicht gespeichert werden“

Workfront blockiert eine öffentliche Freigabe oder speichert, wenn das Formular Felder enthält, die externe Benutzer nicht verwenden können. Die Meldung listet die Feldnamen auf.

- **Freigabe:** „Sie können das Formular nicht öffentlich freigeben, da es die folgenden Felder enthält, die für externe Benutzer nicht verfügbar sind: {fields}. Bitte diese Felder entfernen und erneut versuchen.“
- **Speichern eines bereits öffentlichen Formulars:** „Sie können das Formular nicht speichern oder veröffentlichen, da es öffentlich freigegeben wurde und die folgenden Felder enthält, die für externe Benutzer nicht verfügbar sind: {fields}. Bitte diese Felder entfernen und erneut versuchen.“

Um dies zu beheben, entfernen Sie die aufgelisteten Felder und geben oder speichern Sie sie dann erneut. Felder in einem Abschnitt, der nur von Administratoren bzw. Administratorinnen verwendet werden kann, zählen als eingeschränkt, auch wenn die Felder selbst nicht als privat gekennzeichnet sind.

## &#x200B;5. Festlegen von Anfrageberechtigungen

1. Wählen Sie die Standardberechtigung aus, die Absender für ihre Anfragen erhalten:
   - **Anzeigen:** kann anzeigen und kommentieren
   - **Mitwirken:** kann anzeigen, bearbeiten und kommentieren
   - **Verwalten:** alles, was Contribute zulässt, plus Löschen
2. Fügen Sie optional genehmigende Personen hinzu. Jede über das Formular eingereichte Anfrage wird zur Genehmigung an sie weitergeleitet.

## &#x200B;6. Formular veröffentlichen

1. Überprüfen Sie die Einstellungen für Felder, Logik, Routing und Freigabe.
2. Veröffentlichen Sie das Formular.

Die Veröffentlichung ist erforderlich, bevor Sie das Formular zur Übermittlung freigeben können.

## &#x200B;7. Formular überprüfen

1. Öffnen Sie das Formular als Absender und senden Sie eine Testanfrage.
2. Bestätigen Sie, dass das richtige Projekt, die richtige Aufgabe oder das richtige Problem erstellt wurde.
3. Bestätigen Sie in der Liste der gesendeten Anfragen, dass die Anfrage mit dem erwarteten Status angezeigt wird.

## Fehlerbehebung

| Problem | Wahrscheinliche Ursache und Problembehebung |
| --- | --- |
| Option zur öffentlichen Freigabe fehlt | Öffentliche Freigabe ist für Ihre Umgebung nicht aktiviert |
| Formular kann nicht gespeichert werden | Das Formular ist öffentlich freigegeben und enthält ein Feld, das externe Benutzer nicht verwenden können. Entfernen der aufgelisteten Felder |
| Routing-Felder verschwanden | Sie haben die **Aktion** geändert. Felder für die neue Auswahl neu konfigurieren |
| Ein Feldtyp ist nicht verfügbar | Planning-Verbindung, Datenaggregation, Einzelzeilenaggregation und Dokumente werden nicht unterstützt |
| Absender können das Formular nicht finden | Benutzer von Light/Team und Free können nur Formulare finden, die mit ihnen geteilt wurden. Externe Benutzer können nur über einen öffentlichen Link übermitteln |


