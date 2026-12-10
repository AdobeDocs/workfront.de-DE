---
title: Erste Schritte mit Ideation Space für Adobe Workfront Planning
description: Adobe Workfront Planning bietet jetzt eine zusätzliche Funktion, mit der Sie Ideen ausarbeiten können, bevor Sie Ihre Kampagnen starten. Nutzen Sie die Leistungsfähigkeit von KI, um Daten umzuwandeln und Eingaben in greifbare Pläne zu lenken und Teams einen informierten Ausgangspunkt anstelle einer leeren Seite zu geben.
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
source-wordcount: '1588'
ht-degree: 1%
---

# Erste Schritte mit Ideation Space für Adobe Workfront Planning

<!--
Should we add a new Feature to ExL for "Strategic Ideation"?
-->

<!--
information in this article come from this document, in addition to my notes for this project up to August 31, 2026:
https://adobe-my.sharepoint.com/:w:/r/personal/alinaw_adobe_com/_layouts/15/Doc.aspx?sourcedoc=%7B513DE769-B70B-4040-8C9E-6A9B8E3167BB%7D&file=getting-started-catalyze.docx&action=default&mobileredirect=true
-->

<span class="preview">Die Informationen auf dieser Seite beziehen sich auf Funktionen, die noch nicht allgemein verfügbar sind. Sie ist nur im Rahmen des Programms **Ideation Space Beta** verfügbar. </span>\
</span>

>[!IMPORTANT]
>
>Die Informationen in diesem Artikel beziehen sich auf Adobe Workfront Planning. Ihr Unternehmen muss ein zusätzliches Planungspaket erwerben, um auf Workfront Planning zugreifen zu können.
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

Der Adobe Ideation-Bereich ist Adobes KI-gestützte strategische Ideationsfunktion, die direkt in Workfront Planning integriert ist. Es bietet Marketing-Teams einen strukturierten, dateninformierten Ausgangspunkt für die Kampagnenstrategie. Sie ersetzen manuelle Recherchen und Rätselraten durch KI-generierte Briefs, die auf der realen Leistungsgeschichte eines Unternehmens basieren.

Der Bereich „Ideen“, der nur über Workfront Planning oder das Workfront-Hauptmenü zugänglich ist, befindet sich ganz am Anfang des Kampagnenlebenszyklus, vor der Planung, Produktion und Bereitstellung und fließt direkt in den Workfront Planning-Arbeitsbereich ein, in dem die Teams ihre Arbeit planen und ausführen.

Die Ideation-Spaces nutzen die Adobe Enterprise CX Coworker, um Briefs zu generieren, die Sie später in Planungsdatensätze konvertieren oder als PDFs herunterladen können.

## Produktverfügbarkeit

Der geplante Veröffentlichungszeitplan für Ideation Space kann sich ändern und umfasst die folgenden Milestones:

* **Geschlossener Beta:** Launch im Juli 2026, für eine geringe Anzahl von Kunden.

  Ideenraum steht teilnehmenden Kunden in der Produktionsumgebung zur Verfügung.
* **Beta öffnen:** Geplant für den 12. November 2026. Hierbei handelt es sich um ein Opt-in-Angebot, bei dem Sie die Option aktiv aktivieren müssen, anstatt sie aktiv abzuwählen.

  Ideationsraum steht in Produktions-, Vorschau- und Sandbox-Umgebungen für alle Kunden zur Verfügung, die alle anderen Anforderungen erfüllen.

* **Allgemeine Verfügbarkeit:** Geplant für den 1. Februar 2027.

## Eignungsanforderungen für ein Produkt

<!--section duplicated here: help/quicksilver/planning/ideation/access-needed-to-use-ideation-space.md-->

>[!NOTE]
>
>Sie benötigen keine separate Anmeldung, um auf Ideation Space zuzugreifen. Sie ist sofort verfügbar, wenn Sie sich bei Workfront anmelden können und Workfront Planning besitzen.
>
>Weitere Informationen zum Zugriff, der für die Verwendung des Ideationsraums erforderlich ist, finden Sie unter [Zugriff, der für die Verwendung des Ideationsraums erforderlich ist](/help/quicksilver/planning/ideation/access-needed-to-use-ideation-space.md).

Sie können auf den Ideenbereich Ihrer Organisation zugreifen und haben Zugriff auf Folgendes:

* Cloud-Anbieter:

  * Amazon Web Services (AWS)

    Azure- und GCP-Anbieter werden nicht unterstützt.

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

* Adobe Workfront-Lizenz:

  * Workflow- und Planungs-Systemadministratoren oder Benutzer mit Standardlizenz

Weitere Informationen finden Sie unter [Zugriff erforderlich, um den Ideationsraum zu verwenden](/help/quicksilver/planning/ideation/access-needed-to-use-ideation-space.md).

<!--not required anymore: * Adobe GenStudio for Performance Marketing-->

<!-- only required for closed beta, see below: * Adobe Customer Journey Analytics-->

<!--
No longer required or recommended, per Et:

In addition to above requirements, you must also meet the following criteria to participate in the Closed Beta program: 

* Have an active Adobe Customer Journey Analytics (CJA) account with campaign tracking in place
* Have multi-channel campaigns with a repeatable planning process
* Actively use Workfront Planning for marketing operations
* Have at least one identified strategist or ideation user who will be the primary Ideation space user
-->

## Zugriff auf den Ideenraum

So erhalten Sie Zugriff auf den Ideenraum:

1. Stellen Sie sicher, dass Sie die Produktanforderungen erfüllen, wie im Abschnitt [Produktanforderungen](#product-requirements) in diesem Artikel beschrieben.
1. Wenden Sie sich an Ihren Adobe-Kundenbetreuer, um Interesse an der Teilnahme an Closed Beta zu bekunden oder Open Beta beizutreten, sobald es verfügbar ist.

   Systemadministratoren haben standardmäßig Zugriff auf den Ideation Space und können ihn nicht entfernen, wenn er in Open Beta verfügbar wird. Sie können sie für alle anderen Benutzer in einer der folgenden Umgebungen aktivieren:

   * Produktion
   * Vorschau
   * Benutzerdefinierte Sandboxes

1. Gehen Sie als Systemadministrator wie folgt vor:

   * Aktivieren Sie in Ihren Systemeinstellungen die Einstellung „Mitarbeiter- und MCP-Tools“, um dem gesamten Unternehmen Zugriff auf Mitarbeiter zu gewähren.
   * Deaktivieren Sie die folgenden Einstellungen für Benutzer von Standardlizenzen in ihren Zugriffsebenen:
     * CX-Coworker-Panel in Workfront deaktivieren
     * Bereich zum Entwickeln von Ideen deaktivieren

   Weitere Informationen zur Verwendung des Ideationsbereichs finden Sie auch in den folgenden Artikeln:

   * [Zugriff für die Nutzung des Ideenraums erforderlich](/help/quicksilver/planning/ideation/access-needed-to-use-ideation-space.md)
   * [Erstellen von Planungsdatensätzen aus Ideation Space Briefs](/help/quicksilver/planning/ideation/create-records-in-ideation-space-for-planning.md)
   * [Erstellen von Briefs im Ideationsraum](/help/quicksilver/planning/ideation/create-briefs-in-ideation-space.md)
1. Akzeptieren Sie das Beta-Abkommen.

   Dies ist eine Anforderung während des Beta-Programms. Sie können Ideation Space nicht nutzen, ohne den Bedingungen des Beta-Programms zuzustimmen.

   Wenn Sie die Vereinbarung akzeptieren, tun Sie dies für Ihre Benutzerin bzw. Ihren Benutzer und nicht für die Organisation. Jeder Nutzer muss die Vereinbarung einzeln akzeptieren.

1. (Empfohlen) Identifizieren Sie Ihre erste Kampagne: eine kürzlich aktualisierte Kampagne oder eine neue Initiative, die von Grund auf neu erstellt werden soll.

## Suchen des Ideationsbereichs

Nachdem Sie sichergestellt haben, dass Sie Zugriff auf die richtigen Produkte, Pakete sowie konfigurierte System- und Zugriffsebenen haben, können Sie den Ideationsbereich in mehreren Bereichen von Workfront und Workfront Planning finden.

>[!TIP]
>
>Sie können den Bereich „Ideen“ nicht mithilfe einer Layout-Vorlage aus dem Hauptmenü entfernen.
>
>Weitere Informationen dazu, wie Sie einem Benutzer den Zugriff auf den Ideationsbereich verweigern, finden Sie unter [Zugriff erforderlich für die Verwendung des Ideationsbereichs](/help/quicksilver/planning/ideation/access-needed-to-use-ideation-space.md).
>

Zugriff auf Ideation Space in den folgenden Bereichen von Workfront:

* Öffnen Sie im Workfront-Hauptmenü den Bereich Ideation .

  ![Ideationsbereich im Hauptmenü](assets/ideation-space-area-icon-in-main-menu.png)

* In Workfront Planning beim manuellen Hinzufügen eines neuen Datensatzes

  ![Ideenraum beim Hinzufügen eines neuen Eintrags](assets/ideation-space-in-planning-new-record.png)

* In Workfront Planning beim Bearbeiten eines vorhandenen Datensatzes

  ![Ideenraum auf der Seite mit den Datensatzdetails](assets/ideation-space-button-in-details-page.png)

>[!IMPORTANT]
>
>Der Punkt, von dem aus Sie den Ideenraum starten, bestimmt, wie die kurze Struktur aussehen wird. Die folgenden Szenarien sind vorhanden:
>
>* Wenn Sie ihn in Planning über die Schaltfläche Neuer Datensatz starten, enthält die Zusammenfassung dieselben Felder wie der Datensatztyp, mit dem Sie beginnen.
>
>* Wenn Sie es über einen vorhandenen Planungsdatensatz starten, enthält die Zusammenfassung dieselben Felder mit denselben Werten wie der Datensatz.
>
>* Wenn Sie sie über das Hauptmenü von Workfront starten, enthält die Zusammenfassung Felder und Informationen aus den Dateien, die Sie auf die Arbeitsfläche hochladen.


## Ideationsraum und die Adobe CX Enterprise Coworker

Der Bereich „Ideen“ verwendet die Adobe CX Enterprise Coworker als Eingabeaufforderung.

Benutzer können Folgefragen stellen und ein kurzes Gespräch verfeinern, anstatt ein einziges Ergebnis zu erhalten.

Wenn ein Brief an einen Live-Workfront-Planungsdatensatz gebunden ist, verhindert Coworker, dass er überschrieben wird, damit der zugrunde liegende Plan intakt bleibt. Der Datensatz wird nur überschrieben, wenn Sie den Brief in Workfront Planning exportieren.

<!--
Previous intro but oped for the more direct one above: 
The Ideation space is a collaborative strategic marketing ideation tool for brand and product marketers to build stronger campaigns faster and with better team alignment. It grounds AI suggestions in real-marketing context — past briefs, performance data, audience insights, brand guidelines, and existing campaign assets — so results are relevant, not generic.

Ideation space works exclusively with the CX Enterprise Coworker for Workfront as the prompting agent for all its capabilities. 
-->

Im Folgenden finden Sie einige der Funktionen von Coworker bei der Verwendung im Bereich Ideen :

* Führen Sie eine Was-wäre-wenn-Analyse durch, um verschiedene Kampagnenthemen und Nachrichten zu vergleichen oder Ihre strategische Ausrichtung zu testen
* Dokumente oder soziale Erkenntnisse hochladen
* Zugreifen auf Web-Inhalte, die für die von Ihnen erstellte Zusammenfassung relevant sind
* Definieren eines Kampagnenziels
* Abrufen einer Zusammenfassung der Zielgruppeneinblicke
* Erzeugen von Zielgruppen-Personas
* Kampagnennachrichten idealisieren
* Arbeiten Sie auf einer großen visuellen Arbeitsfläche, indem Sie mithilfe von KI-Eingabeaufforderungen Text-, Bild-, Datei-, Diagramm- und insight-Karten generieren
* Karten organisieren, überarbeiten und erweitern, um sie schließlich in Kampagnenseminare zu übersetzen
* Arbeiten Sie mit mehreren Benutzern zusammen, die Ideen hinzufügen, Kommentare auf bestimmten Arbeitsflächen-Elementen hinterlassen oder Haftnotizen für Freiformideen verwenden können, bevor eine Zusammenfassung abgeschlossen ist.
* Wir empfehlen die folgenden Best Practices bei der Verwendung von Kollegen im Ideationsbereich:

  * **Spezifisch sein**. Reichere Kampagnenbeschreibungen erzeugen relevantere, besser fundierte Karten.
  * **Überprüfen vor Abschluss**. KI-generierte Antworten sind möglicherweise ungenau. Überprüfen Sie daher immer **Quellen** auf einer Karte und vergleichen Sie sie mit verknüpften Quellen, bevor Sie einen Datensatz abschließen.
  * **KI-Karten mit echten Datensätzen mischen**. Ziehen Sie die tatsächlichen Datensätze per Drag-and-Drop in den Ideenbereich.

## Zielgruppe und Anwendungsfälle

Der Bereich „Ideen“ richtet sich an Produkt- und Markenvermarkter, die für die Gestaltung der Kampagnenstrategie und die Erstellung von Kampagnenseminaren verantwortlich sind.

<!--
Too much: 

| Role | Primary job to be done |
|---|---|
| Brand Marketer | Identify messaging, trends, and cultural shifts that resonate with target audiences |
| Product Marketer | Launch insight-driven, culturally relevant campaigns that deliver business impact |
| Collaborators | Internal creative studios, external agencies, media planners/managers, and executives who need visibility into strategic direction |
-->

Als Workspace-Manager können Sie den Ideationsbereich verwenden, um Datensätze in Workfront Planning zu erstellen, indem Sie die folgenden Schritte ausführen:

* Erstellen Sie im Ideenbereich eine Zusammenfassung, nachdem Sie es über „Planung“ gestartet haben, während Sie mit der Erstellung oder Bearbeitung von Datensätzen beginnen.
* Verwenden Sie KI-Aufforderungen, um Details aus anderen Datensätzen in Ihrem System oder aus dem Web zu erfassen und die Erstellung von Ideenbeschreibungen abzuschließen.
* Erstellen Sie aus den Briefs Planungs-Datensatztypen.
* Verfeinern Sie Ihre Ideenbeschreibungen und aktualisieren Sie bestehende Datensatztypen in Planning.

Im Folgenden finden Sie Anwendungsfälle für die Verwendung von Ideation Space:

* **Aktualisieren einer früheren Kampagne mit historischer Leistung**

  * Sie können beispielsweise vorhandene Kampagnen für ein neues Quartal, eine neue Saison oder ein neues Produktmoment aktualisieren.
  * Dadurch entsteht ein „Delta Brief“, der auf der vorherigen Leistung basiert und beschreibt, was bleibt, welche Änderungen vorgenommen werden und warum.

* **Erstellen einer neuen Kampagne mit historischer Leistung**

  * Sie können beispielsweise eine Kampagne erstellen, wenn Sie ein neues Produkt, Segment oder eine neue Initiative ohne direkten Kampagnenverlauf starten.
  * Dies erzeugt einen neuen Überblick durch geführte Ideen, einen empfohlenen Kanal-Mix und das anfängliche Konzept oder die Ausrichtung der Nachricht.

## Vom Ideationsraum generierte Objekte

Sie können den Ideationsraum nutzen, um Ideen zu diskutieren und zu formulieren, die Sie später in für Ihren Workflow wichtige Elemente konvertieren können.

Der Ideationsraum nimmt all Ihre Ideen und Informationen aus internen oder externen (Web-)Quellen und erstellt eine Zusammenfassung. Nachdem Sie entschieden haben, dass die Zusammenfassung abgeschlossen ist, können Sie sie in die folgenden Dateien oder Objekte exportieren:

* Eines der folgenden Dateiformate: PDF, Word, PowerPoint, PowerPoint-Vorlage
* Ein Planungsdatensatz

  Sie können eine Zusammenfassung nur dann in einen Planungsdatensatz exportieren, wenn Sie über Workfront Planning auf den Ideationsraum zugreifen oder wenn Sie zuvor einen Planungsdatensatz mit einer Ideationsbeschreibung verbunden haben.

<!--
**************** CONSIDER INCLUDING THIS INFORMATION FROM JESH BARLOW ABOUT COWORKER IN CATALYZE?? - https://adobecorpdev.slack.com/archives/C091C0Y735W/p1788917610365089?thread_ts=1788917251.550099&cid=C091C0Y735W

Catalyze Coworker needs — panel inside Catalyze, not a rail from Unified ShellWhy this matters. Catalyze is AI-first. You can't use it without a prompt, so the prompting surface can't be something you open and close from Unified Shell. Coworker's rail was built to bolt onto apps that already work fine without AI. We need the opposite.

What we need

* Coworker embedded as a panel inside Catalyze (the Photoshop/Illustrator model), always present, minimized or expanded, never fully closeable.
* Not the Unified Shell rail that slides in, pushes the app, and only opens and closes from the shell.
* Quick terminology flag, since Coworker inverts it. By "panel" we mean embedded in the app. Their team uses "panel" for the shell version, so we have to be explicit every time.


Must-haves

* Minimized and expanded prompt bar states that live inside Catalyze, not tied to the shell.
* Minimize, never close. There's no state where the prompt disappears.
* Full UI control over how the prompt behaves.
* Headless Coworker so the panel can always sit on the canvas.


Where it stands (Aug 20 Shell/Catalyze sync with Stephen Gould)

* Headless is technically possible. Coworker can be hosted in Catalyze's own front-end.
* But Horia's team has no capacity to build or own an in-app rail. Deeper embedding means Catalyze eng builds the panel and owns it going forward.
* The open question is ownership, one-time integration vs owning the panel long-term. Still unresolved, and it's the thing that decides this.


Worth noting

* Experience Workspace and Brand Visibility (AM) already run Coworker without the shell, so headless isn't net-new. Let's learn how they did it before anyone calls it infeasible.
* Next step everyone agreed on is getting clarity from Horia's team and Joshua on rail ownership.

*************************************
-->

<!--
## Additional resources

* [Adobe Workfront Campaign Planning](https://business.adobe.com/de/products/workfront/campaign-planning.html)
* [Adobe Workfront Planning documentation](/help/quicksilver/planning/planning-information.md)
* [Adobe GenStudio Overview](https://business.adobe.com/de/products/genstudio.html)
* [Adobe Customer Journey Analytics](https://business.adobe.com/de/products/adobe-analytics/customer-journey-analytics.html)

-->

<!--

Not sure if we should disclose this: 

## The problem the Ideation space solves

Before the Ideation space, campaign strategy relied on two slow, manual processes:

- **Gathering insights** — fragmented, time-consuming, and difficult when no prior audience data exists
- **Aligning stakeholders** — without a shared, data-backed "hook," executives, creatives, and channel partners often work from different assumptions, causing rework and delays

The Ideation space automates insight synthesis and generates a structured brief that gives everyone a shared starting point.
-->

<!--
## What's included, phase by phase

| Phase | Timeline | What's included |
|---|---|---|
| Closed Beta | July 2026 | Limited customers/users/campaigns; core agent skills (strategy framing, messaging ideation, audience definition, data ingestion, brief generation); CJA data integration |
| Open Beta | ~Sept 2026 (planned) | Quality/performance improvements; CJA integration refinements; Workfront Planning handoff; data visualization; Planning workspace structure ingestion; Unity/Conversational UI integration |
| General Availability | H2 2026 (planned) | Bring Your Own Data Source (BYODS); Workfront/Workfront Planning data integration; audience data integration; social data integration; workflow ingestion; strategy testing capabilities |

At GA, the Ideation space is also expected to be accessible through the GenStudio Home conversational UI, running as part of Adobe's Agent Orchestrator suite of agents.
-->