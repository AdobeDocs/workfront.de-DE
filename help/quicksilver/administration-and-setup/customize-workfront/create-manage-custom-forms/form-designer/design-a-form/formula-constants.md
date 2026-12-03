---
title: Erstellen und Verwenden von Formelkonstanten
user-type: administrator
product-area: system-administration
navigation-topic: create-and-manage-custom-forms
description: Formelkonstanten sind global definierte, wiederverwendbare Ausdrücke, auf die Sie in berechneten Feldern verweisen können.
author: Becky
feature: System Setup and Administration, Custom Forms
role: Admin
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: d5896d07-2812-5418-8b18-8957a0d7f0fb
    internal-label: System Setup and Administration
subfeature_v2:
  - id: d87de1f9-8e24-4c4d-aa4c-a403075091a1
    internal-label: Custom forms
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: a4641e0761e653ccc6925b4511336386dfadad64
workflow-type: tm+mt
source-wordcount: '716'
ht-degree: 6%
---
# Erstellen und Verwenden von Formelkonstanten

{{preview-fast-release-general}}

<!-- BECKY CHECK ME: Confirm the preview/fast-release tag and release timing. -->

Formelkonstanten sind global definierte, wiederverwendbare Ausdrücke, auf die Sie in berechneten Feldern in Adobe Workfront verweisen können.

Wie ein berechnetes Feld besteht eine Formelkonstante aus drei Komponenten:

* **Name:** Eine eindeutige Kennung, die nach dem Erstellen der Konstante nicht geändert werden kann.
* **Ausdruck:** Ein gültiger Formelausdruck.
* **Beschreibung:** (Optional) Der Zweck der Formelkonstanten.

Im Gegensatz zu berechneten Feldern, deren Ausdrücke in einem bestimmten benutzerdefinierten Formular definiert sind, werden Formelkonstanten global definiert. Sie können denselben Ausdruck in mehreren benutzerdefinierten Formularen wiederverwenden, ohne die Berechnungslogik zu duplizieren.

## Zugriffsanforderungen

+++ Erweitern, um die Zugriffsanforderungen für die in diesem Artikel beschriebene Funktionalität anzuzeigen.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>Adobe Workfront-Paket</td> 
   <td><p>Beliebig</p></td> 
  </tr> 
  <tr> 
   <td>Adobe Workfront-Lizenz</td> 
   <td><p>Standard</p>
       <p>Abo</p></td>
  </tr> 
  <tr> 
   <td>Konfigurationen der Zugriffsebene</td> 
   <td> <p>Administrativer Zugriff auf benutzerdefinierte Formulare</p> </td> 
  </tr>  
 </tbody> 
</table>

<!-- BECKY CHECK ME: Access requirements copied from the calculated fields article. Confirm they apply to formula constants. -->

Weitere Informationen finden Sie unter [Zugriffsanforderungen in der Dokumentation zu Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Formelkonstante erstellen

{{step-1-to-setup}}

1. Klicken Sie im linken Bedienfeld auf **Benutzerdefinierte Forms** und dann auf **Formelkonstanten**.

   Auf der Seite Formelkonstanten wird eine Liste der vorhandenen Formelkonstanten angezeigt.

1. Klicken Sie auf **Neue Formelkonstante**.
1. Geben Sie einen eindeutigen Namen für die Formelkonstante ein.

   Sie können den Namen nicht mehr ändern, nachdem Sie die Formelkonstante gespeichert haben.
1. Geben Sie einen gültigen Ausdruck ein.
1. (Optional) Geben Sie eine Beschreibung ein.
1. Klicken Sie auf **Speichern**.

<!-- BECKY CHECK ME: Confirm the navigation path (Setup > Custom Forms > Formula constants) and the button labels. -->

>[!INFO]
>
>**Beispiel:** Mit der folgenden Formelkonstanten wird die Anzahl der Tage zwischen dem geplanten Startdatum eines Projekts und einem benutzerdefinierten Veröffentlichungsdatum berechnet.
>
><table style="table-layout:auto">
>&gt; <col>
>&gt; <col>
>&gt; <tbody>
>&gt;  <tr><td role="rowheader">Name</td><td>DaysUntilRelease</td></tr>
>&gt;  <tr><td role="rowheader">Ausdruck</td><td><code>DATEDIFF({DE:releaseDate}, {plannedStartDate})</code></td></tr>
>&gt;  <tr><td role="rowheader">Beschreibung</td><td>Berechnet die Anzahl der Tage zwischen dem geplanten Startdatum und dem Veröffentlichungsdatum.</td></tr>
>&gt; </tbody>
>&gt;</table>
>
>Dieser Ausdruck kombiniert ein natives Feld (`plannedStartDate`) und ein benutzerdefiniertes Feld (`releaseDate`).

<!-- BECKY CHECK ME: Confirm the DATEDIFF argument order and that the result is the number of days. -->

## Verwenden einer Formelkonstante in einem berechneten Feld

1. Öffnen eines benutzerdefinierten Formulars.
1. Select : Ein berechnetes Feld.
1. Klicken Sie auf **Maximieren**, um den Berechnungs-Editor zu öffnen.
1. Suchen Sie den Abschnitt **Formelkonstanten** rechts im Editor.
1. Klicken Sie auf die Formelkonstante, um sie in den Ausdruck einzufügen, oder geben Sie die Referenz direkt im Ausdruckseditor ein.

Konstante Formelverweise verwenden die Syntax `{CONST:constantName}`, ähnlich wie benutzerdefinierte Feldverweise, die die Syntax `{DE:fieldName}` verwenden.

<!-- BECKY CHECK ME: Confirm the "Formula constants" section name and its location in the calculation editor. -->

>[!INFO]
>
>**Beispiel:** Um auf die Formelkonstante DaysUntilRelease zu verweisen, geben Sie `{CONST:DaysUntilRelease}` ein.
>
>Sie können Formelkonstanten auch mit anderen Funktionen, Feldern und Operatoren kombinieren. Beispielsweise prüft der folgende Ausdruck, ob die Anzahl der Tage bis zur Veröffentlichung 30 überschreitet:
>
>`IF({CONST:DaysUntilRelease} > 30, "Extended", "Standard")`

Weitere Informationen zu berechneten Feldern finden Sie unter [Hinzufügen berechneter Felder zu einem Formular](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/add-a-calculated-field.md).

## Verwenden von nativen und benutzerdefinierten Feldern in Formelkonstanten

Berechnete Felder sind mit den Objekttypen ihrer benutzerdefinierten Formulare verknüpft, sodass ihre Ausdrücke nur auf Felder verweisen können, die von diesen Objekttypen unterstützt werden. Beispielsweise können Sie das native Feld `{firstName}` in einem berechneten Feld in einem benutzerdefinierten Benutzerformular verwenden, jedoch nicht in einem benutzerdefinierten Projektformular.

Formelkonstanten sind keinem bestimmten Objekttyp zugeordnet. Wenn Sie ein Feld definieren, können Sie auf jedes native oder benutzerdefinierte Feld im System verweisen.

Objekttypbeschränkungen gelten auch dann, wenn Sie eine Formelkonstante in einem Ausdruck verwenden. Eine Formelkonstante mit dem Namen FullName hat beispielsweise diesen Ausdruck:

`CONCAT({firstName}, " ", {lastName})`

Sie können diese Konstante in einem berechneten Feld in einem benutzerdefinierten Benutzerformular verwenden. Sie können sie nicht in einem benutzerdefinierten Formular des Projekts verwenden, da der Projektobjekttyp die referenzierten Felder nicht unterstützt.

Durch die globale Definition einer Formelkonstanten werden Objekttypbeschränkungen nicht überschrieben.

## Verschachtelte Formelkonstanten

Eine Formelkonstante kann andere Formelkonstanten referenzieren. Auf diese Weise können Sie komplexe Berechnungen in kleinere, wiederverwendbare Ausdrücke unterteilen.

>[!INFO]
>
>**Beispiel:** Die Formelkonstante ReleaseDurationInWeeks verweist zur Berechnung der Dauer in Wochen auf die Formelkonstante DaysUntilRelease .
>
>Name: `ReleaseDurationInWeeks`
>
>Ausdruck: `{CONST:DaysUntilRelease} / 7`

## Formelkonstante bearbeiten

Nachdem Sie eine Formelkonstante erstellt haben, können Sie ihren Namen nicht ändern. Sie können den Ausdruck aktualisieren.

Wenn Sie eine Formelkonstante bearbeiten, werden im Dialogfeld „Bearbeiten“ die benutzerdefinierten Formulare aufgelistet, die in ihren berechneten Feldausdrücken darauf verweisen.

Wenn Sie Ihre Änderungen speichern, steuert das Kontrollkästchen **Auf vorhandene Berechnungen anwenden**, ob vorhandene berechnete Feldwerte mit dem aktualisierten Ausdruck neu berechnet werden:

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Ausgewählt</td> 
   <td>Nach dem Speichern werden die Berechnungen für alle vorhandenen Objekte neu berechnet, an die die betroffenen benutzerdefinierten Formulare angehängt sind.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Nicht ausgewählt</td> 
   <td>Vorhandene berechnete Feldwerte ändern sich beim Speichern nicht. Nachfolgende Berechnungen verwenden den aktualisierten Ausdruck.</td> 
  </tr> 
 </tbody> 
</table>

<!-- BECKY CHECK ME: Confirm whether formula constants can be deleted, and whether recalculation on many objects is delayed. -->

## Einschränkungen bei Formelkonstanten

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Eindeutige Bezeichnung</td> 
   <td>Jede Formelkonstante muss einen eindeutigen Namen haben.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Namensänderung</td> 
   <td>Nach dem Erstellen der Konstante können die Namen nicht mehr geändert werden.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Konstanten pro berechnetem Ausdruck</td> 
   <td>Maximal 100.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Verschachtelte konstante Tiefe</td> 
   <td>Maximal 10 Stufen.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">Kompatibilität des Objekttyps</td> 
   <td>Alle referenzierten Felder müssen von dem Objekttyp unterstützt werden, in dem Sie die Konstante verwenden.</td> 
  </tr> 
 </tbody> 
</table>

<!-- BECKY CHECK ME: Confirm whether the 100-constant maximum counts nested constants. -->
