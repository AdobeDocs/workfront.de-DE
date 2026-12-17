---
title: Verwalten von Benutzern in Adobe Workfront Planning als eigenständiges Produkt
description: In diesem Artikel wird beschrieben, wie Sie Benutzer und Teams in Adobe Workfront Planning verwalten können, wenn Planning als eigenständiges Produkt erworben wird.
author: Alina
feature: Workfront Planning
role: User, Admin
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
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 794654629c4ae17208182ce05ff7a1211bf9ec64
workflow-type: tm+mt
source-wordcount: '850'
ht-degree: 1%
---

# Verwalten von Benutzern in Adobe Workfront Planning als eigenständiges Produkt

>[!IMPORTANT]
>
>Die Informationen in diesem Artikel beziehen sich auf Adobe Workfront Planning, wenn es als eigenständiges Produkt gekauft wird. Lesen Sie diesen Artikel, wenn Ihr Unternehmen ein reines Adobe Workfront Planning-Paket erworben und kein Workfront Workflow-Paket gekauft hat.
>
>Informationen zu Adobe Workfront Planning beim Kauf zusammen mit einem Workfront-Paket finden Sie unter [Erste Schritte mit Adobe Workfront Planning](/help/quicksilver/planning/general/planning-overview.md).
>

Sie können Benutzende in Adobe Workfront Planning als eigenständiges Produkt auf dieselbe Weise verwalten wie in Adobe Workfront.

Es gibt einige Einschränkungen bei den Zugriffsebenen, die Sie Benutzenden in Workfront Planning zuweisen können.

## Zugriffsanforderungen

+++ Erweitern Sie , um die Zugriffsanforderungen für die Funktion in diesem Artikel anzuzeigen. 

<table style="table-layout:auto"> 
<col> 
</col> 
<col> 
</col> 
<tbody> 
    <tr> 
<tr> 
</tr>   
<tr> 
   <td role="rowheader"><p>Adobe Workfront-Planungspaket</p></td> 
   <td> 
<p>Beliebige Workfront-Planung als eigenständiges Paket</p>

</td> </tr>
  <tr> 
   <td role="rowheader"><p>Adobe Workfront-Lizenz</p></td> 
   <td><p>Planungsadmin</p>
   </td> 
  </tr>

</tbody> 
</table>

Weitere Informationen zum Zugriff, der für Workfront als eigenständiges Paket erforderlich ist, finden Sie unter [Zugriff, der für Adobe Workfront Planning als eigenständiges Produkt erforderlich ist](/help/quicksilver/planning/planning-sta/access-needed-for-planning-sta.md).
+++    

## Zugriffsebenen in Adobe Workfront Planning

Benutzenden in Workfront Planning können beim Kauf als eigenständiges Produkt die folgenden Zugriffsebenen zugewiesen werden:

* Planungsadmin
* Planungsstandard

Weitere Informationen zu den in jedem Zugriff enthaltenen Funktionen finden Sie unter [Zugriff erforderlich für Adobe Workfront Planning als eigenständiges Produkt](/help/quicksilver/planning/planning-sta/access-needed-for-planning-sta.md).

Beachten Sie beim Arbeiten mit Zugriffsebenen in Workfront Planning als eigenständiges Produkt Folgendes:

<!--* In the Production environment: modify indent here*******-->

* Zugriffsebenen in Workfront Planning können nicht erstellt oder geändert werden. Sie sind vorkonfiguriert.

* Nachdem Sie einen Benutzer zur Adobe Admin Console hinzugefügt haben, wird er automatisch dieser Zugriffsebene in Workfront Planning zugewiesen, und seine Zugriffsebene kann in Planning nicht bearbeitet werden. Wenn Sie einen Benutzer als Administrator zur Adobe Admin Console hinzufügen, wird er in Planning automatisch als Systemadministrator zugewiesen.
* Eine Planning Standard-Zugriffsebene kann nur Benutzern in Planning zugewiesen werden, nachdem sie der Admin Console hinzugefügt wurden. Dies ist die einzige Zugriffsebene, die Sie einem Benutzer manuell zuweisen können.

<!--
<div class="preview">

* In the Preview environment:

    * You can configure and assign custom access levels in Workfront Planning. 

    * After you add a user to the Adobe Admin Console, you can assign them a custom access level in Planning. 
    * You can only assign a Planning Standard license to an access level in Planning. This is the only license available to assign to an access level in Planning when purchased as a standalone product. 

        For information, see [Manage your instance of Adobe Workfront Planning as a standalone product](/help/quicksilver/planning/planning-sta/manage-planning-sta-instance.md). 

</div>
-->

## Verwalten von Benutzern in Workfront Planning als eigenständiges Produkt

1. Führen Sie als Planning-Admin einen der folgenden Schritte aus:

   * Wenn Sie Neukunde von Workfront Planning sind, erhalten Sie eine E-Mail von Adobe Workfront, in der Sie darauf hingewiesen werden, dass Sie jetzt über ein Konto in Adobe Workfront verfügen. Verwenden Sie den Link in der E-Mail, um sich bei der Admin Console anzumelden.

   * Wenn Sie bereits ein Workfront Planning-Administrator sind und andere zu Ihrem Konto hinzufügen möchten, melden Sie sich bei Admin Console an.

   Weitere Informationen finden Sie unter [Verwalten von Benutzern in der Adobe Admin Console](/help/quicksilver/administration-and-setup/add-users/create-and-manage-users/admin-console.md).

1. Beginnen Sie in der Admin Console damit, Benutzer auf einer der folgenden Registerkarten hinzuzufügen:

   * **Administratoren**: Benutzer werden in Planning automatisch als Planning-Administrator erstellt.
   * **Benutzer**: In Workfront Planning müssen Sie eine Zugriffsebene zuweisen.

1. (Bedingt) Melden Sie sich von der Adobe CX Enterprise-Startseite aus bei Workfront an.

   Workfront Planning wird geöffnet.
1. Klicken Sie auf **Hauptmenü** > **Benutzer** > **Neuer Benutzer**.

   ![Neues Benutzerfeld in Planning eigenständig](assets/new-user-box-planning-sta.png)

1. Aktualisieren Sie im Feld **Neuer Benutzer** die folgenden Informationen:

   * **Vorname(n)**: Der Name, den Sie der Admin Console hinzugefügt haben.
   * **Nachname**: Der Name, den Sie der Admin Console hinzugefügt haben.
   * **E-Mail-Adresse (Benutzername)**: Dieselbe E-Mail, die Sie der Admin Console hinzugefügt haben.
   * **Benutzer ist aktiv**: Wenn Sie angeben möchten, dass der Benutzer aktiv ist und sich bei Workfront Planning anmelden und Datensätzen zugewiesen werden kann, aktivieren Sie die Einstellung.
   * **Zugriffsebene**: Select Planning Standard für Benutzer ohne Administratorrechte. Das ist die einzige Option.

     >[!TIP]
     >
     >Durch das Hinzufügen eines Benutzers, der bereits als Administrator in der Admin Console eingerichtet wurde, wird dem Benutzer automatisch die Zugriffsebene „Planning-Administrator“ hinzugefügt. Dieser kann nicht bearbeitet werden.

   * **Teams**: Wählen Sie aus dem Dropdown-Menü Teams aus, die mit dem Benutzer verknüpft werden sollen. Teams müssen erstellt werden, bevor Sie sie Benutzern zuweisen können.

     Weitere Informationen finden Sie unter [Teams verwalten](/help/quicksilver/planning/planning-sta/manage-teams-in-planning-sta.md).

1. Klicken Sie auf **Jetzt hochladen**, um ein Profilbild hinzuzufügen, und klicken Sie dann auf **Speichern**.

1. Klicken Sie auf **Speichern** oder **Person hinzufügen und beginnen Sie eine weitere**, um den Benutzer zu speichern und eine weitere hinzuzufügen.

   Benutzende werden hinzugefügt und erhalten eine E-Mail, um sich bei Workfront Planning anzumelden.
1. (Optional) Führen Sie einen der folgenden Schritte aus, um einen vorhandenen Benutzer zu bearbeiten:

   * Bewegen Sie den Mauszeiger über den Namen des Benutzers in der Liste und klicken Sie dann auf das Menü **Mehr** ![Mehr Menü](assets/more-menu.png) > **Benutzer bearbeiten**
   * Select den Benutzer in der Liste aus und klicken dann unten auf der Seite in der blauen Symbolleiste auf **Benutzer bearbeiten**.
1. (Optional) Führen Sie einen der folgenden Schritte aus, um einen Benutzer zu löschen:

   * Bewegen Sie den Mauszeiger über den Namen des Benutzers in der Liste und klicken Sie dann auf das Menü **Mehr** ![Mehr Menü](assets/more-menu.png) > **Benutzer löschen**
   * Select das Team in der Liste aus und klicken dann unten auf der Seite in der blauen Symbolleiste auf **Benutzer löschen**
1. Klicken Sie zur Bestätigung auf **Löschen**.
1. (Optional) Führen Sie einen der folgenden Schritte aus, um einen Benutzer zu deaktivieren:

   * Bewegen Sie den Mauszeiger über den Namen des Benutzers in der Liste und klicken Sie dann auf das Menü **Mehr** ![Mehr Menü](assets/more-menu.png) > **Deaktivieren**
   * Das Team in der Liste Select und anschließend in der blauen Symbolleiste am unteren Seitenrand auf **Deaktivieren** klicken
1. Klicken Sie zur Bestätigung auf **Deaktivieren**.

   Um historische Aufzeichnungen über Ihre Arbeit zu speichern, empfehlen wir, Benutzer zu deaktivieren, anstatt sie zu löschen.

