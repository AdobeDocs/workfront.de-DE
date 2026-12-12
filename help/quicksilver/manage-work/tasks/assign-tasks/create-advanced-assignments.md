---
product-area: projects;user-management
navigation-topic: assign-tasks
title: Erweiterte Zuweisungen erstellen
description: Sie können Aufgaben- oder Problemzuweisungen mithilfe von „Erweiterte Zuweisungen“ verwalten.
author: Lisa
feature: Work Management, Resource Management
role: User
exl-id: 09780f78-4eb8-404d-859b-d066d462776d
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
autotag-review: '2026-06-18T17:43:58.800Z'
TQID: 'https://experienceleague.adobe.com/qZvXwTMlCd5p08duYVqbyHpkML4oXtbijHuCzlukywg'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: e14a7f57-c82c-4874-a495-5d036cbbdc3d
    internal-label: Resource management
subfeature_v2:
  - id: b91c0848-76c4-4da4-8b81-3aade0518dd0
    internal-label: Tasks
  - id: ce22a157-dd2c-405f-b740-c2f204bb4c1a
    internal-label: Timesheets
  - id: f0dd7b45-76b5-49d4-afe3-39f436b6fbd3
    internal-label: Projects
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 1e6380b0422efdd98449ab1e74cadb4f330917f1
workflow-type: tm+mt
source-wordcount: '3507'
ht-degree: 1%
---
# Erstellen erweiterter Arbeitsaufträge

<!-- Audited: 11/2025-->

<!--remove the bullet indicated when we get rid of the new/old experience of editing tasks-->


<!--
<div class="preview"> 

The highlighted information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. The same features will also be available in the Production environment for all customers starting with  a week from the Preview release.      

For more information, see [Interface modernization](/help/quicksilver/product-announcements/product-releases/interface-modernization/interface-modernization.md).  

</div>
-->

Sie können Aufgaben- oder Problemzuweisungen mithilfe von „Erweiterte Zuweisungen“ verwalten.

Sie können bei erweiterten Zuweisungen die folgenden Zuweisungsinformationen anpassen:

* Weisen Sie der Aufgabe oder dem Problem Benutzer zu (dies kann außerhalb einer erweiterten Zuweisung erfolgen).
* Anpassen und Verteilen der Anzahl der Stunden, die jedem Zugewiesenen zugewiesen werden.
* Legen Sie fest, welcher Benutzer als Eigentümer oder Primärer Bevollmächtigter der Aufgabe oder des Problems bestimmt werden soll.
* Geben Sie an, welche Rolle jeder Benutzer bei der Arbeit an der Aufgabe oder dem Problem erfüllt.
* Fügen Sie Abrechnungs- und Kostensatzinformationen auf Zuordnungsebene hinzu.
* Überprüfen Sie für jede Zuweisung die folgenden Details: Geplante Stunden, Gesamtkosten und Gesamtumsatz.

>[!NOTE]
>
>Wenn Sie Benutzende einer Arbeit zuweisen, wirkt sich ihre Verfügbarkeit entsprechend den Zeitplänen auf die geplanten und erwarteten Termine von Aufgaben und Problemen aus. Weitere Informationen zu Zeitplänen finden Sie unter [Erstellen eines Zeitplans](../../../administration-and-setup/set-up-workfront/configure-timesheets-schedules/create-schedules.md).

## Zugriffsanforderungen

+++ Erweitern, um die Zugriffsanforderungen für die in diesem Artikel beschriebene Funktionalität anzuzeigen.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>Adobe Workfront-Paket</td> 
   <td> <p>So fügen Sie Abrechnungs- und Kostensätze für Aufgabenzuweisungen hinzu und verwenden die erweiterte Suche: Workflow-Ultimate</p> <p>So erstellen Sie erweiterte Zuweisungen: Beliebiges Workfront- oder Workflow-Paket</p></td> 
  </tr> 
  <tr> 
   <td>Adobe Workfront-Lizenz</td> 
   <td> <p>Standard</p>
   <p>Work oder höher</p>
   </td> 
  </tr> 
  <tr> 
   <td role>Konfigurationen der Zugriffsebene</td> 
   <td> <p>Zugriff auf Aufgaben und Probleme bearbeiten</p>  </td> 
  </tr> 
  <tr> 
   <td>Objektberechtigungen</td> 
   <td> <p>Mitwirken an oder höhere Berechtigungen für die Aufgabe oder das Problem</p></td> 
  </tr> 
 </tbody> 
</table>

Weitere Informationen finden Sie unter [Zugriffsanforderungen](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md) in der Dokumentation zu Workfront.

+++

## Bereiche von Adobe Workfront, in denen Sie erweiterte Zuweisungen vornehmen können

In diesem Artikel wird beschrieben, wie Sie in der Kopfzeile der Aufgabe oder des Problems auf erweiterte Zuweisungen zugreifen können.

Darüber hinaus können Sie in den folgenden Bereichen von Workfront erweiterte Zuweisungen vornehmen:

* In Listen und Berichten, wenn das Feld „Zuweisungen“ in der Ansicht angezeigt wird.
* Im Abschnitt Arbeitsaufträge beim Bearbeiten einer Aufgabe. Weitere Informationen finden Sie unter [Aufgaben bearbeiten](../../../manage-work/tasks/manage-tasks/edit-tasks.md). <!--When we remove the old/ new experience: take this bullet out completely; in the new Edit Task experience, this is no longer possible-->
* In der Aufgaben- oder Problem-Kopfzeile im Bereich Zuweisungen .
* Im Workload Balancer. Weitere Informationen finden Sie unter [Arbeiten manuell über den Workload-Balancer zuweisen](../../../resource-mgmt/workload-balancer/assign-work-in-workload-balancer-manually.md).

Das Erstellen erweiterter Zuweisungen hängt davon ab, welches Workfront-Paket Ihr Unternehmen erworben hat.

## Erweiterte Zuweisungen für Workflow-Ultimate-Pakete erstellen

Dieses Layout für erweiterte Zuweisungen gilt nur für Aufgaben. Informationen zu Problemen finden Sie im Abschnitt [Erstellen erweiterter Zuweisungen für alle anderen Pakete](#create-advanced-assignments-for-all-other-packages) in diesem Artikel.

>[!NOTE]
>
>Das alte Erlebnis Erweiterte Zuweisungen ist die Standardeinstellung. Sie müssen das neue Erlebnis manuell über die Schaltfläche oben rechts im Fenster Erweiterte Zuweisungen aktivieren.
>Weitere Informationen zum alten Erlebnis finden Sie im Abschnitt [Erstellen erweiterter Zuweisungen für alle anderen Pakete](#create-advanced-assignments-for-all-other-packages) in diesem Artikel.

1. Wechseln Sie zu dem Projekt, dem Sie eine Aufgabe zuweisen möchten.
1. Klicken Sie im linken Bedienfeld auf **Aufgaben** oder **Probleme** und klicken Sie dann auf den Namen einer Aufgabe in der Liste.

   >[!TIP]
   >
   >Erweiterte Zuweisungen können direkt in der Aufgabenliste vorgenommen werden. Klicken Sie in das Feld **Arbeitsaufträge** in derselben Zeile wie die Aufgabe und anschließend unten in der Liste auf **Erweitert** oder auf das Symbol **Personen** in der oberen rechten Ecke des Arbeitsauftragsfelds, um das Fenster „Erweiterte Arbeitsaufträge“ zu öffnen. Fahren Sie mit Schritt 5 fort, um mit dem Erstellen erweiterter Zuweisungen fortzufahren.
   >![Klicken Sie auf Erweitert oder auf das Personen-Symbol](assets/access-aa-from-lists.png)

1. Klicken Sie im Feld **Arbeitsaufträge** in der Kopfzeile der Aufgabe auf **Zuweisen zu**

   ODER

   Klicken Sie auf einen der zugewiesenen Namen, wenn die Aufgabe bereits zugewiesen ist.

1. Klicken Sie auf **Erweitert**.

   ![Auf Erweitert klicken](assets/assignments-from-task-header-0825.png)

   Das Fenster Erweiterte Zuweisungen wird geöffnet.

   ![Fenster „Erweiterte Zuweisungen“](assets/advanced-assignments-031826.png)

1. Überprüfen Sie die Informationen zur Aufgabendauer nach Bedarf. Diese Felder sind alle schreibgeschützt unter Erweiterte Zuweisungen, und Sie können sie in der Aufgabe aktualisieren.

   Informationen zur Aufgabendauer, zu den Dauertypen, den Zeiteinheiten und den geplanten Stunden finden Sie unter [Übersicht über die Aufgabendauer und den Dauertyp](/help/quicksilver/manage-work/tasks/taskdurtn/task-duration-and-duration-type.md).

   >[!NOTE]
   >
   >Wenn eine Datenspalte, die Sie anzeigen möchten, nicht angezeigt wird, können Sie sie hinzufügen. Siehe [Hinzufügen und Entfernen von Spalten in der Liste „Erweiterte Zuweisungen“](#add-and-remove-columns-on-the-advanced-assignments-list) weiter unten.

1. (Optional) Select **Stunden**, **FTE** oder **Prozentsatz** für die Anzeige der Zuweisungen.

   Sie können sehen, wie viel einem Benutzer in geplanten Stunden, als Prozentsatz seiner Kapazität oder in VZÄ (Vollzeitäquivalent, Skala 0-1) zugewiesen wird. Die Standardeinstellung ist Stunden.

   Informationen zu FTE finden Sie unter [Voreinstellungen für die Ressourcenverwaltung konfigurieren](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/configure-resource-mgmt-preferences.md).

1. Klicken Sie auf **Neue Zeile**, um der Aufgabe eine Zuweisung hinzuzufügen.

1. Klicken Sie in die Spalte **Verantwortlicher**, um einen Benutzer oder ein Team hinzuzufügen. Geben Sie den Namen des Benutzers oder Teams ein und klicken Sie auf den Namen, wenn er in der Dropdown-Liste angezeigt wird.

   >[!NOTE]
   >
   >Wenn der Name ein Sonderzeichen enthält, müssen Sie dieses in das Suchfeld einschließen.

   Wenn Sie einen Benutzer hinzufügen, der über ein primäres Aufgabengebiet verfügt, wird das Feld **Rolle des Verantwortlichen** ausgefüllt.

   Wenn dem/der Benutzenden Attribute seinem/ihrem Profil zugewiesen sind, werden die Attribute bei der Aufgabenzuweisung ausgefüllt.

1. Um ein Aufgabengebiet hinzuzufügen, wenn Sie den Benutzer nicht kennen, der an der Aufgabe arbeiten wird, klicken Sie in die Spalte **Rolle des Verantwortlichen**. Geben Sie den Namen des Aufgabengebiets ein und klicken Sie auf den Namen, wenn er in der Dropdown-Liste angezeigt wird.

   >[!NOTE]
   >
   >Wenn der Name ein Sonderzeichen enthält, müssen Sie dieses in das Suchfeld einschließen.

   Wenn dem Aufgabengebiet Attribute aus der Tarifkarte eines Projekts zugewiesen sind, werden die Attribute in der Aufgabenzuweisung ausgefüllt.

   Wenn Sie einen Benutzer später über das Feld Bevollmächtigter zuweisen, folgt die einfache Suche diesem Algorithmus:

   * Vollständige Übereinstimmung: Aufgabengebiet und alle Attribute
   * Teilweise Übereinstimmung: Aufgabengebiet und einige Attribute
   * Nur Übereinstimmung bei Aufgabengebieten

   Weitere Informationen zur erweiterten Suche finden Sie unter [Verwenden der erweiterten Suche](#use-the-advanced-search) in diesem Artikel.

1. (Optional) Fügen Sie weitere Verantwortliche in neuen Zeilen hinzu, um der Aufgabe mehrere Ressourcen hinzuzufügen.

   >[!TIP]
   >
   >* Sie können mehrere Benutzer, Aufgabengebiete oder Teams zuweisen. Sie können nur aktive Benutzer, Aufgabengebiete und Teams zuweisen. Pro Aufgabe sind maximal 200 Beauftragte zulässig.
   >
   >
   >* Beachten Sie beim Hinzufügen einer Benutzerzuweisung den Avatar, die Primäre Rolle des Benutzers oder seine E-Mail-Adresse, um zwischen Benutzern mit identischen Namen zu unterscheiden.
   >Benutzende müssen mindestens einem Aufgabengebiet zugeordnet sein, damit sie es beim Hinzufügen anzeigen können.
   >Die Einstellung Kontaktinformationen anzeigen muss in Ihrer Zugriffsebene aktiviert sein, damit Benutzer die E-Mails von Benutzern anzeigen können. Weitere Informationen finden Sie unter [Benutzern Zugriff gewähren](../../../administration-and-setup/add-users/configure-and-grant-access/grant-access-other-users.md).
   >
   >
   >* Wenn ein(e) Benutzende(r), ein Aufgabengebiet oder ein Team zugewiesen wurde, bevor sie/er deaktiviert wurden, bleiben sie/sie dem Arbeitselement zugewiesen. In diesem Fall empfehlen wir Folgendes:
   >   
   >   * Weisen Sie das Arbeitselement den aktiven Ressourcen neu zu.
   >   * Verknüpfen Sie die Benutzer in einem deaktivierten Team mit einem aktiven Team und weisen Sie das Arbeitselement dem aktiven Team zu.

1. Um einen Verantwortlichen als Aufgabenbesitzer zu markieren, aktivieren Sie das Kontrollkästchen für die Zeile und klicken Sie auf **Primär festlegen** in der Aktionsleiste am unteren Rand des Fensters Erweiterte Zuweisungen.

   Standardmäßig markiert Workfront den ersten Benutzer oder das erste Aufgabengebiet, das Sie einer Aufgabe zuweisen, als Eigentümer oder Primäre Zuweisung. Ein Team kann nicht zum Primären Aufgabenbesitzer bestimmt werden.

   Wenn der Primäre Aufgabenbesitzer nicht angezeigt wird, können Sie die Spalte **Ist Primär** zur Tabelle hinzufügen.

   >[!IMPORTANT]
   >
   >Je nachdem, wie der Workfront-Administrator oder der Gruppenadministrator Ihre Projektvoreinstellungen eingerichtet hat, kann Workfront den Zeitplan des Aufgabenbesitzers verwenden, um den Zeitplan der Aufgabe zu berechnen, wenn mehrere Benutzende der Aufgabe zugewiesen sind. Informationen zu mehreren Aufgabenzuweisungen finden Sie im Abschnitt [Überlegungen zu mehreren Zuweisungen zu Aufgabengebieten, Teams und Benutzern](/help/quicksilver/manage-work/tasks/assign-tasks/assign-tasks.md#considerations-for-multiple-assignments-to-job-roles-teams-and-users) im Artikel [Aufgaben zuweisen](../../../manage-work/tasks/assign-tasks/assign-tasks.md).

1. Geben Sie für jeden Benutzer in der Spalte **Verantwortlicher** die folgenden Informationen an:

   * (Optional) **Aufgabengebiet für die Fakturierung**: Suchen Sie nach dem Aufgabengebiet für die Fakturierung für diesen spezifischen Bevollmächtigten und diese Aufgabe und wählen Sie es aus.

     Das Aufgabengebiet für die Fakturierung wird nur für diesen Arbeitsauftrag verwendet und nicht automatisch auf die anderen Arbeitsaufträge des Benutzers angewendet. Das Aufgabengebiet einer Benutzerin oder eines Benutzers ist beispielsweise Designer, in einer Aufgabe agiert sie jedoch als Senior Designer und der Abrechnungssatz sollte dies widerspiegeln. Das Aufgabengebiet für die Fakturierung gilt nur für Benutzer und kann nicht für andere Aufgabengebiete verwendet werden.

     Wenn ein Aufgabengebiet für die Fakturierung auf die Benutzerzuordnung angewendet wird, kann in Abrechnungs- und Umsatzberechnungen der mit dem Aufgabengebiet für die Fakturierung verknüpfte Satz anstelle der Sätze für Benutzer oder Aufgabengebiet verwendet werden.

     Ein Aufgabengebiet auf Projektebene für die Fakturierung kann auch für einen Benutzer festgelegt werden, wobei dieser Wert für alle Zuweisungen des Benutzers zu diesem Projekt verwendet wird.

     Weitere Informationen finden Sie unter [Aufgabengebiet für Abrechnung einrichten](/help/quicksilver/manage-work/projects/project-finances/set-up-job-role-for-billing.md).

   * **Zuordnung**: Wenn der Dauertyp einer Aufgabe „Einfach“ ist, geben Sie die Anzahl der Stunden an, die jeder Benutzer oder jedes Aufgabengebiet der Aufgabe zugewiesen werden soll. Die Summe aller zugewiesenen Stunden für jeden Benutzer ist gleich der Zahl im Feld **Geplante Stunden** oben im Fenster Erweiterte Zuweisungen. Geben Sie in allen anderen Fällen den Prozentsatz der Zeit (oder Zuordnung) an, die der Beauftragte für die Lösung der Aufgabe aufwenden soll.

     >[!TIP]
     >
     >Nachdem Sie die Zuweisungen für Aufgaben manuell geändert haben, werden die geplanten Stunden der Aufgaben möglicherweise entsprechend aktualisiert. Beachten Sie, dass Sie die Zuweisungen für Teams, die Aufgaben zugewiesen sind, nicht manuell ändern können. Weitere Informationen finden Sie im Abschnitt [Aktualisieren der geplanten Stunden für die Aufgabe bei der Verwaltung von Benutzerzuweisungen](/help/quicksilver/manage-work/tasks/task-information/planned-hours.md#update-task-planned-hours-when-managing-user-allocations) im Artikel [Übersicht über die geplanten Stunden](/help/quicksilver/manage-work/tasks/task-information/planned-hours.md).

   * **Attribute**: Alle für den Benutzer verfügbaren Attribute werden in den Attributfeldern angezeigt. Der Administrator richtet die Attribute ein und sie werden dem Benutzerprofil hinzugefügt oder mit einem Aufgabengebiet in einer Tarifkarte verknüpft. Weitere Informationen finden Sie unter [Tarifattribute definieren](/help/quicksilver/administration-and-setup/manage-enterprise-operations/define-rate-attributes.md) und [Benutzerprofil bearbeiten](/help/quicksilver/administration-and-setup/add-users/create-and-manage-users/edit-a-users-profile.md).

     Attribute sind derzeit bei Benutzerzuweisungen schreibgeschützt. Sie können für Aufgabengebiete bearbeitet werden.

   * **Kurswährung**: Die Währung für die Abrechnungs- und Kostensätze wird standardmäßig aus dem Projekt übernommen, Sie können jedoch die Währung für diese Zuweisung ändern.

   * (Optional) **Abrechnungssatz**: Der Abrechnungssatz kann aus anderen Bereichen des Systems stammen, z. B. Tarifkarten. Weitere Informationen finden Sie unter [Übersicht über die Umsatz- und Kostenhierarchie](/help/quicksilver/manage-work/projects/project-finances/overview-revenue-cost-hierarchy.md). Sie können den Abrechnungssatz für diese spezifische Zuweisung in diesem Feld manuell überschreiben. Außerdem werden alle anderen Sätze für den Benutzer in den Umsatzberechnungen überschrieben.
   * (Optional) **Kostensatz**: Der Kostensatz kann aus anderen Bereichen des Systems stammen. Weitere Informationen finden Sie unter [Übersicht über die Umsatz- und Kostenhierarchie](/help/quicksilver/manage-work/projects/project-finances/overview-revenue-cost-hierarchy.md). Sie können den Kostensatz für diese spezifische Zuweisung in diesem Feld manuell überschreiben. Außerdem werden alle anderen Sätze für den Benutzer in Kostenberechnungen überschrieben.
   * **Ist fakturierbar**: Select verwendet diese Option, um die Zuweisung in Finanzberechnungen einzubeziehen. Deaktivieren Sie diese Option, um die Zuordnung aus Finanzberechnungen auszuschließen.

     Dieses Feld ist standardmäßig für alle Zuweisungen aktiviert, wenn die Aufgabe über einen Umsatztyp verfügt.

1. (Optional) Um Zuweisungsdaten nach Datum für einen Benutzer oder eine Rolle anzuzeigen, wählen Sie die Tabellenzeile aus und klicken Sie auf **Nach Datum anzeigen** in der Aktionsleiste am unteren Rand des Fensters „Erweiterte Zuweisungen“. Weitere Informationen finden Sie unter [Zuweisungsdaten nach Datum anzeigen](#view-assignment-data-by-dates) in diesem Artikel.
1. (Optional) Um eine oder mehrere Zuweisungen aus der Liste zu löschen, aktivieren Sie das Kontrollkästchen für jede Zeile und klicken Sie auf **Löschen** in der Aktionsleiste am unteren Rand des Fensters „Erweiterte Zuweisungen“.
1. Klicken Sie auf **Speichern** oder **Speichern und schließen**, wenn Sie mit der Bearbeitung der erweiterten Zuweisungen fertig sind.

### Hinzufügen und Entfernen von Spalten in der Liste „Erweiterte Zuweisungen“

Felder müssen vorhanden sein, bevor Sie sie der Liste hinzufügen können.

1. Klicken Sie oben rechts in der Liste auf **+**, um den **Spalten-Manager** zu öffnen.

   ![Spaltenmanager für erweiterte Zuweisungen](assets/aa-column-manager.png)

1. Select die Registerkarte **Eigenschaften** oder die Registerkarte **KPIs**, um den Feldtyp auszuwählen, den Sie hinzufügen möchten.

   Eigenschaften wie Standort oder Kostenstelle bieten kontextuelle Informationen. Zeitphasenbezogene KPIs wie Umsatz- oder Kostenaufschlüsselungswerte über Zeiträume hinweg.

1. Suchen Sie im Abschnitt **Verfügbar** nach einem vorhandenen Objektfeld und klicken Sie dann rechts neben dem Feldnamen auf **+**, um es zur Spalte **Ausgewählt** hinzuzufügen.
1. Klicken Sie rechts neben einem Feld im Abschnitt **Ausgewählt** auf **-**, um es aus der Liste zu entfernen.
1. Klicken Sie auf **Speichern**.

   Weitere Informationen zum Spalten-Manager finden Sie unter [Erweiterte Listen verwenden](/help/quicksilver/workfront-basics/navigate-workfront/use-lists/enhanced-lists.md).

### Ansicht auf die Liste „Erweiterte Zuweisungen“ anwenden

Eine Ansicht ist ein personalisierter Satz von Spaltenanordnungen, die Sie auf die Liste anwenden können.

1. Klicken Sie auf das Dropdown-Menü **Ansichten** und wählen Sie die Ansicht aus, die Sie auf die Liste anwenden möchten.

   **Systemansichten** sind Ansichten, die der Systemadministrator hinzugefügt hat, und sie können nicht geändert werden. **Meine Ansichten** sind Ansichten, die Sie erstellt haben oder die für Sie freigegeben wurden.

1. Klicken Sie in der Dropdown-Liste **Ansichten** auf **Neue Ansicht**, um eine Ansicht zu erstellen.

   Wenn Sie die Spalten hinzufügen, entfernen oder neu anordnen, werden die Änderungen automatisch in der Ansicht gespeichert. Wenn Sie diese Ansicht das nächste Mal anwenden, bleiben die Spalten so, wie Sie sie festlegen.

   Weitere Informationen zu Ansichten finden Sie unter [Erweiterte Listen verwenden](/help/quicksilver/workfront-basics/navigate-workfront/use-lists/enhanced-lists.md).

### Verwenden der erweiterten Suche

Die erweiterte Suche hilft Ihnen, den richtigen Benutzer oder das richtige Aufgabengebiet zu finden, das der Zuweisung hinzugefügt werden soll.

1. Führen Sie einen der folgenden Schritte aus, um das Fenster für die erweiterte Suche zu öffnen:

   * Klicken Sie oben rechts im Fenster Erweiterte Zuweisungen auf **Erweiterte Suche**.
   * Fügen Sie eine Arbeitsauftragszeile hinzu und klicken Sie auf **Erweiterte Suche** in der Aktionsleiste am unteren Rand des Fensters „Erweiterte Arbeitsaufträge“. Dadurch wird die erweiterte Suche mit Filtern geöffnet, die automatisch für diese spezifische Zuweisung angewendet werden.

1. Select : Verwenden Sie im Fenster „Erweiterte Suche“ die Registerkarte „Benutzer“ oder „Aufgabengebiete“.
1. Filter nach Bedarf anwenden:

   1. Klicken Sie über der Liste auf **Filter**.
   1. Klicken Sie im Feld Filter auf **Bedingung hinzufügen**.
   1. Wählen Sie ein Feld aus, nach dem gefiltert werden soll.
   1. Select verfügt über einen Filtermodifikator, z. B. „Hat eines von“, „hat keines von“, „ist vor“ oder „ist nach“. Die Modifikatoroptionen unterscheiden sich je nach dem Typ des Felds, nach dem Sie filtern.
   1. Select : Der oder die Feldwerte. Je nach Feldtyp, nach dem Sie filtern, werden Sie möglicherweise aufgefordert, das Element aus einer Liste auszuwählen, danach zu suchen oder einen Kalender zu verwenden, um einen Datumsbereich auszuwählen.

   Der Filter wird automatisch auf die Liste angewendet. Weitere Informationen zu Filtern finden Sie unter [Erweiterte Listen verwenden](/help/quicksilver/workfront-basics/navigate-workfront/use-lists/enhanced-lists.md).

1. Nach einem Aufgabengebiet oder Benutzer suchen.

   Bei der Suche nach einem Benutzer, der einer Aufgabenrollenzuweisung entspricht, werden nur vollständige Übereinstimmungen (Aufgabengebiet und alle Attribute) angezeigt.

1. Klicken Sie auf **+**, um Spalten zur Tabelle hinzuzufügen. Weitere Informationen finden Sie unter [Hinzufügen und Entfernen von Spalten in der Liste „Erweiterte Zuweisungen“](#add-and-remove-columns-on-the-advanced-assignments-list).
1. Select kann mindestens einen Benutzer oder ein Aufgabengebiet hinzufügen und auf **Benutzer hinzufügen** oder **Rollen hinzufügen** in der Aktionsleiste am unteren Fensterrand klicken.

   Die Arbeitsaufträge werden im Fenster „Erweiterte Arbeitsaufträge“ hinzugefügt.

### Zuweisungsdaten nach Datum anzeigen

Das Fenster **Nach Datum anzeigen** für erweiterte Zuweisungen zeigt den gesamten Verlauf der Zuweisung zum aktuellen Datum für einen bestimmten Benutzer oder eine bestimmte Rolle an. Es werden sowohl vergangene als auch zukünftige Änderungen angezeigt.

Beispiele für datumswirksame Elemente, die sich auf den Arbeitsauftragsverlauf auswirken können:

* Primäre/andere Aufgabengebiete des/der Benutzenden
* Aufgabengebiet auf Projektebene für die Fakturierung
* Benutzerprofil-Abrechnungs-/Kostensätze
* Projekt überschreiben Abrechnungs-/Kostensätze (Benutzer oder Aufgabengebiet)
* Tarife für Tarifkarten nach Aufgabengebiet/Attributen
* Benutzerattribute
* Benutzerzeitplan

Beachten Sie, dass es sich nicht um eine umfassende Liste handelt und das geänderte Feld nicht unbedingt in der Tabelle der Zuweisungsdaten angezeigt wird, sondern sich auf die Abrechnungs- und Kostensätze oder Attribute für den Benutzer oder das Aufgabengebiet auswirkt.

Zuweisungsdaten können nur nach Daten für einen einzelnen Benutzer oder eine einzelne Rolle angezeigt werden.

1. Select erstellt die Tabellenzeile für einen Benutzer oder eine Rolle und klickt unten im Fenster „Erweiterte Zuweisungen“ in der Aktionsleiste auf **Nach Datumsangaben anzeigen**.

   Das Fenster **Nach Datum anzeigen** wird angezeigt. Die Daten sind schreibgeschützt.

   Jede Zeile in der Tabelle stellt eine Datumsänderung für die Zuweisung dar. Wenn keine datumswirksamen Änderungen stattgefunden haben, enthält die Tabelle eine Zeile mit den aktuellen Daten. Hervorgehobene Felder zeigen auf, was sich geändert hat, und das Start- und Enddatum für jede Aktualisierung werden aufgelistet. Wenn sich der Abrechnungssatz beispielsweise von 202 am 20. August auf 205 am 21. August geändert hat, ist der Satz hervorgehoben. Der Text in Klammern gibt an, wo die Änderung an der Rate vorgenommen wurde, z. B. bei einem Projekt.

   ![Nach Datumsfenster anzeigen](assets/resource-changes-view-by-dates.png)

   Wenn Sie mit der Überprüfung der Daten fertig sind, klicken Sie auf den Pfeil oben links, um zum Fenster Erweiterte Zuweisungen zurückzukehren.

## Erweiterte Zuweisungen für alle anderen Pakete erstellen

Dieses Layout für erweiterte Zuweisungen gilt sowohl für Aufgaben als auch für Probleme.

1. Wechseln Sie zu dem Projekt, dem Sie eine Aufgabe oder ein Problem zuweisen möchten.
1. Klicken Sie im linken Bedienfeld auf **Aufgaben** oder **Probleme** und klicken Sie dann auf den Namen einer Aufgabe oder eines Problems in der Liste.

   >[!TIP]
   >
   >Erweiterte Zuweisungen können direkt in der Aufgaben- oder Problemliste vorgenommen werden. Klicken Sie in das Feld **Arbeitsaufträge** in derselben Zeile wie die Aufgabe oder das Problem und klicken Sie dann unten in der Liste auf **Erweitert** oder auf das Symbol **Personen** in der oberen rechten Ecke des Arbeitsauftragsfelds, um das Fenster „Erweiterte Arbeitsaufträge“ zu öffnen. Fahren Sie mit Schritt 5 fort, um mit dem Erstellen erweiterter Zuweisungen fortzufahren.
   >![Klicken Sie auf Erweitert oder auf das Personen-Symbol](assets/access-aa-from-lists.png)

1. Klicken Sie im Feld **Arbeitsaufträge** in der Kopfzeile der Aufgabe oder des Problems auf **Zuweisen zu**

   ODER

   Klicken Sie auf einen der zugewiesenen Namen, wenn die Aufgabe oder das Problem bereits zugewiesen ist.

1. Klicken Sie auf **Erweitert**.

   ![Auf Erweitert klicken](assets/assignments-from-task-header-0825.png)

1. Beginnen Sie im Feld **Personen, Rollen und Teams suchen**, den Namen eines Benutzers, einer Rolle oder eines Teams einzugeben, und klicken Sie dann auf den Namen, wenn er in der Dropdown-Liste angezeigt wird.

   >[!NOTE]
   >
   >Wenn der Name des Benutzers ein Sonderzeichen enthält, müssen Sie das Sonderzeichen in das Suchfeld einschließen.

1. (Optional) Fügen Sie im Feld **Personen, Rollen und Teams durchsuchen** weiterhin Verantwortliche hinzu, um der Aufgabe oder dem Problem mehrere Ressourcen hinzuzufügen.

   >[!TIP]
   >
   >* Sie können mehrere Benutzer, Aufgabengebiete oder Teams zuweisen. Sie können nur aktive Benutzer, Aufgabengebiete und Teams zuweisen.
   >
   >
   >* Beachten Sie beim Hinzufügen einer Benutzerzuweisung den Avatar, die Primäre Rolle des Benutzers oder seine E-Mail-Adresse, um zwischen Benutzern mit identischen Namen zu unterscheiden.
   >Benutzende müssen mindestens einem Aufgabengebiet zugeordnet sein, damit sie es beim Hinzufügen anzeigen können.
   >Die Einstellung Kontaktinformationen anzeigen muss in Ihrer Zugriffsebene aktiviert sein, damit Benutzer die E-Mails von Benutzern anzeigen können. Weitere Informationen finden Sie unter [Benutzern Zugriff gewähren](../../../administration-and-setup/add-users/configure-and-grant-access/grant-access-other-users.md).
   >
   >
   >* Wenn ein(e) Benutzende(r), ein Aufgabengebiet oder ein Team zugewiesen wurde, bevor sie/er deaktiviert wurden, bleiben sie/sie dem Arbeitselement zugewiesen. In diesem Fall empfehlen wir Folgendes:
   >   
   >   * Weisen Sie das Arbeitselement den aktiven Ressourcen neu zu.
   >   * Verknüpfen Sie die Benutzer in einem deaktivierten Team mit einem aktiven Team und weisen Sie das Arbeitselement dem aktiven Team zu.

1. Geben Sie für jeden Benutzer in der Spalte **Verantwortlicher** die folgenden Informationen an:

   * **Verantwortlicher**: Bewegen Sie den Mauszeiger über den Namen des Verantwortlichen und klicken Sie im Feld „Verantwortlicher“ auf **Primär machen**, wenn Sie den Verantwortlichen als Aufgaben- oder Problembesitzer markieren möchten. Ein grünes Kontrollkästchen gibt an, dass der angegebene Benutzer der Primäre Ansprechpartner für die Aufgabe oder das Problem ist. Adobe Workfront markiert den ersten Benutzer oder das erste Aufgabengebiet, das Sie einer Aufgabe oder einem Problem zuweisen, als Inhaber oder Primäre Zuweisung. Ein Team kann nicht zum Primären Eigentümer einer Aufgabe oder eines Problems bestimmt werden.

     >[!IMPORTANT]
     >
     >Je nachdem, wie der Workfront-Administrator oder der Gruppenadministrator Ihre Projektvoreinstellungen eingerichtet hat, kann Workfront den Zeitplan des Aufgabenbesitzers verwenden, um den Zeitplan der Aufgabe zu berechnen, wenn mehrere Benutzende der Aufgabe zugewiesen sind. Informationen zu mehreren Aufgabenzuweisungen finden Sie im Abschnitt [Überlegungen zu mehreren Zuweisungen zu Aufgabengebieten, Teams und Benutzern](/help/quicksilver/manage-work/tasks/assign-tasks/assign-tasks.md#considerations-for-multiple-assignments-to-job-roles-teams-and-users) im Artikel [Aufgaben zuweisen](../../../manage-work/tasks/assign-tasks/assign-tasks.md).

   * **Zuteilungen**: Wenn der Dauertyp einer Aufgabe „Einfach“ ist, geben Sie die Anzahl der Stunden an, die jeder Benutzer oder jedes Aufgabengebiet der Aufgabe zugewiesen werden soll. Die Summe aller zugewiesenen Stunden für jeden Benutzer ist gleich der Zahl im Feld **Geplante Stunden** unten in der Spalte „Zuweisungen“. Geben Sie in allen anderen Fällen den Prozentsatz der Zeit (oder Zuordnung) an, die der Beauftragte für die Lösung der Aufgabe oder des Problems aufwenden soll.

     >[!TIP]
     >   
     >   * Nachdem Sie die Zuweisungen für Aufgaben manuell geändert haben, werden die geplanten Stunden der Aufgaben möglicherweise entsprechend aktualisiert. Weitere Informationen finden Sie im Abschnitt [Aktualisieren der geplanten Stunden für die Aufgabe bei der Verwaltung von Benutzerzuweisungen](/help/quicksilver/manage-work/tasks/task-information/planned-hours.md#update-task-planned-hours-when-managing-user-allocations) im Artikel [Übersicht über die geplanten Stunden](/help/quicksilver/manage-work/tasks/task-information/planned-hours.md).
     >   * Zuweisungen für Probleme können nicht manuell geändert werden.
     >   * Zuteilungen für Teams, die Aufgaben zugewiesen sind, können nicht manuell geändert werden.

   * **Rolle des Verantwortlichen:** Select Die Rolle, die der Benutzer bei der Erfüllung dieser Zuweisung verwenden sollte.  Standardmäßig wird die Primäre Rolle des/r Benutzenden angezeigt. Klicken Sie in das Feld **Rolle des Verantwortlichen**, um eine andere Rolle auszuwählen. Wenn Sie die Aufgabe oder das Problem zuerst einer Rolle zuweisen und dann einen Benutzer hinzufügen, der diese Rolle als zweite Zuweisung erfüllen kann, wird die Liste der vorgeschlagenen Benutzer nach den Benutzern gefiltert, die die der Aufgabe und dem Problem bereits zugewiesenen Rollen erfüllen können.

     ![Rolle des Verantwortlichen](assets/advanced-assignments-select-role.png)

   * **Dauertyp**: Dieser ist nur für Aufgaben verfügbar. Klicken Sie auf den Namen des Dauertyps und wählen Sie aus dem Dropdown-Menü einen Dauertyp aus. Informationen zu Dauertypen finden Sie unter [Übersicht über die Aufgabendauer und den Dauertyp](../../../manage-work/tasks/taskdurtn/task-duration-and-duration-type.md).

   * **Dauer:** Sie können dieses Feld für eine Aufgabe aktualisieren, wenn Sie über Verwaltungsberechtigungen für die Aufgabe verfügen.

     Weitere Informationen finden Sie unter [Übersicht über die Aufgabendauer und den Dauertyp](../../../manage-work/tasks/taskdurtn/task-duration-and-duration-type.md). Bei der Massenbearbeitung von Zuweisungsinformationen wird ein ähnliches Dialogfeld angezeigt, in dem Benutzer, Stunden, Zuordnung und Aufgabenbesitzer zugewiesen werden.

   * **Geplante Stunden**: Wenn der Dauertyp „Berechnete Zuweisung“ oder „Einfach“ ist, aktualisieren Sie die Anzahl der geplanten Stunden. Dadurch werden die Prozentsätze der Zuordnungen bzw. die Stunden für jede Ressource gleichmäßig verteilt. Workfront berechnet die geplanten Stunden, wenn der Dauertyp „Berechnete Arbeit“ oder „Leistungsgesteuert“ ist. Weitere Informationen finden Sie unter [Übersicht über die Aufgabendauer und den Dauertyp](../../../manage-work/tasks/taskdurtn/task-duration-and-duration-type.md).

1. Klicken Sie auf **Speichern**.


