---
title: Hinzufügen berechneter Felder zu einem Formular
user-type: administrator
product-area: system-administration
navigation-topic: create-and-manage-custom-forms
description: Sie können ein berechnetes benutzerdefiniertes Feld hinzufügen, das vorhandene Daten verwendet, um neue Daten zu generieren, wenn das benutzerdefinierte Formular an ein Objekt angehängt wird.
author: Lisa
feature: System Setup and Administration, Custom Forms
role: Admin
exl-id: 407aae49-4bc3-4364-a794-7e170a57a6d3
TQID: 'https://experienceleague.adobe.com/MkpKnVckztNvRWKb2rSDUzt8fnJMWIGKG4sYUmuefig'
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
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: a4641e0761e653ccc6925b4511336386dfadad64
workflow-type: tm+mt
source-wordcount: '2841'
ht-degree: 9%
---
# Hinzufügen berechneter Felder zu einem Formular

{{preview-fast-release-general}}

<!-- Audited: 5/2025 -->

Sie können ein berechnetes benutzerdefiniertes Feld hinzufügen, das vorhandene Daten verwendet, um neue Daten zu generieren, wenn das benutzerdefinierte Formular an ein Objekt angehängt wird.

Ein berechnetes benutzerdefiniertes Feld kann Folgendes enthalten:

* Ein einfacher Verweis auf ein einzelnes integriertes Feld.

  >[!INFO]
  >
  >**Beispiel:** Um den durch Projekte und Aufgaben generierten Umsatz zu berechnen, können Sie ein berechnetes benutzerdefiniertes Feld erstellen, das das integrierte Feld Tatsächlicher Umsatz enthält. Wenn jemand das benutzerdefinierte Formular an ein Projekt oder eine Aufgabe anhängt, wird der Umsatz für das Projekt oder die Aufgabe im Feld angezeigt.

* Ein Ausdruck, der auf ein oder mehrere Felder verweist. Dabei kann es sich um benutzerdefinierte Felder, andere berechnete benutzerdefinierte Felder und integrierte Felder handeln.

  >[!INFO]
  >
  >**Beispiel:** Um den durch Projekte und Aufgaben generierten Gewinn zu berechnen, können Sie ein berechnetes benutzerdefiniertes Feld namens Gewinn erstellen, das einen mathematischen Ausdruck enthält, der Kosten vom Umsatz abzieht.
  >
  >Dazu können Sie den mathematischen Ausdruck SUB (subtrahieren) mit den integrierten Workfront-Feldern Istkosten und Istumsatz verwenden.
  >
  >In den folgenden Schritten können Sie sehen, wie Sie einen Ausdruck wie in diesem Beispiel erstellen.

>[!NOTE]
>
>Bei Änderungen an einem Direktfeld wird automatisch eine Aktualisierung des berechneten Feldwerts Trigger. (Direkte Felder sind Felder, die im Workfront-API-Explorer verfügbar sind, oder benutzerdefinierte Felder in einem benutzerdefinierten Formular, das an ein Objekt angehängt ist.) Änderungen an einer Referenz oder Formel erfordern eine manuelle Neuberechnung der Feldwerte.

<span class="preview">Um einen Ausdruck in mehreren benutzerdefinierten Formularen wiederzuverwenden, können Sie in Ihrer Berechnung auf eine Formelkonstante verweisen. Weitere Informationen finden Sie unter [Erstellen und Verwenden von Formelkonstanten](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/formula-constants.md).</span>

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

Weitere Informationen finden Sie unter [Zugriffsanforderungen in der Dokumentation zu Workfront](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).

+++

## Vorhandenes berechnetes benutzerdefiniertes Feld in einem benutzerdefinierten Formular wiederverwenden

Sie können dasselbe berechnete benutzerdefinierte Feld für benutzerdefinierte Formulare verwenden, die zu verschiedenen Objekten gehören. Sie können beispielsweise das berechnete Feld Gewinn verwenden, das Sie für das benutzerdefinierte Formular Projekt in einem benutzerdefinierten Formular für eine Aufgabe erstellt haben.

Bei Verwendung eines vorhandenen berechneten benutzerdefinierten Felds wird die Berechnung nicht auf das neue Formular übertragen. Fügen Sie die Berechnung erneut für dasselbe Feld im neuen benutzerdefinierten Formular hinzu.

Sie können für dasselbe Feld auch auf dem neuen Formular eine andere Berechnung verwenden. Die Beibehaltung des gleichen Namens für das berechnete benutzerdefinierte Feld stellt die Kohärenz und Konsistenz Ihrer Namenskonvention sicher.

>[!IMPORTANT]
>
>Änderungen an berechneten Ausdrücken können dazu führen, dass der Feldwert in Objekten veraltet ist. Führen Sie einen der folgenden Schritte aus, um sicherzustellen, dass Sie in diesen Feldern immer die aktuelle Berechnung anzeigen:
>
>* Nachdem Sie ein Objekt gespeichert haben, bei dem Sie Daten in einem angehängten benutzerdefinierten Formular bearbeitet haben, klicken Sie auf das **Mehr**-Symbol ![Mehr-Symbol](assets/more-icon.png) auf der Hauptseite des Objekts und dann auf **Benutzerdefinierte Ausdrücke neu berechnen**.
>* Select verwendet die Option **Benutzerdefinierte Ausdrücke neu berechnen**, wenn Objekte stapelweise bearbeitet werden.
>* Select aktualisiert die Option „Vorherige Berechnungen“ beim Bearbeiten eines berechneten benutzerdefinierten Felds in einem benutzerdefinierten Formular.

So verwenden Sie ein vorhandenes berechnetes benutzerdefiniertes Feld wieder:

{{step-1-to-setup}}

1. Klicken Sie im linken Bedienfeld auf **Benutzerdefinierte Forms** und dann auf **Forms**.

1. Klicken Sie auf **Neues benutzerdefiniertes Formular**.

1. Wählen Sie im Dialogfeld **Neues benutzerdefiniertes Formular**, an welche Objekttypen Sie das benutzerdefinierte Formular anhängen möchten, und klicken Sie dann auf **Weiter**.
1. Klicken Sie oben links im Bildschirm auf **Feldbibliothek**.

   ![Feldbibliothek](assets/field-library.png)

1. Verwenden Sie das Suchfeld oder erweitern Sie den Abschnitt **Berechnet**, um das gewünschte berechnete Feld zu finden, und ziehen Sie das Feld dann an die Stelle, an der es im benutzerdefinierten Formular angezeigt werden soll.

1. (Bedingt) Klicken Sie auf **Auf Konflikte prüfen**, um alle Objekte zu überprüfen, die von einer Änderung der Formel in diesem berechneten Feld betroffen sein könnten.

   Wenn zwei oder mehr Formulare, die dasselbe berechnete Feld enthalten, an ein Objekt angehängt werden, müssen die Formeln in allen Formularen identisch sein. Das Bearbeiten der Formel ist nicht zulässig, wenn die Änderung einen Konflikt verursachen könnte.

1. (Optional) Wiederholen Sie den vorherigen Schritt, um weitere Felder hinzuzufügen.

   >[!NOTE]
   >
   >Sie können bis zu 500 Felder in einem einzigen benutzerdefinierten Formular hinzufügen. Je nach Komplexität Ihres benutzerdefinierten Formulars kann es jedoch zu Leistungseinbußen kommen, wenn mehr als 100 Felder in einem Formular vorhanden sind.
   >
   >
   >Beispiele für komplexe Formulare sind Formulare mit kaskadierenden Parametern, berechnete benutzerdefinierte Datenfelder und Optionen mit mehreren Werten in einem bestimmten Feld.

1. Um Ihre Änderungen zu speichern, klicken Sie auf **Anwenden** und wechseln Sie zu einem anderen Abschnitt, um mit der Erstellung Ihres Formulars fortzufahren.

   oder

   Klicken Sie auf **Speichern und schließen**.

## Neues berechnetes Feld hinzufügen

>[!IMPORTANT]
>
>Bevor Sie ein neues berechnetes benutzerdefiniertes Feld erstellen, identifizieren Sie die vorhandenen Felder, die Sie einbeziehen möchten, damit Sie sicher sein können, dass die für die Berechnung erforderlichen Daten in Workfront vorhanden sind.

{{step-1-to-setup}}

1. Klicken Sie im linken Bedienfeld auf **Benutzerdefinierte Forms** und dann auf **Forms**.

1. Klicken Sie auf **Neues benutzerdefiniertes Formular**.

1. Wählen Sie im Dialogfeld **Neues benutzerdefiniertes Formular**, an welche Objekttypen Sie das benutzerdefinierte Formular anhängen möchten, und klicken Sie dann auf **Weiter**.

1. Suchen Sie auf der linken Seite des Bildschirms nach **Berechnet** und ziehen Sie es in einen Abschnitt auf der Arbeitsfläche.

   ![Feld in Abschnitt ziehen](assets/drag-field-to-section.png)

1. Konfigurieren Sie auf der rechten Seite des Bildschirms die Optionen, die für den Typ des benutzerdefinierten Feldes verfügbar sind, das Sie hinzufügen:

   <table style="table-layout:auto"> 
    <col> 
    </col> 
    <col> 
    </col> 
    <tbody> 
     <tr> 
      <td role="rowheader">Label</td> 
      <td>Geben Sie einen Titel für das Feld ein. Dies wird Benutzern angezeigt, wenn sie das benutzerdefinierte Formular verwenden. Das Feld <b>API-Name</b>, das automatisch ausgefüllt wird, wird von Workfront in Berichten referenziert.</td> 
     </tr> 
     <tr> 
      <td role="rowheader" id="instructions">Anleitung</td> 
      <td> Standardmäßig wird die Formel, die Sie für das Feld erstellen, hier gespeichert. Sie können Text hinzufügen, um zusätzliche Informationen über das Feld und die darin enthaltene Formel bereitzustellen. Dies kann auf zwei Arten nützlich sein: 
       <ul> 
      <li><p>Als Erinnerung daran, was die Formel ist und wie sie funktioniert. Dies ist besonders hilfreich, wenn Sie dieses berechnete benutzerdefinierte Feld in mehreren Formularen verwenden möchten.</p> </li> 
      <li> <p>Als QuickInfo können Benutzer sehen, wenn sie den Mauszeiger über das Feld bewegen. Hier können Sie Text hinzufügen, der in der QuickInfo angezeigt werden soll.</p> <p>Wenn Sie nicht möchten, dass die Formel in der QuickInfo angezeigt wird, was für sie verwirrend sein könnte, können Sie sie ausblenden.</li> 
       </ul> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Format</td> 
      <td> <p>Das Format, in dem die Ergebnisse des Felds gespeichert und angezeigt werden sollen.</p> <p>Wenn das Feld für mathematische Berechnungen verwendet wird, verwenden Sie immer das Format <strong>Zahl</strong> oder <strong>Währung</strong>. Wenn Sie <strong>Zahl</strong> oder <strong>Währung</strong> auswählen, kürzt das System automatisch Zahlen, die mit 0 beginnen.</p> 
      <p><b>WICHTIG</b>: Bevor Sie ein Format auswählen, überlegen Sie, welches Format für das neue Feld korrekt ist. Das Formatfeld kann nach dem Speichern des benutzerdefinierten Formulars nicht mehr bearbeitet werden. Die Auswahl des falschen Formats kann sich auf zukünftige Berechnungen und Aggregatwerte in Berichts- und Listengruppierungen auswirken.</p>
      <p><strong>HINWEIS</strong>: Berechnete Felder mit dem Format <strong>Währung</strong> sollten keine Anführungszeichen enthalten. (Verwenden Sie beispielsweise 800.00 und nicht „800.00.„) Die Verwendung von Anführungszeichen kann aufgrund von Nuancen bei der Sprachformatierung für Währungstypen unerwartete Folgen haben.</p></td>
     </tr>
     <tr>
      <td>Als Favoriten kennzeichnen</td>
      <td><span class="preview">Select : Mit dieser Option wird das Feld beim Erstellen von Filtern, Ansichten und Gruppierungen in Listen und Berichten sowie oben in der Feldbibliothek im Formular-Designer als empfohlenes Feld angezeigt.</span></td>
     </tr>
     <tr>
      <td>Aktiv</td>
      <td><p>Diese Option ist standardmäßig aktiviert.<p><p>Wenn Sie ein Feld als inaktiv festlegen, wird es aus Berichten, Filtern und Ansichten ausgeschlossen und ist nicht mehr in der Feldbibliothek für benutzerdefinierte Formulare verfügbar.</p></td>
     </tr>
     <tr>
      <td>Automatische Berechtigung</td>
      <td><p>Aktivieren Sie diese Option, damit die Finanzberechtigungen automatisch aus den Feldern stammen, die in der Formel verwendet werden. Die Berechtigungsdefinitionen werden im Feld Finanzberechtigungstyp unten angezeigt.</p><p>Zugriff ist für alle Felder in der Formel erforderlich. Wenn beispielsweise ein berechnetes Feld zwei Felder verwendet - eines mit Rechnungsberechtigungen und eines mit Kostenberechtigungen - muss der Benutzer über die Berechtigung zum Anzeigen beider Felder verfügen, um den berechneten Wert sehen zu können.</p></td>
     </tr>
     <tr>
      <td>Berechtigungstyp „Finanzen“</td>
      <td><p>Wenn das Feld Automatische Berechtigung deaktiviert ist, können Sie den Finanzberechtigungstyp auswählen, den die Benutzer haben müssen, bevor sie dieses benutzerdefinierte Feld anzeigen oder bearbeiten können. Für berechnete Felder ist ein beliebiges Format zulässig. Die in der Formel verwendeten Felder bestimmen, ob dieses Feld aktiv ist. Wenn das Berechtigungsfeld leer ist, unterstützen die Felder in der Formel nicht die Finanzberechtigungen.</p>
      <ul>
      <li><p><strong>Keine Berechtigungen erforderlich:</strong> Alle Benutzer können dieses Feld sehen</p></li>
      <li><p><strong>Allgemein:</strong> Benutzer müssen über Berechtigungen zum Bearbeiten oder Anzeigen der allgemeinen Finanzen verfügen</p></li>
      <li><p><strong>Rechnung:</strong> Benutzer müssen über Berechtigungen zum Bearbeiten oder Anzeigen von Abrechnungssätzen verfügen</p></li>
      <li><p><strong>Kosten:</strong> Benutzer müssen über Berechtigungen zum Bearbeiten oder Anzeigen von Kostensätzen verfügen</p></li>
      </ul>
      <p>Weitere Informationen finden Sie unter <a href="/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/restrict-access-to-financial-data.md">Einschränken des Zugriffs auf Finanzdaten in benutzerdefinierten Feldern</a>.</p>
      </td>
     </tr>
    </tbody> 
   </table>

1. Beginnen Sie im Feld **Berechnung** mit der Erstellung Ihrer Berechnung:
   1. Klicken Sie auf **Maximieren**, um den Berechnungs-Editor zu öffnen und die Berechnung zu erstellen.
      Eine Berechnung beginnt normalerweise mit einem Ausdruck, gefolgt von Klammern mit den Feldern, auf die Sie verweisen möchten, wenn das benutzerdefinierte Formular an ein Objekt angehängt wird.

      Jedes Feld muss von geschweiften Klammern umgeben sein. Wenn Sie mit der Eingabe eines Feldnamens beginnen, macht das System Vorschläge, und Sie können einen auswählen, um ihn in Ihre Berechnung einzufügen.

      +++ **Erweitern, um die in berechneten benutzerdefinierten Feldern erforderliche Syntax anzuzeigen**

      Jedes Feld muss die unten beschriebene Syntax verwenden, wobei die einzelnen Feldnamen in geschweiften Klammern stehen müssen. Wenn Sie mit der Eingabe eines Feldnamens beginnen, macht das System Vorschläge, und Sie können einen auswählen, um ihn in Ihre Berechnung einzufügen. Wenn Sie Daten in eine Berechnung falsch eingeben, werden Sie durch eine Warnmeldung informiert. Das Formular kann erst gespeichert werden, wenn die Berechnung so bearbeitet wurde, dass sie gültige Felder und einen gültigen berechneten Ausdruck enthält.

      >[!NOTE]
      >
      >Derzeit macht das System Vorschläge nur, wenn Sie mit der Eingabe des Namens eines Felds beginnen, auf das Sie verweisen möchten, und zwar für ein Objekt, an das das benutzerdefinierte Formular angehängt wird. Felder aus dem übergeordneten Objekt werden nicht empfohlen.

      **Umschließende Feldnamen mit geschweiften Klammern**

      * Wenn die Berechnung auf ein integriertes Feld verweisen soll, muss der Name des Felds von geschweiften Klammern umgeben sein.

        Beispiel: `{actualRevenue}`

        Bei Feldnamen wird zwischen Groß- und Kleinschreibung unterschieden und sie müssen in der Berechnung genau so angezeigt werden, wie sie im Workfront-System angezeigt werden.

        Navigieren Sie zum [Workfront-API-Explorer](https://developer.adobe.com/workfront/api-explorer/), um die Feldnamen zu identifizieren, die bei Berechnungen verwendet werden können.

      * Wenn die Berechnung auf ein benutzerdefiniertes Feld verweisen soll, muss der Name des Felds von geschweiften Klammern umgeben sein und innerhalb der Klammern `DE:` vorangestellt werden.

        Beispiel: `{DE:Profit}`

        Das System listet alle benutzerdefinierten Felder auf, aus denen Sie bei der Eingabe von `DE:` auswählen können.

        * Wenn die Berechnung auf ein Feld verweisen soll, das Daten aus dem *übergeordneten* Objekt abruft, wenn das benutzerdefinierte Formular mit einem Objekt verbunden ist, müssen Sie dem Feldnamen den Objekttyp des übergeordneten Objekts voranstellen, auch in geschweiften Klammern.

        Wenn beispielsweise das benutzerdefinierte Formular für die Verwendung mit Aufgaben konfiguriert ist und Sie möchten, dass das Feld den tatsächlichen Umsatz des übergeordneten Objekts berechnet, wenn das Formular mit einer Aufgabe verknüpft ist, müssen Sie `Project` als Objekttyp des Felds angeben:

        `{project}.{actualRevenue}`

        Oder, wenn es ein benutzerdefiniertes Feld ist:

        `{project}.{DE:profit}`

        **Elemente mit Punkten trennen**

        Wenn Sie in einem berechneten benutzerdefinierten Feld auf ein verwandtes Objekt verweisen, müssen Sie Objektnamen und Attribute durch Punkte trennen.

        Um beispielsweise in einem benutzerdefinierten Formular vom Typ Aufgabe den Namen des Portfolio-Verantwortlichen in einem berechneten benutzerdefinierten Feld anzuzeigen, geben Sie Folgendes ein:

        `{project}.{porfolio}.{owner}`

        Dadurch würde Folgendes bestimmt: Über das Objekt des benutzerdefinierten Formulars (eine Aufgabe) können Sie auf das nächste Objekt zugreifen, das mit der Aufgabe verknüpft ist (ein Projekt). Dort können Sie auf das nächste mit dem Projekt verknüpfte Objekt (ein Portfolio) zugreifen und dann auf die Felder verweisen, die für das Portfolioobjekt (den Eigentümer) definiert sind

        **Namenssyntax für den Verweis auf ein benutzerdefiniertes Feld**

        Wenn Sie in einem berechneten benutzerdefinierten Feld auf ein anderes benutzerdefiniertes Feld verweisen, müssen Sie den Feldnamen so eingeben, wie er in der Benutzeroberfläche von Workfront angezeigt wird.

        Um beispielsweise auf die ausgewählte Option in einem benutzerdefinierten Feld mit der Bezeichnung „Executive Sponsor“ zu verweisen, geben Sie Folgendes ein:

        `{DE:Executive sponsor}`

        >[!NOTE]
        >
        >Die Syntax für ein internes Suchfeld unterscheidet sich etwas von der für andere Feldtypen, da Sie am Ende `:name` hinzufügen müssen.
        >
        >Um beispielsweise auf die ausgewählte Option in einem benutzerdefinierten internen Suchfeld mit dem Namen „Executive Sponsor“ zu verweisen, geben Sie Folgendes ein:
        >
        >`{DE:Executive sponsor}.{name}`
        >
        >In demselben Beispiel geben Sie mit einem Feld mit automatischer Textvervollständigung Folgendes ein:
        >
        >`{DE:Executive sponsor:name}`


        **Berechnete benutzerdefinierte Felder in benutzerdefinierten Formularen mit mehreren Objekten**

        In einem benutzerdefinierten Formular mit mehreren Objekten müssen die ausgewählten Objekttypen mit mindestens einem Feld kompatibel sein, auf das in den berechneten benutzerdefinierten Feldern des Formulars verwiesen wird. Felder, die nicht mit dem Objekt kompatibel sind, werden im Formular nicht angezeigt.

        Um sicherzustellen, dass das berechnete Feld ein korrektes Ergebnis für alle Objekttypen anzeigt, müssen Sie `$$OBJCODE` verwenden, um eine Berechnung für jeden Objekttyp zu definieren.

        >[!INFO]
        >
        >**Beispiel:**
        >
        >In einem benutzerdefinierten Formular, das für die Arbeit mit Projekten, Aufgaben und Problemen konfiguriert wurde, können Sie die folgende Formel verwenden, um den Objekttyp anzuzeigen:
        >
        >`IF($$OBJCODE="PROJ","This is a project",IF($$OBJCODE="TASK","This is a task","This is an issue"))`
        >
        >Bei einem Projekt wird im Feld „Dies ist ein Projekt“ angezeigt, bei einer Aufgabe „Dies ist eine Aufgabe“ und bei einem Problem „Dies ist ein Problem“.


        >[!INFO]
        >
        >**Beispiel:** Obwohl es in Projekten kein Feld Zugewiesen an: Name gibt, gibt es ein integriertes Besitzerfeld (das automatisch mit dem Namen der Person ausgefüllt wird, die das Projekt erstellt hat, es sei denn, diese Person ändert dies manuell).
        >
        >In Ihrem benutzerdefinierten Feld „Verantwortlicher“ können Sie daher `$$OBJCODE` verwenden, wie unten dargestellt, um auf das Feld „Verantwortlicher“ zu verweisen, wenn das benutzerdefinierte Formular an ein Projekt angehängt wird, und auf das Feld „Zugewiesen an: Name“, wenn das Formular an eine Aufgabe angehängt wird:
        >
        >`IF($$OBJCODE="PROJ",{owner}.{name},{assignedTo}.{name})`

        Weitere Informationen zu Variablen wie `$$OBJCODE,` finden Sie unter [Übersicht über Platzhalterfiltervariablen](/help/quicksilver/reports-and-dashboards/reports/reporting-elements/understand-wildcard-filter-variables.md).

        **Automatische Aktualisierungen berechneter benutzerdefinierter Felder**

        Berechnete benutzerdefinierte Felder eines Objekts werden automatisch neu berechnet, wenn Folgendes passiert:

        * Etwas im Objekt ändert sich, z. B. eine tägliche Zeitleistenberechnung.
        * Jemand bearbeitet ein anderes Feld, auf das ein berechnetes benutzerdefiniertes Feld im -Objekt verweist.
        * Der berechnete Ausdruck ist leer und das Feld enthält einen Wert. Dadurch wird der Wert auf null festgelegt.

          >[!NOTE]
          >
          ><div>In einem benutzerdefinierten Formular, das an ein Objekt angehängt ist, werden Datums- und Zeitangaben in berechneten benutzerdefinierten Feldern durch die koordinierte Weltzeit (UTC) berechnet und gespeichert, nicht durch die Zeitzonenkonfigurationen, die für die Instanz Ihres Unternehmens und Ihr Benutzerprofil festgelegt sind. Berechnungen in einem benutzerdefinierten Formular, die auf der Grundlage der individuellen Zeitzonen der einzelnen Benutzenden erstellt werden.</div>

        +++

   1. Klicken Sie in das große Textfeld und dann auf **Ausdrücke** und **Felder**, die verfügbar sind, um sie zu Ihrer Berechnung hinzuzufügen.

      Erweitern Sie einen Objektnamen unter **Felder**, um alle für dieses Objekt verfügbaren Felder anzuzeigen. Die Liste ist auf 200 Elemente beschränkt. Wenn Sie den Feldnamen kennen, können Sie danach suchen.

      Sie können auch beginnen, einen Ausdruck oder ein Feld in das große Textfeld einzugeben, und ihn dann bei der Anzeige auswählen. Jedes Element wird mit einem „F“ für Feld oder einem „E“ für Ausdruck angezeigt.

      <span class="preview">Um einen wiederverwendbaren Ausdruck einzufügen, wählen Sie eine Formelkonstante im Abschnitt **Formelkonstanten** aus. Weitere Informationen finden Sie unter [Erstellen und Verwenden von Formelkonstanten](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/formula-constants.md).</span>

      Wenn Sie eine öffnende Klammer eingeben, wird die schließende Klammer automatisch hinzugefügt.

      +++ **Erweitern, um hilfreiche Tipps anzuzeigen**

      >[!TIP]
      >
      >Sie können einen der folgenden Schritte ausführen, um Hilfe bei Ihrer Berechnung zu erhalten:
      > 
      >* Bewegen Sie den Mauszeiger über einen Ausdruck in Ihrer Berechnung, um eine Beschreibung und ein Beispiel anzuzeigen, die zeigen, wie er verwendet werden kann. <!--and a **Learn More** link to more information in the article [Overview of calculated data expressions](/help/quicksilver/reports-and-dashboards/reports/calc-cstm-data-reports/calculated-data-expressions.md).-->
      >  ![Hilfetext für Ausdruck](assets/hover-expression-help-text.png)
      >* Verwenden Sie die Farbcodierung, um die hinzugefügten Komponenten zu identifizieren. Ausdrücke werden in blauen und Felder in grün angezeigt.
      >  ![Farben für Feldausdrücke](assets/colors-fields-expressions.png)
      >* Suchen Sie nach Berechnungsfehlern, die beim Vorgang rot unterstrichen werden. Sie können den Mauszeiger über einen markierten Fehler bewegen, um eine kurze Beschreibung der Ursache anzuzeigen.
      >  ![Fehlerhilfe](assets/error-help.png)
      >* Zeigen Sie im Bereich unterhalb Ihrer Berechnung die Ergebnisse eines vorhandenen Workfront-Objekts an.
      >  ![Berechnung in der Vorschau anzeigen](assets/preview-calc.png)
      >* Referenzausdrücke in einer langen Berechnung unter Verwendung der Zeilennummern, die links angezeigt werden.

      +++

   1. Klicken Sie auf **Minimieren**, wenn Sie die Erstellung der Berechnung für das berechnete benutzerdefinierte Feld abgeschlossen haben.

   1. (Optional) Verwenden Sie eine der folgenden Optionen, um Ihr berechnetes benutzerdefiniertes Feld weiter zu konfigurieren:

      <table style="table-layout:auto">
   <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader">Logik hinzufügen</td> 
      <td>Sie können eine Anzeigelogik hinzufügen, um zu bestimmen, ob das berechnete Feld angezeigt wird, basierend auf mindestens einer Auswahl, die ein Benutzer beim Ausfüllen des Formulars in einem vorangehenden Feld mit Mehrfachauswahl (Dropdown, Kontrollkästchen oder Optionsfelder) trifft. Weitere Informationen finden Sie unter <a href="/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/display-skip-logic-form-designer.md">Logikregeln zu benutzerdefinierten Formularen und Feldern hinzufügen</a>. <p>Dies ist nur verfügbar, wenn dem berechneten benutzerdefinierten Feld im Formular mindestens ein Kontrollkästchen, ein Optionsfeld oder ein Dropdown-Feld vorangeht. </p> <p>Logik überspringen und andere Logiktypen sind für berechnete benutzerdefinierte Felder nicht verfügbar.</p> <p><b>Hinweis:</b> Benutzerdefinierte Felder, die durch die Anzeigelogik ausgeblendet werden, behalten ihre Werte bei und sind weiterhin in Ausdrücken wie CONCAT enthalten.</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Vorherige Berechnungen aktualisieren</td> 
      <td>Wenn Sie ein bestehendes berechnetes benutzerdefiniertes Feld bearbeiten, können Sie diese Option auswählen, um beim Speichern des benutzerdefinierten Formulars eine Aktualisierung in der Berechnung Trigger. Dies geschieht nur einmal beim Speichern des benutzerdefinierten Formulars. Danach kehrt die Option in den deaktivierten Zustand zurück.</td> 
     </tr> 
     <tr> 
      <td role="rowheader">Formel in Anleitungen anzeigen</td> 
      <td>Lassen Sie diese Option aktiviert, wenn die Benutzer, die das benutzerdefinierte Formular ausfüllen, die Formel des Felds sehen sollen, wenn sie den Mauszeiger über das Feld bewegen. Weitere Informationen finden Sie in den Informationen zu <a href="#instructions" class="MCXref xref">Anweisungen</a> weiter oben in dieser Tabelle.</td> 
     </tr> 
    </tbody> 
   </table>

1. Um Ihre Änderungen zu speichern, klicken Sie auf **Anwenden** und wechseln Sie zu einem anderen Abschnitt, um mit der Erstellung Ihres Formulars fortzufahren.

   oder

   Klicken Sie auf **Speichern und schließen**.
