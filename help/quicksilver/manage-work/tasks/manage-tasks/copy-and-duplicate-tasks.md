---
product-area: projects
navigation-topic: manage-tasks
title: Aufgaben kopieren und duplizieren
description: Sie können eine Aufgabe aus einem Projekt in ein anderes Projekt kopieren oder innerhalb desselben Projekts duplizieren.
author: Alina
feature: Work Management
exl-id: daf89062-cf58-4c39-83ff-727d969a9630
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: https://experienceleague.adobe.com/4woD6-qOZKqPQvGDYALAku7uX3-wD90jxj58zAjc2N0
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
subfeature_v2:
  - id: b04e3dc0-3a59-45b1-aa02-b0b6d5f87eff
    internal-label: Approvals
  - id: b91c0848-76c4-4da4-8b81-3aade0518dd0
    internal-label: Tasks
  - id: d87de1f9-8e24-4c4d-aa4c-a403075091a1
    internal-label: Custom forms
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
source-git-commit: fed1ff5e6a3993384f8c2e72b5b84865af83f955
workflow-type: tm+mt
source-wordcount: '1937'
ht-degree: 2%
---
# Kopieren und Duplizieren von Aufgaben

Sie können eine Aufgabe aus einem Projekt in ein anderes Projekt kopieren oder innerhalb desselben Projekts duplizieren.

Sie können eine oder mehrere Aufgaben oder übergeordnete Aufgaben gleichzeitig kopieren oder duplizieren.

## Zugriffsanforderungen

+++ Erweitern, um die Zugriffsanforderungen für die in diesem Artikel beschriebene Funktionalität anzuzeigen. 

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Adobe Workfront-Paket</td> 
   <td> <p>Beliebig</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Adobe Workfront-Lizenz</td> 
   <td> <p>Standard</p> 
   <p>Work oder höher</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Konfigurationen der Zugriffsebene</td> 
   <td> <p>Zugriff auf Aufgaben und Projekte bearbeiten</p></td> 
  </tr> 
  <tr> 
   <td role="rowheader">Objektberechtigungen</td> 
   <td> <p>Verwalten der Berechtigungen für eine Aufgabe</p> <p>Mitwirken an oder höhere Berechtigungen für das Projekt</p> 
   </td> 
  </tr> 
 </tbody> 
</table>

Weitere Informationen finden Sie unter [Zugriffsanforderungen in der Dokumentation zu Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

<!--
Old:

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Adobe Workfront plan*</td> 
   <td> <p>Any </p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Adobe Workfront license*</td> 
   <td> <p>Current license: Standard</p> 
   Or
   <p>Legacy license: Work or higher </p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Access level configurations*</td> 
   <td> <p>Edit access to Tasks and Projects</p> <p><b>NOTE</b>
   
   If you still don't have access, ask your Workfront administrator if they set additional restrictions in your access level. For information on how a Workfront administrator can modify your access level, see <a href="../../../administration-and-setup/add-users/configure-and-grant-access/create-modify-access-levels.md" class="MCXref xref">Create or modify custom access levels</a>.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Object permissions</td> 
   <td> <p>Manage permissions to a task</p> <p>Contribute or higher permissions to the project</p> 
   <p>For information on requesting additional access, see <a href="../../../workfront-basics/grant-and-request-access-to-objects/request-access.md" class="MCXref xref">Request access to objects </a>.</p> </td> 
  </tr> 
 </tbody> 
</table>
-->

## Überlegungen zum Kopieren von Aufgaben

Beachten Sie beim Kopieren einer Aufgabe Folgendes:

* Wenn Sie eine Aufgabe von einem Projekt in ein anderes kopieren, werden die Aufgabentermine möglicherweise neu berechnet. Bei der Neuberechnung werden der Zeitplan, den das neue Projekt verwendet, und die Zeitplaninformationen des Projekts aus berücksichtigt.
* Benutzerdefinierte Formulare werden mit der Aufgabe kopiert. Die Informationen in den benutzerdefinierten Feldern werden nur dann an die kopierten Aufgaben übertragen, wenn Sie beim Kopieren der Aufgabe die Option Benutzerdefinierte Daten kopieren auswählen.
* Sie haben während des Kopiervorgangs die Möglichkeit, einige mit der Aufgabe verknüpfte Elemente in die kopierte Aufgabe zu kopieren. Standardmäßig werden die folgenden Objekte jedoch nicht an die kopierte Aufgabe übertragen:
  * Probleme
  * Protokollierte Stunden
  * Benutzerkommentare <!--not sure about this, enable only if requested by users and verified by Product: System activity comments transfer to the new task if they relate to information that you specifically select to be copied. For example, if you select to copy Expenses to the new task, system comments that identify adding expenses to the task will transfer to the copied task. -->
* Die folgenden Elemente werden standardmäßig zur kopierten Aufgabe verschoben:

  * Meilensteine werden auf die kopierte Aufgabe übertragen und aus der ursprünglichen Aufgabe entfernt.
  * Teilaufgaben werden auf die neue Aufgabe übertragen.

* Sie können jeweils nur eine Aufgabe kopieren oder mehrere Aufgaben gleichzeitig kopieren, wenn Sie Aufgaben in einer Liste bearbeiten.

* Wenn Ihr Unternehmen sowohl den alten Workfront-Speicher als auch den Adobe-Cloud-Speicher verwendet, können Sie Aufgaben zwischen Projekten kopieren, die dasselbe Speichermodell verwenden. Sie können auch Aufgaben aus einem alten Workfront-Speicherprojekt in ein Adobe-Cloud-Speicherprojekt kopieren. Sie können keine Aufgaben aus einem Adobe Cloud-Speicherprojekt in ein Legacy-Workfront-Speicherprojekt kopieren.

  Weitere Informationen finden Sie unter [Objektportabilität](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md#object-portability) in [Unterschiede im Adobe Cloud-Speicher](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md).

* Wenn Sie eine Aufgabe aus einem alten Workfront-Speicherprojekt in ein Adobe-Cloud-Speicherprojekt kopieren:

  * Teilaufgaben sind in der Kopie enthalten.
  * Dokumente, Dateiordner, Korrekturabzüge und Arbeitsgenehmigungen werden nicht kopiert.
  * Kommentare und Dokumentanhänge zu Kommentaren werden nicht kopiert.

  Workfront benennt die kopierte Aufgabe und ihre Teilaufgaben automatisch um, wenn ihre Namen nicht den Benennungsregeln für den Adobe Cloud-Speicher entsprechen.

  Weitere Informationen finden Sie unter [Regeln für die Objektbenennung](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md#object-naming-rules) in [Unterschiede im Adobe Cloud-Speicher](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md).

## Aufgaben in eine Liste kopieren {#copy-tasks-in-a-list}

1. Wechseln Sie zu dem Projekt, das die Aufgabe(n) enthält, die Sie kopieren möchten.

   ODER

   Zu einem Aufgabenbericht wechseln.

1. (Bedingt) Klicken Sie im linken Bereich auf **Aufgaben**, wenn Sie das Projekt geöffnet haben, das die Aufgaben enthält.
1. Klicken Sie auf das Symbol **Planmodus** ![Listenmodus oder Speichermodus-Symbol](assets/qs-list-mode-or-save-mode-icon-small.png), und stellen Sie sicher, dass die Option **Automatisches Speichern** aktiviert ist.

   ![Symbol für automatisches Speichern unter und hervorgehoben](assets/autosave-icon-on-highlighted-350x202.png)

   >[!IMPORTANT]
   >
   >Sie können Aufgaben nur dann in eine Liste kopieren, wenn Sie Ihre Änderungen automatisch speichern. Informationen zum Speichern von Optionen beim Bearbeiten von Aufgaben finden Sie unter [Aufgaben in einer Liste bearbeiten](../../../manage-work/tasks/manage-tasks/edit-tasks-in-a-list.md).

1. Select : Die Aufgabe(n), die Sie kopieren möchten, und führen Sie einen der folgenden Schritte aus:

   * Klicken Sie oben in der Aufgabenliste auf das Menü **Mehr** und dann auf **Kopieren nach**.
   * Klicken Sie mit der rechten Maustaste auf die ausgewählten Aufgaben und dann auf **Kopieren nach**.
   * Klicken Sie bei der Auswahl einer Aufgabe auf das **Mehr**-Menü ![Mehr-Symbol in der Aufgabenliste](assets/more-icon-task-list.png) neben dem Aufgabennamen in der Liste und dann auf **Kopieren nach**.

   ![Aufgabe in Liste kopieren](assets/copy-task-in-list-nwe-350x131.png)

1. Fahren Sie mit dem Kopieren der Aufgabe fort, wie im Abschnitt [Kopieren einer Aufgabe auf Aufgabenebene](#copy-a-task-at-the-task-level) beschrieben, beginnend mit Schritt 4.

   <!--
      (NOTE: is this still accurate?!)
   -->

## Kopieren einer Aufgabe auf Aufgabenebene {#copy-a-task-at-the-task-level}

Sie können Aufgaben nicht nur in eine Aufgabenliste kopieren, sondern auch nach dem Öffnen einer Aufgabe kopieren.

1. Suchen Sie nach einer Aufgabe in Ihrem Workfront-System.
1. Klicken Sie auf den Namen der Aufgabe, um sie zu öffnen.
1. Klicken Sie auf das Dropdown-Menü **Mehr** ![Mehr Menü](assets/qs-more-menu.png) neben dem Namen der Aufgabe und dann auf **Kopieren nach**.

   ![Aufgabenkopie nach Option auf Aufgabenebene](assets/taskcopy-to-at-the-task-level-nwe-350x200.png)

   Das Feld Aufgabe kopieren wird angezeigt.

1. (Optional) Aktualisieren Sie den **Aufgabennamen**.

   >[!TIP]
   >
   >Dieses Feld ist abgeblendet und kann nicht bearbeitet werden, wenn mehrere Aufgaben in einer Liste kopiert werden sollen. Sie können den Mauszeiger über das Feld Aufgabenname bewegen, und eine Liste aller ausgewählten Aufgaben wird angezeigt.
   >
   >![Aufgabe in ein Feld mit mehreren Aufgaben kopieren](assets/copy-task-multiple-tasks-box-with-list-of-task-names-nwe-350x130.png)

1. Geben Sie den Namen des **Zielprojekts**, in das Sie die Aufgabe kopieren möchten, in das Feld **Select-Zielprojekt** ein.

   >[!TIP]
   >
   >* Beim Namen des Projekts wird zwischen Groß- und Kleinschreibung unterschieden.
   >* Sie können auch mit der Eingabe der Referenznummer beginnen oder die ID des Projekts eingeben. Auf diese Weise können Sie zwischen Projekten mit identischen Namen unterscheiden.
   >* In der Liste werden nur 100 Projekte angezeigt.

   Standardmäßig wird der aktuelle Projektname angezeigt. Wenn Sie die Aufgabe innerhalb desselben Projekts kopieren möchten, lassen Sie dieses Feld unverändert.

1. (Bedingt) Klicken Sie auf **Zugriff anfordern**, um Zugriff auf das Projekt anzufordern, wenn Sie keinen Zugriff auf das ausgewählte Projekt haben.
1. (Bedingt) Kopieren Sie die Aufgabe weiterhin in das ausgewählte Zielprojekt, ohne Zugriff anzufordern, wenn Sie Zugriff zum Hinzufügen von Aufgaben zu einer der Aufgaben im Zielprojekt haben.

   ![Anforderungszugriff für Aufgabe aus Projekt kopieren](assets/copy-task-request-access-from-project-nwe-350x125.png)

   >[!TIP]
   >
   >Ähnliche Meldungen werden angezeigt, wenn das ausgewählte Projekt ausstehend, genehmigt, abgeschlossen oder eingestellt ist und der Workfront-Administrator das Hinzufügen von Aufgaben zu diesen Projekten verhindert. Weitere Informationen finden Sie unter [Systemweite Projektvoreinstellungen konfigurieren](../../../administration-and-setup/set-up-workfront/configure-system-defaults/set-project-preferences.md).

1. Klicken Sie im linken Bedienfeld auf **Optionen** und heben Sie dann die Auswahl der Aufgabenattribute auf, die Sie nicht mit der Aufgabe kopieren möchten. Alle Optionen sind standardmäßig ausgewählt.

   >[!TIP]
   >
   >Durch Auswählen und anschließendes Aufheben der Auswahl von **Select alle** werden alle Optionen aufgehoben.

   Deaktivieren Sie die Auswahl aus den folgenden Optionen, um sie nicht auf die kopierte Aufgabe zu übertragen. In der folgenden Tabelle wird beschrieben, was passiert, wenn die Optionen deaktiviert sind:

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader">Beschränkung</td> 
      <td> <p>Die Aufgabenbeschränkung wird auf So bald wie möglich oder So spät wie möglich basierend auf der Einstellung des Projektzeitplanmodus festgelegt.</p> <p> Wenn diese Option aktiviert ist, wird die aktuelle Einschränkung der Aufgabe auf die kopierte Aufgabe übertragen. </p> <p>Hinweis: Wenn ein Vorgang mit datumsspezifischen Einschränkungen in ein anderes Projekt verschoben oder kopiert wird und die Einschränkungstermine des Vorgangs außerhalb der Termine des neuen Projekts liegen, wird entweder die Aufgabenbeschränkung auf „So bald wie möglich“ oder „So spät wie möglich“ geändert oder die geplanten Start- oder Abschlussdaten der Projekte werden angepasst. Einige Beispiele für datumsspezifische Einschränkungen sind „Muss beginnen am“, „Muss enden am“, „Nicht früher als“, „Start nicht später als“ usw. Informationen zu Aufgabenbeschränkungen und dazu, wie sich Vorgangseinschränkungen oder Projekttermine auswirken können, finden Sie unter <a href="../../../manage-work/tasks/task-constraints/task-constraint-overview.md" class="MCXref xref">Übersicht über die Aufgabenbeschränkung</a>. Suchen Sie nach einer bestimmten Beschränkung.</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Arbeitsaufträge</td> 
      <td> <p>Alle Zuweisungen werden aus der Aufgabe entfernt. </p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Genehmigungsprozess</td> 
      <td><p>Alle Genehmigungsprozesse werden aus der Aufgabe entfernt.</p>
      <p>Wenn Sie eine Aufgabe aus einem alten Workfront-Speicherprojekt in ein Adobe-Cloud-Speicherprojekt kopieren, ist diese Option deaktiviert und nicht verfügbar.</p></td> 
     </tr> 
     <tr> 
      <td role="rowheader">Fortschritt</td> 
      <td>Der Aufgabenstatus ist Neu. Andernfalls behält die kopierte Aufgabe den Status der vorhandenen Aufgabe bei.</td> 
     </tr> 
     <tr> 
      <td role="rowheader">Finanzinformationen</td> 
      <td>Die Finanzinformationen für die Aufgabe werden entfernt.</td> 
     </tr> 
     <tr> 
      <td role="rowheader">Alle Vorgänger</td> 
      <td> <p>Das bedeutet, dass die Abhängigkeiten nicht auf die kopierten Aufgaben übertragen werden. </p> <p>Wenn diese Option aktiviert ist, werden die Vorgänger innerhalb der Gruppe kopierter Aufgaben beibehalten, andere werden gelöscht.</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Dokumente</td> 
      <td> <p>Die an die Aufgabe angehängten Dokumente werden nicht an die kopierte Aufgabe übertragen. Dazu gehören Versionen, Testsendungen und verknüpfte Dokumente.</p> <p>Dies umfasst keine Dokumentengenehmigungen. Dokumentgenehmigungen können beim Kopieren einer Aufgabe niemals kopiert werden.</p>
      <p>Wenn Sie eine Aufgabe aus einem alten Workfront-Speicherprojekt in ein Adobe-Cloud-Speicherprojekt kopieren, ist diese Option deaktiviert und nicht verfügbar.</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Erinnerungsnachrichten</td> 
      <td>Die Aufgabenerinnerungen werden nicht an die kopierte Aufgabe übertragen. </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Ausgaben</td> 
      <td>Die für die Aufgabe protokollierten Ausgaben werden nicht auf die kopierte Aufgabe übertragen. </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Berechtigungen</td> 
      <td>Workfront entfernt die Namen aller Entitäten, die in der Freigabeliste der Aufgabe angezeigt werden. </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Benutzerdefinierte Daten</td> 
      <td> <p>Die Werte für die benutzerdefinierten Felder werden gelöscht und die benutzerdefinierten Formulare werden an die kopierte Aufgabe übertragen. </p> <p>Wenn diese Option aktiviert ist, werden sowohl die Formulare als auch die Werte für die benutzerdefinierten Felder an die kopierte Aufgabe übertragen. </p> </td> 
     </tr> 
    </tbody> 
   </table>

1. (Optional) Klicken Sie im linken Bereich auf **Übergeordnetes Select** und wählen Sie dann im Zielprojekt die Aufgabe aus, die Sie der kopierten Aufgabe übergeordnet machen möchten.

   >[!TIP]
   >
   >Wenn Sie auswählen, dass mehrere Aufgaben in einer Liste kopiert werden sollen, werden alle ausgewählten Aufgaben zu untergeordneten Aufgaben des ausgewählten übergeordneten Elements.

   Select ist ein übergeordnetes Element, indem Sie einen der folgenden Schritte ausführen:

   * Wählen Sie in der Aufgabenliste eines der übergeordneten Elemente im Projektplan aus.
   * Klicken Sie auf das Suchsymbol ![Suchsymbol](assets/search-icon.png) und suchen Sie nach einer übergeordneten Aufgabe anhand des Namens.

   Die Aufgabe wird in der Liste angezeigt.

   ![Übergeordnete Select-Aufgabe beim Verschieben einer Aufgabe mit Suchfunktion &#x200B;](assets/select-parent-when-moving-tasks-with-search-functionality-nwe-350x110.png)

1. Nachdem Sie das Optionsfeld gefunden haben, wählen Sie Select für das übergeordnete Element aus.

   Wenn Sie keine übergeordnete Aufgabe auswählen, werden die Aufgaben als Hauptaufgaben anstatt als Teilaufgaben kopiert und an das Ende der Aufgabenliste im Zielprojekt gesetzt.

1. Klicken Sie auf **Aufgabe kopieren**

   ODER

   Klicken Sie auf **Aufgaben kopieren**, wenn Sie mehrere Aufgaben in einer Liste auswählen.
   Die kopierten Aufgaben befinden sich nun im angegebenen Projekt und sind entweder Teilaufgaben der ausgewählten übergeordneten Aufgabe oder die letzten Aufgaben im Projekt.

## Aufgaben duplizieren

Sie können eine Aufgabe schnell in einer Aufgabenliste duplizieren, wenn Sie eine identische Aufgabe für dasselbe Projekt benötigen.

* [Überlegungen zum Duplizieren von Aufgaben](#considerations-for-duplicating-tasks)
* [Aufgaben duplizieren](#duplicate-tasks)

### Überlegungen zum Duplizieren von Aufgaben {#considerations-for-duplicating-tasks}

* Sie können eine Aufgabe in einer Aufgabenliste nur duplizieren, wenn die Liste nach Aufgabennummer sortiert ist.
* Die neue Aufgabe hat denselben Namen wie die ursprüngliche Aufgabe.
* Es kann nicht ausgewählt werden, welche Informationen für die neue Aufgabe dupliziert werden sollen. Fast alle Informationen aus der ursprünglichen Aufgabe werden standardmäßig an die duplizierte Aufgabe übertragen, einschließlich der übergeordneten Beziehung.
* Die folgenden Elemente werden nicht auf die neue Aufgabe übertragen:

  * Protokollierte Stunden
  * Anmerkungen
  * Probleme
  * Nur die Vorgänger, die derselben Gruppe kopierter Aufgaben angehören, werden ebenfalls mit ihren Nachfolgeaufgaben kopiert.

    **BEISPIEL**

    Wenn Sie z. B. Aufgabe 2 und ihren Vorgänger, Aufgabe 1, gleichzeitig kopieren, verfügen Sie über eine Kopie von Aufgabe 2 und eine Kopie von Aufgabe 1. Die Kopie von Aufgabe 1 ist der Vorgänger der Kopie von Aufgabe 2. Wenn Sie jedoch nur Aufgabe 2 kopieren, ohne den Vorgänger zu kopieren, hat die Kopie keinen Vorgänger.

* Wenn Sie eine übergeordnete Aufgabe duplizieren, werden auch alle untergeordneten Aufgaben dupliziert, selbst wenn die untergeordneten Aufgaben nicht ausgewählt sind.
* Sie können eine oder mehrere Aufgaben gleichzeitig duplizieren.

  Es ist jedoch nicht möglich, mehrere Aufgaben zu duplizieren, die nicht gleichzeitig sequenziell sind.

* Meilensteine werden in die neue Aufgabe verschoben und aus der ursprünglichen Aufgabe entfernt.

### Aufgaben duplizieren

1. Wechseln Sie zu dem Projekt, das die Aufgabe(n) enthält, die Sie duplizieren möchten.
1. Klicken Sie im linken Bedienfeld auf **Aufgaben**.
1. Führen Sie einen der folgenden Schritte aus:

   * (Bedingt) Klicken Sie auf das Symbol **Planmodus** ![Listenmodus oder Speichermodus-kleines Symbol](assets/qs-list-mode-or-save-mode-icon-small.png) und stellen Sie sicher, dass die Option **Automatisches Speichern** aktiviert ist, wählen Sie die Aufgaben aus, die Sie duplizieren möchten, und klicken Sie dann auf das Menü **Mehr** ![Menü erweitern](assets/qs-more-menu-29x11.png) > **Duplizieren**.

     ![Doppelte Aufgaben in Listenmenüelement](assets/duplicate-tasks-in-list-nwe-350x196.png)

   * (Bedingt) Klicken Sie auf das Symbol **Planungsmodus** ![Listenmodus oder Speichermodus-kleines Symbol](assets/qs-list-mode-or-save-mode-icon-small.png) > **Manuelles Speichern** > **Standard** oder **Timeline-Planung**, und führen Sie dann folgende Schritte aus:

     1. Select die Aufgabe(n), die/die Sie duplizieren möchten, und klicken Sie auf **Duplizieren**.
     1. (Optional) Klicken Sie auf **Rückgängig**, um Ihre Änderungen rückgängig zu machen und die Aufgaben nicht zu duplizieren.
     1. (Optional und bedingt) Klicken Sie auf **Wiederholen**, wenn Sie zuvor auf **Rückgängig** geklickt haben, um die Änderungen beizubehalten und die Aufgaben zu duplizieren.

     1. Klicken Sie auf **Speichern**, um Ihre Änderungen zu speichern.

        Die Aufgaben werden dupliziert und demselben Projekt wie die ursprünglichen Aufgaben hinzugefügt.
