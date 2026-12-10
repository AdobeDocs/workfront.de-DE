---
title: Zugriff für die Nutzung des Ideenraums erforderlich
description: Adobe Workfront Planning bietet jetzt eine zusätzliche Funktion, mit der Sie Ideen ausarbeiten können, bevor Sie Ihre Kampagnen starten. Nutzen Sie die Leistungsfähigkeit von KI, um Daten umzuwandeln und Eingaben in greifbare Pläne zu lenken und Teams einen fundierten Ausgangspunkt anstelle einer leeren Seite mit Adobe Ideation-Raum zu bieten.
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
source-git-commit: 189336e0527f37073aecb00b07df5708974a7d46
workflow-type: tm+mt
source-wordcount: '1017'
ht-degree: 1%
---

# Zugriff für die Nutzung des Ideationsraums erforderlich

<span class="preview">Die Informationen auf dieser Seite beziehen sich auf Funktionen, die noch nicht allgemein verfügbar sind. Sie ist nur im Rahmen des Programms **Ideation Space Beta** verfügbar. </span>

<span class="preview">Weitere Informationen finden Sie unter [Erste Schritte mit Ideationsraum für Adobe Workfront Planning](/help/quicksilver/planning/ideation/get-started-with-planning-ideation.md).</span>


>[!IMPORTANT]
>
>Die Informationen in diesem Artikel beziehen sich auf Funktionen, die nur für Workfront-Kunden verfügbar sind, die auch über Adobe Workfront Planning verfügen. Ihr Unternehmen muss ein zusätzliches Planungspaket erwerben.
>
>Die hier beschriebene Funktion ist nicht verfügbar, wenn Ihr Unternehmen Workfront Planning als eigenständiges Produkt erworben hat.
>
>Allgemeine Informationen zu Workfront Planning finden Sie unter [Erste Schritte mit Adobe Workfront Planning](/help/quicksilver/planning/general/planning-overview.md).
> 
>

<!--
Future - when they make it available in Planning: replace the above with this OR ... insert the snippet:

>[!IMPORTANT]
>
>The information in this article refers to Adobe Workfront Planning which your organization can purchase either as an Adobe Workfront package or a standalone product. 
>
>Not all capabilities included in the Planning package are available to Workfront Planning when it is purchased as a standalone product. 
>
>For general information about Workfront Planning, see [Get started with Adobe Workfront Planning](/help/quicksilver/planning/general/planning-overview.md).
> 
>For information about Workfront Planning as a standalone product, see [Get started with Adobe Workfront Planning as a standalone product](/help/quicksilver/planning/planning-sta/planning-sta-overview.md). 
>
-->

Adobe Workfront Planning bietet jetzt eine zusätzliche Funktion, mit der Sie Ideen ausarbeiten können, bevor Sie Ihre Kampagnen starten.

Wenn Sie den Ideationsbereich in Workfront verwenden, können Sie die Dialogfunktionen der Adobe Enterprise CX Coworker in Workfront nutzen, um Daten umzuwandeln und Eingaben in greifbare Pläne zu lenken und Teams einen informierten Ausgangspunkt anstelle einer leeren Seite zu geben.

In diesem Artikel werden die Zugriffsberechtigungen beschrieben, die Sie für den Zugriff auf den Ideationsbereich von Workfront Planning benötigen.

Allgemeine Informationen zu Ideation Space finden Sie unter [Erste Schritte mit Ideation Space für Adobe Workfront Planning](/help/quicksilver/planning/ideation/get-started-with-planning-ideation.md).

## Produktanforderungen

<!--section duplicated here: help/quicksilver/planning/ideation/access-needed-to-use-ideation-space.md-->

>[!NOTE]
>
>Sie benötigen keine separate Anmeldung, um auf Ideation Space zuzugreifen. Sie ist sofort verfügbar, wenn Sie sich bei Workfront anmelden können und gleichzeitig Workfront Planning nutzen.
>
>Weitere Informationen zum Zugriff, der für die Verwendung des Ideationsraums erforderlich ist, finden Sie unter [Zugriff, der für die Verwendung des Ideationsraums erforderlich ist](/help/quicksilver/planning/ideation/access-needed-to-use-ideation-space.md).

Sie können auf den Ideenbereich Ihrer Organisation zugreifen und haben Zugriff auf Folgendes:

* Cloud-Anbieter:

  * Amazon Web Services (AWS)

    Azure- und GCP-Anbieter werden für Ideation Space nicht unterstützt.

* Produkte:

  * Adobe Workfront mit Workfront Planning
  * CX Enterprise Coworker in Workfront

    >[!IMPORTANT]
    >
    >CX Enterprise Coworker ist derzeit nicht für Organisationen im Gesundheits- und Finanzwesen oder in einigen anderen Branchen mit sensiblen Daten verfügbar.
    >
    >KI-Assistent steht diesen Unternehmen zur Verfügung, der Raum für Ideen steht Workfront-Kunden jedoch nicht zur Verfügung, die keine Kollegen haben.

* Adobe-Pakete: <!--Et wanted the Coworker added to these-->

  * Während der Open Beta-Version (beginnend mit dem 12. November 2026) müssen Sie über Folgendes verfügen:

    * Ein Adobe Workfront-Workflow-Paket mit einem Workfront-Planungspaket mit aktiviertem Adobe CX Enterprise Coworker

  * Nach der Veröffentlichung der allgemeinen Verfügbarkeit (geplant für den 1. Februar 2027) haben Sie möglicherweise eine der folgenden Möglichkeiten:

    * Ein Adobe Workfront Workflow-Paket mit einem Workfront Planning-Paket
    * Ein Adobe Workfront Planning als eigenständiges Produkt

    Für beide Pakete muss Adobe CX Enterprise Coworker aktiviert sein




<!--
No longer the case: 

Your organization must purchase a package for the following products to access the Ideation space: 

* An Adobe Workfront Workflow package in addition to a Planning package

    Or
    
    An Adobe Workfront Planning purchased as a standalone product. 
* An Adobe GenStudio for Performance Marketing license

    >[!TIP]
    >
    >GenStudio for Performance Marketing is needed to have access to the correct font entitlements. 

-->

<!--only required for closed beta:* An Adobe Customer Journey Analytics license that includes campaign tracking-->

## System- und Zugriffsebenen-Anforderungen

Der Zugriff auf Ideationsbereiche wird in Workfront konfiguriert, indem eine Kombination aus Einstellungen auf Systemebene und auf Zugriffsebene aktiviert wird.

Die folgenden Einstellungen sind erforderlich, um in Workfront auf Ideation Space zuzugreifen:

* Aktivieren Sie die Einstellungen für Kollegen und MCP im Bereich „Systemeinstellungen“ von Setup <!--check the UI because Becky was going to change it-->.

  Weitere Informationen finden Sie unter [Systemeinstellungen konfigurieren](/help/quicksilver/administration-and-setup/manage-workfront/security/configure-security-preferences.md).

  >[!IMPORTANT]
  >
  >CX Enterprise Coworker ist derzeit nicht für Organisationen im Gesundheits- und Finanzwesen oder in einigen anderen Branchen mit sensiblen Daten verfügbar.
  >
  >KI-Assistent steht diesen Organisationen zur Verfügung.
  >
  >Ideationsraum steht Workfront-Kunden nicht zur Verfügung, die keine Kollegen haben, aber möglicherweise über einen KI-Assistenten verfügen.

* Deaktivieren Sie die folgenden Einstellungen im Abschnitt Zusätzliche Einschränkung festlegen der Zugriffsebene eines Benutzers:

  * CX-Coworker-Panel in Workfront deaktivieren
  * Bereich zum Entwickeln von Ideen deaktivieren

    >[!TIP]
    >
    >Als Workfront-Admin können Sie den Zugriff auf Ideation Space für bestimmte Benutzende einschränken, indem Sie die Einstellung Ideation Space deaktivieren in ihrer Zugriffsebene deaktivieren.
    >
    > Systemadministratoren haben immer Zugriff auf Ideation Space.
    >
    >Weitere Informationen finden Sie unter [Erstellen und Ändern benutzerdefinierter Zugriffsebenen](/help/quicksilver/administration-and-setup/add-users/configure-and-grant-access/create-modify-access-levels.md).

* Akzeptieren des Beta-Abkommens

  Dies ist eine Anforderung während des Beta-Programms. Sie können Ideation Space nicht nutzen, ohne den Bedingungen des Beta-Programms zuzustimmen. Wenn Sie die Vereinbarung akzeptieren, tun Sie dies für Ihre Benutzerin bzw. Ihren Benutzer und nicht für die Organisation. Jeder Nutzer muss die Vereinbarung einzeln akzeptieren.


## Lizenzanforderungen

Ihre Workfront-Zugriffsebene muss die folgenden Lizenztypen enthalten, um auf Ideation Space zugreifen zu können:

* Eine Standard-Workflow-Lizenz, wenn Ihr Unternehmen ein Workflow-Paket zusätzlich zu einem Planungspaket erworben hat.
* Eine Standard Planning-Lizenz, wenn Ihr Unternehmen eine der folgenden Komponenten erworben hat:

  * Ein Workflow- und ein Planungspaket während der offenen Beta-Version
  * Ein Workflow- und ein Planungspaket oder ein Workfront Planning als eigenständiges Produkt nach allgemeiner Verfügbarkeit.

## Anforderungen an Workfront-Planungsberechtigungen

Wenn Sie den Ideation-Bereich aus Workfront Planning verwenden, wird jeder Planning-Datensatz mit einer Zusammenfassung in Ideation-Bereich verbunden.

Die Berechtigungen für die Ideationsspeicherübersicht werden von den Berechtigungen für Workfront-Planungsdatensätze übernommen.

Sie müssen Beitragen oder höhere Berechtigungen für einen Datensatztyp in Planen zum Erstellen von Datensätzen haben, um einen Datensatz im Ideationsbereich zu erstellen oder zu bearbeiten.

Planende Benutzer mit Ansichtsberechtigungen für Datensätze können den Ideenraum eines Datensatzes anzeigen.

Die folgende Tabelle zeigt die Verbindung zwischen den Berechtigungen für Workfront Planning-Datensätze und den kurzen Ideation Space-Berechtigungen:

| Berechtigung auf Datensatzebene planen | Berechtigungen auf kurzer Ebene zu Ideenraum |
|---|---|
| Beitragen von oder höhere Berechtigungen für einen Datensatz | Kann eine Zusammenfassung im Ideenbereich des Datensatzes erstellen |
| Anzeigen der Berechtigungen für einen Datensatz | Kann die Zusammenfassung des Datensatzes im Ideationsraum lesen, ihn jedoch nicht ändern |

Sie können auch eine Ideen-Arbeitsfläche mit anderen teilen. Weitere Informationen finden Sie im folgenden Abschnitt in diesem Artikel.

## Ideenraum-Berechtigungen

<!--this is also duplicated in the intro of the Share an ideation space article-->

Planungsberechtigungen werden in den Ideenraum eines Datensatzes übertragen.

Darüber hinaus können Sie anderen Benutzern die Berechtigung erteilen, den Ideenraum zu verwenden und ihm Ideen hinzuzufügen.

Beachten Sie Folgendes:

* Ersteller von Ideenbeschreibungen haben immer Editor-Berechtigungen für ihre eigenen Beschreibungen.

* Sie müssen über Editor-Berechtigungen für einen Ideenraum verfügen, um Briefs zu erstellen und sie in Planning oder eine Datei zu exportieren.

Im Folgenden finden Sie Ideenraum-Berechtigungen und die Funktionen, die sie bieten:

| Ideationsraum-Berechtigung | Funktionen |
|---|---|
| Bearbeiterin bzw. Bearbeiter | Kann einen Ideenraum bearbeiten, herunterladen und freigeben |
| Kommentator | Kann einen Ideenraum anzeigen und kommentieren |
| Viewer | Kann einen Ideenraum anzeigen |

Weitere Informationen zum Freigeben eines Ideenraums finden Sie unter [Freigeben eines Ideenraums](/help/quicksilver/planning/ideation/share-the-ideation-space.md).

<!--
there is no additional setup for Workfront layout template assignment because Contributors an below cannot access Ideation space; only Standard users
-->


<!-- 
Not sure if this is needed. Maybe all orgs have IMS for all Adobe?? - asking Becky: 

## Org/IMS-level entitlements

Beyond Planning access itself, a customer's IMS Org needs specific entitlements for the full Ideation space experience to work:

| Requirement | Type | Why it matters |
|---|---|---|
| IMS Org with Workfront Planning | Org requirement | Baseline product access |
| IMS Org with GenStudio PEM | Org requirement | Provides the font entitlements and storage needed to use the Ideation space |
| Fonts entitlement | Entitlement | Missing entitlement can block the full Ideation space experience |
| Adobe Cloud Platform / document storage entitlement | Entitlement | Existing documentation indicates users may be able to reach ideation entry points but fail during actual usage if storage-related entitlements are missing |

Historically, some customer teams relied on GenStudio (GenS) provisioning without realizing they could use the Ideation space directly — provisioning conversations should confirm both Planning and GenStudio PEM entitlements are explicitly set up for the Ideation space, not just assumed via GenS.
-->



<!--
From Claude: Internal information, not customer-facing: 

The permissions and entitlement model below reflects what was documented and confirmed as of the Closed Beta (through Aug 2026). Internal teams were still finalizing a formal access-model document and access-level definitions at this time, so treat this as the current best understanding rather than a final spec — confirm against the latest internal documentation before publishing externally.

## Practical checklist for provisioning a customer

1. Confirm the customer has Workfront Planning (via Workflow+Planning or Planning standalone).
2. Confirm the customer's IMS Org has GenStudio PEM entitlements provisioned (not just assumed).
3. Confirm font and document-storage entitlements are active — test actual usage, not just entry-point visibility.
4. Confirm the "strategic ideation" product is enabled at the org level.
5. During Closed Beta, confirm the user-level feature flag is set for named ideation users.
6. Confirm the target users have **create** (not just view) access to the records they need to ideate on.
7. If the Coworker integration inside the Ideation space is in scope, verify its availability separately.

## Packaging

| Detail | Description |
|---|---|
| Included with Workfront Planning | Yes |
| Standalone option | Can also be launched as its own surface |
| Agent platform | Runs within the Adobe Agent Orchestrator |
| Billing | Monetized through Adobe's AI-credits framework |
-->

<!--

Original Claude write-up, in addition to the info above:

## Baseline product requirement

The Ideation space isn't a standalone purchase — you need **Workfront Planning** to access it, through either:

- Adobe Workfront Workflow with a Workfront Planning package, or
- Adobe Workfront Planning as a standalone product

If your org has Workfront Planning, it has the Ideation space too. The Ideation space can't exist without Planning.

For the Closed Beta and Open Beta, the Ideation space is available only to Planning and GenStudio (GenS) customers.

## Customer-level entry requirements (Closed Beta)

To participate in the Closed Beta, customers needed to meet these criteria:

- An active Adobe Customer Journey Analytics (CJA) deployment with campaign tracking in place
- Multi-channel campaigns with a repeatable planning process
- Active use of Workfront Planning for marketing operations
- At least one identified strategist or ideation user who will be the primary Ideation space user

## Org- and user-level enablement

- Workfront surfaces the Ideation space integration to users only after a Workfront administrator enables the **strategic ideation** product at the org level.
- During the Closed Beta, a user-level feature flag also controls access, so org-level enablement alone isn't enough.
- For Open Beta, access is expected to move to an opt-in model, where customers actively configure themselves in, rather than opt-out.

## Record-level permissions

Your Ideation space permissions come from your Workfront Planning record permissions — there's no separate permission system layered on top:

- If you can create a record in Planning, you can also create a canvas in the Ideation space. Any Planning license is sufficient for this.
- If you have read-only access to a record, you have read-only access to the canvas connected to that record.
- If you only have view access to an existing record, you can't open the Ideation space from it. Workfront shows an "Insufficient permissions" message instead.
- Each canvas is related to exactly one record.

>[!NOTE]
>As of August 2026, the team was still defining discrete access levels for the Ideation space. These are expected to include, at minimum, Can read, Can view, and Can create.

## Org and IMS-level entitlements

Beyond Planning access, your organization's IMS Org needs specific entitlements for the Ideation space to work fully.

| Requirement | Type | Why it matters |
|---|---|---|
| IMS Org with Workfront Planning | Org requirement | Baseline product access |
| IMS Org with GenStudio PEM | Org requirement | Provides the font entitlements and storage needed to use the Ideation space |
| Fonts entitlement | Entitlement | A missing entitlement can block the full Ideation space experience |
| Adobe Cloud Platform or document storage entitlement | Entitlement | Users may be able to reach Ideation space entry points but fail during actual use if storage-related entitlements are missing |

>[!IMPORTANT]
>When you provision a customer, confirm that both the Planning and GenStudio PEM entitlements are set up specifically for the Ideation space. Don't assume that GenStudio (GenS) provisioning alone includes Ideation space access.

## Content-sharing and abuse controls

Because the Ideation space lets you create content and share it with other users through Adobe systems, a **Report Abuse** capability is planned as a requirement before General Availability (GA). Workfront needs this roughly one month ahead of GA to support Adobe's platform license agreement process. This capability may reuse the existing Report Abuse functionality from Adobe Horizon rather than being built from scratch.

## Coworker (conversational AI) access

Access to the **Coworker** integration inside the Ideation space, the conversational right-rail assistant, is being rolled out separately from core Ideation space and Planning access:

- As of mid-August 2026, Coworker access wasn't yet generally available for customer testing.
- By August 17, 2026, Coworker was available inside the Ideation space for internal use, but still being refined.
- If you're documenting or testing the Coworker integration inside the Ideation space specifically, verify current availability separately. Don't assume it's included automatically with standard Planning or Ideation space provisioning.

For more information, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md).

-->
