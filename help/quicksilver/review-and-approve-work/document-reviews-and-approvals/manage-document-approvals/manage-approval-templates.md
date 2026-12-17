---
product-area: documents
navigation-topic: approvals
title: Genehmigungsvorlagen verwalten
description: Sie können Genehmigungsvorlagen bearbeiten, freigeben und löschen, nachdem sie erstellt wurden.
author: Courtney
feature: Work Management, Digital Content and Documents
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
  - id: b04e3dc0-3a59-45b1-aa02-b0b6d5f87eff
    internal-label: Approvals
  - id: b70a979b-965d-47a9-a360-e7ec2a19b8c1
    internal-label: Digital content and documents
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 4ba3c56fa21597952e3b9a13afa373e51b659772
workflow-type: tm+mt
source-wordcount: '506'
ht-degree: 10%
---
# Genehmigungsvorlagen verwalten

Nachdem Sie eine Validierungsvorlage erstellt haben, können Sie sie bearbeiten, freigeben oder löschen. Systemadministratoren können auch jede Vorlage im Konto bearbeiten, löschen und stapelweise löschen, unabhängig davon, wer sie erstellt oder freigegeben hat.

>[!IMPORTANT]
>
>Der Inhalt dieses Artikels bezieht sich auf aktualisierte Dokumentgenehmigungsfunktionen, die nur für bestimmte Konten verfügbar sind. Informationen zu standardmäßigen Genehmigungsprozessen finden Sie in den Artikeln, die unter [Arbeitsgenehmigungen](/help/quicksilver/review-and-approve-work/manage-approvals/manage-approvals.md) aufgeführt sind.

## Zugriffsanforderungen

+++ Erweitern, um die Zugriffsanforderungen für die in diesem Artikel beschriebene Funktionalität anzuzeigen.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Adobe Workfront-Paket</td> 
   <td><p>Jedes Workfront-Paket zur Verwaltung von Genehmigungen unter Verwendung des alten Workfront-Speichers</p>
<p>Beliebiges Workflow-Paket zum Verwalten von Genehmigungen mithilfe des Adobe-Cloud-Speichers</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Adobe Workfront-Lizenz</td> 
   <td> <p>Standard</p> 
   <p>Abo</p>
   </td> 
  </tr> 
 </tbody> 
</table>

Weitere Details zu den Informationen in dieser Tabelle finden Sie unter [Zugriffsanforderungen in der Dokumentation zu Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Bearbeiten einer Vorlage

So bearbeiten Sie eine Vorlage:

1. Klicken Sie im linken Bedienfeld auf **Überprüfen und genehmigen** > **Genehmigungsvorlagen**.
1. Aktivieren Sie das Kontrollkästchen neben der Vorlage, die Sie bearbeiten möchten, in Select. Unten auf der Seite wird eine Leiste angezeigt.
1. Klicken Sie in der Leiste auf **Bearbeiten**.
1. Aktualisieren Sie die Vorlage nach Bedarf.
1. Klicken Sie auf **Speichern**.

Sie können die von Ihnen erstellten Vorlagen bearbeiten. Systemadministratoren können jede Vorlage im Konto bearbeiten, unabhängig davon, wer sie erstellt hat.

## Freigeben einer Vorlage

Standardmäßig ist eine Vorlage nur für Sie als Ersteller sichtbar. Sie können sie für bestimmte Benutzer oder für alle Personen in Ihrer Organisation freigeben, damit diese sie anzeigen, bearbeiten und verwenden können, wenn sie eine Genehmigung anfordern.

Freigeben einer Vorlage:

1. Klicken Sie im linken Bedienfeld auf **Überprüfen und genehmigen** > **Genehmigungsvorlagen**.
1. Aktivieren Sie das Kontrollkästchen neben der Vorlage, die Sie freigeben möchten, in Select. Unten auf der Seite wird eine Leiste angezeigt.
1. Klicken Sie in der Leiste auf **Freigeben**. Das Dialogfeld **Freigabegenehmigungsvorlage** wird geöffnet.
1. Klicken Sie auf die Dropdown-Liste Freigabe und wählen Sie dann eine der folgenden Optionen:

   <table>
   <tr>
   <td><strong>Freigegeben für alle</strong></td>
   <td>Alle Benutzer in Ihrer Organisation können die Vorlage anzeigen und verwenden.</td>
   </tr>
   <tr>
   <td><strong>Nur eingeladene Personen haben Zugriff</strong></td>
   <td>Nur Sie und die von Ihnen hinzugefügten Benutzer können die Vorlage anzeigen, bearbeiten und verwenden. Dies ist der Standard für neue Vorlagen.</td>
   </tr>
   </table>

1. Wenn Sie **Nur eingeladene Personen können zugreifen**, geben Sie unter **Genehmigungsvorlage Zugriff auf**, das Feld **Nach Personen suchen**, um die Benutzer hinzuzufügen, denen Sie Zugriff gewähren möchten.
1. Klicken Sie auf **Freigabe**.

Die Spalte **Freigegeben für** in der Liste der Genehmigungsvorlagen zeigt an, wer Zugriff auf jede Vorlage hat. Sie werden immer als Ersteller der Vorlage aufgeführt und können nicht entfernt werden.

## Löschen einer Vorlage

Sie können eine von Ihnen erstellte Vorlage löschen. Systemadministratoren können alle Vorlagen im Konto löschen oder stapelweise löschen, einschließlich Vorlagen, die von anderen Systemadministratoren erstellt wurden, unabhängig von den Freigabeeinstellungen.

Löschen einer oder mehrerer Vorlagen:

1. Klicken Sie im linken Bedienfeld auf **Überprüfen und genehmigen** > **Genehmigungsvorlagen**.
1. Aktivieren Sie das Kontrollkästchen neben einer oder mehreren Vorlagen in Select.
1. Klicken Sie in der Leiste unten auf der Seite auf **Löschen** und bestätigen Sie dann den Löschvorgang.

>[!WARNING]
>
>Das Löschen einer Vorlage ist dauerhaft. Wenn Sie Systemadministrator sind, kann Ihre Auswahl Vorlagen enthalten, deren Inhaber Sie nicht sind. Überprüfen Sie die Liste sorgfältig, bevor Sie sie bestätigen, insbesondere wenn Sie mehrere Vorlagen gleichzeitig löschen.
