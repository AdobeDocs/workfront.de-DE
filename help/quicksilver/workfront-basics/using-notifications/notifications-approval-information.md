---
content-type: reference
navigation-topic: notifications
title: 'Benachrichtigungen: Genehmigungsinformationen'
description: Die folgenden Benachrichtigungen informieren Sie über Genehmigungsaktivitäten, die für ein Arbeitselement durchgeführt werden, an dem Sie beteiligt sind. Informationen zum Konfigurieren der empfangenen Benachrichtigungen finden Sie unter Ändern Ihrer eigenen E-Mail-Benachrichtigungen .
author: Courtney
feature: Get Started with Workfront
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c042179c-157b-516d-b27c-e3bf303e8567
    internal-label: Get Started with Workfront
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: d1b135e77f5cc702d46306c7dd7efaba08fb58b1
workflow-type: tm+mt
source-wordcount: '704'
ht-degree: 1%
---
# Benachrichtigungen: Genehmigungsinformationen

Die folgenden Benachrichtigungen informieren Sie über Genehmigungsaktivitäten, die für ein Arbeitselement durchgeführt werden, an dem Sie beteiligt sind. Informationen zum Konfigurieren der empfangenen Benachrichtigungen finden Sie unter [Eigene E-Mail-Benachrichtigungen ändern](../../workfront-basics/using-notifications/activate-or-deactivate-your-own-event-notifications.md).

>[!NOTE]
>
>Diese Benachrichtigungen gelten nur für ältere Dokumentgenehmigungen. Informationen zu einheitlichen Genehmigungsbenachrichtigungen finden Sie unter [Benachrichtigungen: einheitliche Genehmigungen](/help/quicksilver/workfront-basics/using-notifications/notifications-unified-approvals.md).

Siehe auch [Ereignisbenachrichtigungen](../../workfront-basics/using-notifications/event-notifications.md).

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <col> 
 <thead> 
  <tr> 
   <th>Benachrichtigung</th> 
   <th> <p>Enthaltene Felder </p> <p> *Nur Tägliche Digest-Felder</p> </th> 
   <th>Standardstatus</th> 
  </tr> 
 </thead> 
 <tbody> 
  <tr> 
   <td> <p><strong>Eine delegierte Anfragegenehmigungsanfrage wurde abgeschlossen</strong> </p> <p>Eine Problemgenehmigung, die Sie an einen anderen Benutzer delegiert haben, wurde von diesem Benutzer genehmigt oder abgelehnt.</p> <p>Der Betreff der sofortigen Benachrichtigungs-E-Mail ist: <em>[!UICONTROL Problem Approval/ Rejection Made in Your Bevollmächtigte by] &lt;Benutzername&gt;</em></p> <p>Der Betreff der täglichen Digest-Benachrichtigung ist:<em> [!UICONTROL Digest of Approval Information] &lt;Datum der täglichen Digest&gt;</em></p> </td> 
   <td> <p>Anfragename<br>Projektname<br>Anfragenummer<br>Name des Benutzers, der das Problem in Ihrem Auftrag genehmigt/abgelehnt hat<br>Genehmigungsentscheidung<br>Anfragenstatus<br>Name des Benutzers, der die Genehmigung angefordert hat<br><strong>[!UICONTROL Weitere Details anzeigen]</strong>-Schaltfläche<br>*Projekt-Referenznummer<br>*Projektname<br>*Gesamtzahl der delegierten Anfragengenehmigungen<br>*Anfragename<br>*Name der genehmigenden Person<br>*Datum der täglichen Zusammenfassung<br><br></p> </td> 
   <td><strong>Täglich</strong> </td> 
  </tr> 
  <tr> 
   <td> <p><strong>Eine delegierte Projektgenehmigungsanfrage ist abgeschlossen</strong> </p> <p>Eine Projektgenehmigung, die Sie an einen anderen Benutzer delegiert haben, wurde von diesem Benutzer genehmigt oder abgelehnt.</p> <p>Der Betreff der E-Mail mit der sofortigen Benachrichtigung ist: <em>[!UICONTROL in Ihrem Auftrag von] &lt;Benutzername&gt;</em> Projektgenehmigung/-ablehnung</p> <p><em>Der Betreff der täglichen Digest-Benachrichtigung ist: [!UICONTROL Digest of Approval Information] &lt;Datum der täglichen Digest&gt;</em> </p> </td> 
   <td> Projektname<br>[!UICONTROL Portfolio-Name]<br>[!UICONTROL -Projekt-Referenznummer]<br>Name des Benutzers, der das Projekt in Ihrem Namen genehmigt/abgelehnt hat<br>[!UICONTROL -Genehmigungsentscheidung]<br>[!UICONTROL -Projektstatus]<br>Name des Benutzers, der die Genehmigung angefordert hat<br><strong>[!UICONTROL Weitere Details anzeigen]</strong>-Schaltfläche <br>*Projekt-Referenznummer<br>*Projektname<br>*Name des genehmigenden Benutzers<br>[!UICONTROL *Datum der täglichen Zusammenfassung]<br></td> 
   <td><strong>Täglich</strong> </td> 
  </tr> 
  <tr> 
   <td> <p><strong>Eine delegierte Aufgabengenehmigungsanfrage wurde abgeschlossen</strong> </p> <p>Eine Aufgabengenehmigung, die Sie an einen anderen Benutzer delegiert haben, wurde von diesem Benutzer genehmigt oder abgelehnt.</p> <p>Der Betreff der sofortigen Benachrichtigungs-E-Mail ist: <em>[!UICONTROL Aufgabe in Ihrem Auftrag von] &lt;Benutzername&gt;</em> genehmigt/abgelehnt</p> <p>Der Betreff der täglichen Digest-Benachrichtigung ist:<em> [!UICONTROL Digest of Approval Information] &lt;Datum der täglichen Digest&gt;</em></p> </td> 
   <td> Aufgabenname<br>Projektname<br>Aufgabennummer<br>Name des Benutzers, der die Aufgabe in Ihrem Auftrag genehmigt/abgelehnt hat<br>Genehmigungsentscheidung<br>Aufgabenstatus<br>Name des Benutzers, der die Genehmigung angefordert hat<br><strong>Schaltfläche Weitere Details anzeigen</strong>*Projektreferenznummer<br>*Projektname<br>*Projektname<br>*Gesamtzahl der delegierten Aufgabengenehmigungen<br>*Aufgabenname<br>*Name der genehmigenden Person<br>*Datum der täglichen Zusammenfassung<br></td> 
   <td><strong>Täglich</strong> </td> 
  </tr> 
  <tr> 
   <td> <p><strong>Eine Dokumentgenehmigungsanfrage wurde abgebrochen</strong> </p> <p>Der Dokument-Genehmiger des Dokuments erhält eine E-Mail-Benachrichtigung, wenn die Dokumentgenehmigungsanfrage storniert wird.</p> <p>Der Betreff der sofortigen Benachrichtigungs-E-Mail ist: <em>&lt;Benutzername&gt; [!UICONTROL hat die Dokumentgenehmigungsanfrage storniert]</em></p> <p> <p>Hinweis: Sie können diese Benachrichtigung nicht für eine Daily Digest -E-Mail konfigurieren.</p> </p> </td> 
   <td> Name des Benutzers, der die Genehmigungsanfrage storniert hat<br>[!UICONTROL Dokumentname] </td> 
   <td><strong>Sofort</strong> </td> 
  </tr> 
  <tr> 
   <td> <p><strong>Ich wurde als genehmigende Person zugewiesen</strong> </p> <p>Wenn Ihnen jemand eine Genehmigung delegiert hat, erhalten Sie eine E-Mail-Benachrichtigung. </p> <p>Der Betreff der sofortigen Benachrichtigungs-E-Mail ist: <em>[!UICONTROL delegiert] &lt;Objekttyp&gt; [!UICONTROL Genehmigung - Bitte überprüfen] &lt;Objektname&gt;</em></p> <p> <p>Hinweis: Sie können diese Benachrichtigung nicht für eine Daily Digest -E-Mail konfigurieren.</p> </p> </td> 
   <td> <p>[!UICONTROL Objektname]<br>[!UICONTROL Name des übergeordneten Objekts]<br>[!UICONTROL Objektreferenznummer]<br>Name des Benutzers, der das Objekt zur Genehmigung eingereicht hat<br>Name des Benutzers, für den Sie das Objekt genehmigen<br>Objektstatus<br>Datum und Uhrzeit der Anforderung der Genehmigung<br>Objektpriorität<br>Name des Genehmigungsschritts<br>[!UICONTROL Geplantes Abschlussdatum] des Objekts<br><strong>[!UICONTROL Genehmigungsentscheidung treffen]</strong></p> </td> 
   <td><strong>Sofort</strong> </td> 
  </tr> 
  <tr> 
   <td> <p><strong>Meine Arbeitszeittabelle wurde genehmigt</strong> </p> <p>Wenn Ihre Arbeitszeittabelle genehmigt wurde, erhalten Sie eine E-Mail-Benachrichtigung.</p> <p>Der Betreff der Sofortbenachrichtigungs-E-Mail ist: <em>[!UICONTROL Arbeitszeittabelle genehmigt]: &lt;Startdatum der Arbeitszeittabelle&gt; - &lt;Enddatum der Arbeitszeittabelle&gt;</em></p> <p> <p>Hinweis: Sie können diese Benachrichtigung nicht für eine Daily Digest -E-Mail konfigurieren.</p> </p> <p> <p>Hinweis: Sie müssen über eine Standardlizenz verfügen, um diese Benachrichtigung zu erhalten. Benutzende mit einer Light-Lizenz oder niedriger erhalten die E-Mail zur Genehmigung der Arbeitszeittabelle nicht, selbst wenn sie aktiviert ist.</p> </p> </td> 
   <td> Name des Benutzers, der Ihre Arbeitszeittabelle genehmigt hat<br>Datum und Uhrzeit der Genehmigung der Arbeitszeittabelle<br>Status der Arbeitszeittabelle ([!UICONTROL Genehmigt])<br>Startdatum und Enddatum der Arbeitszeittabelle<br>In der Arbeitszeittabelle protokollierte Gesamtstunden<br>In der Arbeitszeittabelle protokollierte Überstunden </td> 
   <td><strong>Sofort</strong> </td> 
  </tr> 
 </tbody> 
</table>

