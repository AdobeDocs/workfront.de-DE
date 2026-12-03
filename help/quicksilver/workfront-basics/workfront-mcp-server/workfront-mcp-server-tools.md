---
product-area: workfront-basics
navigation-topic: workfront-mcp-server
title: Adobe Workfront MCP-Server-Tools
description: Referenzliste der über den Adobe Workfront MCP-Server verfügbaren Tools, gruppiert nach Workfront-Bereich.
author: Courtney
feature: Get Started with Workfront
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c042179c-157b-516d-b27c-e3bf303e8567
    internal-label: Get Started with Workfront
source-git-commit: 11925c0d9486b2714e0e33b99866fcdd45a536c3
workflow-type: tm+mt
source-wordcount: '3776'
ht-degree: 4%
---

# Adobe Workfront MCP-Server-Tools

{{preview-fast-release-general}}

In diesem Artikel werden die Tools aufgelistet, die der [!DNL Adobe Workfront] MCP-Server für eine verbundene KI-Agent-Plattform bereitstellt. Die -Plattform ruft diese Tools in Ihrem Namen auf, wenn Sie sie zum Suchen, Erstellen, Aktualisieren oder Löschen von Workfront-Elementen auffordern.

Informationen zur Verwendung dieser Tools über eine KI-Agentenplattform finden Sie unter [Verwenden des Adobe Workfront MCP-Servers](/help/quicksilver/workfront-basics/workfront-mcp-server/use-workfront-mcp-server.md). Informationen zum Einrichten der Verbindung finden Sie unter [Konfigurieren des Adobe Workfront MCP-Servers](/help/quicksilver/workfront-basics/workfront-mcp-server/configure-workfront-mcp-server.md).

>[!IMPORTANT]
>
>Die KI-Agentenplattform agiert in Workfront unter Verwendung Ihres Workfront-Kontos, Ihrer Zugriffsebene und Ihrer Objektberechtigungen. Ein Tool funktioniert nur, wenn Sie den entsprechenden Zugriff in Workfront haben. Adobe übernimmt keine Verantwortung für Änderungen, die die KI-Agentenplattform an Ihren Workfront-Daten vornimmt.

## Auswirkungen von Produktberechtigungen auf die Werkzeugliste

Die Tools, die in Ihrer KI-Agentenplattform angezeigt werden, hängen von den Workfront-Produktberechtigungen Ihres Unternehmens ab.

* Kunden, die nur über eine Lizenz für Workfront Planning verfügen, sehen Planungswerkzeuge, jedoch keine Workflow-Werkzeuge.
* Kunden, die nur über eine Lizenz für Workfront Workflow verfügen, finden weitere Informationen unter Workflow-Tools , nicht jedoch unter Planungs-Tools.
* Kunden, die sowohl für Workfront Workflow als auch für Workfront Planning lizenziert sind, sehen beide Tools.
* Einblicke und Kontextwerkzeuge stehen allen Kunden zur Verfügung.

Wenn Ihr Unternehmen nicht über die Berechtigung für einen Produktbereich verfügt, werden die zugehörigen Tools nicht in der Toolliste für diese Verbindung angezeigt. Wenn eine KI-Agent-Plattform versucht, ein Tool aufzurufen, das für Ihre Berechtigungen nicht verfügbar ist, wird die Anfrage blockiert.

In den folgenden Tabellen wird angegeben, zu welchem Produktbereich die einzelnen Tools gehören.

## Toolsets im Workfront MCP-Server

>[!IMPORTANT]
>
>Toolsets werden ausgewählt, wenn Sie Ihre Verbindung mit dem Workfront MCP-Server konfigurieren.
>Weitere Informationen und Anweisungen finden Sie unter [Konfigurieren des Adobe Workfront MCP-Servers](/help/quicksilver/workfront-basics/workfront-mcp-server/configure-workfront-mcp-server.md)

Mit Toolsets können Sie die Workfront-Funktionen auswählen, die Ihr KI-Client benötigt, anstatt den vollständigen MCP-Katalog bereitzustellen. Dies ist nützlich für Clients, die alle Tool-Definitionen im Voraus laden, innerhalb der Tool-Anzahl bleiben oder von einer fokussierteren Tool-Liste profitieren müssen.

Sie können Toolsets angeben, indem Sie den Abfrageparameter `toolsets` zur Workfront MCP-Server-URL hinzufügen.

>[!BEGINSHADEBOX]

Beispiel:

```
https://mcp.workfront.adobe.com/mcp/v1/workfront?toolsets=core,comment-stream
```

Dieses Beispiel stellt die Funktionen `core` und `comment-stream` bereit. Die Gruppe `core` wird automatisch eingeschlossen, wenn eine Teilmenge ausgewählt wird.

>[!ENDSHADEBOX]

Zu den verfügbaren Toolsets gehören:

* `core`: Das Workfront-Basis-Toolset, das automatisch einbezogen wird, wenn Sie eine Untergruppe von Toolsets auswählen.
* `comment-stream`: Tools für Kommentar- und Diskussions-Workflows.
* `planning`: Tools für Workfront-Planungsfunktionen.
* `approvals`: Tools für Genehmigungs-Workflows.
* `reporting`: Tools für das Reporting.

Um den vollständigen autorisierten Katalog anzuzeigen, lassen Sie den Parameter weg oder verwenden Sie `toolsets=all`.

Sie können optionale Gruppen mit Kommas kombinieren, z. B. `toolsets=core,planning,approvals`.

Die Auswahl gilt für Tools, Ressourcen und Ressourcenvorlagen, Eingabeaufforderungen und MCP-Apps, die Workfront-Tools in ihrer Benutzeroberfläche anzeigen. Backend-spezifische Server-Anweisungen folgen ebenfalls der ausgewählten Toolset-Konfiguration.

Toolsets ändern die Berechtigungen nicht. Ihre Workfront-Zugriffsebene und -Objektberechtigungen werden weiterhin erzwungen.

Wenn der KI-Client auf eine andere Domain zugreifen soll, aktualisieren Sie die Verbindungskonfiguration, um das entsprechende Toolset auszuwählen.


## Lese- und Schreibaktionen

Jedes Tool in den folgenden Tabellen wird in der Spalte Aktion entweder als Lese- oder Schreibaktion klassifiziert:

* **Lesen**: Ruft Informationen aus Workfront ab, ohne die Daten zu ändern. Zum Beispiel, um ein Projekt zu finden, Dokumente aufzulisten oder die Details eines Datensatzes abzurufen.
* **Schreiben**: Erstellt, aktualisiert oder löscht Workfront-Daten. Beispielsweise beim Erstellen eines Projekts, Aktualisieren eines Datensatzes oder Löschen einer Ansicht.

Ihr Workfront-Administrator steuert über zwei Umschalter in den Systemeinstellungen, welche Toolkategorien die KI-Agentenplattform verwenden kann:

* **Schreibgeschützte MCP-Tools** (standardmäßig aktiviert)
* **MCP-Tools schreiben** (standardmäßig deaktiviert)

Wenn die KI-Agentenplattform Workfront-Elemente finden, diese jedoch nicht erstellen, aktualisieren oder löschen kann, bitten Sie Ihren Workfront-Administrator, Schreibaktionen zu aktivieren. Weitere Informationen finden Sie unter [Voraussetzungen für den Administrator](/help/quicksilver/workfront-basics/workfront-mcp-server/configure-workfront-mcp-server.md#admin-prerequisites) in *Konfigurieren des Adobe Workfront MCP-Servers*.

## Validierungs-Tools

Produktanforderung: Alle Kunden

Es gibt derzeit keine Berechtigungsbeschränkungen für Genehmigungs-Tools.

### Dokumente

| Titel | Tool-Name | Funktion | Aktion |
| --- | --- | --- | --- |
| Dokument in Workfront hochladen** | `upload_document_ui` | Damit können Sie eine Datei in ein Projekt, eine Aufgabe, ein Problem, ein Programm, ein Portfolio oder eine Vorlage und optional in einen Ordner hochladen. | Schreiben |
| Dokumentversion nach Namen suchen | `approvals_find_document_version_by_name` | Sucht die aktuelle Versions-ID eines Dokuments nach Dateinamen. Unterstützt Teilübereinstimmungen. | Lesen |
| Dokument nach Versions-ID abrufen | `approvals_get_document_by_version_id` | Ruft Dokumentdetails (Name, Größe, Upload-Datum, Uploader) für eine bekannte Dokumentversions-ID ab. | Lesen |
| Dokumentbereich auflösen | `approvals_resolve_document_scope` | Erweitert ein Projekt oder einen Ordner in die Liste der darin enthaltenen Dokumentversions-IDs. Unterstützt Bereiche mit Projekt-, Ordner- und Ordnernamen. | Lesen |
| Auflisten von mit AEM verknüpften Ordnern* | `approvals_list_aem_linked_folders` | Listet Workfront-Dokumentordner auf, die mit Adobe Experience Manager verknüpft sind. | Lesen |
| Senden von Dokumenten an den AEM-Ordner* | `approvals_send_documents_to_aem_folder` | Verschiebt ein oder mehrere Workfront-Dokumente in einen mit AEM verknüpften Ordner. | Schreiben |

*Für die Verwendung dieser Tools muss in Ihrer Workfront-Instanz eine native Integration von [!DNL Adobe Experience Manager] konfiguriert sein. Weitere Informationen finden Sie unter [Übersicht über Adobe Experience Manager Assets-Integrationen](/help/quicksilver/documents/adobe-workfront-for-experience-manager-assets-essentials/aem-asset-integrations.md).


* Das Senden von Dokumenten an einen AEM-Ordner wird für Projekte im Adobe Cloud-Speicher noch nicht unterstützt. Unterstützung wird in einer zukünftigen Version erwartet.
**Dieses Tool öffnet ein interaktives Upload-Panel im Chat, sodass es nur in Tools funktioniert, die MCP-Apps unterstützen. Derzeit wird für dieses Tool nur Claude unterstützt. Er wird unter „Interaktive Tools“ in den Berechtigungen des Tools angezeigt und fordert standardmäßig zur Genehmigung auf.

### Genehmigungs-Workflows

| Titel | Tool-Name | Funktion | Aktion |
| --- | --- | --- | --- |
| Informationen zum Genehmigungs-Workflow abrufen | `approvals_get_approval_info` | Gibt den aktuellen Genehmigungs-Workflow (Phasen, Teilnehmer, Status) für eine Dokumentversion aus. <span class="preview">Bei Validierungen mit mehreren Pfaden werden jeder Pfad und seine Phasen angezeigt.</span> | Lesen |
| Genehmigungs-Workflow erstellen oder aktualisieren | `approvals_create_or_update_approval_workflow` | Erstellt oder aktualisiert die Genehmigungs-Workflow-Phasen für eine Dokumentversion. <span class="preview">Unterstützt eine einzelne Spur von Phasen oder mehrere parallele Überprüfungspfade.</span> | Schreiben |
| Genehmigung aus Vorlage erstellen | `approvals_create_approval_from_template` | Erstellt einen Genehmigungs-Workflow für ein Dokument unter Verwendung einer vorhandenen Vorlage, <span class="preview">einschließlich Vorlagen, die mehrere parallele Pfade definieren.</span> | Schreiben |
| Genehmigungsphase löschen | `approvals_delete_approval_stage` | Löscht eine einzelne Phase aus einem Genehmigungs-Workflow nach Name oder Position. Nur nicht gestartete Stadien können gelöscht werden. | Schreiben |
| <span class="preview">Pfad zur Genehmigung hinzufügen</span> | <span class="preview">`approvals_add_path_to_approval`</span> | <span class="preview">Fügt einem vorhandenen Genehmigungs-Workflow einen neuen parallelen Überprüfungspfad hinzu, sodass mehrere Überprüfungsspuren gleichzeitig auf einer Dokumentversion ausgeführt werden.</span> | <span class="preview">Write</span> |
| <span class="preview">Pfad von Genehmigung entfernen</span> | <span class="preview">`approvals_remove_path_from_approval`</span> | <span class="preview">Entfernt einen parallelen Pfad aus einem Genehmigungs-Workflow. Der erste Pfad kann nicht entfernt werden, und Pfade, die abgeschlossene oder gesperrte Phasen enthalten, sind geschützt.</span> | <span class="preview">Write</span> |
| <span class="preview">Schritt zum Pfad hinzufügen</span> | <span class="preview">`approvals_add_stage_to_path`</span> | <span class="preview">Fügt am Ende eines bestimmten Pfads innerhalb eines parallelen Genehmigungs-Workflows eine Überprüfungsphase hinzu.</span> | <span class="preview">Write</span> |
| <span class="preview">Stadium aus Pfad entfernen</span> | <span class="preview">`approvals_remove_stage_from_path`</span> | <span class="preview">Entfernt einen nicht gestarteten Schritt aus einem bestimmten Pfad in einem parallelen Genehmigungs-Workflow. Jeder Pfad muss mindestens ein Stadium enthalten.</span> | <span class="preview">Write</span> |
| <span class="preview">Stadien im Pfad neu anordnen</span> | <span class="preview">`approvals_reorder_stages_in_path`</span> | <span class="preview">Ändert die Reihenfolge der Phasen innerhalb eines einzelnen Pfads eines parallelen Genehmigungs-Workflows.</span> | <span class="preview">Write</span> |


### Reminders

| Titel | Tool-Name | Funktion | Aktion |
| --- | --- | --- | --- |
| Erinnerung an Teilnehmer senden | `approvals_send_reminder_to_participants` | Sendet Erinnerungs-E-Mails an bestimmte Teilnehmer in einer Genehmigungsphase. Funktioniert nur bei gestarteten, nicht abgeschlossenen, nicht gesperrten Phasen. | Schreiben |
| Erinnerung an unentschlossene Teilnehmer senden | `approvals_send_reminder_to_undecided` | Sendet Erinnerungs-E-Mails an alle unentschlossenen Teilnehmer (benachrichtigt, geöffnet oder kommentiert) in einer Genehmigungsphase. | Schreiben |

### Genehmigungsvorlagen

| Titel | Tool-Name | Funktion | Aktion |
| --- | --- | --- | --- |
| Genehmigungsvorlagen auflisten | `approvals_list_templates` | Listet die in dieser Workfront-Instanz verfügbaren Validierungsvorlagen auf. Unterstützt das Filtern nach Ersteller, Teilnehmer und das Sortieren nach Verwendung. | Lesen |
| Vorlage nach Namen suchen | `approvals_search_template_by_name` | Sucht Validierungsvorlagen nach Namen (Teilübereinstimmung ohne Berücksichtigung der Groß-/Kleinschreibung). | Lesen |
| Erstellen einer Validierungsvorlage | `approvals_create_template` | Erstellt eine neue Validierungsvorlage mit linearen oder diagrammbasierten Stufenabhängigkeiten. | Schreiben |
| Genehmigungsvorlage aktualisieren | `approvals_update_template` | Aktualisiert eine vorhandene Vorlage mit strukturierten Änderungen (Teilnehmer hinzufügen oder entfernen, Stadien umbenennen, Fristen festlegen usw.) | Schreiben |
| Erinnern von Stakeholdern an Massengenehmigungen | `approvals_send_approval_reminder` | Senden Sie E-Mails zur Erinnerung an ausstehende genehmigende Personen an alle ausstehenden genehmigenden Personen im gesamten Projekt-, Ordner-, Kampagnen- oder Fälligkeitsdatumsfenster. | Schreiben |
| Massenaktualisierung von Genehmigungsvorlagen | `approvals_update_template` | Führen Sie Vorlagenaktualisierungen für mehrere Vorlagen durch, z. B. Anwenden von Vorlagen auf Assets, Erstellen neuer Vorlagen von Grund auf oder aus vorhandenen Genehmigungsflüssen, Bearbeiten von Vorlagen und Ausführen von Massenvorgängen für Vorlagen und Assets. | Schreiben |
| Genehmigungsteilnehmer stapelweise hinzufügen oder entfernen. | `approvals_update_approval_participants` und `approvals__submit_update_approval_participants` | Teilnehmer in einem Vorgang über ein gesamtes Portfolio, Programm oder Projekt hinweg hinzufügen, entfernen oder ersetzen. | Schreiben |


### Suchen und Benutzer

| Titel | Tool-Name | Funktion | Aktion |
| --- | --- | --- | --- |
| Projekt nach Namen suchen | `approvals_find_project_by_name` | Entfernt am 13. August 2026. `insights_find_id_by_name` stattdessen verwenden. Dieses Tool suchte Workfront-Projekte nach einer teilweisen Namensübereinstimmung im gesamten System. | Lesen |
| Projekte nach Besitzer abrufen | `approvals_get_projects_by_owner` | Entfernt am 13. August 2026. `insights_find_workfront_data` stattdessen verwenden. In diesem Tool wurden Workfront-Projekte aufgelistet, deren Besitzer der aufrufende Benutzer war. | Lesen |
| Aktuellen Benutzer abrufen | `approvals_get_current_user` | Entfernt am 13. August 2026. Dieses Tool hat die Workfront-Identität des aufrufenden Benutzers zurückgegeben, einschließlich Name, Benutzer-ID, Name des Home-Teams und ID des Home-Teams. Eine ähnliche Funktion finden Sie unter [Abrufen des aktuellen Benutzers](#insights-tools) unter den Insights-Tools. | Lesen |

## Planungstools

Produktanforderung: Workfront Planning

>[!IMPORTANT]
>
>* Um MCP mit Workfront Planning verwenden zu können, muss Ihr Unternehmen ein Workfront-Paket verwenden, das Adobe Workfront Planning enthält.

### Arbeitsbereiche

| Titel | Tool-Name | Funktion | Aktion |
| --- | --- | --- | --- |
| Arbeitsbereich abrufen | `planning_get_workspace` | Ruft vollständige Details eines Arbeitsbereichs nach ID oder Alias ab. | Lesen |
| Arbeitsbereichsliste abrufen | `planning_get_workspace_list` | Listet alle verfügbaren Arbeitsbereiche mit Cursor-basierter Paginierung auf. | Lesen |
| Arbeitsbereich erstellen | `planning_create_workspace` | Erstellt einen neuen leeren Arbeitsbereich zum Organisieren von Datensatztypen, Feldern und Daten. | Schreiben |
| Arbeitsbereich aus Vorlage erstellen | `planning_create_workspace_from_template` | Erstellt einen neuen Workspace, der mit einer vorhandenen Vorlage vorausgefüllt wurde. | Schreiben |
| Arbeitsbereich aktualisieren | `planning_update_workspace` | Aktualisiert teilweise einen Arbeitsbereich - Name, Beschreibung, Symbol, Abschnitte oder Eigentümer. | Schreiben |
| Arbeitsbereich löschen | `planning_delete_workspace` | Löscht dauerhaft einen Arbeitsbereich und alle zugehörigen Daten. | Schreiben |
| Arbeitsbereich in Vorlage konvertieren | `planning_convert_workspace_to_template` | Speichert einen vorhandenen Arbeitsbereich als wiederverwendbare Vorlage (Administrator erforderlich). | Schreiben |
| Workspace-Freigabe abrufen | `planning_get_workspace_sharing` | Gibt die aktuelle Freigabe- und Berechtigungskonfiguration für einen Arbeitsbereich aus. | Lesen |
| Workspace-Freigabe ändern | `planning_modify_workspace_sharing` | Aktualisiert, wer Zugriff auf einen Arbeitsbereich hat und auf welcher Berechtigungsebene. | Schreiben |

### Eintragstypen

| Titel | Tool-Name | Funktion | Aktion |
| --- | --- | --- | --- |
| Datensatztyp abrufen | `planning_get_record_type` | Ruft alle Details eines Datensatztyps ab, einschließlich der Felder und Ansichten. | Lesen |
| Erstellen von Eintragstypen | `planning_create_record_types` | Erstellt einen oder mehrere Datensatztypen in einem Workspace-Abschnitt. | Schreiben |
| Eintragstyp aktualisieren | `planning_update_record_type` | Aktualisiert teilweise den Namen, die Beschreibung, das Symbol oder die Farbe eines Datensatztyps. | Schreiben |
| Eintragstyp löschen | `planning_delete_record_type` | Löscht einen Datensatztyp und alle zugehörigen Datensätze, Felder und Ansichten dauerhaft. | Schreiben |
| Auflisten globaler Datensatztypen | `planning_list_global_record_types` | Listet alle zentral definierten (globalen) Datensatztypen auf, die für den aktuellen Benutzer sichtbar sind. | Lesen |
| Auflisten der hinzuzufügenden globalen Datensatztypen | `planning_list_addable_global_record_types` | Listet globale Datensatztypen auf, die einem bestimmten Arbeitsbereich hinzugefügt werden können. | Lesen |
| Globalen Datensatztyp zu Arbeitsbereich hinzufügen | `planning_add_global_record_type_to_workspace` | Verknüpft einen globalen Datensatztyp mit einem angegebenen Arbeitsbereich. | Schreiben |
| Globalen Eintragstyp aus Arbeitsbereich entfernen | `planning_remove_global_record_type_from_ws` | Hebt die Verknüpfung eines globalen Datensatztyps mit einem Arbeitsbereich auf und löscht alle Datensätze in diesem Arbeitsbereich. | Schreiben |
| Abrufen von externen Datensatzarbeitsbereichen | `planning_get_external_record_workspaces` | Findet heraus, welche Arbeitsbereiche und Datensatztypen mit einem bestimmten externen Datensatz verbunden sind. | Lesen |
| Datensatztyp-Freigabe abrufen | `planning_get_record_type_sharing` | Gibt die Freigabe und Berechtigungen für einen bestimmten Datensatztyp aus. | Lesen |
| Freigabe des Datensatztyps ändern | `planning_modify_record_type_sharing` | Aktualisiert, wer auf welchen Datensatztyp und welche Berechtigungsstufe zugreifen darf. | Schreiben |

### Einträge

| Titel | Tool-Name | Funktion | Aktion |
| --- | --- | --- | --- |
| Datensatz abrufen | `planning_get_record` | Ruft alle Details eines einzelnen Datensatzes nach ID ab. | Lesen |
| Datensätze suchen | `planning_search_records` | Durchsucht und filtert Datensätze innerhalb eines Datensatztyps. | Lesen |
| Masseneintragsaktionen | `planning_bulk_record_actions` | Erstellt, aktualisiert, löscht oder stellt mehrere Datensätze in einer Anfrage wieder her. | Schreiben |
| Verbindungsdatensatz erstellen | `planning_create_connection_record` | Erstellt einen neuen Datensatz in einem verbundenen externen System (z. B. einem Workfront-Projekt). | Schreiben |
| Reihenfolge der Einträge aktualisieren | `planning_update_records_order` | Ändert die Anzeigereihenfolge der Datensätze innerhalb eines Datensatztyps. | Schreiben |
| Datensatz-Änderungsprotokoll abrufen | `planning_get_record_change_log` | Gibt den Bearbeitungsverlauf auf Feldebene für einen Datensatz zurück. | Lesen |
| Datensatzfreigabe abrufen | `planning_get_record_sharing` | Gibt die Freigabekonfiguration für einen bestimmten Datensatz aus. | Lesen |
| Freigabe von Datensätzen ändern | `planning_modify_records_sharing` | Aktualisiert, wer auf einen oder mehrere Datensätze zugreifen kann und auf welcher Berechtigungsebene. | Schreiben |

### Felder

| Titel | Tool-Name | Funktion | Aktion |
| --- | --- | --- | --- |
| Feld abrufen | `planning_get_field` | Ruft vollständige Details und Schemawerte für ein Feld nach ID ab. | Lesen |
| Erstellen von Feldern | `planning_create_fields` | Fügt einem Datensatztyp mindestens ein Feld (Spalten) hinzu. | Schreiben |
| Feld aktualisieren | `planning_update_field` | Aktualisiert teilweise den Namen, die Beschreibung, die Optionen oder die Konfiguration eines Felds. | Schreiben |
| Feld löschen | `planning_delete_field` | Entfernt ein Feld und alle zugehörigen Daten dauerhaft aus einem Datensatztyp. | Schreiben |

### Ansichten

| Titel | Tool-Name | Funktion | Aktion |
| --- | --- | --- | --- |
| Ansicht abrufen | `planning_get_view` | Gibt vollständige Details einer Ansicht nach ID zurück. | Lesen |
| Ansicht erstellen | `planning_create_view` | Erstellt eine neue Tabelle, Timeline oder Kalenderansicht für einen Datensatztyp. | Schreiben |
| Ansicht aktualisieren | `planning_update_view` | Aktualisiert teilweise die Konfiguration, Filter oder Sortierung einer vorhandenen Ansicht. | Schreiben |
| Ansicht löschen | `planning_delete_view` | Löscht eine Ansicht dauerhaft (Datensätze sind nicht betroffen). | Schreiben |
| Ansicht freigeben | `planning_get_view_sharing` | Gibt die Freigabekonfiguration für eine bestimmte Ansicht aus. | Lesen |
| Ansichtsfreigabe ändern | `planning_modify_view_sharing` | Aktualisiert, wer auf welche Berechtigungsstufe Zugriff auf eine Ansicht hat. | Schreiben |

### Vorlagen

| Titel | Tool-Name | Funktion | Aktion |
| --- | --- | --- | --- |
| Vorlagenliste abrufen | `planning_get_template_list` | Listet alle verfügbaren Arbeitsbereichsvorlagen mit Zusammenfassungsinformationen auf. | Lesen |
| Vorlage abrufen | `planning_get_template` | Ruft alle Details einer bestimmten Vorlage nach ID ab. | Lesen |

### Suche und Dienstprogramme

| Titel | Tool-Name | Funktion | Aktion |
| --- | --- | --- | --- |
| Ressourcen durchsuchen | `planning_search_resources` | Sucht nach Arbeitsbereichen, Datensatztypen und Ansichten nach Namen. | Lesen |
| Daten zur Suchfreigabe | `planning_search_sharing_data` | Sucht Benutzende, Gruppen, Teams, Rollen und Unternehmen nach Namen für Freigabe und Berechtigungen. | Lesen |
| Benutzende suchen | `planning_search_users` | Sucht nach Benutzern mit Paginierungsunterstützung. | Lesen |

<div class="preview">

### Planungskalender

Die Tools beziehen sich auf die regionalen Feiertage und benutzerspezifischen Ereignisse von Planning im Abschnitt Datum und Uhrzeit von Setup.

| Titel | Tool-Name | Funktion | Aktion |
| ------- | ----------- | -------------- | -------- |
| Kalenderliste | Planning_GET_CALENDER_LIST | Gibt die Kalenderliste aus. | Lesen |
| Länder mit einem Urlaubskalender suchen | Planning_GET_HOLIDAY_COUNTRIES | Gibt die für Ferienkalender verfügbaren Länder aus. | Lesen |
| Urlaubsvorschau | Planning_Preview_Holidays | Zeigen Sie eine Vorschau der Feiertage an, bevor sie einem Kalender hinzugefügt werden. | Lesen |
| Feiertage suchen | Planning_GET_CALENDER_HOLIDAYS | Gibt die Feiertage in einem Kalender zurück. | Lesen |
| Kalender-Zeitleiste suchen | Planning_GET_CALENDER_TIMELINE | Gibt die Zeitleiste eines Kalenders zurück. | Lesen |
| Kalenderereignisse suchen | Planning_Search_Calendar_Events | Sucht nach Ereignissen in einem Kalender. | Lesen |
| Kalender erstellen | Planning_Create_Calendar | Erstellt einen Kalender. | Schreiben |
| Kalender aktualisieren | Planning_Update_Calendar | Aktualisiert einen Kalender. | Schreiben |
| Kalender löschen | Planning_Delete_Calendar | Löscht einen Kalender. | Schreiben |
| Kalenderereignisse erstellen | Planning_Create_Calendar_Events | Erstellt ein oder mehrere Kalenderereignisse. | Schreiben |
| Aktualisieren von Kalenderereignissen | Planning_Update_Calendar_Event | Aktualisiert ein Kalenderereignis | Schreiben |
| Kalenderereignisse löschen | Planning_Delete_Calendar_Events | Löscht ein oder mehrere Kalenderereignisse. | Schreiben |

</div>



## Workflow-Tools

Produktanforderung: Workfront Workflow

Workflow-Tools sind allgemeine Aktionen, die die KI-Agentenplattform für die Arbeit mit beliebigen Workfront-Objekten verwendet - Projekten, Aufgaben, Problemen, Stunden, Zuweisungen, Programmen, Portfolios usw.

### Objekte und Felder

| Titel | Tool-Name | Funktion | Aktion |
| --- | --- | --- | --- |
| Objekt erstellen | `workflow_create_any_object` | Erstellt ein neues Workfront-Objekt wie ein Projekt, eine Aufgabe, ein Problem, eine Stunde, eine Zuweisung, ein Programm oder ein Portfolio. | Schreiben |
| Objekt aktualisieren | `workflow_update_any_object` | Aktualisiert die Felder eines vorhandenen Objekts. Unterstützt auch das Verschieben einer Aufgabe oder eines Problems in ein anderes Projekt, das Konvertieren einer Aufgabe oder eines Problems in ein neues Projekt (oder ein Problem in eine Aufgabe) sowie das Festlegen von Aufgabenvorgängern (Abhängigkeiten). | Schreiben |
| Objekt löschen | `workflow_delete_any_object` | Löscht ein Workfront-Objekt nach ID. Erfordert eine explizite Benutzerbestätigung, bevor die Aktion ausgeführt wird. | Schreiben |
| Workflow-Dokumente lesen | `workflow_read_workflow_docs` | Lädt die Workfront Workflow-Dokumentation, einschließlich Handbüchern zur Tool-Nutzung und objektspezifischen Playbooks für Vorgänge. Dies ist der erste erforderliche Schritt vor dem Ausführen von Workflow-Aktionen. | Lesen |

### Funktionen der Objektwerkzeuge aktualisieren

Das Tool „Objekt aktualisieren“ ändert nicht nur die Feldwerte. Außerdem kann sie Arbeit zwischen Projekten verschieben, Arbeitselemente in neue Objekte hochstufen und Aufgabenabhängigkeiten verknüpfen.

#### Aufgabe oder Problem in ein anderes Projekt verschieben

Durch Verschieben wird ein Arbeitselement an Ort und Stelle neu übergeordnet. Das Objekt behält seine Identität und seine Links bei, es lebt nur in einem anderen Projekt oder einer anderen übergeordneten Aufgabe.

>[!NOTE]
>
>Beim Festlegen eines Projektfelds in einem einfachen Aktualisierungsfeld wird keine Aufgabe oder kein Problem verschoben. Verwenden Sie stattdessen die Funktion Verschieben .

* **Aufgabe verschieben**: Verschiebt die Aufgabe in ein Zielprojekt und optional unter eine übergeordnete Zielaufgabe.
* **Problem verschieben**: Verschiebt das Problem (Anfrage) in ein Zielprojekt.

Beispiel-Eingabeaufforderungen:

* „Aufgabe *Wireframes* in das Projekt *Neugestaltung der Mobile App* verschieben.“
* „Verschieben Sie diese Anfrage in das Projekt *Launch4*.“

#### Anfrage oder Aufgabe in ein Projekt konvertieren

>[!NOTE]
>
>Die Konvertierung erzeugt ein neues -Objekt. Das Quellelement wird im Prozess verwendet.

* **Aufgabe in ein Projekt konvertieren**: Erstellt ein neues Projekt aus der Aufgabe. Sie können optional die benutzerdefinierten Daten der Aufgabe kopieren und das neue Projekt auf einer Projektvorlage basieren.
* **Problem (Anfrage) in ein Projekt konvertieren**: Erstellt ein neues Projekt auf Basis des Problems. Sie können optional die benutzerdefinierten Daten des Problems kopieren, die nativen Feldwerte kopieren und eine Projektvorlage anwenden.
* **Problem (Anfrage) in eine Aufgabe konvertieren**: Erstellt eine Aufgabe für ein vorhandenes Projekt ausgehend vom Problem.

Jede Konvertierung gibt das neu erstellte -Objekt zusammen mit einem Link zurück, damit Sie es direkt in Workfront öffnen können.

Beispiel-Eingabeaufforderungen:

* „Konvertieren Sie die Aufgabe *Website-Aktualisierung* mithilfe unserer Standardvorlage in ein Projekt mit dem Namen *Website-Aktualisierung 2026*.“
* „Diese Anfrage in ein Projekt umwandeln und über die benutzerdefinierten Felder kopieren.“

#### Festlegen von Aufgabenvorgängern (Abhängigkeiten)

Sie können die Vorgänger einer Aufgabe definieren. Vorgänger unterstützen die folgenden Abhängigkeitstypen plus optionaler Verzögerungszeit:

* **Start beenden (FS)**: Die Aufgabe beginnt, wenn ihr Vorgänger abgeschlossen ist. (Standard)
* **Start-Start (SS)**: Die Aufgabe beginnt, wenn ihr Vorgänger beginnt.
* **Beenden-Beenden (FF)**: Die Aufgabe wird beendet, wenn ihr Vorgänger abgeschlossen ist.
* **Start-Ende (SF)**: Die Aufgabe wird beendet, wenn ihr Vorgänger beginnt.

Sie können eine Verzögerung (eine Verzögerung) oder einen Lead (eine negative Verzögerung) in Arbeitstagen hinzufügen, mehrere Vorgänger für eine einzelne Aufgabe verketten und auf eine Aufgabe in einem anderen Projekt verweisen.

Beispiel-Eingabeaufforderungen:

* „Make *development* start after *Design* findes.“
* „Legen Sie *QA* so fest, dass sie mit einer Verzögerung von zwei Tagen beginnt, wenn die *Entwicklung* beginnt.“
* „Fügen Sie #3 und #5 als Vorgänger von *Launch* hinzu.“

### Kommentare

| Titel | Tool-Name | Funktion | Aktion |
| --- | --- | --- | --- |
| Kommentare zur Abfrage | `comment-stream_query_comments` | Kommentare nach Objekt-ID mit Paginierung abfragen. | Lesen |
| Kommentar abrufen | `comment-stream_get_comment` | Erhalten Sie einen einzelnen Kommentar nach ID. | Lesen |
| Anzahl der Kommentare abrufen | `comment-stream_get_comments_count` | Ermittelt die Gesamtzahl der Kommentare auf oberster Ebene für ein Objekt. | Lesen |
| Kommentar erstellen | `comment-stream_create_comment` | Erstellen Sie einen neuen Kommentar zu einem Objekt. | Schreiben |
| Antwort erstellen | `comment-stream_create_reply` | Erstellen einer Antwort auf einen vorhandenen Kommentar. | Schreiben |
| Kommentar aktualisieren | `comment-stream_update_comment` | Aktualisieren eines vorhandenen Kommentars oder einer vorhandenen Antwort. | Schreiben |
| Kommentar löschen | `comment-stream_delete_comment` | Löschen eines Kommentars anhand seiner ID. | Schreiben |
| Reaktion hinzufügen | `comment-stream_add_reaction` | Fügen Sie einem Kommentar eine Reaktion (wie ) hinzu. | Schreiben |
| Reaktion entfernen | `comment-stream_remove_reaction` | Eine Reaktion (wie) aus einem Kommentar entfernen. | Schreiben |

### Insights-Tools

Produktanforderung: Workfront Workflow oder Workfront Planning.

Insights-Tools rufen Informationen zu Workfront-Objekten ab.

>[!NOTE]
>
>Die Insights-Daten sind nahezu in Echtzeit, mit einem SLA von bis zu etwa 15 Minuten. In Workfront durchgeführte Änderungen werden möglicherweise nicht sofort in den Insights-Ergebnissen angezeigt.

| Titel | Tool-Name | Funktion | Aktion |
| --- | --- | --- | --- |
| Dokumente lesen | `insights_read_docs` | Laden Sie die Workfront-Playbook- oder Domain-Dokumentation, z. B. Bedingungen, Status, Daten oder Feldpfade. Dies ist der erste erforderliche Schritt vor der Datenabfrage. | Lesen |
| Aktuellen Benutzer abrufen | `insights_get_current_user` | Rufen Sie Ihre eigene Workfront-Identität ab, einschließlich Name, ID und URL. | Lesen |
| Felder suchen | `insights_search_fields` | Suchen Sie nach verfügbaren Feldern (Standard und Benutzerdefiniert) zu Projekten, Aufgaben, Problemen, Benutzern, Portfolios, Teams usw. | Lesen |
| Abrufen von Feldpfaden | `insights_get_field_paths` | Auflösen von Punktnotation-Feldpfaden für Entitäten, die vom Datenabfrage-Tool benötigt werden. | Lesen |
| ID nach Namen suchen | `insights_find_id_by_name` | Suchen Sie die ID eines beliebigen Workfront-Objekts nach Namen, z. B. Projekte, Aufgaben, Benutzer, Portfolios usw. | Lesen |
| Workfront-Daten suchen | `insights_find_workfront_data` | Workfront-Daten suchen, filtern, zählen, sortieren und aggregieren. Dies ist das wichtigste Abfrage- und Berichts-Tool. | Lesen |
| Objekt zusammenfassen | `insights_summarize_object` | Abrufen und Zusammenfassen eines einzelnen Workfront-Objekts nach ID. | Lesen |
| Entitäten auflisten | `insights_list_entities` | Listet alle Workfront-Objekttypen auf, die für Abfragen verfügbar sind. | Lesen |
| Benutzende suchen | `insights_search_users` | Suchen Sie Personen in Ihrer Workfront-Instanz anhand des Namens. Geben Sie einen vollständigen oder teilweisen Namen ein und kehren Sie zu den oberen übereinstimmenden Benutzern zurück. Dies kann optional auch KI-Collaborator-„Bots“ neben regulären Benutzern enthalten. | Lesen |

## Feedback-Tools

Produktanforderung: Workfront Workflow oder Workfront Planning.

<span class="preview">Mit Feedback-Tools können Sie Ihre Erfahrungen mit dem Workfront MCP-Server direkt über Ihre KI-Agentenplattform melden.</span>

| Titel | Tool-Name | Funktion | Aktion |
| --- | --- | --- | --- |
| <span class="preview">Feedback geben</span> | <span class="preview">`share_feedback`</span> | <span class="preview">Zeichnet Ihre gemeldeten Sentiment-Daten und die Ereignisse während des Gesprächs auf, sodass die MCP-Tools von Workfront verbessert werden können. Wird nur verwendet, wenn Sie ausdrücklich darum bitten, Feedback zu geben (z. B. „Feedback geben“ oder „Fehler melden„).</span> | <span class="preview">Write</span> |

## Reporting-Tools

Produktanforderung: Alle Kunden

<!--

### Boards

| Title | Tool name | What it does | Action |
| --- | --- | --- | --- |
| Get board | `boards_get_board` | Fetches board data at varying detail levels. | Read |
| Get card | `boards_get_card` | Fetches a single card by board ID and card ID. | Read |
| Create card | `boards_create_card` | Creates a new card on a board in a given column. | Write |
| Update card | `boards_update_card` | Updates a card, including scalar fields, moves, archive state, tags, members, or disconnecting it from Workfront. | Write |
| Connect card | `boards_connect_card` | Creates a Workfront task or issue and links it to a card. | Write |
| Create board tag | `boards_create_board_tag` | Creates a new tag in a board's tag catalog. | Write |
| Create checklist item | `boards_create_checklist_item` | Adds a checklist item or subtask to a card. | Write |
| Update checklist item | `boards_update_checklist_item` | Updates a checklist item's name, description, due date, status, or estimate. | Write |
| Delete checklist item | `boards_delete_checklist_item` | Deletes a checklist item from its parent card. | Write |
| Create column | `boards_create_column` | Adds a new plain column to a board. | Write |
| Update column | `boards_update_column` | Renames a board column. | Write |
| Delete column | `boards_delete_column` | Deletes a board column, moving cards first if needed. | Write |
| Create board | `boards_create_board` | Creates a new basic board, optionally inside a workspace. | Write |

-->

### Dashboards für die Arbeitsfläche

Mit den Tools für Arbeitsflächen-Dashboards können Sie über den Chat Arbeitsflächen-Dashboards erstellen und verwalten. Beschreiben Sie den gewünschten Bericht in einfacher Sprache, und die KI-Agentenplattform erstellt das Dashboard und die Widgets für Sie, indem Sie Ihre Workfront-Daten verwenden.

| Titel | Tool-Name | Funktion | Aktion |
| --- | --- | --- | --- |
| Auflisten von Dashboards | `reporting_relist_dashboards` | Listet die für Sie sichtbaren Reporting-Dashboards auf. Unterstützt die `view` Werte `"my"`, `"shared"`, `"all"` und `"favorites"`. Gibt nur Dashboard-Metadaten zurück, einschließlich einer URL zum Öffnen jedes Dashboards. | Lesen |
| Dashboard abrufen | `reporting_get_dashboard` | Ruft ein Arbeitsflächen-Dashboard nach ID ab, einschließlich Metadaten, Layout, Eingabeaufforderungen, Filter und Widget-IDs. Widget-Daten sind nicht hydriert. | Lesen |
| Widget abrufen | `reporting_get_widget` | Ruft eine Widget-Shell und ihre reduzierte Inhaltskonfiguration ab. Feldverweise werden als `{id, label, dataType}` zurückgegeben, damit sie direkt in den `reporting_update_*_widget`-Tools wiederverwendet werden können. Unterstützte Inhaltstypen sind „Table“, „KPI“ und „MultiSeries“. | Lesen |
| Dashboard erstellen | `reporting_create_dashboard` | Erstellt ein leeres Reporting-Dashboard. Gibt das vollständige erstellte Dashboard zurück, einschließlich ID, Titel, Beschreibung, Währung, Ersteller-ID, Erstellungsdatum und leeres Widget, Eingabeaufforderung und Filtersammlungen. | Schreiben |
| Dashboard aktualisieren | `reporting_update_dashboard` | Aktualisiert teilweise den Titel, die Beschreibung, die Währung, die Eingabeaufforderung, den Filter und die Layout-Einstellungen pro Widget `ignoreDashboardFilters`. Ausgelassene Felder bleiben unverändert und Eingabeaufforderung und Filter werden vollständig ersetzt, wenn sie angegeben werden. | Schreiben |
| Tabellen-Widget erstellen | `reporting_create_table_widget` | Erstellt ein Tabellen-Widget und dessen Berichtskonfiguration in einem Dashboard. Gibt das vollständig erstellte Widget in der reduzierten `get_widget`-Form zurück. | Schreiben |
| Tabellen-Widget aktualisieren | `reporting_update_table_widget` | Aktualisiert ein vorhandenes Tabellen-Widget und seine Berichtskonfiguration. Ersetzt die gespeicherte Tabellenkonfiguration, einschließlich Spalten, Buckets, Zeilenbegrenzung, Beschriftung, Beschreibung, Bedingung und Run-as-User-Einstellungen. | Schreiben |
| KPI-Widget erstellen | `reporting_create_kpi_widget` | Erstellt ein KPI-Widget und dessen Berichtskonfiguration in einem Dashboard. Gibt das vollständig erstellte Widget in der reduzierten `get_widget`-Form zurück. | Schreiben |
| KPI-Widget aktualisieren | `reporting_update_kpi_widget` | Aktualisiert ein vorhandenes KPI-Widget und dessen Berichtskonfiguration. `fieldId` und `aggregation` sind erforderlich, und der zugrunde liegende Bericht wird vollständig ersetzt. | Schreiben |
| Diagramm-Widget erstellen | `reporting_create_chart_widget` | Erstellt ein Diagramm-Widget und dessen Berichtskonfiguration. Unterstützte Diagrammtypen sind BALKEN, SPALTEN, LINIEN und TORTEN, einschließlich SIMPLE, MULTI_SERIES und STACKED-Varianten, sofern unterstützt. | Schreiben |
| Diagramm-Widget aktualisieren | `reporting_update_chart_widget` | Aktualisiert ein vorhandenes Diagramm-Widget und seine Berichtskonfiguration. `aggregationFieldId`, `aggregationType`, `groupByFields` und `chartType` sind erforderlich, und der zugrunde liegende Bericht wird vollständig ersetzt. | Schreiben |
| Widget kopieren | `reporting_copy_widget` | Kopiert ein vorhandenes Widget in dasselbe Dashboard oder in ein anderes Dashboard und dupliziert damit das Widget und seine Berichtskonfiguration. | Schreiben |
| Dashboard kopieren | `reporting_copy_dashboard` | Kopiert ein Dashboard in ein neues Dashboard, einschließlich seiner Widgets und Berichtskonfigurationen. Sie können optional nur eine Untergruppe von Widgets kopieren und auswählen, ob die Eingabeaufforderung und der Filter einbezogen werden sollen. | Schreiben |
| Objekt löschen | `reporting_delete_object` | Löscht dauerhaft ein Reporting-Dashboard und alle zugehörigen Widgets oder ein einzelnes Widget. Diese Aktion kann nicht rückgängig gemacht werden. | Schreiben |

## So werden Tools aktualisiert

Wenn Adobe eine neue Version des Workfront MCP-Servers veröffentlicht, verwendet die KI-Agentenplattform automatisch den aktualisierten Toolsatz.

Die Werkzeugliste wird festgelegt, wenn die Verbindung beginnt. Wenn sich die Produktberechtigungen Ihres Unternehmens ändern, wird die aktualisierte Toolliste angezeigt, wenn Sie das nächste Mal eine neue Verbindung zum Workfront MCP-Server herstellen.



## Intent-Telemetrie

Der Workfront MCP-Server verfolgt die Benutzerinteressen von Kunden. Die erfassten Absichtsdaten dienen allgemeinen Telemetriedaten und werden nur für den Zweck eines Benutzers erfasst, da sie sich auf das Workfront-Produkt beziehen. Die Prompt-Intent-Telemetrie wird nur verwendet, um bestehende MCP-Tools zu verbessern, um genauere Antworten zu erhalten.

Benutzer können die Telemetriesammlung deaktivieren, indem sie sich an den Support wenden, um eine Anfrage zu stellen.


