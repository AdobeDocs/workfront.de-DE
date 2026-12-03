---
title: Festlegen von Standardberechtigungen für Datensätze
description: Sie können Standardberechtigungen für Datensätze festlegen, wenn Sie den Datensatztyp oder die Arbeitsbereichseinstellungen ändern. Sie können allen Datensätzen, die für einen Datensatztyp hinzugefügt werden, offene oder eingeschränkte Berechtigungen erteilen.
feature: Workfront Planning
role: User
author: Alina
recommendations: noDisplay, noCatalog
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
source-git-commit: 7f8e35111021c1bddf42537607f83b39f6f2c28c
workflow-type: tm+mt
source-wordcount: '973'
ht-degree: 3%
---

# Festlegen von Standardberechtigungen für Datensätze

<span class="preview">Die hervorgehobenen Informationen auf dieser Seite beziehen sich auf Funktionen, die noch nicht allgemein verfügbar sind. Sie ist nur in der Vorschau -Umgebung für alle Kunden verfügbar. Nach der Veröffentlichung in der Vorschau sind dieselben Funktionen auch monatlich in der Produktionsumgebung für Kunden verfügbar, die schnelle Versionen aktiviert haben. </span>\
<span class="preview">Informationen zu Schnellversionen finden Sie unter [Aktivieren oder Deaktivieren von Schnellversionen für Ihre Organisation](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>

{{planning-important-intro}}


Sie können Standardberechtigungen für Datensätze festlegen, wenn Sie den Datensatztyp oder die Arbeitsbereichseinstellungen ändern.

Sie können allen Datensätzen, die für einen Datensatztyp hinzugefügt werden, offene oder eingeschränkte Berechtigungen erteilen.


## Zugriffsanforderungen

+++ Erweitern, um die Zugriffsanforderungen für die in diesem Artikel beschriebene Funktionalität anzuzeigen. 

<!--
at GA, check that the Workfront plans article linked below has Planning info
-->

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
   <p><b>NOTIZ</b></p>
   <p>Nur Personen mit einer Planning Standard-Lizenz können Berechtigungen zum Verwalten von Datensätzen erhalten. Alle anderen Lizenzen können nur über Anzeigeberechtigungen verfügen und die Option Verwalten ist für sie abgeblendet.</p>
  </td> 
  </tr> 
<td role="rowheader"><p>Konfiguration der Zugriffsebene</p></td> 
   <td> <p>Sie müssen der Zugriffsebene sowohl einen Workflow- als auch einen Planning-Lizenztyp hinzufügen, wenn Sie sowohl einen Workflow als auch ein Planning-Paket haben</p>   
</td>   
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Objektberechtigungen</p></td> 
   <td>  <p>Verwalten von Berechtigungen für einen Arbeitsbereich und einen Datensatztyp</p>  
   <p><b>WICHTIG</b></p>
   <p>Nur Benutzer mit der Berechtigung Verwalten für einen Arbeitsbereich können einen Datensatz freigeben</p></td> 
  </tr>
</tbody> 
</table>

Weitere Informationen finden Sie unter [Zugriffsanforderungen in der Dokumentation zu Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Überlegungen zum Festlegen von standardmäßigen Datensatzberechtigungen

Beachten Sie Folgendes bei der Konfiguration von standardmäßigen Datensatzberechtigungen:

* Pro Datensatztyp kann jeweils nur eine Standardberechtigungsregel aktiv sein.
* Eine Änderung der Regel betrifft nur Datensätze, die nach der Änderung erstellt wurden. Vorhandene Datensätze behalten ihre aktuellen Berechtigungen bei.
* Systemadministratoren und Arbeitsbereichsmanager behalten unabhängig von der Regel immer den Verwaltungszugriff auf alle Datensätze.
* Nachdem ein Datensatz erstellt wurde, können seine Berechtigungen unabhängig in seinem Freigabedialog geändert werden, ohne dass die Standardregel betroffen ist.
* Für globale Datensatztypen kann jeder Arbeitsbereich (primär und sekundär) eine eigene Standardregel konfigurieren. Neue Datensätze übernehmen die Regel des Arbeitsbereichs, in dem sie erstellt werden.

## Konfigurieren von standardmäßigen Datensatzberechtigungen für einen Arbeitsbereich

>[!IMPORTANT]
>
><span class="preview">Es ist nicht mehr möglich, die standardmäßigen Datensatzberechtigungen für einen Arbeitsbereich in der Vorschau-Umgebung zu konfigurieren.</span>


1. Wechseln Sie zu einem Arbeitsbereich > **Menü Mehr** ![Menü Mehr](assets/more-menu.png) > **Einstellungen** > **Datensatztypen**.

   ![Einstellungsbereich für Workspace-Datensatztypen](assets/workspace-record-types-settings-area.png)

1. (Optional) Klicken Sie in die Zelle eines **Datensatztyps**, um Namen von Datensatztypen zu bearbeiten.

1. Klicken Sie in der Spalte „Standardeinstellung für neue Eintragsberechtigung **&quot; auf die Zelle für den Datensatztyp, dessen Berechtigungen Sie aktualisieren möchten.**

1. Wählen Sie aus den folgenden Optionen:

   * **Öffnen**: Alle Mitwirkenden am Arbeitsbereich können den neu erstellten Datensatz verwalten. Dies ist das aktuelle Standardverhalten für alle vorhandenen und neuen Datensatztypen.
   * **Eingeschränkt**: Nur der Ersteller des Datensatzes und jeder, den Sie explizit hinzufügen, kann neu erstellte Datensätze bearbeiten. Alle anderen erhalten schreibgeschützten Zugriff.

1. (Bedingt) Wenn Sie die Standardberechtigungen von **Eingeschränkt** in **Öffnen** ändern, klicken Sie im Feld **Zum Öffnen wechseln** auf **Umschalten**, um Ihre Auswahl zu bestätigen.
1. (Bedingt) Wenn Sie **Eingeschränkt** ausgewählt haben, fügen Sie zusätzliche Editoren in die Spalte **Wer kann Datensätze bearbeiten** hinzu. Sie können Benutzer, Gruppen, Teams, Rollen oder Unternehmen hinzufügen.

   >[!NOTE]
   >
   >* Der Ersteller des Datensatzes ist immer enthalten und kann nicht entfernt werden.
   >* Sie können nur Entitäten auswählen, die bereits über die Berechtigung Beitragen oder Verwalten für den Datensatztyp verfügen.

   Änderungen werden automatisch gespeichert. Nach dem Speichern wird die Regel sofort wirksam und gilt automatisch für alle Datensätze, die für diesen Datensatztyp erstellt wurden.

## Konfigurieren von Standardeintragsberechtigungen für einen Datensatztyp

Je nachdem, in welcher Umgebung auf Datensätze zugegriffen wird, variiert die Konfiguration der standardmäßigen Datensatzberechtigungen für einen Datensatztyp.

### Konfigurieren von standardmäßigen Datensatzberechtigungen für einen Datensatztyp in der Produktion

1. Navigieren Sie zu einem Datensatztyp > **Menü Mehr** ![Menü Mehr](assets/more-menu.png) > **Einstellungen** > **Datensatzeinstellungen**.

   ![Registerkarte „Datensatzeinstellungen“ im Bereich „Einstellungen für Datensatztyp“](assets/record-settings-tab-in-record-type-settings-area.png)

1. Klicken Sie im Feld **Datensatzberechtigungstyp** auf eine der folgenden Optionen:

   * **Öffnen**: Alle Mitwirkenden am Arbeitsbereich können den neu erstellten Datensatz verwalten. Dies ist das aktuelle Standardverhalten für alle vorhandenen und neuen Datensatztypen.
   * **Eingeschränkt**: Nur der Ersteller des Datensatzes und jeder, den Sie explizit hinzufügen, kann neu erstellte Datensätze bearbeiten. Alle anderen erhalten schreibgeschützten Zugriff.
1. (Bedingt) Wenn Sie die Standardberechtigungen von **Eingeschränkt** in **Öffnen** ändern, klicken Sie im Feld **Zum Öffnen wechseln** auf **Umschalten**, um Ihre Auswahl zu bestätigen.
1. (Bedingt) Wenn Sie **Eingeschränkt** ausgewählt haben, fügen Sie zusätzliche Editoren in das Feld **Wer kann Datensätze bearbeiten** hinzu. Sie können Benutzer, Gruppen, Teams, Rollen oder Unternehmen hinzufügen.

   >[!NOTE]
   >
   >* Der Ersteller des Datensatzes ist immer enthalten und kann nicht entfernt werden.
   >* Sie können nur Entitäten auswählen, die bereits über die Berechtigung Beitragen oder Verwalten für den Datensatztyp verfügen.

   Änderungen werden automatisch gespeichert. Nach dem Speichern wird die Regel sofort wirksam und gilt automatisch für alle Datensätze, die für diesen Datensatztyp erstellt wurden.


<div class="preview">

### Konfigurieren von Standardeintragsberechtigungen für einen Datensatztyp in der Vorschau

1. Navigieren Sie zu einem Datensatztyp > **Menü Mehr** ![Menü Mehr](assets/more-menu.png) > **Einstellungen** > **Datensatzeinstellungen**.

   ![Registerkarte „Datensatzeinstellungen“ im Bereich „Einstellungen für Datensatztyp“](assets/record-settings-tab-in-record-type-settings-area-with-only-invited-drop-down.png)
1. Select **Alle Personen mit Zugriff auf den Datensatztyp können** im Dropdown-Menü „Berechtigungen“ anzeigen, um allen Personen Zugriff zum Anzeigen aller Datensätze in diesem Datensatztyp zu gewähren.
1. (Optional) Deaktivieren Sie die Einstellung **Deaktiviert** für **Geerbte Berechtigungen** vom Datensatztyp. Wenn diese Option deaktiviert ist, erbt kein Benutzer die Berechtigungen vom Datensatztyp.

   Datensatzersteller sind immer berechtigt, ihre Datensätze zu verwalten.

1. Wählen Sie aus dem Dropdown-Menü Berechtigungen die Option **Nur eingeladene Personen können zugreifen** und fügen Sie dann Benutzer, Gruppen, Teams, Rollen oder Unternehmen in das Feld **Select-Personen** ein.
1. Passen Sie die Berechtigungen für jede Entität an, die Sie hinzugefügt haben.

   >[!NOTE]
   >
   >Der Ersteller des Datensatzes ist immer enthalten und kann nicht entfernt werden.

   Änderungen werden automatisch gespeichert. Nach dem Speichern wird die Regel sofort wirksam und gilt automatisch für alle Datensätze, die für diesen Datensatztyp erstellt wurden.

</div>
