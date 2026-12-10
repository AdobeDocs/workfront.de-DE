---
title: Verwenden der KI-gestützten Formularausfüllung zum Ausfüllen einer Anfrage mithilfe von Prompts oder Dokumenten
content-type: reference
description: Sie können KI zum automatischen Ausfüllen von Anfragefeldern verwenden, indem Sie eine Eingabeaufforderung eingeben oder ein Dokument angeben.
author: Alina, Becky
feature: Get Started with Workfront
exl-id: 4a22f9ea-c9ee-4947-8683-9989c54903b1
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/Z2t6RQBsQZK6MNRd3w2gWEY8k9YU48Jsco7pev7papM'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: c042179c-157b-516d-b27c-e3bf303e8567
    internal-label: Get Started with Workfront
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 189336e0527f37073aecb00b07df5708974a7d46
workflow-type: tm+mt
source-wordcount: '1875'
ht-degree: 5%
---
# Verwenden der KI-gestützten Formularausfüllung zum Ausfüllen einer Anfrage mithilfe von Prompts oder Dokumenten

>[!IMPORTANT]
>
>Um diese Funktion nutzen zu können, muss Ihr Unternehmen die Anforderungen für die Verwendung des Workfront AI Assistant erfüllen. Weitere Informationen finden Sie unter [Voraussetzungen für den KI-Assistenten](/help/quicksilver/ai-in-workfront/ai-assistant/ai-assistant-overview.md#prerequisites-to-ai-assistant).
>
>Ab September 2026 wechselt der KI-Assistent zu CX Enterprise Coworker, einer Gesprächsoberfläche zur Erledigung von Aufgaben.
>
>Coworker steht derzeit Organisationen im Gesundheitswesen, im Finanzwesen oder in einigen anderen Branchen mit sensiblen Daten nicht zur Verfügung.
>
>AI Assistant steht diesen Organisationen zur Verfügung, wenn sie die AI-Vereinbarung vor dem Launch der CX Enterprise Coworker akzeptiert haben.
>
>Der KI-Assistent ist nach dem 15. April 2027 nicht mehr verfügbar.
>
>Informationen zu Coworker finden Sie unter [Übersicht über CX Enterprise Coworker in Workfront](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md).

Mit KI-Formularausfüllen können Sie Anfragefelder basierend auf einer von Ihnen eingegebenen Eingabeaufforderung automatisch ausfüllen. Sie kann auch Felder basierend auf den folgenden Informationen ausfüllen, die Sie der Eingabeaufforderung hinzufügen:

* Eine E-Mail
* Hochgeladene Dokumente
* Link zu einem Projekt, einer Aufgabe oder einem Problem

Sie können diese Vorschläge vor dem Absenden der Anfrage genehmigen oder ablehnen.

Diese Funktion ist beim Erstellen einer Anfrage im Bereich Workfront-Anfragen sowohl für Workfront- als auch für Workfront Planning-Anfragen verfügbar.

## Zugriffsanforderungen

+++ Erweitern, um die Zugriffsanforderungen für die in diesem Artikel beschriebene Funktionalität anzuzeigen.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Adobe Workfront- oder Workflow-Paket</td> 
   <td> <p>Beliebig </p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Adobe Workfront-Lizenz</td> 
   <td> <p>Mitwirkende oder höher</p>
   <p>Anfragende oder höher</p>
    </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Konfigurationen der Zugriffsebene</td> 
   <td> <p>Zugriff auf Anfragen bearbeiten</p>  </td> 
  </tr> 
   <td role="rowheader">Objektberechtigungen</td> 
   <td><p>Zugriff zum Hinzufügen von Anfragen zu einer Anfragewarteschlange</p> <p>Anzeigen von oder höheren Berechtigungen für die vorhandene Anfrage</p> <p>Informationen zum Einrichten einer Anfrage-Warteschlange finden Sie unter <a href="../../../manage-work/requests/create-and-manage-request-queues/create-request-queue.md" class="MCXref xref">Erstellen einer Anfrage-Warteschlange</a>. </p> </td> 
  <tr>
  </tr>
 </tbody> 
</table>

Weitere Informationen finden Sie unter [Zugriffsanforderungen](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md) in der Dokumentation zu Workfront.

+++

## Voraussetzungen

Um ein von KI gesteuertes Ausfüllen von Formularen zum Ausfüllen einer Anfrage mithilfe einer Eingabeaufforderung oder eines Dokuments zu verwenden, müssen **alle** der folgenden Bedingungen erfüllt sein:

* Ihr Unternehmen muss über ein Select-, Prime- oder Ultimate Workfront- oder Workflow-Paket verfügen
* Die folgenden Einstellungen müssen vor dem Start von CX Coworker im September 2026 aktiviert worden sein. Die folgenden Einstellungen sind nicht mehr verfügbar. Wenn Sie sie für Ihr Unternehmen aktivieren möchten, wenden Sie sich an Ihren Workfront-Kundenbetreuer:
  * Ihr Workfront-Administrator muss die Adobe Gen AI-Vereinbarung für Ihr Unternehmen unterzeichnet haben

    Weitere Informationen zum Unterzeichnen des Vertrags finden Sie unter [Unterschreiben des Adobe Gen AI-Vertrags](/help/quicksilver/ai-in-workfront/ai-assistant/sign-adobe-gen-ai-agreement.md).
  * Ihr Workfront-Administrator muss den KI-Assistenten in den Systemeinstellungen Ihres Unternehmens aktiviert haben

    Weitere Informationen zum Aktivieren des KI-Assistenten in den Systemeinstellungen finden Sie unter [Aktivieren oder Deaktivieren des KI-Assistenten](/help/quicksilver/ai-in-workfront/ai-assistant/enable-or-disable-assistant.md).

## Überlegungen zur Verwendung von Formularausfüllen mit KI

Beachten Sie bei der Verwendung von Formularausfüllen auf Basis von KI Folgendes

* KI-Formularausfüllung überschreibt keine Felder, die Sie bereits ausgefüllt haben.
* Benutzer erhalten keine Vorschläge für Daten, auf die sie sonst keinen Zugriff hätten.
* Felder, die von berechneten Daten abhängen, werden nicht unterstützt. Wenn beispielsweise Feld A ein berechnetes Feld ist und die Optionen von Feld B von Feld A abgeleitet sind, kann Feld B nicht automatisch ausgefüllt werden.

<!--
* Files that you use in Form Fill powered by AI are uploaded to Azure storage for 24 hours. This is necessary for document processing. 
* All files uploaded to Azure are currently stored in US Azure clusters for the 24 hour storage window. 
-->

## Aktivieren von Formularausfüllen mit KI für Ihre Organisation

>[!NOTE]
>
>Das Ausfüllen von Formularen mit künstlicher Intelligenz ist auf Organisationsebene aktiviert und kann für bestimmte Benutzer oder Zugriffsebenen nicht aktiviert oder deaktiviert werden.

Weitere Informationen finden Sie unter [Systemeinstellungen konfigurieren](/help/quicksilver/administration-and-setup/manage-workfront/security/configure-security-preferences.md).

<!--

This should point to the System Preferences article, since it's not a user function: 

1. Click the **[!UICONTROL Main Menu]** icon ![Main Menu](/help/_includes/assets/main-menu-icon-left-nav.png) in the upper-left corner, then click **[!UICONTROL Setup]** ![Setup icon](/help/_includes/assets/gear-icon-setup.png).
1. Click **System**, then under System, click **Preferences**.
1. In the AI preference section, turn on the **Enable AI** setting.
1. Turn on the **AI Form Fill** setting.
1. To disable Form Fill powered by AI, turn off **AI Form Fill**.

-->

## Abrufen von Vorschlägen aus einer Textaufforderung

Das Ausfüllen eines KI-Formulars kann Feldwerte basierend auf Text wie E-Mails vorschlagen. Sie fügen einen Textblock ein, und Workfront verarbeitet den Text, um auf der Grundlage des Texts Feldwerte vorzuschlagen.

Wenn die E-Mail beispielsweise „Dies ist am 1. Juni fällig“ enthält und das Anfrageformular ein Feld für das Fälligkeitsdatum hat, würde das Ausfüllen des KI-Formulars für diesen Feldwert den 1. Juni vorschlagen.

Beim Ausfüllen eines Formulars prüft Workfront auch frühere Anfragen auf ähnliche Kontexte. Wenn in der Eingabeaufforderung beispielsweise erwähnt wird, dass die Anfrage für einen bestimmten Client gilt, kann Workfront die Rechnungsadresse für diesen Client basierend auf früheren Anfragen automatisch suchen und eingeben.

Sie können Text einfügen, der auf das gesamte Formular oder auf einen einzelnen Abschnitt des Formulars angewendet wird.

So verwenden Sie Vorschläge basierend auf einer eingefügten Textaufforderung:

1. Erstellen Sie eine Anfrage.

   Anweisungen finden Sie unter [Erstellen und Senden von Anfragen](/help/quicksilver/manage-work/requests/create-requests/create-submit-requests.md).

1. Um die Textaufforderung auf das gesamte Formular anzuwenden, klicken Sie auf das KI-Symbol ![KI-Symbol](assets/request-prompt-icon.png) unter dem Formularnamen.

   ODER

   Um die Textaufforderung auf einen einzelnen Abschnitt anzuwenden, klicken Sie auf das KI-Symbol ![KI-Symbol](assets/request-prompt-icon.png) neben dem Abschnittsnamen.

1. Fügen Sie den Text in das Eingabeaufforderungsfeld ein.
1. Klicken Sie auf **Formular ausfüllen**.

   Workfront generiert Vorschläge für das Formular.
1. Wählen Sie für jeden Feldvorschlag **Akzeptieren** oder **Ablehnen** für dieses Feld aus.

   ![Vorschlag annehmen oder ablehnen](assets/accept-reject-suggestion.png)

   ODER

   Select **Alle annehmen** oder **Alle ablehnen** oben auf der Seite, um alle Vorschläge anzunehmen oder abzulehnen.

   >[!NOTE]
   >
   >Alle nicht überprüften Vorschläge werden automatisch akzeptiert, wenn Sie die Anfrage senden.
1. Klicken Sie auf **Senden**, um die Anfrage zu senden.

### Beispiele für Textaufforderungen

Diese Beispiele zeigen Aufforderungen zu verschiedenen Möglichkeiten, wie die KI auf andere Projekte verweisen kann.

#### Verweisen auf eine frühere Kundenkampagne

>[!BEGINSHADEBOX]

Erstellen Sie eine ähnliche Kampagnenanfrage wie bei der Einführung im 2. Quartal, diesmal jedoch für den Unternehmensbereich Automotive. Beibehalten des Lieferumfangs und des Zielgruppenprofils.

>[!ENDSHADEBOX]

#### Aufbauen auf einem vorhandenen Projekt

>[!BEGINSHADEBOX]

Verwenden Sie das gleiche Setup, das wir beim Projektstart (Projektname) im letzten Frühjahr hatten. Ich möchte eine digitale Werbekampagne mit demselben Executive-Publikum, aber aktualisierten Daten für dieses Quartal durchführen.

>[!ENDSHADEBOX]

#### Wiederverwenden eines Stils aus einer früheren Leistung

>[!BEGINSHADEBOX]

Bereiten Sie eine Anfrage ähnlich der Sommerförderungskampagne vor, die wir im letzten Jahr ausgeführt haben (Kundenfirma). Konzentrieren Sie sich auf Social-Media-Assets, behalten Sie Spanisch als primäre Sprache bei und passen Sie das Budget auf 75.000 Dollar an.

>[!ENDSHADEBOX]

#### Erweitern auf einen älteren Kampagnentyp

>[!BEGINSHADEBOX]

Nehmen Sie die Webinar-Reihe (Name der Kampagne) aus dem 1. Quartal als Referenz. Ich möchte denselben Registrierungs-Workflow und dieselben Assets, aber dieses Mal ist das Thema „KI in der Finanzplanung“ und das Publikum sind junge Profis.

>[!ENDSHADEBOX]

#### Wiederholen einer Anfrage für ein anderes Produkt

>[!BEGINSHADEBOX]

Richten Sie eine Kampagnenanfrage genauso ein wie das von uns behandelte Rebranding-Projekt (Client-Unternehmen), ersetzen Sie jedoch durch (neues Client-Unternehmen) als Client. Sorgen Sie dafür, dass alle Ergebnisse mit dem Unternehmens-Branding übereinstimmen.

>[!ENDSHADEBOX]

#### Erzählstil mit impliziten Verweisen

>[!BEGINSHADEBOX]

Wir planen eine Kampagne, die der Holiday Social Ads ähnelt, die wir letztes Jahr geschaltet haben. Das Budget sollte etwa 50.000 sein, das Ziel sollte die Lead-Generierung sein, und die Ergebnisse sollten Instagram- und TikTok-Assets umfassen.

>[!ENDSHADEBOX]


## Abrufen von Vorschlägen basierend auf einem hochgeladenen Dokument

Das Ausfüllen von Formularen mit KI kann eine Anfrage mithilfe von Eingabeaufforderungen ausfüllen oder Feldwerte basierend auf einem hochgeladenen Dokument vorschlagen.

Diese Art von Vorschlag überprüft auch frühere Anfragen nach ähnlichen Kontexten. Wenn in der Eingabeaufforderung beispielsweise erwähnt wird, dass die Anfrage für einen bestimmten Client gilt, kann Workfront die Rechnungsadresse für diesen Client basierend auf früheren Anfragen automatisch suchen und eingeben.

### Leitplanken beim Hochladen von Dokumenten

#### Unterstützte Dateitypen

Die folgenden Dateitypen werden unterstützt:

<table>
<tr style="border: 0;">
<td>
<ul>
<li>BMP</li>
<li>DOC</li>
<li>DOCX</li>
<li>GIF</li>
<li>JPEG</li>
<li>ODP</li>
</ul>
</td>
<td>
<ul>
<li>ODS</li>
<li>ODT</li>
<li>PDF</li>
<li>PNG</li>
<li>PPT</li>
<li>PPTX</li>
</ul>
</td>
<td>
<ul>
<li>RTF</li>
<li>TIFF</li>
<li>TXT</li>
<li>WEBP</li>
<li>XLS</li>
<li>XLSX</li>
</ul>
</td>
</tr>
</table>

#### Unterstützte Dateigröße

Jede Datei kann bis zu 100 MB groß sein

#### Anzahl Dateien

Sie können bis zu 50 Dateien (Seiten, Folien oder Blätter) hochladen.

>[!IMPORTANT]
>
>Dokumente werden in eine Reihe von Bildern konvertiert, die jeweils als separate Datei betrachtet werden.
>
>Sie können beispielsweise einen PowerPoint mit 50 Folien oder 5 Word-Dokumente mit jeweils 10 Seiten hochladen.

#### Unterstützte Feldtypen

Workfront-Feldtypen beeinflussen, ob ein bestimmtes Feld automatisch ausgefüllt werden kann.

<table>
<tr>
<td><b>Unterstützte </b><br> Formulare ausfüllen, die von KI unterstützt werden, können ausfüllen</td>
<td><b>Nicht unterstützter</b> <br>Formularausfüllen mit KI wird nicht ausgefüllt</td>
</tr>
<tr>
<td>
<ul>
<li>Einzeiliger Text</li>
<li>Textbereich oder Absatz</li>
<li>Datumsfeld</li>
<li>Kontrollkästchen</li>
<li>Optionsfelder</li>
<li>Dropdown-Listen für einzelne und mehrere Select</li>
<li>Externer Lookup</li>
<li>Interne Suche</li>
<li>Referenz</li>
<li>Eingebettete Workfront-Felder planen</li>
</ul>
</td>
<td><li>Typeahead</li>
</ul>
</td>
</tr>
</table>

#### Andere Best Practices

Beachten Sie beim Hochladen eines Dokuments zum Ausfüllen eines KI-Formulars Folgendes:

* Das Ausfüllen von KI-Formularen ist derzeit für das lateinische Alphabet optimiert.
* Es wird empfohlen, eine Textgröße von 8 Punkten oder mehr zu verwenden.
* Das Ausfüllen von KI-Formularen kann Probleme mit Bildern im Dokument haben, z. B. gedrehte oder verzerrte Bilder, Diagramme und das Zählen oder Verwenden räumlicher Gründe für Objekte in Bildern.
* Wie immer empfehlen wir, die Ergebnisse vor dem Senden der Anfrage auf Korrektheit zu überprüfen.

### Dokument hochladen, um eine Anfrage automatisch auszufüllen

Sie können ein Dokument hochladen, das auf das gesamte Formular oder auf einen einzelnen Abschnitt des Formulars angewendet werden soll.

1. Erstellen Sie eine Anfrage.

   Anweisungen finden Sie unter [Erstellen und Senden von Anfragen](/help/quicksilver/manage-work/requests/create-requests/create-submit-requests.md).

1. Um das Dokument auf das gesamte Formular anzuwenden, klicken Sie auf das KI-Symbol ![KI-Symbol](assets/request-prompt-icon.png) unter dem Formularnamen.

   ODER

   Um das Dokument auf einen einzelnen Abschnitt anzuwenden, klicken Sie auf das KI-Symbol ![KI-Symbol](assets/request-prompt-icon.png) neben dem Abschnittsnamen.

1. Klicken Sie auf **Dateien hochladen** und wählen Sie dann die Datei aus Ihrem Datei-Manager aus.

   ODER

   Ziehen Sie das Dokument aus Ihrem Datei-Manager in das Feld **Dateien hochladen, um das Anfrageformular automatisch auszufüllen**.
1. Klicken Sie auf **Formular ausfüllen** oder auf **Abschnitt ausfüllen**.

   Workfront generiert Vorschläge für das Formular.
1. Wählen Sie für jeden Feldvorschlag **Akzeptieren** oder **Ablehnen** für dieses Feld aus.

   ![Vorschlag annehmen oder ablehnen](assets/accept-reject-suggestion.png)

   ODER

   Select **Alle annehmen** oder **Alle ablehnen** oben auf der Seite, um alle Vorschläge anzunehmen oder abzulehnen.

   >[!NOTE]
   >
   >Alle nicht überprüften Vorschläge werden automatisch akzeptiert, wenn Sie die Anfrage senden.
1. Klicken Sie auf **Senden**, um die Anfrage zu senden.

### Link zu einem anderen Objekt hinzufügen, um eine Anfrage automatisch auszufüllen

Sie können zu Ihrer Eingabeaufforderung einen Link zu einem vorhandenen Projekt, einer vorhandenen Aufgabe oder einem vorhandenen Problem hinzufügen, damit er auf das gesamte Formular oder auf einen einzelnen Abschnitt des Formulars angewendet wird.

1. Wechseln Sie zu einem Projekt, einer Aufgabe oder einem Problem, dessen Informationen in einer neuen Anfrage enthalten sein sollen, und kopieren Sie den Link des Objekts aus der Adresszeile des Browsers in die Zwischenablage.

   Das Projekt, die Aufgabe oder das Problem müssen sich in derselben Instanz von Workfront befinden wie Ihre Anfrage.

1. Erstellen Sie eine Anfrage.

   Anweisungen finden Sie unter [Erstellen und Senden von Anfragen](/help/quicksilver/manage-work/requests/create-requests/create-submit-requests.md).

1. Um Informationen aus einem verknüpften Objekt auf das gesamte Formular anzuwenden, klicken Sie auf das **AI-Symbol** ![AI-Symbol](assets/request-prompt-icon.png) unter dem Formularnamen.

   ODER

   Um die Informationen aus dem verknüpften Objekt auf einen einzelnen Abschnitt anzuwenden, klicken Sie auf das **AI-Symbol** ![AI-Symbol](assets/request-prompt-icon.png) neben dem Abschnittsnamen.

1. Beginnen Sie mit dem Hinzufügen Ihrer Eingabeaufforderung und fügen Sie dann den Link, den Sie aus dem Projekt, der Aufgabe oder dem Problem kopiert haben, in das Eingabeaufforderungsfenster ein.
1. (Bedingt) Klicken Sie auf **Auf Formular anwenden** oder **Auf Abschnitt anwenden**.
1. Klicken Sie auf **Formular ausfüllen** oder auf **Abschnitt ausfüllen**.

   Workfront generiert Vorschläge für das Formular.
1. Klicken Sie für jeden Feldvorschlag auf die Symbole **Vorschlag annehmen** oder **Vorschlag ablehnen** für dieses Feld.

   ![Vorschlag annehmen oder ablehnen](assets/accept-reject-suggestion.png)

   ODER

   Select **Alle annehmen** oder **Alle ablehnen** oben auf der Seite, um alle Vorschläge anzunehmen oder abzulehnen.

   >[!NOTE]
   >
   >Alle nicht überprüften Vorschläge werden automatisch akzeptiert, wenn Sie die Anfrage senden.
1. Klicken Sie auf **Senden**, um die Anfrage zu senden.

## Fehlerbehebung

Wenn Sie nicht die erwarteten Vorschläge erhalten, kann dies auf eine der folgenden Ursachen zurückzuführen sein:

* Sie müssen mindestens einen Monat an Anfragedaten im System haben, bevor es Feldwerte aus früheren Anfragen vorschlagen kann.
* Sie haben möglicherweise die Leitplanken für den Dokument-Upload nicht befolgt, wenn Sie ein Dokument hochladen, aus dem Sie Vorschläge abrufen möchten. Weitere Informationen finden Sie unter [Leitplanken für Dokument-Uploads](#document-upload-guardrails) in diesem Artikel.
* Mit KI-Formularausfüllen kann ein externer Wert für ein Suchfeld ausgefüllt werden. Wenn das externe Suchfeld jedoch eine Abhängigkeit von einem Formelfeld aufweist, kann die KI die Feldoptionen nicht genau abrufen und füllt diesen Feldwert nicht aus.


