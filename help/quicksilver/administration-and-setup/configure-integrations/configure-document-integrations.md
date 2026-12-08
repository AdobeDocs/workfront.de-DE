---
title: Konfigurieren von Dokumentenintegrationen
user-type: administrator
product-area: system-administration;workfront-integrations;setup
navigation-topic: administrator-integrations
description: Als Adobe Workfront-Administrator können Sie Dokumentintegrationen konfigurieren, um Dokumente in Workfront zu verwalten.
author: Courtney, Becky
feature: System Setup and Administration, Workfront Integrations and Apps, Digital Content and Documents
role: Admin
exl-id: cf5c4e3d-b45f-46cd-a938-22e412d1c491
TQID: 'https://experienceleague.adobe.com/RUHFPYpCgZq0qAMGB8-Na2olK7uHVtViIcygLUiTkSo'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: f48b5020-b9cd-4d99-bc6e-42c35e90c1f8
    internal-label: Integrations
  - id: d5896d07-2812-5418-8b18-8957a0d7f0fb
    internal-label: System Setup and Administration
  - id: a1f87682-0525-5459-aa06-3560bb4c3b2a
    internal-label: Workfront Integrations and Apps
  - id: e14a7f57-c82c-4874-a495-5d036cbbdc3d
    internal-label: Resource management
subfeature_v2:
  - id: c4a58f26-aa43-4761-aafe-56f1e034d7d5
    internal-label: Adobe Workfront for Outlook
  - id: b70a979b-965d-47a9-a360-e7ec2a19b8c1
    internal-label: Digital content and documents
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 0019ae4d6ee6cb5679c78285bd905e5007d6fa45
workflow-type: tm+mt
source-wordcount: '1184'
ht-degree: 6%
---
# Dokumentintegrationen konfigurieren

{{highlighted-preview}}

<!-- Audited: 12/2023 -->

<!--
<p data-mc-conditions="QuicksilverOrClassic.Draft mode">***DON'T DELETE, DRAFT OR HIDE THIS ARTICLE. IT IS LINKED TO THE PRODUCT, THROUGH THE CONTEXT SENSITIVE HELP LINKS. **</p>
-->

Als [!DNL Adobe Workfront]-Administrator können Sie Dokumentintegrationen konfigurieren, um Dokumente in [!UICONTROL Workfront] zu verwalten. Sie können [!UICONTROL Workfront] auch so konfigurieren, dass Dokumente nur in Document Services-Programmen und nicht in [!UICONTROL Workfront] selbst gespeichert werden. Weitere Informationen finden Sie unter [Aktualisieren und Verknüpfen eines Dokuments von [!UICONTROL Workfront] mit einem externen Cloud-Anbieter](../../documents/adding-documents-to-workfront/link-documents-from-external-apps.md#update-and-link-a-document-from-workfront-to-an-external-cloud-provider) in [Verknüpfen von Dokumenten aus externen Programmen](../../documents/adding-documents-to-workfront/link-documents-from-external-apps.md).

>[!NOTE]
>
>Um eine offene Kommunikation zwischen [!DNL Workfront Proof] und den [!DNL Workfront] Servern zu ermöglichen, müssen Sie möglicherweise bestimmte IP-Adressen zu Ihrer hinzufügen. Weitere Informationen finden Sie unter [Konfigurieren der Firewall-Zulassungsliste](../../administration-and-setup/get-started-wf-administration/configure-your-firewall.md).

## Zugriffsanforderungen

+++ Erweitern, um die Zugriffsanforderungen für die in diesem Artikel beschriebene Funktionalität anzuzeigen.

<table>
  <tr>
   <td>Adobe Workfront-Paket
   </td>
   <td> <p>Prime oder Ultimate</p>
    <p>Workflow Ultimate</p>
   </td>
  </tr>
    <tr>
   <td>Adobe Workfront-Lizenzen
   </td>
   <td>Standard
   <p>Abo</p>
   </td>
  </tr>
   <tr>
   <td>Konfigurationen der Zugriffsebene
   </td>
   <td>Sie müssen ein [!DNL Workfront]-Administrator sein.
   </td>
  </tr>
</table>

Weitere Details zu den Informationen in dieser Tabelle finden Sie unter [Zugriffsanforderungen in der Dokumentation zu Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++



## Unterstützte Integrationen

<!--DON'T DELETE, DRAFT OR HIDE THIS SECTION IT IS LINKED TO THE PRODUCT, THROUGH THE CONTEXT SENSITIVE HELP LINKS.-->

Sie können die folgenden Integrationen zum Verwalten von Dokumenten konfigurieren:

<!--
   Experience Manager Assets Essentials </p>
   -->

* [!DNL Workfront DAM]

* [!DNL Workfront Proof]

  Das Verknüpfen von Korrekturabzügen über [!DNL Workfront Proof] ermöglicht es Ihnen, Korrekturabzüge, die ursprünglich in [!DNL Workfront Proof] erstellt wurden, innerhalb von [!DNL Workfront] verfügbar zu machen.

* [!DNL Microsoft SharePoint]

  Informationen zur Integration von mit [!DNL SharePoint] finden Sie unter [Konfigurieren der  [!DNL SharePoint] Integration](../../administration-and-setup/configure-integrations/configure-sharepoint-integration.md).

* Drittanbieter von Cloud-Dokumenten:

  * [!DNL Box]
  * [!DNL Dropbox]
  * [!DNL Dropbox Business]
  * [!DNL WebDAM]
  * [!DNL Microsoft OneDrive]
  * [!DNL Microsoft SharePoint]
  * [!UICONTROL Google-Laufwerk]
  * Quip

  >[!TIP]
  >
  >Sie können von einem externen Cloud-Anbieter verknüpfte Dokumente auf die gleiche Weise prüfen und genehmigen wie Dokumente, die direkt in [!DNL Workfront] hochgeladen wurden.

* Andere Dokumentanbieter (über benutzerdefinierte Dokumentintegrationen).

Darüber hinaus können Sie Ihr [!DNL Workfront]-Dokumenterlebnis mit DAM-Integrationen von Drittanbietern verbessern. Administratoren müssen diese Funktionen aktivieren, damit Benutzer den Dienst mit ihrem [!DNL Workfront]-Konto verknüpfen können.

## Konfigurieren von Integrationen zum Verwalten von Dokumenten

{{step-1-to-setup}}

1. Klicken Sie im linken Bedienfeld auf **[!UICONTROL Dokumente]** > **[!UICONTROL Cloud-Anbieter].**

1. (Optional) Um gespeicherte Dokumente in einer Document Services-Anwendung und nicht in [!DNL Workfront] zu speichern, wählen Sie **[!UICONTROL Verhindern, dass Benutzer Dokumente in [!DNL Workfront]] speichern.**

1. Select die Integrationen, die aktiviert werden sollen.
1. Klicken Sie auf **[!UICONTROL Speichern]**.

Wenn Sie Integrationen mit [!DNL Workfront DAM] einrichten, können Sie [!DNL Workfront] aktivieren, um Metadaten in Dokumente einzuschließen. Informationen zum Zuordnen von Metadaten finden Sie unter [Einrichten der Metadatenzuordnung](../../administration-and-setup/configure-integrations/set-up-metadata-mapping.md).

## Konfigurieren von benutzerdefinierten Dokumentintegrationen

<!--
<p data-mc-conditions="QuicksilverOrClassic.Draft mode">(NOTE: ***DON'T DELETE, DRAFT OR HIDE THIS SECTION IT IS LINKED TO THE PRODUCT, THROUGH THE CONTEXT SENSITIVE HELP LINKS. **)</p>
-->

Eine benutzerdefinierte Dokumentintegration ermöglicht es [!DNL Workfront] Benutzern, Dateien aus praktisch jedem System mit [!DNL Workfront] zu verknüpfen, vorausgesetzt, das System ist für die Verwendung mit [!DNL Workfront] ausgelegt.

Um die benutzerdefinierte Integration für -Benutzer verfügbar zu machen, müssen Sie zunächst die Integration erstellen. Informationen zum Erstellen von Integrationen für die Verwendung mit [!DNL Workfront] finden Sie unter [Document Webhooks API](../../wf-api/doc-wbhks-api/docu-webhook-api.md).

Nachdem die benutzerdefinierte Dokumentenintegration erstellt wurde, können Sie sie für Benutzer auf Ihrer Site verfügbar machen.

{{step-1-to-setup}}

1. Klicken Sie im linken Bedienfeld auf **[!UICONTROL Dokumente]** > **[!UICONTROL Benutzerdefinierte Integration]**.

1. Klicken Sie auf **[!UICONTROL Benutzerdefinierte Integration hinzufügen]**.
1. Geben Sie die folgenden Informationen ein, um die Integration zu konfigurieren:

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader">[!UICONTROL Name]</td> 
      <td>Der Name der benutzerdefinierten Integration. Dies ist der Name, den Benutzer sehen, wenn sie die Integration in Workfront verwenden.</td> 
     </tr> 
     <tr> 
      <td role="rowheader">[!UICONTROL Basis-API-URL] </td> 
      <td>Die HTTP-Basis- oder sichere HTTP-URL für API-Aufrufe. Beispiel: <code>https://&lt;documentprovider&gt;.com/api/v2</code></td> 
     </tr> 
     <tr> 
      <td role="rowheader">[!UICONTROL Authentifizierungstyp]</td> 
      <td> <p>Die Authentifizierungsmethode, die bei der Durchführung autorisierter API-Aufrufe an die benutzerdefinierte Integration verwendet werden muss.</p> 
       <ul> 
        <li>Wenn Sie <strong>[!UICONTROL OAuth]</strong> auswählen, fahren Sie mit Schritt 5 fort.</li> 
        <li>Wenn Sie <strong>[!UICONTROL APIkey]</strong> auswählen, fahren Sie mit Schritt 6 fort.</li> 
       </ul> </td> 
     </tr> 
    </tbody> 
   </table>

1. (Bedingt) Wenn Sie die **[!UICONTROL OAuth]**-Authentifizierung für den **[!UICONTROL Authentifizierungstyp]** ausgewählt haben, geben Sie die folgenden Informationen ein:

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader">[!UICONTROL Authentifizierungs-URL]</td> 
      <td>Die für die Benutzerauthentifizierung verwendete vollständige URL. [!DNL Workfront] navigiert Benutzer zu dieser Adresse im Rahmen des OAuth-Bereitstellungsprozesses.</td> 
     </tr> 
     <tr> 
      <td role="rowheader">[!UICONTROL Token-Endpunkt-URL]</td> 
      <td>Die zum Abruf von OAuth-Token verwendete vollständige API-URL.</td> 
     </tr> 
     <tr> 
      <td role="rowheader">[!UICONTROL Client-ID]</td> 
      <td>Die OAuth-Client-ID für diese Integration.</td> 
     </tr> 
     <tr> 
      <td role="rowheader">[!UICONTROL Client-Geheimnis]</td> 
      <td>Das OAuth-Client-Geheimnis für diese Integration.</td> 
     </tr> 
     <tr> 
      <td role="rowheader">[!UICONTROL Anforderungsparameter]</td> 
      <td> <p>Geben Sie optionale Werte ein, die an die Abfragezeichenfolge jedes API-Aufrufs angehängt werden sollen. Beispiel: access_type=offline.</p> <p>Um mehrere Anfrageparameter hinzuzufügen, klicken Sie auf <strong>+Anfrageparameter hinzufügen</strong>.</p> </td> 
     </tr> 
    </tbody> 
   </table>

   >[!TIP]
   >
   >Der Umleitungs-URI [!DNL Workfront], der unten auf der Seite [!UICONTROL Benutzerdefinierte Integration] angezeigt wird, listet den URI auf, mit dem diese Integration beim externen Dokumentanbieter registriert wurde.

1. (Bedingt) Wenn Sie die **[!UICONTROL ApiKey]**-Authentifizierung für den **[!UICONTROL Authentifizierungstyp]** ausgewählt haben, geben Sie den API-Schlüssel ein, der vom benutzerdefinierten Dokumentanbieter ausgestellt wurde.

   [!DNL Workfront] verwendet diesen API-Schlüssel für autorisierte API-Aufrufe an den Dokumentanbieter.

1. (Optional) <span class="preview">Um die Unterstützung großer Dateien zu aktivieren, wählen Sie **[!UICONTROL Chunked Upload für große Dateien aktivieren]** im Abschnitt **[!UICONTROL Unterstützung großer Dateien]** aus und geben Sie dann die maximale Chunkgröße in MB in das Feld **[!UICONTROL Chunked Upload Threshold (MB)]** ein. Dieses Feld akzeptiert Werte bis zu 100 MB. Wenn diese Option aktiviert ist, werden Dateien mit mehr als 25 MB in Blöcken dieser Größe hochgeladen anstatt in einer einzigen Anfrage.</span>

1. Klicken Sie auf **[!UICONTROL Speichern]**, um die Integration zu erstellen.

## Verwenden von Dokumentintegrationen

Informationen dazu, wie Benutzer Proofing verwenden können, finden Sie unter [Erstellen von Korrekturabzügen](../../review-and-approve-work/proofing/creating-proofs-within-workfront/create-proofs-in-wf.md).

Informationen dazu, wie Benutzer nach der Konfiguration Dokumentenintegrationen von Drittanbietern verwenden können, finden Sie unter [Verknüpfen von Dokumenten aus externen Programmen](../../documents/adding-documents-to-workfront/link-documents-from-external-apps.md).

### [!DNL Workfront] konfigurieren, um Metadaten an [!UICONTROL [!DNL Workfront] DAM] zu senden {#configure-workfront-to-send-metadata-to-workfront-dam}

<!--
<p data-mc-conditions="QuicksilverOrClassic.Draft mode">(NOTE: ***DON'T DELETE, DRAFT OR HIDE THIS SECTION IT IS LINKED TO THE PRODUCT, THROUGH THE CONTEXT SENSITIVE HELP LINKS. **) </p>
-->

Beim Senden eines Dokuments von [!DNL Workfront] an [!DNL Workfront DAM] können Sie auch mit diesem Dokument verknüpfte Informationen senden. Informationen über das Dokument werden [!DNL Workfront DAM] als Metadaten zugeordnet.

Informationen werden nur in eine Richtung zugeordnet, von [!DNL Workfront] bis [!DNL Workfront DAM], und sie werden nur übertragen, wenn das Dokument in [!DNL Workfront DAM] hochgeladen wird. Zukünftige Änderungen in den Workfront-Feldern werden die Metadatenfelder in [!DNL Workfront DAM] nicht aktualisieren, nachdem das Dokument bereits hochgeladen wurde.\
Sie können dasselbe [!DNL Workfront]-Feld verschiedenen [!DNL Workfront DAM]-Feldern zuordnen, aber Sie können dasselbe [!DNL Workfront DAM]-Feld nicht für mehrere [!DNL Workfront]-Felder verwenden.

Wenn Sie mehrere [!DNL Workfront] Felder konfigurieren müssen, um sie in ein [!DNL Workfront DAM]-Feld zu exportieren, erstellen Sie zunächst ein berechnetes benutzerdefiniertes Feld in [!DNL Workfront], um alle einzelnen benutzerdefinierten Felder eines Objekts anzuzeigen. Ordnen Sie dann das berechnete Feld [!DNL Workfront] einem Feld [!DNL Workfront DAM] zu.\
Weitere Informationen zu berechneten benutzerdefinierten Feldern finden Sie unter [Hinzufügen berechneter Felder zu einem Formular](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/add-a-calculated-field.md).

Die Zuordnung wirkt sich auf alle Dokumente aus, die von einem Benutzer vom [!DNL Workfront] in das [!UICONTROL Workfront] DAM hochgeladen werden.

Als [!DNL Workfront]-Administrator müssen Sie [!DNL Workfront DAM] in Workfront aktivieren, bevor Sie die Felder für den Metadatenzuordnungsprozess zuordnen können.

[!DNL Workfront] zum Senden von Metadaten an [!DNL Workfront DAM] konfigurieren:

{{step-1-to-setup}}

1. Klicken Sie auf **[!UICONTROL Dokumente]** > **[!UICONTROL Metadatenzuordnung]**.

1. Beginnen Sie im Feld **[!UICONTROL Select Source für die Zuordnung]** mit der Eingabe des Namens des Workfront-Felds, das Sie [!DNL Workfront DAM] zuordnen möchten, und wählen Sie es aus, wenn Sie es in der Liste sehen.
1. Wählen Sie im Zielfeld **[!UICONTROL Select für die Zuordnung]** das Feld [!DNL Workfront DAM] aus, das Sie mit den Informationen im ausgewählten Feld [!DNL Workfront] füllen möchten.

   >[!NOTE]
   >
   > Bei allen Dokumenten, die von dazu berechtigten Benutzern an [!DNL Workfront DAM] gesendet werden, werden ihre Metadaten mit den [!DNL Workfront] Feldern hier zugeordnet aktualisiert, wenn sie in [!DNL Workfront DAM] hochladen.

1. Klicken Sie auf **[!UICONTROL Zuordnung hinzufügen]**.

1. Fügen Sie weitere [!UICONTROL Workfront]-Felder und entsprechende [!DNL Workfront DAM]-Felder hinzu.

### Zugeordnete Felder löschen

{{step-1-to-setup}}

1. Erweitern Sie **[!UICONTROL Dokumente]** und klicken Sie dann auf **[!UICONTROL Metadatenzuordnung]**.

1. Wählen Sie in der Liste der Felder eines der Felder aus, die Sie aus der Metadatenzuordnung entfernen möchten.
1. Klicken Sie auf **[!UICONTROL Löschen]**.

   Die Felder werden aus der Metadatenzuordnung entfernt und die darin enthaltenen Informationen werden nicht mit den hochgeladenen Dokumenten an [!DNL Workfront DAM] übertragen.


## Einschränkungen

### Google Drive-Integration

* Wenn ein verknüpfter Ordner zu Workfront hinzugefügt wird, werden die Dateien im Ordner nicht mehr automatisch hinzugefügt.
  * Sie können den Google-Ordner ohne die Dateien zu Workfront hinzufügen und dann die einzelnen Dateien zu Workfront hinzufügen. Die Dateien werden automatisch zum Google-Ordner in Workfront hinzugefügt.
    ODER
  * Sie können einen Dokumentordner in Workfront erstellen, dann alle Dateien im Google-Ordner auswählen und sie zum Workfront-Ordner hinzufügen.


* Die Google Drive-Dokumentintegration unterstützt das Hinzufügen von Dateien aus dem Bereich Mein Laufwerk Ihres Google-Laufwerks. Sie können keine Ordner oder Bilder von einem freigegebenen Laufwerk hinzufügen. Weitere Informationen zu [Google Shared Drives](https://support.google.com/a/users/answer/7212025?hl=en).
