---
user-type: administrator
product-area: system-administration;setup
navigation-topic: system-tracked-update-feeds
title: Systemaktualisierungen konfigurieren
description: Workfront generiert automatische Systemaktualisierungen im Bereich [!UICONTROL Aktualisierungen] eines Objekts, um die Änderungen aufzuzeichnen, die Benutzende am Objekt durchführen. Als [!DNL Workfront]-Administrator können Sie konfigurieren, welche Objektfelder und Aktionen [!DNL Workfront] verfolgt, um Systemaktualisierungen aufzuzeichnen.
author: Alina
feature: System Setup and Administration
role: Admin
exl-id: 54fc3f77-57d1-47f1-8e16-73626a6733ec
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/xucBhD4dm4gA-BJt-mqb3Lstxgc5NFGd49rJhX1MGRk'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: d5896d07-2812-5418-8b18-8957a0d7f0fb
    internal-label: System Setup and Administration
subfeature_v2:
  - id: ce22a157-dd2c-405f-b740-c2f204bb4c1a
    internal-label: Timesheets
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 0019ae4d6ee6cb5679c78285bd905e5007d6fa45
workflow-type: tm+mt
source-wordcount: '1036'
ht-degree: 9%
---
# Konfigurieren von Systemaktualisierungen

<!-- Audited: 08/2025 -->


<span class="preview">Die Informationen auf dieser Seite beziehen sich auf Funktionen, die noch nicht allgemein verfügbar sind. Sie ist nur in der Vorschau -Umgebung für alle Kunden verfügbar. Nach der Veröffentlichung in der Vorschau sind dieselben Funktionen auch monatlich in der Produktionsumgebung für Kunden verfügbar, die schnelle Versionen aktiviert haben. </span>

<span class="preview">Informationen zu Schnellversionen finden Sie unter [Aktivieren oder Deaktivieren von Schnellversionen für Ihre Organisation](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>

[!DNL Adobe Workfront] generiert automatische Systemaktualisierungen im Bereich [!UICONTROL Aktualisierungen] eines Objekts, um die folgenden Ereignisse aufzuzeichnen:

* Änderungen, die Benutzer in einem Objektfeld vornehmen
* Aktionen, die Benutzer für ein Objekt ausführen

Diese Systemaktualisierungen enthalten die folgenden Informationen:

* Die vorgenommene Änderung
* Der Name des Benutzers, der die Änderung vorgenommen hat
* Uhrzeit und Datum der Änderung

Weitere Informationen zu Systemaktualisierungen finden Sie unter [Vom System verfolgte Aktualisierungen](../system-tracked-update-feeds/system-tracked-update-feeds.md).

Als [!DNL Workfront]-Administrator können Sie konfigurieren, welche Objektfelder und Aktionen [!DNL Workfront] verfolgt, um Systemaktualisierungen aufzuzeichnen.

Beispielsweise könnten Sie [!DNL Workfront] veranlassen, alle Änderungen zu verfolgen, die Benutzer an den Namen von Problemen im gesamten System vornehmen. Jede Änderung des Problemnamens wird dann als Systemaktualisierung im Bereich [!UICONTROL Aktualisierungen] des Problems angezeigt.

## Zugriffsanforderungen

+++ Erweitern, um die Zugriffsanforderungen für die in diesem Artikel beschriebene Funktionalität anzuzeigen.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!DNL Adobe Workfront] Packstück</td> 
   <td><p>Beliebig</p></td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!DNL Adobe Workfront] Lizenz</td> 
   <td><p>[!UICONTROL Standard]</p>
   <p>[!UICONTROL Plan]</p>
   </td> 
  </tr>  
  <tr> 
   <td role="rowheader">Konfigurationen der Zugriffsebene</td> 
   <td><p>[!UICONTROL Systemadministrator]</p></td>
  </tr> 
 </tbody> 
</table>

*Weitere Informationen zu den Informationen in dieser Tabelle finden Sie unter [Zugriffsanforderungen in der Dokumentation zu Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

<!--
Old:
<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">[!DNL Adobe Workfront] plan</td> 
   <td>Any</td> 
  </tr> 
  <tr> 
   <td role="rowheader">[!DNL Adobe Workfront] license*</td> 
   <td><p>New: [!UICONTROL Standard]</p>
   Or
   <p>Current: [!UICONTROL Plan]</p>
   </td> 
  </tr>  
  <tr> 
   <td role="rowheader">Access level configurations</td> 
   <td>[!UICONTROL System Administrator]</td>
  </tr> 
 </tbody> 
</table>
-->

## Bestimmen, welche Felder [!DNL Workfront] für einen Objekttyp nachverfolgen

Sie können bestimmen, welche Informationen [!DNL Workfront] nachverfolgt, wenn Benutzende in der gesamten [!DNL Workfront]-Benutzeroberfläche Informationen ändern, die einem bestimmten Objekttyp zugeordnet sind. Dies geschieht durch Hinzufügen oder Entfernen der Felder, die [!DNL Workfront] für diesen Objekttyp verfolgen soll.

>[!NOTE]
>
>* [!DNL Workfront] kann Aktualisierungen zu berechneten benutzerdefinierten Feldern nicht verfolgen und aufzeichnen.
>* Sie können die Systemaktualisierung für Projekte, Aufgaben, Probleme, Portfolios, Programme und Benutzer anpassen. Sie können die Systemaktualisierung für Vorlagen, Dokumente oder Arbeitszeittabellen nicht anpassen, aber [!DNL Workfront] zeichnet Systemaktualisierungen für diese Objekte auf.
>


### Felder hinzufügen, die [!DNL Workfront] verfolgen soll {#add-fields-you-want-workfront-to-track}

Sie können Felder hinzufügen, die [!DNL Workfront] für einen bestimmten Objekttyp in der gesamten [!DNL Workfront]-Benutzeroberfläche verfolgen soll. Wenn Benutzende Informationen in diesem Feld ändern, zeichnet [!DNL Workfront] Informationen über die Änderung als Systemaktualisierung im Bereich [!UICONTROL Aktualisierungen] für das Objekt auf.

>[!NOTE]
>
>Sie können bis zu 300 integrierte und benutzerdefinierte Felder in den Aktualisierungs-Feeds verfolgen. Wenn Sie die maximale Anzahl von Feldern nachverfolgen und zusätzliche Felder nachverfolgen möchten, die nicht in der Unterregisterkarte [!UICONTROL Alle Felder] angezeigt werden, müssen Sie zunächst einige der nachverfolgten Felder entfernen, um neue Felder nachverfolgen zu können. Weitere Informationen zum Entfernen von Feldern aus den Aktualisierungsfeldern finden Sie unter [Entfernen von Feldern, die nicht verfolgt werden sollen](#remove-fields-you-don-t-want-tracked).

{{step-1-to-setup}}

1. Klicken Sie im Bedienfeld links auf **[!UICONTROL Schnittstelle]** und dann auf **[!UICONTROL Feeds aktualisieren]**.
1. (Optional) Wählen Sie auf der Registerkarte **Nachverfolgte Felder** je nachdem, welche Feldtypen Sie im Aktualisierungs-Feed nachverfolgen möchten, im Dropdown-Menü eine der folgenden Optionen aus:

   * **Alle Felder**: Zeigt eine Liste der integrierten und benutzerdefinierten Felder an.
   * **Integrierte Felder**: Zeigt eine Liste der integrierten Felder an.
   * **Benutzerdefinierte Felder**: Zeigt eine Liste der benutzerdefinierten Felder an. Sie müssen die benutzerdefinierten Felder erstellen, bevor sie in der Liste verfügbar sind.

1. Klicken Sie auf **[!UICONTROL Felder hinzufügen]** und wählen Sie dann aus der Dropdown-Liste das Objekt aus, das verfolgt werden soll.

   Die manuelle Auswahl von Feldern ist nicht für alle Objekte verfügbar, die einen Bereich „Aktualisierungen“ aufweisen.

   Select aus -Feldern für die folgenden Objekte:

   * Projekt
   * Aufgabe
   * Problem
   * Portfolio
   * Programm
   * Benutzerin oder Benutzer

   Das Feld **Felder hinzufügen** wird für jedes ausgewählte Objekt geöffnet.
1. Beginnen Sie im Feld **Felder hinzufügen** mit der Eingabe eines integrierten (standardmäßigen) Felds oder eines benutzerdefinierten Felds für das Objekt und wählen Sie es aus, wenn es in der Liste angezeigt wird.

   >[!NOTE]
   >
   >Wenn [!DNL Workfront] das Feld bereits nachverfolgt, kann es nicht ein zweites Mal aus der Liste hinzugefügt werden.

1. Nachdem Sie alle Felder hinzugefügt haben, die [!DNL Workfront] verfolgen soll, klicken Sie auf **[!UICONTROL Hinzufügen]**.
Die hinzugefügten integrierten Felder werden auf der Unterregisterkarte **[!UICONTROL Integrierte Felder]** und die benutzerdefinierten Felder auf der Unterregisterkarte **[!UICONTROL Benutzerdefinierte Felder]** angezeigt.
Die Unterregisterkarte **[!UICONTROL Alle Felder]** zeigt sowohl die integrierten als auch die benutzerdefinierten Felder, die von [!DNL Workfront] verfolgt werden.

### Felder entfernen, die nicht verfolgt werden sollen {#remove-fields-you-don-t-want-tracked}

Sie können Felder entfernen, die das System nicht für einen bestimmten Objekttyp über die gesamte [!DNL Workfront]-Benutzeroberfläche verfolgen soll.

{{step-1-to-setup}}

1. Klicken Sie auf **[!UICONTROL Schnittstelle]**, dann auf **[!UICONTROL Feeds aktualisieren]**.

1. Wählen Sie auf der Registerkarte **[!UICONTROL Getrackte Felder]** die Unterregisterkarte **[!UICONTROL Alle Felder]** aus. Sowohl die integrierten als auch die benutzerdefinierten Felder, die derzeit verfolgt werden, werden angezeigt.

1. Select : Geben Sie das Feld an, dessen Tracking Sie stoppen möchten, und klicken Sie dann auf das Symbol **[!UICONTROL Entfernen]** ![Symbol entfernen](assets/remove-icon.png).

1. Klicken Sie im angezeigten Feld **[!UICONTROL Feld]** „Entfernen“ auf **[!UICONTROL Ja, „Entfernen“]**, um zu bestätigen.

   Alle Aktualisierungen zu den zuvor verfolgten Feldern bleiben in dem Bereich [!UICONTROL Aktualisierungen] erhalten, in dem sie aufgezeichnet wurden.

## Bestimmen, welche Aktionen [!DNL Workfront] für einen Objekttyp nachverfolgt

Sie können festlegen, dass [!DNL Workfront] Aktionen verfolgt, die Benutzer für Objekte in der [!DNL Workfront]-Benutzeroberfläche ausführen.

Sie können beispielsweise [!DNL Workfront] jedes Mal eine Aktualisierung aufzeichnen lassen, wenn ein Benutzer eine Zuweisung zu einer Aufgabe oder einem Problem ändert.

Die Änderung wird dann als Systemaktualisierung im Bereich [!UICONTROL Aktualisierungen] für die Aufgabe oder das Problem angezeigt.

Wenn Sie eine Aktion deaktivieren, werden alle zuvor aufgezeichneten Aktualisierungen zu dieser Aktion im Bereich [!UICONTROL Aktualisierungen] beibehalten, in dem sie aufgezeichnet wurde. [!DNL Workfront] stoppt die Aufzeichnung aller neuen Aktualisierungen für die deaktivierte Aktion.

In der folgenden Tabelle werden die Aktionen beschrieben, die Sie für Objekte in [!DNL Workfront] nachverfolgen können:

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <col> 
 <thead> 
  <tr> 
   <th><strong>Aktion</strong> </th> 
   <th><strong>Objekte, für die die Aktion gilt</strong> </th> 
   <th><strong>Standardstatus</strong> </th> 
  </tr> 
 </thead> 
 <tbody> 
  <tr> 
   <td>Zuweisung wurde geändert</td> 
   <td>Aufgaben, Probleme</td> 
   <td> <p>Aktiviert</p> </td> 
  </tr> 
  <tr> 
   <td>Baseline wird gelöscht</td> 
   <td>Projekte</td> 
   <td> <p>Deaktiviert</p> </td> 
  </tr> 
  <tr> 
   <td>Rechnungsnachweis wird erstellt oder gelöscht</td> 
   <td>Projekte</td> 
   <td> <p>Aktiviert</p> </td> 
  </tr> 
  <tr> 
   <td>Dokument wird erstellt bzw. gelöscht</td> 
   <td>Projekte, Aufgaben, Probleme, Portfolios, Programme</td> 
   <td> <p>Aktiviert</p> </td> 
  </tr> 
  <tr> 
   <td>Ausgabe wird erstellt bzw. gelöscht</td> 
   <td>Projekte, Aufgaben</td> 
   <td> <p>Aktiviert</p> </td> 
  </tr> 
  <tr> 
   <td>Stunde wird protokolliert bzw. gelöscht</td> 
   <td>Projekte, Aufgaben, Probleme</td> 
   <td> <p>Aktiviert</p> </td> 
  </tr> 
  <tr> 
   <td>Problem wurde gelöscht</td> 
   <td>Projekte</td> 
   <td> <p>Aktiviert</p> </td> 
  </tr> 
  <tr> 
   <td>Aufgabe wird gelöscht</td> 
   <td>Projekte</td> 
   <td> <p>Aktiviert</p> </td> 
  </tr> 
  <tr> 
   <td>Der Zugriff einer Person wird geändert</td> 
   <td>Projekte, Aufgaben, Probleme, Dokumente, Portfolios, Programme</td> 
   <td> <p>Aktiviert</p> </td> 
  </tr> 
  <tr> 
   <td>Kommentarobjekt abonnieren</td> 
   <td>Projekte, Aufgaben, Probleme</td> 
   <td> <p>Aktiviert</p> </td> 
  </tr> 
 </tbody> 
</table>

So konfigurieren Sie, welche Aktionen von [!DNL Workfront] verfolgt werden sollen:

{{step-1-to-setup}}

1. Klicken Sie auf **[!UICONTROL Schnittstelle]**, dann auf **[!UICONTROL Feeds aktualisieren]**.

1. Klicken Sie auf die Registerkarte **[!UICONTROL Aktionen]**.

1. Aktivieren Sie das Kontrollkästchen einer Aktion in Select, um sie zu aktivieren, oder deaktivieren Sie es, um sie zu deaktivieren.
1. Klicken Sie auf **[!UICONTROL Speichern]**.

   <span class="preview">Die Schaltfläche **Speichern** wurde aus der Vorschau-Umgebung entfernt und die Änderungen werden automatisch gespeichert. </span>


