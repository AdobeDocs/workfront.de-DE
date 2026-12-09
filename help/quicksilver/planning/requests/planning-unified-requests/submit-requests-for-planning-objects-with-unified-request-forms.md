---
title: Übermitteln von Anfragen für Workfront Planning-Objekte mithilfe eines einheitlichen Anfrageformulars
description: Senden Sie eine Anfrage über ein einheitliches Anfrageformular, verfolgen Sie sie, geben Sie sie frei und arbeiten Sie gemeinsam daran.
author: Alina
feature: Workfront Planning
role: User
recommendations: noDisplay, noCatalog
autotag-review: '2026-12-09T17:00:48.388Z'
TQID: 'https://experienceleague.adobe.com/RZCtTXokbyKv5otyrUjQq9HyTq3tRpaxOlp8ntbRwCU'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: 9e23143e-3f4f-5cbb-821d-095a63bee200
    internal-label: Strategic Planning
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: ea962a3458b52b2bd7f18f5922930b4929dd9440
workflow-type: tm+mt
source-wordcount: '763'
ht-degree: 2%
---

# Senden von Anfragen für Workfront Planning-Objekte mithilfe eines einheitlichen Anfrageformulars

<!--add to minitoc for parent folder-->
<!--add to TOC-->

<span class="preview">Die Informationen auf dieser Seite beziehen sich auf Funktionen, die noch nicht allgemein verfügbar sind. Sie ist nur in der Vorschau -Umgebung für alle Kunden verfügbar. Nach der Veröffentlichung in der Vorschau sind dieselben Funktionen auch monatlich in der Produktionsumgebung für Kunden verfügbar, die schnelle Versionen aktiviert haben. </span>

<span class="preview">Informationen zu Schnellversionen finden Sie unter [Aktivieren oder Deaktivieren von Schnellversionen für Ihre Organisation](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>

{{planning-important-intro}}

Senden Sie eine Anfrage über ein einheitliches Anfrageformular, verfolgen Sie sie, geben Sie sie frei und arbeiten Sie gemeinsam daran. Hintergrundinformationen finden Sie unter Übersicht über die einheitliche Aufnahme (unified-take-overview.md).

## Wer kann eine Anfrage einreichen?

| Benutzertyp | Wie sie übermitteln |
| --- | --- |
| Systemadmins | Beliebiges Formular |
| Standard-Benutzer | Forms hat Formulare für sie freigegeben, die sie verwalten, oder (für Planungsformulare) Formulare für Datensatztypen, auf die sie Zugriff haben |
| Leichte/Team- und kostenlose (Mitwirkende) Benutzer | Forms für sie freigegeben |
| Externe Benutzer (kein Workfront-Konto) | Nur über einen öffentlichen Link. Sie können nicht nach Formularen suchen |

Wenn Sie ein Formular nicht finden können, bitten Sie den Besitzer des Formulars, es für Sie freizugeben.

## Voraussetzungen

- Vergewissern Sie sich, dass das Formular veröffentlicht und für Sie freigegeben ist oder dass Sie einen öffentlichen Link haben.
- Wenn Sie ein Workfront-Benutzer sind, melden Sie sich an, bevor Sie ein internes Formular öffnen.
- Wenn Sie einen öffentlichen Link haben, öffnen Sie ihn, während Sie sich abgemeldet haben. Öffentliche Links sind nur für Personen verfügbar, die nicht angemeldet sind.

## Senden Sie eine Anfrage

1. Öffnen Sie das Formular auf eine der folgenden Arten:
   - Formular nach Namen suchen (für externe Benutzer nicht verfügbar).
   - Öffnen Sie das Formular über einen Link, der für Sie freigegeben wurde.
   - Öffnen Sie den öffentlichen Link (externe Benutzer).
2. Füllen Sie die Felder aus.
   - Füllen Sie alle erforderlichen Felder aus.
   - Wenn in einem Feld eine Fehlermeldung angezeigt wird, korrigieren Sie den Wert. Einige Felder verfügen über Validierungsregeln mit einer benutzerdefinierten Nachricht.
   - Einige Felder sind möglicherweise schreibgeschützt, haben einen Standardwert oder werden erst angezeigt, nachdem Sie andere Felder beantwortet haben. Dies wird durch die Logik des Formulars gesteuert.
3. Senden Sie das Formular.

Nach dem Senden erstellt Workfront das für das Formular konfigurierte Projekt, die Aufgabe oder das Problem.

## Was passiert nach der Übermittlung?

- **Ihr Zugriff:** Sie erhalten automatisch Verwaltungszugriff auf Ihre Anfrage oder die Zugriffsebene des Administratorsatzes des Formulars. Sie können nicht Ihren eigenen Verwaltungszugriff entfernen.
- **Genehmigungen:** Wenn das Formular genehmigende Personen enthält, werden diese zur Überprüfung aufgefordert. Nur die ausgewählten genehmigenden Personen können sie genehmigen.
- **Externe Absender:** Nur Absenden möglich. Sie erhalten kein Workfront-Konto und haben keinen Zugriff auf die Anfrage.

## Nachverfolgen Ihrer Anfrage

1. Öffnen Sie die Anfrageliste.
2. Finden Sie Ihre Anfrage. Es werden von Ihnen gesendete Anfragen und Anfragen angezeigt, auf die Sie Zugriff erhalten haben.
3. Überprüfen Sie die Spalte **Status**. Es zeigt den genauen Status der Anfrage an, einschließlich benutzerdefinierter Status für Anfrage-Anfragen.

Sie können die Liste nach Status filtern, gruppieren, sortieren und formatieren. Sie können auch Aufgabenfelder als Spalten hinzufügen.

## Freigeben einer Anfrage

Sie können eine Anfrage für bestimmte Benutzer, Teams, Rollen, Gruppen oder Unternehmen freigeben. Sie können Inhalte nur auf oder unter Ihrer eigenen Zugriffsebene freigeben.

| Ihr Zugriff | Sie können freigeben für |
| --- | --- |
| Ansicht | Ansicht |
| Mitwirken | Anzeigen oder Mitwirken |
| Verwalten | Anzeigen, Mitwirken oder Verwalten |

1. Öffnen Sie die Anfrage.
2. Wählen Sie **Freigeben** aus.
3. Personen, Teams, Funktionen, Gruppen oder Unternehmen hinzufügen.
4. Wählen Sie jeweils eine Zugriffsebene aus.
5. Speichern Sie.

## Zugriffsebenen für eine Anfrage

| Ebene | Sie können |
| --- | --- |
| Ansicht | Anzeigen und Kommentieren |
| Mitwirken | Anzeigen, Bearbeiten und Kommentieren |
| Verwalten | Alles, was Contribute zulässt, plus Löschen der Anfrage |

Administratoren können alle Anfragen anzeigen und verwalten. Der Löschvorgang kann in einigen Setups eingeschränkt sein, sodass Benutzende mit Verwaltungszugriff eine Anfrage bearbeiten, sie jedoch nicht löschen können.

## Kommentar zu einer Anfrage

Jeder Benutzer mit Ansichtszugriff oder höher kann einen Kommentar abgeben, einschließlich Benutzer, die durch Freigabe oder Vererbung Zugriff erhalten haben. Genehmigende Personen und Prüfende können ebenfalls Kommentare abgeben.

1. Öffnen Sie die Anfrage.
2. Geben Sie Ihren Kommentar ein.
3. Posten Sie es.

## Fehlerbehebung

| Problem | Wahrscheinliche Ursache und Problembehebung |
| --- | --- |
| Ich kann das Formular nicht finden | Benutzer von Light/Team und Free finden nur Formulare, die mit ihnen geteilt wurden. Bitten Sie den Besitzer des Formulars, es freizugeben |
| Der öffentliche Link wird nicht geöffnet | Öffentliche Links werden nur für abgemeldete Benutzer geöffnet. Melden Sie sich ab und versuchen Sie es erneut |
| Ich kann meine Anfrage nicht bearbeiten | Zum Bearbeiten ist der Zugriff auf Contribute oder höher erforderlich. Bitten Sie jemanden mit der Zugriffsberechtigung Verwalten , es auf dieser Ebene für Sie freizugeben. |
| Ich kann meine Anfrage nicht löschen | Das Löschen erfordert Verwaltungszugriff und kann durch die Einrichtung des Formulars eingeschränkt sein |
| Ich kann eine Anfrage nicht genehmigen | Nur festgelegte genehmigende Personen können sie genehmigen, unabhängig von anderen Berechtigungen |
| Meine Anforderung wird nicht in der Liste angezeigt | Die Liste enthält die Anfragen, die Sie gesendet haben oder auf die Sie Zugriff haben. Filter überprüfen |

