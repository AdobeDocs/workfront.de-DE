---
title: Übersicht über einheitliche Adobe Workfront-Planungsanfragen
description: Einheitliche Anforderungen sind in Workfront ein zentrales Anforderungsformular. Sie können damit Arbeitsaufträge erfassen, an den richtigen Ort weiterleiten und steuern, wer jede Anforderung sehen, freigeben und bearbeiten kann.
author: Alina
feature: Workfront Planning
role: User
recommendations: noDisplay, noCatalog
feature_v2:
  - id: 9e23143e-3f4f-5cbb-821d-095a63bee200
    internal-label: Strategic Planning
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: ea962a3458b52b2bd7f18f5922930b4929dd9440
workflow-type: tm+mt
source-wordcount: '987'
ht-degree: 2%
---

# Übersicht über einheitliche Adobe Workfront-Planungsanfragen

<!--add to minitoc for parent folder-->
<!--add to TOC-->

<span class="preview">Die Informationen auf dieser Seite beziehen sich auf Funktionen, die noch nicht allgemein verfügbar sind. Sie ist nur in der Vorschau -Umgebung für alle Kunden verfügbar. Nach der Veröffentlichung in der Vorschau sind dieselben Funktionen auch monatlich in der Produktionsumgebung für Kunden verfügbar, die schnelle Versionen aktiviert haben. </span>

<span class="preview">Informationen zu Schnellversionen finden Sie unter [Aktivieren oder Deaktivieren von Schnellversionen für Ihre Organisation](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>

{{planning-important-intro}}

Die einheitliche Aufnahme ist ein einzelnes Anfrageformular-Erlebnis in Workfront. Sie können damit Arbeitsaufträge erfassen, an den richtigen Ort weiterleiten und steuern, wer jede Anforderung sehen, freigeben und bearbeiten kann.

## Was eine einheitliche Aufnahme bewirkt

- **Ein Formular kann verschiedene Arbeitsobjekte erstellen.** Mit einem einzelnen Anfrageformular kann je nach konfiguriertem Routing ein Projekt, eine Aufgabe oder ein Problem erstellt werden. Sie benötigen nicht mehr für jeden Objekttyp ein separates Formular.
- **Forms funktioniert modulübergreifend.** Wenn Sie ein Formular erstellen, wählen Sie das Modul, den Workflow oder die Planung aus. Workflow-Formulare erstellen Workfront-Arbeitsobjekte. Planungsformulare erstellen Datensätze unter einem Datensatztyp.
- Der Zugriff auf **wird pro Formular und Anfrage gesteuert.** Sie entscheiden, wer ein Formular verwalten kann, wer es senden kann und wer jede gesendete Anfrage anzeigen, zu ihr beitragen oder verwalten kann.

## Wichtigste Funktionen

### Felder und Feldeinstellungen

Administratoren können neue Felder direkt im Formular-Builder erstellen. Neue Felder werden auch in der Feldbibliothek im benutzerdefinierten Formular-Builder angezeigt.

Mit Ausnahme der folgenden werden alle Feldtypen unterstützt:

- Planungsverbindung
- Datenaggregation
- Einzeilige Datenaggregation
- Dokumente

Administratoren können die Feldeinstellungen verwenden, die im benutzerdefinierten Formular-Builder für jeden unterstützten Feldtyp verfügbar sind. Einige Einstellungen sind möglicherweise für einige Feldtypen nicht verfügbar.

### Logic Builder

Administratoren können die erweiterte Formularlogik in einem benutzeroberflächenbasierten Builder erstellen, ohne dass eine Syntax für berechnete Ausdrücke erforderlich ist. Der Builder unterstützt die folgenden Logiktypen:

| Logiktyp | Funktion |
| --- | --- |
| Validierung | Prüft Werte und zeigt eine benutzerdefinierte Fehlermeldung an, wenn die Bedingungen nicht erfüllt sind |
| Bearbeitbarkeit | Legt fest, ob ein Feld bearbeitet oder schreibgeschützt werden kann |
| Standardwert | Empfiehlt für das Feld und den Feldtyp gültige Standardwerte |
| Formatierung | Wendet einen Farbstatus (negativ, positiv, informativ, Hinweis) und Textstile (fett, kursiv, unterstreichen) an |
| Anzeigen/Überspringen | Zeigt Felder basierend auf Bedingungen an oder überspringt diese |

Der Logikgenerator unterstützt Auswahl-, Datums- und automatische Vervollständigungsfelder. Vorhandene Formularlogik wird in das neue Logikmodell migriert.

### Objekterstellung und Routing

In **Einstellungen → Objekterstellung und Routing** wählt der Administrator aus, was durch eine gesendete Anfrage erzeugt wird: ein einzelnes Projekt, eine einzelne Aufgabe oder ein einzelnes Problem. Die angezeigten Einstellungen hängen von dieser Auswahl ab. Die vollständigen Schritte finden Sie unter Erstellen eines einheitlichen Anfrageformulars (unified-take-create-request-form.md) .

### Freigabe und Berechtigungen

**Zugriffsebenen anfordern**

| Ebene | Was die Person tun kann |
| --- | --- |
| Ansicht | Anfrage anzeigen und Kommentare dazu eingeben |
| Mitwirken | Anzeigen, Bearbeiten und Kommentieren |
| Verwalten | Alles, was Contribute zulässt, plus Löschen der Anfrage |

- Administratoren können die Standardberechtigung festlegen, die Absender erhalten, wenn sie eine Anfrage erstellen. Anfragenden wird standardmäßig Zugriff auf ihre eigenen Anfragen oder auf die Ebene gewährt, auf der der Administrator konfiguriert hat.
- Administratoren können alle Anfragen anzeigen und haben Verwaltungszugriff auf alle.
- Einsender und Benutzer mit genügend Zugriff können eine Anfrage für bestimmte Benutzer, Teams, Rollen, Gruppen und Unternehmen freigeben. Benutzende können eine Anfrage nur auf oder unter ihrer eigenen Zugriffsebene teilen:
  - Benutzer von anzeigen können mit Ansichtszugriff freigeben.
  - Beitragsbenutzer können mit Ansicht oder Beitragen freigeben.
  - Verwalten von Benutzern kann für Ansicht, Beitragen oder Verwalten freigegeben werden.
- Benutzende mit der Zugriffsberechtigung Verwalten für einen Planungs-Datensatztyp erben die Zugriffsberechtigung Verwalten für das Aufnahmeformular und für Anfragen, die über dieses gesendet werden.

**Wer kann Formulare erstellen und senden**

- Standardbenutzer, die einen Datensatztyp verwalten können, können dafür Formulare erstellen. Ersteller erhalten automatisch Verwaltungszugriff auf die von ihnen erstellten Formulare.
- Leicht-/Team-Benutzer und Benutzer von „Freies Formular“ (Mitwirkende) können keine Formulare erstellen oder verwalten. Sie können Formulare suchen und senden, die für sie freigegeben wurden.
- Externe Benutzer (Personen ohne Workfront-Konto) können nur über einen öffentlichen Link übermitteln. Sie können nicht nach Formularen suchen.

**Öffentliche Freigabe für Workflow-Formulare**

Ein Workflow-Formular kann mit einem öffentlichen Link des Typs „Jeder mit dem Link“ geteilt werden, sodass Benutzer außerhalb von Workfront es senden können. Da die öffentlichen Absender anonym sind, muss jedes Feld im Formular von einer externen Person ausgefüllt werden können. Workfront blockiert die öffentliche Freigabe bzw. das Speichern, wenn das Formular einen der folgenden Punkte enthält:

- Berechnete Felder
- Interne Suchen
- Externe Suche
- Native Feldverweise
- Felder für Verbindung oder Planungsreferenz (Verweise vom Typ Datensatz sind zulässig)
- Private (nur Admin) Felder, einschließlich aller Felder in einem Abschnitt, der nur Admins vorbehalten ist

Wenn ein Formular blockiert wird, listet Workfront die zu entfernenden Felder auf. Interne Freigabe ist immer verfügbar. Bei der Planung von Eingabeformularen werden die vorhandenen Regeln zur öffentlichen Freigabe beibehalten.

Die öffentliche Freigabe für Workflow-Formulare ist nur verfügbar, wenn sie für Ihre Umgebung aktiviert ist.

### Genehmigungen und Kommentare

Ein Formular kann genehmigende Personen enthalten. Jede über diese gesendete Anfrage wird zur Überprüfung an diese genehmigenden Personen weitergeleitet. Nur die ausgewählten genehmigenden Personen können eine Anfrage genehmigen. Höhere Berechtigungen, einschließlich Administratorzugriff, verleihen keine Genehmigungsrechte. Kommentare folgen Zugriffsanfragen, sodass jeder Benutzer mit Ansichtszugriff oder höher einen Kommentar abgeben kann.

### Anfrageliste und Status

Die neue Anfrageliste verfolgt laufende Anfragen. Er unterstützt veraltete Anfragestatus, einschließlich benutzerdefinierter Status, die jeweils einem zugeordnet sind. Filtern, Gruppieren, Sortieren und Formatieren erfolgen alle im Statusfeld. Benutzer können Aufgabenfelder in der Liste „Gesendete Anfrage“ hinzufügen. Projekt-, Problem- und Aufgabenfelder werden im Spalten-Manager zu einem Satz von Workflow-Feldern kombiniert.

## Bekannte Beschränkungen und laufende Arbeiten

- Dokumentfelder werden noch nicht unterstützt. Ein Machbarkeitsnachweis bewertet, ob Dokumente ohne übergeordnetes Objekt verwaltet werden können.
- Forms, die nicht mit einem übergeordneten Objekt verknüpft sind (unabhängige Formulare), sind noch nicht implementiert. Heute werden Formulare aus einem übergeordneten Objekt erstellt, z. B. einem Planungsdatensatztyp.


