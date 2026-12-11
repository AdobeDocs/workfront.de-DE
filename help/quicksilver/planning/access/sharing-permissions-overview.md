---
title: Übersicht über Freigabeberechtigungen in Adobe Workfront Planning
description: Nicht alle Benutzenden in der Organisation haben dieselben Berechtigungen für die Verwendung von Adobe Workfront Planning. In diesem Artikel werden allgemeine Informationen zum Freigeben oder Entfernen von Berechtigungen für einen Adobe Workfront Planning-Arbeitsbereich oder eine Ansicht beschrieben.
author: Alina
feature: Workfront Planning
role: User, Admin
recommendations: noDisplay, noCatalog
exl-id: 698036a6-b3b4-44a9-91ee-63fdb6a646a1
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/eF7kBTsursbrsXr8Lo6ql6U5JBLQDvi6nw4JDpRxClw'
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
source-git-commit: aaad328c8406796392e77f8434f3b85f55bfbe2c
workflow-type: tm+mt
source-wordcount: '1587'
ht-degree: 5%
---
<!--over time, this article should look like this one does: https://eperienceleague.adobe.com/docs/workfront/using/basics/grant-request-object-permissions/sharing-permissions-on-objects-overview.html?lang=en-->

<!--remove the Prod and Preview references when we release to Prod-->

# Überblick über das Freigeben von Berechtigungen in Adobe Workfront-Planung


<span class="preview">Die hervorgehobenen Informationen auf dieser Seite beziehen sich auf Funktionen, die noch nicht allgemein verfügbar sind. Sie ist nur in der Vorschau -Umgebung für alle Kunden verfügbar. Nach der Veröffentlichung in der Vorschau sind dieselben Funktionen auch monatlich in der Produktionsumgebung für Kunden verfügbar, die schnelle Versionen aktiviert haben. </span>

<span class="preview">Informationen zu Schnellversionen finden Sie unter [Aktivieren oder Deaktivieren von Schnellversionen für Ihre Organisation](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>


{{planning-important-intro}}

Sie können Berechtigungen für einen Adobe Workfront Planning-Arbeitsbereich, einen Datensatztyp oder eine Ansicht freigeben oder entfernen.

Sie können auch Planungsanfrageformulare freigeben. Weitere Informationen finden Sie unter [Anforderungsformular erstellen und verwalten in Adobe Workfront Planning](/help/quicksilver/planning/requests/create-request-form.md).

In diesem Artikel werden die Berechtigungsebenen für Workfront Planning-Arbeitsbereiche, Datensatztypen, Datensätze, Felder und Ansichten beschrieben.

## Objekte, die Sie in Adobe Workfront Planning freigeben können

Einige Workfront Planning-Objekte können manuell freigegeben werden, während andere Objekte diese Berechtigungen von anderen Objekten erben.

Sie können die folgenden Objekte in Workfront Planning manuell freigeben:

* Arbeitsbereiche

  * Sie können Arbeitsbereiche innerhalb Ihrer Organisation für Benutzer, Gruppen, Teams, Unternehmen und Aufgabengebiete freigeben.
  * Wenn Sie einen Arbeitsbereich freigeben, werden alle Datensatztypen, Datensätze und Felder, die mit den Arbeitsbereichen verknüpft sind, ebenfalls freigegeben.
  * Wenn Sie einen Arbeitsbereich freigeben, werden Ansichten nicht freigegeben. Ansichten werden separat freigegeben.

  Weitere Informationen finden Sie unter [Freigeben von Arbeitsbereichen](/help/quicksilver/planning/access/share-workspaces.md)

* Eintragstypen

  * Sie können Datensatztypen innerhalb Ihrer Organisation für Benutzer, Gruppen, Teams, Unternehmen und Aufgabengebiete freigeben.
  * Die Ebene der für den Arbeitsbereich gewährten Berechtigungen wird als geerbte Berechtigungen für den Datensatztyp angezeigt.
  * Sie können keinen Datensatztyp mit einer höheren Berechtigungsstufe freigeben, als der Benutzer für den Arbeitsbereich hat.

  Weitere Informationen finden Sie unter [Freigeben von Datensatztypen](/help/quicksilver/planning/access/share-record-types.md).

* Einträge

  * Sie können Datensätze für Personen innerhalb Ihrer Organisation, für Benutzer, Gruppen, Teams, Unternehmen und Aufgabengebiete freigeben.
  * Benutzer erben standardmäßig Berechtigungen vom Arbeitsbereich und vom Datensatztyp.
  * Sie können einen Datensatz nicht mit einer höheren oder niedrigeren Berechtigungsstufe freigeben, als der Benutzer für den Datensatztyp hat.

  Weitere Informationen finden Sie unter [Datensätze freigeben](/help/quicksilver/planning/access/share-records.md).

* Felder

  * Sie können Felder innerhalb Ihrer Organisation für Benutzer, Gruppen, Teams, Unternehmen und Aufgabengebiete freigeben.
  * Der Zugriff auf ein Feld erfolgt durch die Kombination der folgenden Einstellungen:

    * **Geerbte Berechtigungen**: Standardmäßig erbt ein Feld den gleichen Zugriff, den jemand auf den Datensatztyp hat. Sie können geerbte Berechtigungen deaktivieren und Benutzern einen geringeren Zugriff auf das Feld gewähren, als sie ihn für den Datensatztyp haben.
    * Die **Benutzer mit Zugriff auf den Datensatztyp können** anzeigen oder **Nur eingeladene Benutzer können auf die**-Auswahl zugreifen. Sie können entweder zulassen, dass jeder Benutzer mit Berechtigungen für den Arbeitsbereich das Feld anzeigen kann, oder Berechtigungen nur für einzelne Entitäten erteilen.

  Weitere Informationen finden Sie unter [Freigeben von Feldern](/help/quicksilver/planning/access/share-fields.md).

* Ansichten

  * Sie müssen Benutzenden, einschließlich Systemadministratoren, Berechtigungen für den Zugriff auf Ansichten erteilen, getrennt von ihren Berechtigungen für den Zugriff auf Arbeitsbereiche.
  * Wenn Sie eine Ansicht freigeben, werden alle Ansichtselemente freigegeben, einschließlich Filter, Gruppierung, Sortierung oder Einstellungen.
  * Wenn Sie eine Ansicht freigeben, werden die in der Ansicht sichtbaren Datensätze nicht freigegeben. Datensätze müssen durch die Freigabe von Arbeitsbereichen freigegeben werden.
  * Sie können eine Ansicht öffentlich für Personen außerhalb Ihrer Organisation freigeben, wenn Sie einen öffentlichen Link für eine Ansicht generieren. Personen, die über einen öffentlichen Link auf die Datensatzseite zugreifen, können alle Datensätze und ihre Felder anzeigen, einschließlich der verbundenen Datensätze und Felder.

  Weitere Informationen finden Sie unter [Ansichten freigeben](/help/quicksilver/planning/access/share-views.md).


## Überlegungen zur Freigabe von Objekten in Adobe Workfront Planning

* Ihr Adobe Workfront-Lizenztyp arbeitet mit Ihren Workfront Planning-Berechtigungen zusammen, um Ihnen Zugriff zum Anzeigen, Bereitstellen oder Verwalten von Arbeitsbereichen und deren Objekten zu gewähren.

  Informationen dazu, wie sich Lizenztypen auf Berechtigungsebenen für Workfront Planning auswirken, finden Sie unter [Übersicht über Lizenztypen bei Verwendung von Adobe Workfront Planning](/help/quicksilver/planning/access/license-type-overview.md).
* Systemadministratoren können alle Arbeitsbereiche im System verwalten, einschließlich der Arbeitsbereiche, die sie nicht erstellt haben.
* Andere Benutzende, einschließlich Systemadministratoren, können nur auf Ansichten zugreifen, die sie erstellt haben oder die für sie freigegeben wurden. Systemadministratoren können nur Berechtigungen zum Verwalten einer Ansicht erteilen.

* Wenn Sie Arbeitsbereiche und Datensatztypen für andere freigeben, wird die Berechtigungsstufe des Datensatztyps automatisch auf die Datensätze und Felder vererbt, die mit ihnen standardmäßig verknüpft sind.

* Sie können Planning-Objekte wie folgt freigeben:

  * Intern können Sie Workfront Planning-Objekte für die folgenden Workfront-Entitäten freigeben:

    * Benutzende
    * Gruppen
    * Teams
    * Firmen
    * Aufgabengebiete

    Sie können ein Planning-Objekt für bis zu 100 Entitäten pro Objekt freigeben.

  * Intern durch die Freigabe eines Links zu einem Arbeitsbereich oder einer Ansicht mit anderen Planning-Benutzern. Die folgenden Szenarien sind vorhanden:

    * Benutzer, die den Link zu einem Arbeitsbereich erhalten, müssen aktive Benutzer sein und sich bei Workfront anmelden, um auf den Arbeitsbereich zuzugreifen.
    * Benutzer, die einen internen Freigabelink für eine Ansicht erhalten, müssen aktive Benutzer sein und sich bei Workfront anmelden, um auf die Ansicht zuzugreifen.
  * Extern durch Freigeben eines öffentlichen Freigabe-Links zu einer Ansicht für externe Benutzer, die kein Workfront-Konto haben.

## Freigeben von Berechtigungen für Adobe Workfront Planning-Objekte

Die Tabellen in den folgenden Abschnitten veranschaulichen die Berechtigungsebenen, die Sie beim Freigeben eines Arbeitsbereichs oder einer Ansicht auswählen können, und geben an, welche Funktionen jede Ebene zulässt.

>[!IMPORTANT]
>
>Nicht alle Benutzer können über die unten beschriebenen Berechtigungsebenen verfügen. Die individuelle Lizenz eines Benutzers bestimmt, welche Berechtigungsstufe er für Workfront Planning-Objekte erhalten kann.
>
>Nur Benutzer von Standard- (oder Plan-) Lizenzen können über die Berechtigungen Beitragen oder Verwalten für Arbeitsbereiche und Verwalten von Berechtigungen für Ansichten verfügen.
> 
>Benutzer mit allen anderen Lizenztypen können Ansichtsberechtigungen für Arbeitsbereiche und Ansichten haben.
>
>Weitere Informationen finden Sie unter [Übersicht über den Lizenztyp bei Verwendung von Adobe Workfront Planning](/help/quicksilver/planning/access/license-type-overview.md).


### Berechtigungen für Arbeitsbereiche

Sie müssen Benutzern Berechtigungen für Arbeitsbereiche erteilen, damit sie Zugriff auf die folgenden Entitäten erhalten:

* Arbeitsbereiche
* Eintragstypen
* Einträge
* Felder

Im Folgenden finden Sie die Berechtigungsebenen für Arbeitsbereiche:

|        | Verwalten | Mitwirken | Ansicht |
|--------|--------|------------|-------|
| Bearbeiten | ✓ |            |       |
| Freigeben | ✓ |            |       |
| Löschen | ✓ |            |       |
| Ansicht | ✓ | ✓ | ✓ |


Zusätzlich zu den in der obigen Tabelle beschriebenen Berechtigungen können Sie bei der Freigabe auch den Eigentümer eines Arbeitsbereichs ändern. Weitere Informationen finden Sie unter [Freigeben von Arbeitsbereichen](/help/quicksilver/planning/access/share-workspaces.md).


### Berechtigungen für Datensatztypen

<!--
 old access:
In the Production environment, Record Type permissions are always inherited when you grant permissions to the workspace.

The following are the levels of permissions for record types: 


|        | Manage | Contribute | View  |
|--------|--------|------------|-------|
| Create | ✓      |            |       |
| Delete | ✓      |            |       |
| Edit   | ✓      |            |       |
| View   | ✓      | ✓          | ✓     |

-->

Berechtigungen vom Typ „Datensatz“ werden immer vererbt, wenn Sie Berechtigungen für den Arbeitsbereich erteilen.

Sie können die geerbten Berechtigungen des Datensatztyps, die Sie vom Arbeitsbereich erhalten haben, entfernen.

Sie können Benutzenden für den Datensatztyp niedrigere Berechtigungen erteilen als für den Arbeitsbereich.

Folgendes können Sie jedoch nicht tun:

* Gewähren Sie höhere Berechtigungen für den Datensatztyp als Benutzer für den Arbeitsbereich.
* Erteilen Sie Workspace-Managern niedrigere Berechtigungen für einen Datensatztyp.
* Entfernen Sie Anzeigeberechtigungen für den Datensatztyp oder den Arbeitsbereich, indem Sie Benutzer aus den Berechtigungen für den Datensatztyp entfernen.\
  <!--* <span class="preview">In the Preview environment, you can give specific users permissions to a record type, regardless of their permission to the workspace. They would be able to access the record type directly from a link or through the API.</span>-->

Die folgenden Szenarien sind vorhanden: <!--will this table change with manual permissions to "only invited users"??-->

| Workspace-Berechtigungen | Automatische geerbte Berechtigungen für einen Datensatztyp | Mögliche Datensatztyp-Berechtigungen, wenn übernommene Berechtigungen deaktiviert (manuell gewährt) werden |
|--------|--------|-------------|
| Verwalten | Verwalten | Verwalten, Entfernen von Berechtigungen* |
| Mitwirken | Mitwirken | Beitragen, Anzeigen, Entfernen von Berechtigungen* |
| Ansicht | Ansicht | Anzeigen, Entfernen von Berechtigungen* |

>[!NOTE]
>
>*Wenn Sie Berechtigungen von einem Datensatztyp entfernen, behalten Benutzer weiterhin Anzeigeberechtigungen für den Arbeitsbereich und alle Datensatztypen bei, es sei denn, Sie entfernen deren Berechtigungen vom Arbeitsbereich.

### Berechtigungen für Datensätze

Datensatzberechtigungen werden vom Datensatztyp übernommen, wenn Sie standardmäßig Berechtigungen für den Arbeitsbereich und den Datensatztyp gewähren.

<!--
In the Production environment, the following are the levels of permissions for records: 


|        | Manage | Contribute | View  |
|--------|--------|------------|-------|
| Create | ✓      |     ✓       |       |
| Delete | ✓      |     ✓       |       |
| Edit   | ✓      |    ✓        |       |
| View   | ✓      | ✓          | ✓     |
-->

Im Folgenden finden Sie Berechtigungsebenen für Datensätze:

|        | Verwalten | Ansicht |
|--------|--------|-------|
| Erstellen | ✓ |       |
| Löschen | ✓ |       |
| Bearbeiten | ✓ |       |
| Ansicht | ✓ | ✓ |

Datensatzberechtigungen werden immer vererbt, wenn Sie Berechtigungen für den Arbeitsbereich und den Datensatztyp gewähren.

Sie können die geerbten Berechtigungen des Datensatzes, die Sie vom Datensatztyp erhalten haben, entfernen. Workspace-Manager und Datensatzersteller behalten die Verwaltungsberechtigungen für den Datensatz bei.

Sie können Benutzenden für den Datensatz keine Berechtigungen erteilen, die niedriger oder höher sind als die für den Datensatztyp.

Die folgenden Szenarien sind vorhanden:

| Berechtigungen für Workspace und Datensatztypen | Automatische geerbte Berechtigungen für einen Datensatz | Mögliche Datensatzberechtigungen, wenn geerbte Berechtigungen deaktiviert (manuell gewährt) sind |
|--------|--------|-------------|
| Verwalten | Verwalten | Verwalten, Entfernen von Berechtigungen* |
| Mitwirken | Verwalten | Verwalten, Entfernen von Berechtigungen* |
| Ansicht | Ansicht | Anzeigen, Entfernen von Berechtigungen* |

>[!NOTE]
>
>*Wenn Sie Berechtigungen aus einem Datensatz entfernen, behalten Benutzer weiterhin die Anzeigeberechtigungen für den Arbeitsbereich und den Datensatztyp bei, es sei denn, Sie entfernen deren Berechtigungen aus dem Arbeitsbereich.

### Berechtigungen zum Aufzeichnen von Feldern

<!--

#### Permissions to record fields in the Production environment


Permissions to edit field settings are inherited from the record type, when you grant permissions to the workspace and the record type.

The following permissions refer to the fields settings and not to the values associated with each field. To edit field values you must have permissions to edit records. 

|        | Manage | Contribute | View  |
|--------|--------|------------|-------|
| Create | ✓      |            |       |
| Delete | ✓      |            |       |
| Edit   | ✓      |            |       |
| View   | ✓      | ✓          | ✓     |
-->

Berechtigungen für Feldeinstellungen werden vom Datensatztyp übernommen, wenn Sie Berechtigungen für den Arbeitsbereich und den Datensatztyp gewähren.

Die folgenden Berechtigungen beziehen sich auf die Feldeinstellungen und nicht auf die mit den einzelnen Feldern verknüpften Werte.

|        | Verwalten | Mitwirken | Ansicht |
|--------|--------|------------|-------|
| Erstellen | ✓ |            |       |
| Löschen | ✓ |            |       |
| Bearbeiten | ✓ |            |       |
| Ansicht | ✓ | ✓ | ✓ |


Berechtigungen für Feldwerte werden vom Datensatztyp übernommen und arbeiten mit den Berechtigungen für die Datensätze zusammen.

Sie können Berechtigungen für die Werte einzelner Felder verwalten und Felder einschränken, die möglicherweise vertrauliche Informationen enthalten.

Sie können den Feldwerten die folgenden Berechtigungen erteilen, indem Sie ein Feld freigeben:

|        | Verwalten | Ansicht |
|--------|--------|------|
| Löschen | ✓ |      |
| Bearbeiten | ✓ |      |
| Ansicht | ✓ | ✓ |

Benutzer müssen mindestens über Anzeigeberechtigungen für den Datensatztyp verfügen, um auf die Felder zugreifen zu können.

<div class="preview">

Möglicherweise ist zusätzlicher Zugriff auf Finanzdaten in der Zugriffsebene eines Benutzers erforderlich, um auf Felder vom Typ Währung zuzugreifen. Weitere Informationen finden Sie unter [Felder erstellen](/help/quicksilver/planning/fields/create-fields.md).

</div>

### Berechtigungen für Ansichten

Für Datensatzansichten müssen Sie separate Berechtigungen erteilen. Bei der Erteilung von Berechtigungen für den Arbeitsbereich werden keine Berechtigungen für die Datensatzansichten im Arbeitsbereich gewährt.

Sie müssen Benutzern die Berechtigung für Ansichten erteilen, damit sie Zugriff auf die folgenden Ansichtselemente haben:

* Filter
* Sichtbarkeit der Felder
* Sortieren
* Gruppierung
* Zeilenhöhe
* Einstellungen

Sie können Ansichten intern oder öffentlich austauschen.

Im Folgenden finden Sie die Berechtigungsebenen für Ansichten und Ansichtselemente:

| Interne Freigabe | Verwalten (nur eingeladene Personen können darauf zugreifen) | Anzeigen (nur eingeladene Personen können darauf zugreifen) | Alle Personen im Arbeitsbereich können* |
|--------|--------|-------|------------------------------|
| Bearbeiten | ✓ |       |                            |
| Löschen | ✓ |       |                            |
| Freigeben | ✓ |       |                           |
| Ansicht | ✓ | ✓ | ✓ |
| Anwenden | ✓ | ✓ | ✓ |

| Öffentliche Freigabe | Ansicht |
|--------|-------|
| Ansicht | ✓ |
| Anwenden | ✓ |

>[!NOTE]
>
>*Benutzer müssen über Ansichtsberechtigungen oder höhere Berechtigungen für einen Arbeitsbereich verfügen, um Zugriff auf diese Ansicht zu erhalten.


<!--
old view permissions, before sharing View permissions to a view through a workspace:
|        | Manage | View  |
|--------|--------|-------|
| Edit   | ✓      |       |                            
| Delete | ✓      |       |                            
| Share  | ✓       |       |                           
| View   | ✓      | ✓     |                         
| Apply  | ✓      | ✓     |


|        | Manage (Only invited people can access) | View (Only invited people can access)  |Everyone in the workspace can view*|
|--------|--------|-------|------------------------------|
| Edit   | ✓      |       |                            |
| Delete | ✓      |       |                            |
| Share  | ✓       |       |                           |
| View   | ✓      | ✓     | ✓                         |
| Access the view  | ✓      | ✓     | ✓                          |
| Apply temporary filters, groupings, sort  | ✓      | ✓     | ✓                          |
-->
