---
product-previous: workfront-proof
product-area: documents;system-administration;user-
navigation-topic: account-settings-workfront-proof
title: Konfigurieren von Single Sign-On für [!DNL Workfront Proof] Benutzer
description: Wenn Sie über den Select- oder Premium-Plan verfügen, können Sie eine Single Sign-On (SSO)-Funktion bereitstellen, mit der Sie den Benutzernamen und das Kennwort Ihres bestehenden Unternehmens verwenden können, um auf Ihr [!DNL Workfront Proof]-Konto zuzugreifen.
author: Courtney
feature: Workfront Proof, Digital Content and Documents
exl-id: 52ac1919-1821-424f-89f8-72865b236e4e
TQID: 'https://experienceleague.adobe.com/OhvVg0L6uAWG9uGjqsoCbmBAyTsVl1dlhUv9FDCw0XA'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: e14a7f57-c82c-4874-a495-5d036cbbdc3d
    internal-label: Resource management
subfeature_v2:
  - id: b18b693b-6d59-4359-95fd-a386b7a615fe
    internal-label: Workfront Proof
  - id: b70a979b-965d-47a9-a360-e7ec2a19b8c1
    internal-label: Digital content and documents
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 4c642a8ef31f3b9a03288f2d74e704be6ee86c55
workflow-type: tm+mt
source-wordcount: '1374'
ht-degree: 0%
---
# Konfigurieren von Single Sign-On für [!DNL Workfront Proof] Benutzer

>[!IMPORTANT]
>
>Dieser Artikel bezieht sich auf die Funktionalität im eigenständigen Produkt [!DNL Workfront Proof]. Informationen zum Proofing in [!DNL Adobe Workfront] finden Sie unter [Proofing](../../../review-and-approve-work/proofing/proofing.md).

Wenn Sie über den Select- oder Premium-Plan verfügen, können Sie eine Single Sign-On (SSO)-Funktion bereitstellen, mit der Sie den Benutzernamen und das Kennwort Ihres bestehenden Unternehmens verwenden können, um auf Ihr [!DNL Workfront Proof]-Konto zuzugreifen.

Das bedeutet, dass Sie sich über Ihr eigenes Anmeldesystem authentifizieren, nicht über die Anmeldeseite [!DNL Workfront Proof].

>[!NOTE]
>
>Für Ihr [!DNL Workfront Proof]-Konto muss eine benutzerdefinierte Subdomain oder Domain eingerichtet sein, um SAML zu aktivieren. Benutzerdefinierte Subdomains können frei eingerichtet werden. Weitere Informationen finden Sie unter [Branding](https://support.workfront.com/hc/en-us/sections/115000921208-Branding).Mehr über vollständig angepasste Domains erfahren Sie auf unserer [Brand the [!DNL Workfront Proof] site - advanced](../../../workfront-proof/wp-acct-admin/branding/brand-wp-site-advanced.md).

## SSO wird in [!DNL Workfront Proof] aktiviert

Die Funktion „Single Sign-On“ kann auf der Registerkarte [!UICONTROL Single Sign-On] Ihrer [!UICONTROL Kontoeinstellungen] aktiviert werden und gilt für alle Benutzer Ihres [!DNL Workfront Proof] Kontos. Siehe [Kontoeinstellungen](https://support.workfront.com/hc/en-us/sections/115000912147-Account-settings) für weitere Informationen.

## Entitäts-ID

Als Dienstleister haben wir hier unsere Entitäts-ID veröffentlicht:

[https://yoursubdomain.proofhq.com/saml/module.php/saml/sp/metadata.php/phq](https://yoursubdomain.proofhq.com/saml/module.php/saml/sp/metadata.php/phq) (wobei „IhreSubdomain“ die Subdomain Ihres Kontos ist)

[!DNL Workfront Proof] erfordert die E-Mail-Adresse des Benutzers als eindeutige Kennung, die als eines der folgenden Attribute übergeben werden kann:

* urn:mace:dir:attribute-def:emailAddress
* http://schemas.xmlsoap.org/ws/2005/05/identity/claims/emailaddress
* http://schemas.xmlsoap.org/claims/EmailAddress
* urn:oid:0.9.2342.19200300.100.1.3
* http://axschema.org/contact/email
* openid.serg.email
* E-Mail
* email
* emailAddress

SSO konfigurieren:

1. Öffnen Sie die Registerkarte **[!UICONTROL Single Sign-On]** (1).
1. Geben Sie die **SSO-URL** (2) ein.
Dies ist der Link zu Ihrem SSO-Server (z. B. **https://sso.mycompany.com/opensso**).

1. Geben Sie die **Anmelde-URL ein** (3).
Dies ist die URL, die aufgerufen wird, um die Benutzer an Ihren Identitätsanbieter weiterzuleiten.

   Dies ist keine tatsächliche URL, die Sie im Browser eingeben, sondern ein Endpunkt, der die Informationen verarbeitet, die wir senden, um den Anmeldebildschirm anzuzeigen.

1. Geben Sie die **Abmelde-URL ein** (4).
Dies ist die URL, zu der Sie nach dem Abmelden zurückgegeben werden, z. B.

   **https://www.yourcompany.com/services/logout.asp**

1. Geben Sie den Fingerabdruck des **Zertifikats** (5) ein.
1. Der SHA1-Fingerabdruck des SAML-Zertifikats, das von Ihrem SAML-Identitätsanbieter bereitgestellt wird.
1. Stellen Sie sicher, dass Sie die Schlüsselinformationen einschließen, indem Sie dies für Ihren Identitätsanbieter festlegen.
1. **SSO** zu **[!UICONTROL Aktiviert]** (6) wechseln.
Sobald SSO aktiviert ist, werden Sie und andere Benutzer in Ihrem Konto mit Ihrem eigenen Authentifizierungsmechanismus angemeldet. Das bedeutet, dass Benutzer, die auf Ihren Anmeldebildschirm für Ihr [!DNL Workfront Proof]-Konto zugreifen (z. B. **yourcompany.proofhq.com/login**), über das Übertragungsfenster zur Anmeldeseite Ihrer eigenen Authentifizierung aufgefordert werden.

1. (Optional) Aktivieren Sie **Benutzer automatisch bereitstellen** (7).
Sobald diese Option aktiviert ist, werden die Benutzerkonten automatisch für Personen erstellt, die keine eigenen [!DNL Workfront Proof] Profile haben, aber über ihre Single-Sign-On-Anmeldeinformationen auf Ihr [!DNL Workfront Proof]-Konto zugreifen. Dies wird nur aktiv, wenn das Benutzerlimit für Ihr Konto noch nicht erreicht wurde.

1. Neu bereitgestellten Benutzern werden standardmäßig die Manager-Profilberechtigungen zugewiesen. Weitere Informationen finden Sie unter [Profile für Korrekturabzugsberechtigungen in [!DNL Workfront Proof]](../../../workfront-proof/wp-acct-admin/account-settings/proof-perm-profiles-in-wp.md).

![enable_SSO_SAML_2.0.png](assets/enable-sso-saml-2.0-350x236.png)

## SSO für Satellitenkonten aktivieren

Wenn Sie über Satellitenkonten verfügen, die mit Ihrem Hub-Konto verbunden sind, können Sie diese auf der Ebene des Hub-Kontos verwalten.

Single Sign-On ist eine Select- und Premium-Funktion, sodass Single Sign-On nur für Satelliten aktiviert werden kann, die über Select- und Premium-Pläne verfügen.

1. Klicken Sie auf **[!UICONTROL Einstellungen]** > **[!UICONTROL Kontoeinstellungen]** (1).

1. Klicken Sie im Dropdown-Menü (2) auf das Satellitenkonto.
1. Öffnen Sie die Registerkarte **[!UICONTROL Single Sign-On]** (3).
1. Bearbeiten Sie die SSO-Konfiguration (4).
1. ![Enabling_SSO_-_Satellite_Account.png](assets/enabling-sso---satellite-account-350x266.png)
Hier gibt es zwei Konfigurationsmethoden (5):

1. **Übernommen:** SSO mit der Konfiguration, die von Ihrem Hub-Konto übernommen wurde.
Wenn ein Benutzer über die **Standardanmeldeseite** ([https://business.adobe.com/de/products/workfront/proofing-approvals.html](https://business.adobe.com/de/products/workfront/proofing-approvals.html)) auf [!DNL Workfront Proof] zugreift, gibt es **zwei Autorisierungsebenen**: Zuerst wird ein Benutzer aufgefordert, sich mit [!DNL Workfront Proof] Zugriffsdaten (E-Mail und Passwort) anzumelden, dann wird der Benutzer über ein SSO-Fenster zur SSO-Anmeldeseite übertragen.
Bei aktiviertem SSO-Service empfehlen wir daher, sich über Ihre eigene Subdomain/Domain [!DNL Workfront Proof] anzumelden.

   >[!NOTE]
   >
   >Wenn Single Sign-On in Ihrem [!DNL Workfront Proof]-Konto aktiviert ist, können Sie sich derzeit nicht mit diesen Anmeldeinformationen bei der iPhone-App anmelden.

   1. **Manuell** (Standard): SSO mit einer anderen Konfiguration (z. B. Verweisen auf einen anderen Identitätsanbieter).

      >[!NOTE]
      >
      >Wenn das Satellitenkonto die SSO-Konfiguration vom Hub-Konto übernimmt, ist der Anmeldebildschirm der des Hub-Kontos. Wenn der Benutzer des Satellitenkontos seine SSO-Anmeldedaten auf dieser Seite eingibt, wird er zurück zum Satellitenkonto weitergeleitet.

      ![Enabling_SSO_-_Satellite_Account_2.png](assets/enabling-sso---satellite-account-2-350x224.png)

   1. Klicken Sie auf **[!UICONTROL Speichern]** (6).

## Von einem Hub-Konto geerbte SSO-Einstellungen

Wenn Sie die Einstellungen von Ihrem Hub-Konto übernehmen, werden Sie feststellen, dass alle Felder jetzt mit den Daten aus Ihrem Hub-Konto gefüllt sind (7) und dass Single Sign-On automatisch aktiviert/deaktiviert wird (8), wie bei Ihrem Hauptkonto. Es gibt auch keine Bearbeitungslinks mehr in den Feldern, da die gesamte SSO-Konfiguration für das Satellitenkonto nun von Ihrem Hub-Konto aus festgelegt und verwaltet wird.

![Satellite_Account_-_Inherited_SSO.png](assets/satellite-account---inherited-sso-350x99.png)

In Ihrem Hub-Konto (9) zeigt das Feld [!UICONTROL SSO-Nutzung] an, dass diese Konfiguration von Satellitenkonten verwendet wird (10).\
![Hub_Account_-_Inherited_SSO.png](assets/hub-account---inherited-sso-350x275.png)

## SSO manuell konfiguriert

Wenn die manuelle SSO-Konfiguration für ein Satellitenkonto ausgewählt wurde (1), müssen Sie die Daten für das Single Sign-On manuell eingeben.

1. Klicken Sie auf **[!UICONTROL Einstellungen]** > **[!UICONTROL Kontoeinstellungen]** (1).

1. Öffnen Sie die Registerkarte **[!UICONTROL Single Sign-on]**.
1. Klicken Sie auf **[!UICONTROL Bearbeiten],**, füllen Sie das Feld aus und klicken Sie dann auf **[!UICONTROL Speichern]** (2).

1. Klicken Sie in der Zeile **[!UICONTROL SSO]** auf **[!UICONTROL Aktiviert]** (3).

![Satellite_Account_-_Manual_SSO.png](assets/satellite-account---manual-sso-350x280.png)

## SSO-Anmeldung

1. Klicken Sie auf **[!UICONTROL Einstellungen]** > **[!UICONTROL Kontoeinstellungen]** (1).

1. Öffnen Sie die Registerkarte **[!UICONTROL Single Sign-on]**.
1. Vergewissern Sie sich, dass Ihre [!DNL Workfront Proof]-Domain/Subdomain (1) eingerichtet ist und dass Ihre Benutzer über diese benutzerdefinierte Domain/Subdomain auf Ihr [!DNL Workfront Proof]-Konto zugreifen.
   ![SAML_Subdomain.png](assets/saml-subdomain-350x150.png)
Bei aktiviertem Single Sign-On zeigt Ihre Subdomain-Anmelde-URL (z. B. yourcompany.proofhq.com/login) einen Übertragungsbildschirm (2) an, über den Sie direkt zu Ihrer SSO-Anmeldeseite gelangen.
   ![SSO_login_page.png](assets/sso-login-page-350x164.png)

1. Wenn ein Benutzer über die **Standardanmeldeseite** ([https://business.adobe.com/de/products/workfront/proofing-approvals.html](https://business.adobe.com/de/products/workfront/proofing-approvals.html)) auf [!DNL Workfront Proof] zugreift, gibt es **zwei Autorisierungsebenen**. Zunächst wird ein Benutzer aufgefordert, sich mit [!DNL Workfront Proof] Zugriffsdaten (E-Mail und Passwort) anzumelden. Anschließend wird der Benutzer über ein SSO-Fenster (2) auf die SSO-Anmeldeseite übertragen.\
   Bei aktiviertem SSO-Service empfehlen wir daher, sich über Ihre eigene Subdomain/Domain [!DNL Workfront Proof] anzumelden.

1. Wenn Single Sign-On in Ihrem Workfront Proof-Konto aktiviert ist, können Sie sich derzeit nicht mit diesen Anmeldeinformationen bei der iPhone-App anmelden.

## Informationen zum Hinzufügen neuer Benutzer

Wenn die Single Sign-On-Funktion in Ihrem [!DNL Workfront Proof]-Konto aktiviert ist, erhalten neue Benutzer keine Bestätigungs-E-Mails, da ihre Konten automatisch aktiviert werden und einsatzbereit sind.

Nachdem Sie auf der Anmeldeseite von [!DNL Workfront Proof] auf die Schaltfläche [!UICONTROL Anmelden] geklickt haben, werden Benutzer zu Ihrer SSO-Anmeldeseite weitergeleitet und aufgefordert, Ihre Single-Sign-On-Anmeldedaten einzugeben.

>[!IMPORTANT]
>
>Benutzer werden während des Authentifizierungsprozesses über eine E-Mail-Adresse identifiziert, was bedeutet, dass das für Ihre SSO-Anmeldung verwendete E-Mail-Konto die E-Mail-Adresse des in Ihrem Konto registrierten Benutzers sein muss.

## Active Directory-Verbunddienste (AD FS)

Die Active Directory Federation Services (AD FS) ist eine [!DNL Microsoft]-Softwarekomponente, die auf Windows Server-Betriebssystemen installiert werden kann, um Benutzern Single Sign-On Zugriff auf Systeme und Anwendungen zu gewähren, die sich über Organisationsgrenzen hinweg befinden. Weitere Informationen finden Sie unter „Active Directory Federation Services“ auf der Microsoft Developer Network-Website.

Das System [!DNL Workfront Proof] unterstützt SAML 2.0 und ist nur mit AD FS Version 2.0 oder höher kompatibel.

Detaillierte Anweisungen finden Sie unter [Single Sign-On in [!DNL Workfront Proof]: AD FS-Konfiguration](../../../workfront-proof/wp-acct-admin/account-settings/sso-in-wp-adfs-configuration.md).
