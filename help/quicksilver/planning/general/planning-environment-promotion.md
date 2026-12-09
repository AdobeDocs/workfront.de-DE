---
title: Verwenden der Umgebungsförderung für die Adobe Workfront-Planung
description: Sie können Workfront Planning-Arbeitsbereiche, Datensatztypen, Felder und Ansichten mithilfe von Umgebungsförderungsfunktionen von einer Workfront-Umgebung in eine andere kopieren. Anstatt alles manuell neu zu erstellen, stellen Sie die Konfiguration in einem Paket in der Quellumgebung zusammen und installieren Sie es in der Zielumgebung.
author: Alina, Becky
feature: Workfront Planning
role: User, Admin
recommendations: noDisplay, noCatalog
feature_v2:
  - id: 9e23143e-3f4f-5cbb-821d-095a63bee200
    internal-label: Strategic Planning
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: ea962a3458b52b2bd7f18f5922930b4929dd9440
workflow-type: tm+mt
source-wordcount: '1433'
ht-degree: 2%
---

# Verwenden der Umgebungsförderung für die Adobe Workfront-Planung

<!--add to TOC-->
<!--add to miniTOC-->


<span class="preview">Die Informationen auf dieser Seite beziehen sich auf Funktionen, die noch nicht allgemein verfügbar sind. Sie ist seit dem 12. November 2026 nur für ausgewählte Kundinnen und Kunden in ihren Produktions- und Sandbox-Umgebungen verfügbar. Zu einem späteren Zeitpunkt werden dieselben Funktionen auch in der Produktions-, Vorschau- und Sandbox-Umgebung für alle Kunden verfügbar sein. </span>

<span class="preview">Informationen zu Versionen finden Sie unter [Produktversionen](/help/quicksilver/product-announcements/product-releases/product-releases.md) . </span>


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

Sie können Workfront Planning-Arbeitsbereiche und deren zusätzliche Objekte mithilfe der Funktionen zur Umgebungsförderung von Adobe Workfront von einer Workfront-Umgebung in eine andere kopieren.

Anstatt alles manuell neu zu erstellen, stellen Sie die Konfiguration in einem Paket in der Quellumgebung zusammen und installieren Sie es in der Zielumgebung.

Die Verwendung der Umgebungsförderung mit Planning ähnelt der Verwendung für Workfront. Weitere Informationen finden Sie im Abschnitt „Umgebungsförderung“ im Artikel [Adobe Workfront-Testumgebungen](/help/quicksilver/administration-and-setup/set-up-workfront/workfront-testing-environments/wf-testing-environments.md).

## Überlegungen zur Verwendung der Umgebungsförderung mit Planning

* Sie müssen ein Workfront-Administrator sein, um die Umgebung für die Promotion verwenden zu können.
* Wenn Sie einen Arbeitsbereich in eine andere Umgebung kopieren, werden die folgenden mit diesem Arbeitsbereich verknüpften Objekte ebenfalls durch Umgebungs-Promotion importiert:

  * Arbeitsbereiche
  * Workspace-Abschnitte
  * Eintragstypen
  * Felder
  * Ansichten
  * Hierarchien
  * Freigabeeinstellungen für alle Objekte
  * Antragsformulare
  * Geschäftsregeln
  * Verbundene Objekte
  * Objekte, von denen der Arbeitsbereich abhängig ist oder für die andere Objekte freigegeben sind, z. B. Gruppen, Teams, Aufgabengebiete, Unternehmen und Benutzer.

    Die folgenden Szenarien sind vorhanden:

    * Wenn in der Zielumgebung bereits ein Objekt mit demselben Namen vorhanden ist, kennzeichnet Workfront einen Konflikt und Sie entscheiden, wie Sie ihn handhaben möchten.
    * Wenn ein Team oder eine Gruppe, für die ein Objekt freigegeben ist, nicht in der Zielumgebung vorhanden ist, wird es bei der Promotion erstellt.
  <!--* Automations -- this is not promoted, for now, per Lilit -->
* Für jedes Objekt haben Sie folgende Möglichkeiten:

  * Als neues Objekt erstellen
  * Vorhandenes Objekt verwenden, aber mit einem neuen Namen erstellen
  * Vorhandenes Objekt überschreiben. Das Überschreiben ersetzt die -Konfiguration im Ziel.
* Die folgenden Objekte können nicht exportiert werden:

  * Automatisierungen, die zu dem Arbeitsbereich gehören, den Sie kopieren
  * Einträge
  * Felder, die nicht zu den exportierten Arbeitsbereichen gehören

* Workspace-übergreifende verbundene Datensatztypen können nicht höher gestuft werden, es sei denn, sie existieren bereits in der Zielumgebung.

  Es wird empfohlen, zunächst die Arbeitsbereiche zu bewerben, die die arbeitsbereichsübergreifenden verbindbaren Datensatztypen enthalten, und erst danach die Arbeitsbereiche zu bewerben, die auf diese Datensatztypen verweisen.

* Die Installation kann einige Minuten dauern. Sie können eine Installation bei Bedarf von der Ergebnisseite aus zurücksetzen.
* Es wird empfohlen, den Prozess vor dem Fortfahren zu testen, sofern dies möglich ist. Sie können eine Installation in einer Sandbox- oder Vorschau-Umgebung durchführen, bevor Sie sie zur Produktion weiterleiten.


## Zugriffsanforderungen

+++ Erweitern, um die Zugriffsanforderungen für die in diesem Artikel beschriebene Funktionalität anzuzeigen. 

<table style="table-layout:auto"> 
<col> 
</col> 
<col> 
</col> 
<tbody> 
<tr> 
   <td role="rowheader"><p>Adobe Workfront-Pakete</p></td> 
   <td> 
<p>Prime- oder Ultimate-Workflow-Paket mit einem Prime- oder Ultimate-Planungspaket</p>
<!--This might come later: <p>Prime or Ultimate Planning package when purchased as a standalone product</p>-->
   </td> 
   </tr>
  <tr> 
   <td role="rowheader"><p>Adobe Workfront-Lizenz</p></td> 
   <td><p>Workflow-Standard</p>    
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Planungsgenehmigung</p></td> 
   <td><p>Planungsstandard</p> 
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Konfiguration der Zugriffsebene</p></td> 
   <td> <p>Sie müssen Systemadministrator sein</p> 
</td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Objektberechtigungen</p></td> 
   <td>   <p>Verwalten von Berechtigungen für Arbeitsbereiche</p>  
   <p>Systemadministratoren haben Berechtigungen für alle Arbeitsbereiche, einschließlich der nicht erstellten</p>  
   </td> 
  </tr>  
</tbody> 
</table>

Weitere Informationen zu Zugriffsanforderungen für Workfront finden Sie unter [Zugriffsanforderungen in der Dokumentation zu Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Importieren der Planungskonfiguration mithilfe der Umgebungsförderung

Im Folgenden finden Sie die wichtigsten Schritte zur Förderung der Planungskonfiguration in einer anderen Umgebung:

* [Paket in der Quellumgebung erstellen](#create-a-package-in-the-source-environment)
* [Package zur Installation vorbereiten](#make-the-package-ready-to-install)
* [Installieren des Pakets in der Zielumgebung](#install-the-package-in-the-target-environment)
* [Überprüfen der Ergebnisse](#verify-the-results)

Befolgen Sie die Anweisungen in den folgenden Abschnitten, um eine Planning-Konfiguration zwischen zwei Workfront-Umgebungen zu kopieren.

### Erstellen eines Pakets in der Quellumgebung

1. Wechseln Sie in eine Quellumgebung, in der die gewünschte Konfiguration vorhanden ist.
1. Klicken Sie in der Quellumgebung auf das **Hauptmenü** ![Hauptmenü](assets/main-menu-shell.png) und navigieren Sie dann zu **Einrichtung** > **System** > **Umgebungsaktion**.
Die Liste **Konfigurationspakete** zeigt vorhandene Pakete mit ihrem Status, ihrer Quellumgebung und dem Ort ihrer Bereitstellung an.
1. Klicken Sie auf **Paket erstellen**.

   >[!TIP]
   >
   >Ein Paket benötigt mindestens ein Objekt, bevor es zusammengestellt und installiert werden kann.
1. Geben Sie auf der Registerkarte **Paketdetails** einen **Namen** und eine **Beschreibung** für das Paket ein. Die Quellumgebung ist bereits mit der aktuellen Umgebung (Quelle) ausgefüllt.
1. Wählen Sie in der Liste der Objekttypen auf der linken Seite **Arbeitsbereich planen**.
1. Suchen Sie nach dem Arbeitsbereich, den Sie weiterleiten möchten, aktivieren Sie das entsprechende Kontrollkästchen und klicken Sie auf **Arbeitsbereich hinzufügen**. Der Arbeitsbereich wird unter **Paketinhalt** angezeigt.

   ![Workspace für die Umgebungs-Promotion ausgewählt](assets/workspace-selected-for-environment-promotion.png)
1. Klicken Sie auf **Speichern und zusammenführen**.

   Workfront stellt das Paket zusammen und fügt einen Eintrag auf der Registerkarte **Aktualisierungen** des Pakets hinzu. Sie können überprüfen, was das Paket enthält, indem Sie auf der Registerkarte Inhalt klicken.
1. (Bedingt und optional) Klicken Sie stattdessen auf **Speichern und schließen**, wenn Sie den Vorgang später abschließen möchten.
1. (Optional) Klicken Sie auf **Inhalt**, um den Inhalt des Pakets zu überprüfen, oder klicken Sie auf **Bereitstellungen**, um zu sehen, ob dieses Paket mehrmals bereitgestellt wurde.

   Fahren Sie mit der Installation fort.

### Package zur Installation vorbereiten

Vor der Installation des Pakets in der Zielumgebung wird empfohlen, es in einer Testumgebung zu testen.

1. Nachdem das Paket wie im vorherigen Abschnitt beschrieben fertig erstellt wurde, klicken Sie auf **Paketdetails** und klicken Sie auf **Bearbeiten**, setzen Sie den **Status** auf **Testen** und klicken Sie dann auf **Speichern und schließen**.

   >[!TIP]
   >
   >Nach der Erstellung des Pakets wird sein Status auf **Entwurf** festgelegt. Der Status **Aktiv** ist erst verfügbar, nachdem Sie das Paket getestet haben.
1. (Empfohlen) Klicken Sie auf **Installieren** und wählen Sie eine der verfügbaren Testumgebungen aus, um sie dort bereitzustellen und die Konfiguration zu testen.

   >[!TIP]
   >
   >Die Produktionsumgebung ist nicht als eine der Optionen verfügbar, wenn der Status auf **Testen** festgelegt ist.

1. Klicken Sie nach der Installation in einer Testumgebung erneut auf **Bearbeiten** und legen Sie den **Status** auf **Aktiv** fest. Klicken Sie dann auf **Speichern und schließen**.

   >[!TIP]
   >
   >Die Installation des Pakets in einer Testumgebung ähnelt der Installation in der Produktionsumgebung, wie im folgenden Abschnitt beschrieben.

   Fahren Sie mit dem folgenden Abschnitt fort, um das Paket in Ihrer Zielumgebung zu installieren.


### Installieren des Pakets in der Zielumgebung

1. Klicken Sie auf der Paketseite nach der Überprüfung auf **Installieren**.
1. Wählen Sie in der Liste **Zielumgebung** die Umgebung aus, für die die Bereitstellung durchgeführt werden soll (z. B. Ihre Produktionsumgebung), und klicken Sie auf **Weiter**. Das Standardziel ist die aktuelle Umgebung.
1. Bestätigen Sie auf der Seite **Paketinformationen** die Quellumgebung und die Umgebung, in der Sie bereitstellen.
1. Erweitern Sie im Abschnitt **Objektzuordnung** jede Objektgruppierung, z. B. einen **Planungsarbeitsbereich**, um die Objekte zu überprüfen.

   >[!TIP]
   >
   >Gruppen, Teams, Rollen, Unternehmen und Benutzende werden hier möglicherweise angezeigt, wenn eines der Workspace-Objekte für sie freigegeben ist.

1. Überprüfen Sie für jedes Objekt die Spalten **Kollision** und **Status** und wählen Sie dann eine **Bereitstellungsaktion** aus der Liste aus. Wählen Sie aus den folgenden Optionen:


   * **Neu erstellen**: Fügt das Objekt zum Ziel hinzu. Verwenden Sie diese Option, wenn keine Kollision erkannt wird.
   * **Vorhandenes verwenden**: Ordnet das Objekt einem Objekt zu, das bereits im Ziel vorhanden ist, z. B. einem Arbeitsbereich mit demselben Namen.
   * **Mit neuem Namen erstellen**: Fügt das Objekt unter einem angegebenen Namen hinzu.
   * **Überschreiben**: Ersetzt das vorhandene Objekt im Ziel durch das Objekt aus dem Paket.

   >[!TIP]
   >
   >Wenn das System keinen Arbeitsbereich mit derselben ID findet, versucht es, anhand des Arbeitsbereichsnamens eine Übereinstimmung zu finden.

1. (Optional) Um mehrere Objekte gleichzeitig zu ändern, aktivieren Sie die entsprechenden Kontrollkästchen, wählen Sie eine Aktion in der Liste Bereitstellungsaktion oben in der Gruppe aus und klicken Sie auf Auf ausgewählte anwenden. Verwenden Sie die Filter oberhalb der Liste, z. B. Nur Fehler anzeigen , um den Fokus auf bestimmte Objekte zu legen.
1. Beheben Sie alle Fehlerindikatoren. Wenn Sie **Vorhandenes verwenden** für ein Objekt auswählen, müssen Sie auch das Objekt auswählen, dem es zugeordnet ist.  Andernfalls wird im Status ein Fehler angezeigt und **Bereitstellen** bleibt nicht verfügbar.
1. Klicken Sie zur Bestätigung auf **Bereitstellen** und dann auf **Bereitstellen**.


   Workfront zeigt eine Installationsseite mit der Meldung **Dieses Paket wird installiert**. Dies kann einige Minuten dauern.

   Nach Abschluss der Installation zeigt die Seite eine Erfolgsmeldung, die Umgebung, in der das Paket installiert wurde, und eine Liste der installierten Objekte mit jeweils einem Status an, z. B. **Verwendet vorhanden** oder **Installiert (Neu erstellen)**.
1. (Optional) Klicken Sie auf **Installation zurücksetzen**, wenn erforderlich, um die Installation rückgängig zu machen und die Konfiguration aus der Zielumgebung zu entfernen.

   Überprüfen Sie die Installationsergebnisse.

### Überprüfen der Ergebnisse

1. Gehen Sie zur Zielumgebung > **Hauptmenü** > **Planung** und suchen Sie den importierten Arbeitsbereich.
1. Öffnen Sie die Datensatztypen und -ansichten, um zu bestätigen, dass die Felder und das Layout mit der Quelle übereinstimmen. Die Datensätze sind nicht enthalten, sodass die Tabellen leer sind.


