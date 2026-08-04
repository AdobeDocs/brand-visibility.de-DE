---
title: Google Analytics-Integration
description: Erfahren Sie, wie Sie Google Analytics 4 mit Adobe Brand Visibility verbinden, um KI-gesteuerte Erkennung, Site-Interaktion und Geschäftsergebnisse im Referral Traffic-Dashboard zu messen.
feature: Referral Traffic
autotag-review: '2026-07-15T17:51:53.586Z'
TQID: 'https://experienceleague.adobe.com/SvWn3W6hpVsWNzfWdJFvPs94lwlKX4ufjjcXKM-6xIc'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
feature_v2:
  - id: d1956731-2adb-4bb7-8301-2b239254ac72
subfeature_v2:
  - id: f5a6cbd1-8a9a-4c79-a6db-ba46537f516e
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
source-git-commit: 55d7496358dc4a51cd65480ba22b893fdfd99635
workflow-type: tm+mt
source-wordcount: 1205
ht-degree: 13%

---


# Google Analytics-Integration

Die Google Analytics 4 (GA4)-Integration verbindet Adobe Brand Visibility mit den GA4-Daten Ihres Unternehmens, sodass Sie messen können, wie sich die KI-gesteuerte Erkennung auf Plattformen wie ChatGPT, Gemini, Copilot, Claude und Perplexity in echte Website-Interaktion und Geschäftsergebnisse niederschlägt. Nachdem Sie eine GA4-Eigenschaft verbunden haben, ruft Adobe Brand Visibility die Referral Traffic-, Interaktions- und Konversionsmetriken ab, die GA4 diesen Quellen zuordnet, und zeigt sie im Dashboard **Referral Traffic** auf der Registerkarte **Geschäftsauswirkungen** an.

>[!IMPORTANT]
>
>Die GA4-Integration ist im kostenpflichtigen Adobe Brand Visibility-Angebot enthalten. Kunden, die die kostenlose Testversion verwenden, können GA4 erst dann verbinden, wenn sie ein kostenpflichtiges Upgrade erhalten haben.

## Vorbereitung {#before-you-begin}

Um die Verbindung abzuschließen, benötigen Sie Folgendes:

* Ein Google-Konto mit mindestens **Viewer**-Zugriff auf die GA4-Eigenschaft, die Sie verbinden möchten. Der Zugriff auf Eigenschaftsebene wird in Google Analytics unter **Admin > Zugriffsverwaltung für Eigenschaften** verwaltet.
* Berechtigung zur Konfigurationsverwaltung in Adobe Brand Visibility (andernfalls wird die Schaltfläche Verbinden angezeigt, aber deaktiviert).
* Ein Browser, der Popups von der Adobe Brand Visibility-Herkunft aus zulässt - der Google-Anmeldeschritt wird auf einer neuen Registerkarte geöffnet.

Sie **kein Google** Cloud-Projekt erstellen, ein Service-Konto generieren, einen JSON-Schlüssel hochladen oder eine Eigenschafts-ID eingeben. Adobe Brand Visibility vermittelt die Verbindung über den standardmäßigen OAuth-Einverständnisbildschirm von Google.

## Verbinden von GA4 mit dem Referral Traffic-Dashboard {#connect}

Der Verbindungsfluss beginnt im Dashboard [Referral Traffic](/help/dashboards/referral-traffic.md) wie folgt:

1. Öffnen Sie **Referral Traffic** in Adobe Brand Visibility.

1. Öffnen Sie die Registerkarte **Geschäftsauswirkungen**.

   ![Referral Traffic, Registerkarte „Geschäftsauswirkungen“ mit dem Banner „Verbinden, um die Geschäftsauswirkungen zu sehen“](/help/dashboards/assets/referral-traffic-business-impact-connect.png)

1. Wählen Sie **Mit Analytics verbinden** aus, wodurch Sie automatisch zu &quot;**&quot; > „Analytics“**. Wählen Sie in der Auswahl des Analytics-Anbieters die Option **Google Analytics 4 verbinden** aus.

   ![Auswahl der Analytics-Anbieter in Brands Management mit Adobe Analytics, Google Analytics 4 und Customer Journey Analytics](/help/dashboards/assets/brands-management-analytics-provider-picker.png)

1. Wählen Sie **Konto verbinden** aus. Eine neue Browser-Registerkarte wird geöffnet, auf der der Google-Anmeldebildschirm angezeigt wird.

1. Melden Sie sich mit dem Google-Konto an, das Zugriff auf die GA4-Eigenschaft hat, mit der Sie eine Verbindung herstellen möchten. Genehmigen Sie die `See and download your Google Analytics data` Berechtigung (`analytics.readonly` Bereich), wenn Google Sie dazu auffordert.

1. Google sendet Sie zurück zu Adobe Brand Visibility, wo die GA4-Eigenschaften aufgeführt sind, auf die Ihr Konto zugreifen kann. Wählen Sie die Eigenschaft aus, die verbunden und gesendet werden soll.

1. Kehren Sie zur Registerkarte Adobe Brand Visibility zurück. Die Registerkarte Analytics erkennt die abgeschlossene Verbindung automatisch und die GA4-Karte zeigt den Status **Verbunden** an.

### Nach Herstellen der Verbindung {#after-connect}

Nachdem GA4 mit Adobe Brand Visibility verbunden ist, geschieht Folgendes:

* Adobe Brand Visibility füllt die **letzten vier vollen Kalenderwochen** und die **aktuelle Kalenderwoche bis heute** auf.
* Nach der Aufstockung werden die Daten **täglich** über einen Abruf des **ganzen Vortags** aktualisiert.

>[!NOTE]
>
>Die Aufstockung kann einige Stunden dauern. Das Dashboard „Geschäftsauswirkungen“ wird immer stärker angezeigt, wenn Daten landen. Sie müssen nichts unternehmen, während die Aufstockung ausgeführt wird.

Wenn Sie die Verbindung wiederherstellen (z. B. um entweder das Google-Konto oder die GA4-Eigenschaft zu wechseln), wird nur die aktuelle Kalenderwoche erneut aufgestockt. Bereits geladene vorherige Wochen bleiben erhalten.

## Funktionsweise {#how-it-works}

### Verbindungsmodell

Die Integration verwendet den standardmäßigen, von Benutzenden delegierten OAuth 2.0-Fluss von Google. Adobe Brand Visibility speichert ein Aktualisierungstoken, das sich auf Ihre ausgewählte GA4-Eigenschaft bezieht, und dieses Token ermöglicht Adobe Brand Visibility, die GA4-Daten-API in Ihrem Namen aufzurufen (mit schreibgeschütztem Zugriff), bis Sie es von Ihrem Google-Konto widerrufen.

### Identifizierung von LLM-Traffic

Adobe Brand Visibility fragt GA4 nur für die Sitzungen an, die GA4 selbst einer LLM-Plattform zuordnet. Heute sind dies Sitzungen, deren `sessionSourceMedium` einem von `chatgpt`, `gemini.google.com`, `copilot.microsoft.com`, `claude` oder `perplexity` entspricht. Die Liste der unterstützten LLM-Quellen wird von Adobe verwaltet und kann im Laufe der Zeit erweitert werden.

### Aufgenommene Daten {#data-ingested}

Jeder tägliche Pull ruft einen aggregierten Bericht ab, der Folgendes enthält:

**Dimensionen**

| GA4-Dimension | Was es repräsentiert |
| --- | --- |
| `date` | Der Tag, an dem die Sitzung stattfand. |
| `landingPage` | Die erste Seite, die der Besucher auf Ihrer Site gesehen hat. |
| `countryId` | Das Land des Besuchers, wie durch die IP-Geolokalisierung von GA4 bestimmt. |
| `deviceCategory` | Mobil / Desktop / Tablet. |
| `sessionSourceMedium` | Die von GA4 zugewiesene LLM-Quelle/Medium. |

**Metriken**

| GA4-Metrik | Was es repräsentiert |
| --- | --- |
| `sessions` | Anzahl der Sitzungen im Bucket. |
| `screenPageViews` | Seitenansichten im Bucket. |
| `bounceRate` | Teil der Sitzungen, die zurückkamen. |
| `totalPurchasers` | Unterschiedliche Käufer (wenn E-Commerce in GA4 konfiguriert ist). |
| `transactions` | Transaktionsanzahl (wenn E-Commerce konfiguriert ist). |
| `purchaseRevenue` | Kaufumsatz (USD). |
| `totalRevenue` | Gesamteinnahmen (USD). |

### Verwendung dieser Daten durch Adobe Brand Visibility

Adobe Brand Visibility verwendet diese Daten, um die Leistung auf Seitenebene, die Aufschlüsselungen der Quelle, die Länder- und Geräteaufteilungen sowie die Zeittrends des Business Impact Dashboards auszufüllen. Es werden keine Daten zum Trainieren von Modellen oder zum Freigeben außerhalb Ihres Mandanten verwendet.

### Was nicht aufgenommen wird

Keine Benutzerkennungen (Google-Client-ID, IP-Adresse, Geräte-ID), keine Zeilen auf Sitzungsebene, keine Zeilen auf Ereignisebene, keine benutzerdefinierten Dimensionen oder Metriken, die über die oben aufgeführten hinausgehen, und keine GA4-Zielgruppen- oder Segmentdefinitionen.

## Häufig gestellte Fragen {#faq}

F.: Ist die GA4-Integration während der Testphase verfügbar?

Nein. Die Integration ist nur für Kunden von Paid Adobe Brand Visibility verfügbar.

F.: Muss ich ein Google Cloud-Projekt oder -Service-Konto erstellen?

Nein. Bei der Verbindung handelt es sich um eine standardmäßige Google-Anmeldung. Adobe Brand Visibility verwaltet den Google OAuth-Client von Adobe aus. Sie benötigen lediglich ein Google-Konto mit Viewer-Zugriff auf die GA4-Eigenschaft.

F: Welche Daten werden erfasst oder gespeichert?

Adobe Brand Visibility arbeitet mit aggregierten Metriken aus der von Ihrem Unternehmen autorisierten GA4-Daten-API und nicht mit Rohdaten auf Ereignisebene.

F: Wie werden Daten aufgenommen?

Ihr Unternehmen autorisiert Adobe Brand Visibility, die GA4-Daten-API für die ausgewählte Eigenschaft abzufragen. An LLM-Quellen angepasste Referral Traffic werden über diese API genutzt.

F: Wie oft werden die Daten aktualisiert?

Daten werden **täglich** aktualisiert (ganzer Vortag nach Abschluss der Aufstockung).

F.: Werden in Adobe Brand Visibility Rohdaten auf Ereignisebene gespeichert?

Nein. Nur **aggregierte** Metriken werden zum Verständnis von Traffic-Mustern und -Trends verwendet.

F: Werden vollständige URLs, Abfragezeichenfolgen oder Seiteninhalte gespeichert?

Landingpage-Pfade werden als Teil des Standardberichts aufgenommen. Abfragezeichenfolgen und Seiteninhalte werden für diese Integration nicht aufgenommen.

F.: Werden Benutzerkennungen (Google Client-ID, IP-Adresse, Geräte-ID) gespeichert?

Nein.

F: Wie lange werden Daten aufbewahrt?

Derzeit werden Daten auf unbestimmte Zeit gespeichert.

F: Werden Daten während der Übertragung und im Ruhezustand verschlüsselt?

Derzeit werden Daten während der Übertragung verschlüsselt, nicht im Ruhezustand. Dies kann sich im Rahmen zukünftiger Updates ändern.

F: Werden historische Daten aufgestockt?

Ja. Nach einer erfolgreichen Einrichtung werden die letzten vier vollen Kalenderwochen und die aktuelle Kalenderwoche aufgestockt. Weitere Informationen finden Sie unter [Nach Herstellen der Verbindung](#after-connect).

F.: Kann ich die Verbindung trennen oder den Zugriff widerrufen?

Ja — jederzeit. Sie können entweder die Verbindung zu einem anderen Konto oder einer anderen Eigenschaft von der GA4-Karte in Adobe Brand Visibility wiederherstellen oder Adobe Brand Visibilitys Zugriff vollständig von Ihrem Google-Konto unter [https://myaccount.google.com/permissions](https://myaccount.google.com/permissions) widerrufen. Durch Widerrufen des Zugriffs werden neue Daten-Pull-Vorgänge gestoppt. Zuvor aufgenommene aggregierte Daten verbleiben in Adobe Brand Visibility.

F: Meine GA4-Eigenschaft ist verbunden, aber die Geschäftsauswirkungen sind leer - warum?

Adobe Brand Visibility ruft nur Sitzungen ab, die GA4 selbst einer unterstützten LLM-Quelle/einem unterstützten Medium zuordnet (heute: ChatGPT, Gemini, Copilot, Claude, Perplexity). Wenn Ihre GA4-Eigenschaft noch keine Verweissitzungen aus einer dieser Quellen im angezeigten Zeitfenster aufgezeichnet hat, ist das Dashboard leer, auch wenn die Verbindung in Ordnung ist.
