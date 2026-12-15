---
user-type: administrator
content-type: reference
product-area: system-administration;timesheets
navigation-topic: configure-timesheets-and-schedules
title: Stundentypen verwalten
description: Stundentypen können mit Stundeneinträgen verknüpft werden. Stundentypen sind Beschriftungen, mit denen Sie Ihre Stundeneinträge definieren. Stundentypen können für allgemeine Zeit oder für projektspezifische Zeit sein.
author: Alina
feature: System Setup and Administration
role: Admin
exl-id: ad0d141b-3e56-4bb1-be24-4dd9203e7881
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/3aCTuC7LupZScQ-xJDy1bhsyXT3W95zv5kvV9KBhQEs'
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
source-git-commit: 0765c0f585fe3ac1f055d601ce2aa21fbe2da3d1
workflow-type: tm+mt
source-wordcount: '1134'
ht-degree: 4%
---
# Stundentypen verwalten

<!--Audited: 05/2025-->

<!--
DON'T DELETE, DRAFT OR HIDE THIS ARTICLE. IT IS LINKED TO THE PRODUCT, THROUGH THE CONTEXT SENSITIVE HELP LINKS. 
**Linked to Creating Billing Record
-->

<!--
<span class="preview">The information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>
-->

Stundentypen sind Beschriftungen, mit denen Sie Ihre Stundeneinträge definieren. Stundentypen können mit Stundeneinträgen verknüpft werden.

Es gibt zwei Kategorien von Stundentypen:

* **Projektspezifische Stundentypen**: Diese Zeit wird für Projekte, Aufgaben und Probleme protokolliert. Projektspezifische Stundentypen können Stundeneinträgen an einer beliebigen Stelle in [!DNL Adobe Workfront] zugeordnet werden, wo Sie die Zeit für Projekte, Aufgaben und Probleme protokollieren können.

  Beim Protokollieren der Zeit in [!DNL Workfront] hängen die verfügbaren projektspezifischen Stundentypen von den Konfigurationsoptionen ab, die auf System-, Projekt- und Benutzerebene festgelegt wurden.

  Die folgenden standardmäßigen projektspezifischen Stundentypen sind immer verfügbar:

  * Projektzeit
  * Aufgabenzeit
  * Problemzeit

  Der [!DNL Workfront]-Administrator bestimmt, welche projektspezifischen Stundentypen zur Verfügung gestellt werden, wie unter [Festlegen von Stundentypen und Verfügbarkeit](../../../timesheets/create-and-manage-timesheets/define-hour-types-and-availability.md) beschrieben.

  >[!NOTE]
  >
  >Wenn Sie projektspezifische Stundentypen in Ihrem [!DNL Workfront]-System aktivieren, muss mindestens ein projektspezifischer Stundentyp für jedes Projekt in Ihrem System aktiviert sein. Sie können einen projektspezifischen Stundentyp nicht auf Systemebene aktivieren und haben keine projektspezifischen Stundentypen auf Projektebene verfügbar.

* **Allgemeine Stundentypen**: Allgemeine Stunden können keinem Projekt, keiner Aufgabe und keinem Problem zugeordnet werden und werden direkt in einer Arbeitszeittabelle protokolliert.

Informationen zur Protokollierung und Zuordnung von Stunden zu Stundentypen finden Sie unter [Zeit protokollieren](/help/quicksilver/timesheets/create-and-manage-timesheets/log-time.md).

## Zugriffsanforderungen

+++ Erweitern, um die Zugriffsanforderungen für die in diesem Artikel beschriebene Funktionalität anzuzeigen.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>[!DNL Adobe Workfront] Packstück</td> 
   <td><p>Beliebig</p></td> 
  </tr> 
  <tr> 
   <td>[!DNL Adobe Workfront] Lizenz</td> 
   <td><p>[!UICONTROL Standard]</p>
       <p>[!UICONTROL Plan]</p></td>
  </tr> 
  <tr> 
   <td>Konfigurationen der Zugriffsebene</td> 
   <td>[!UICONTROL Systemadministrator]</td> 
  </tr> 
 </tbody> 
</table>

Weitere Informationen finden Sie unter [Zugriffsanforderungen](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md) in der Dokumentation zu Workfront.

+++

## Integrierte Stundentypen

Workfront verfügt über eine Reihe integrierter Stundentypen. Diese Stundentypen können nicht bearbeitet oder ausgeblendet werden.

Die im Lieferumfang von [!DNL Workfront] enthaltenen Stundentypen sind:

* **[!UICONTROL Krankheitszeit]**: Ein allgemeiner Stundentyp, der nicht mit Stundeneinträgen für ein Projekt, eine Aufgabe oder ein Problem verknüpft werden kann. Krankenstunden können nicht als Umsatz gezählt werden.
* **[!UICONTROL Urlaubszeit]**: Ein allgemeiner Stundentyp, der nicht mit Stundeneinträgen für ein Projekt, eine Aufgabe oder ein Problem verknüpft werden kann. Urlaubszeiten können nicht als Umsatz gezählt werden.
* **[!UICONTROL Allgemeiner Mehraufwand]**: Ein allgemeiner Stundentyp, der keinem Stundeneintrag für ein Projekt, eine Aufgabe oder ein Problem zugeordnet werden kann. Sie können in Ihrem Projektplanungsprozess als Umsatz zählen.
* **[!UICONTROL Projektzeit]**: Ein allgemeiner Stundentyp, der nur Stundeneinträgen in einem Projekt zugeordnet werden kann.
* **[!UICONTROL Aufgabenzeit]**: Ein allgemeiner Stundentyp, der nur Stundeneinträgen für eine Aufgabe zugeordnet werden kann.
* **[!UICONTROL Anfragezeit]**: Ein allgemeiner Stundentyp, der nur Stundeneinträgen für ein Problem zugeordnet werden kann.

## Stundentypen erstellen

Als [!DNL Workfront]-Administrator können Sie Stundentypen für Ihre Organisation auf System- und Projektebene erstellen.

Nachdem Sie Stundentypen auf Systemebene definiert haben, können Benutzerinnen und Benutzer definieren, welche Stundentypen für bestimmte Projekte oder für bestimmte Benutzerinnen und Benutzer verfügbar sind.

Weitere Informationen finden Sie unter [Festlegen von Stundentypen und Verfügbarkeit](../../../timesheets/create-and-manage-timesheets/define-hour-types-and-availability.md)

Stundentypen erstellen:

{{step-1-to-setup}}

1. Klicken Sie im linken Bedienfeld auf **Arbeitszeittabelle und Stunden** und dann auf **Stundentypen**.

1. Klicken Sie im Abschnitt **Stundentypen** auf **Neuer Stundentyp**.
1. Geben Sie im Dialogfeld **Neue Stundentypen** die folgenden Informationen an:

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader">[!UICONTROL Name]</td> 
      <td>Geben Sie einen Namen für den Stundentyp ein, der im System leicht zu erkennen ist.</td> 
     </tr> 
     <tr> 
      <td role="rowheader">[!UICONTROL Beschreibung]</td> 
      <td>Fügen Sie eine Beschreibung für Ihren Stundentyp hinzu.</td> 
     </tr> 
     <tr> 
      <td role="rowheader">[!UICONTROL -Umfang]</td> 
      <td> <p>Select Ob es sich bei dem Stundentyp um einen allgemeinen oder einen projektspezifischen Stundentyp handelt, finden Sie im Dropdown-Menü <strong>Umfang</strong>.</p> <p>Allgemeine Stundentypen sind nur in Arbeitszeittabellen sichtbar und können nicht mit Projekten, Aufgaben oder Problemen verknüpft werden.</p> <p><b>WICHTIG</b></p><p> Wenn Sie einen benutzerdefinierten Stundentyp haben, der [!UICONTROL Project-spezifisch] ist, und Sie ihn in [!UICONTROL Allgemein] ändern, werden alle vorhandenen Aufgaben, Probleme und Projektstunden auf ihre Systemstandardtypen gesetzt.</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">[!UICONTROL Anzahl als Umsatz]</td> 
      <td><p>Select : Wählen Sie diese Option aus, wenn sich der mit diesem Stundentyp verknüpfte Stundeneintrag auf Ihre Umsatzberechnungen auswirken soll.</p>
      <p>Krankenstand und Urlaub können nicht als Umsatz gezählt werden.</p>
      <p><b>NOTIZ</b></p>
      <p>Wenn allgemeine Stundentypen als Umsatz gezählt werden, wird der Kostensatz, der dem Profil des Benutzers zugeordnet ist, der die Zeit erfasst, mit den Stundenkosten verknüpft.  
      </td> 
     </tr> 
    </tbody> 
   </table>

1. Klicken Sie auf **Speichern**.

   Der Stundentyp wird Ihrem Workfront-System hinzugefügt und ist standardmäßig aktiviert.

## Stundentypen bearbeiten

Als [!DNL Workfront]-Administrator können Sie Stundentypen für Ihre Organisation auf System- und Projektebene bearbeiten.

>[!NOTE]
>
>* Integrierte Stundentypen können nicht bearbeitet werden.
>* Stundentypen können nicht zusammen bearbeitet werden.

{{step-1-to-setup}}

1. Klicken Sie im linken Bedienfeld auf **Arbeitszeittabelle und Stunden** und dann auf **Stundentypen**.

1. Klicken Sie auf einen Namen für den Stundentyp, oder wählen Sie den Stundentyp aus und klicken Sie anschließend auf **Bearbeiten**.
1. Geben Sie im Dialogfeld **Stundentypen bearbeiten** die folgenden Informationen an:

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader">[!UICONTROL Name]</td> 
      <td>Geben Sie einen Namen für den Stundentyp ein, der im System leicht zu erkennen ist.</td> 
     </tr> 
     <tr> 
      <td role="rowheader">[!UICONTROL Beschreibung]</td> 
      <td>Fügen Sie eine Beschreibung für Ihren Stundentyp hinzu.</td> 
     </tr> 
     <tr> 
      <td role="rowheader">[!UICONTROL -Umfang]</td> 
      <td> <p>Select Ob es sich bei dem Stundentyp um einen allgemeinen oder einen projektspezifischen Stundentyp handelt, finden Sie im Dropdown-Menü <strong>Umfang</strong>.</p> <p>Allgemeine Stundentypen sind nur in Arbeitszeittabellen sichtbar und können nicht mit Projekten, Aufgaben oder Problemen verknüpft werden.</p> <p><b>WICHTIG</b></p> <p>Wenn Sie einen benutzerdefinierten Stundentyp haben, der [!UICONTROL Project-spezifisch] ist, und Sie ihn in [!UICONTROL Allgemein] ändern, werden alle vorhandenen Aufgaben, Probleme und Projektstunden auf ihre Systemstandardtypen gesetzt.</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">[!UICONTROL Anzahl als Umsatz]</td> 
      <td><p>Select : Wählen Sie diese Option aus, wenn sich der mit diesem Stundentyp verknüpfte Stundeneintrag auf Ihre Umsatzberechnungen auswirken soll.</p>
      <p>Krankenstand und Urlaub können nicht als Umsatz gezählt werden.</p>
      <p><b>NOTIZ</b></p>
      <p>Wenn allgemeine Stundentypen als Umsatz gezählt werden, wird der Kostensatz, der dem Profil des Benutzers zugeordnet ist, der die Zeit erfasst, mit den Stundenkosten verknüpft.  
      </td> 
     </tr> 
    </tbody> 
   </table>


1. Klicken Sie auf **Speichern**.

   Ihre Änderungen werden gespeichert und der Stundentyp wird bearbeitet.

## Stundentypen deaktivieren

Sie können Stundentypen deaktivieren, wenn Sie nicht mehr möchten, dass ihnen Benutzer ihre Stunden zuordnen. Wenn Sie „Stundentypen“ deaktivieren, werden sie an einer beliebigen Stelle in [!DNL Workfront] ausgeblendet, an der Stundentypen sichtbar sind.

>[!NOTE]
>
>* Integrierte Stundentypen können nicht deaktiviert werden.
>* Sie können Stundentypen stapelweise deaktivieren.
>* Wenn Sie einen projektspezifischen Stundentyp deaktivieren, wird die gesamte für diesen Typ protokollierte Zeit automatisch auf einen integrierten projektspezifischen Stundentyp eingestellt. Beispiel: Für ein Projekt protokollierte Zeit ist standardmäßig der Stundentyp Projektzeit; für eine Aufgabe protokollierte Zeit ist standardmäßig der Stundentyp Aufgabenzeit.
>* Wenn Sie einen allgemeinen Stundentyp deaktivieren, bleibt die protokollierte Zeit auf der Arbeitszeittabelle, aber Benutzer können die Zeit für diesen Stundentyp in Zukunft nicht mehr protokollieren.



So deaktivieren Sie einen Stundentyp:

{{step-1-to-setup}}

1. Klicken Sie im linken Bedienfeld auf **[!UICONTROL Arbeitszeittabelle und Stunden]** und dann auf **[!UICONTROL Stundentypen]**.

1. Select Der Stundentyp, den Sie deaktivieren möchten. Sie können mehrere Stundentypen auswählen.

1. Klicken Sie auf **Deaktivieren**.

   ![Stundentyp deaktivieren](assets/activate-and-deactivate-hour-type-links.png)

   Der Stundentyp ist deaktiviert und kann von Benutzern beim Protokollieren von Stunden nicht mehr gefunden werden.

1. (Optional) Um einen Stundentyp erneut zu aktivieren, wählen Sie ihn in der Liste **Stundentypen** aus und klicken Sie dann auf **Aktivieren**.

