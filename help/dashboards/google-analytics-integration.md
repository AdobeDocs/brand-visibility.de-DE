---
title: Google Analytics-Integration
description: Erfahren Sie, wie Sie Google Analytics 4 mit Adobe Brand Visibility verbinden, um KI-gestützte Auffindbarkeit, Site-Interaktion und Geschäftsergebnisse im Dashboard „Referral Traffic“ zu messen.
feature: Referral Traffic
autotag-review: '2026-07-15T17:51:53.586Z'
TQID: 'https://experienceleague.adobe.com/SvWn3W6hpVsWNzfWdJFvPs94lwlKX4ufjjcXKM-6xIc'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Brand Visibility
feature_v2:
  - id: d1956731-2adb-4bb7-8301-2b239254ac72
    internal-label: Administration
subfeature_v2:
  - id: f5a6cbd1-8a9a-4c79-a6db-ba46537f516e
    internal-label: Integrations
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 606e5a712a4f501d5ff2491574b595b70fc0e177
workflow-type: tm+mt
source-wordcount: '1205'
ht-degree: 100%
---

# Google Analytics-Integration

Die Integration von Google Analytics 4 (GA4) verbindet Adobe Brand Visibility mit den GA4-Daten Ihrer Organisation, sodass Sie messen können, wie die KI-gestützte Auffindbarkeit auf Plattformen wie ChatGPT, Gemini, Copilot, Claude und Perplexity in tatsächliche Website-Interaktion und Geschäftsergebnisse umgesetzt wird. Nachdem Sie eine GA4-Eigenschaft verbunden haben, ruft Adobe Brand Visibility die Metriken zu Referral Traffic, Interaktion und Konversionen ab, die GA4 diesen Quellen zuordnet, und stellt diese im Dashboard **Referral Traffic** auf der Registerkarte **Geschäftliche Auswirkungen** bereit.

>[!IMPORTANT]
>
>Die GA4-Integration ist im kostenpflichtigen Adobe Brand Visibility-Angebot enthalten. Kundinnen und Kunden, die die kostenlose Testversion nutzen, können erst dann eine Verbindung zu GA4 herstellen, wenn sie ein Upgrade auf ein kostenpflichtiges Angebot durchführen.

## Vorbereitung {#before-you-begin}

Um die Verbindung herzustellen, benötigen Sie Folgendes:

* Ein Google-Konto mit mindestens der Zugriffsberechtigung **Betrachter** für die GA4-Eigenschaft, mit der Sie eine Verbindung herstellen möchten. Zugriffsberechtigungen auf Eigenschaftsebene werden in Google Analytics unter **Admin > Zugriffsverwaltung für Eigenschaften** verwaltet.
* Berechtigung zur Verwaltung der Konfiguration in Adobe Brand Visibility (andernfalls ist die Schaltfläche „Verbinden“ zwar sichtbar, aber deaktiviert).
* Ein Browser, der Popups aus Adobe Brand Visibility zulässt – der Google-Anmeldeschritt wird in einer neuen Registerkarte geöffnet.

Sie müssen **kein** Google Cloud-Projekt erstellen, kein Dienstkonto generieren, keinen JSON-Schlüssel hochladen und keine Eigenschafts-ID eingeben. Adobe Brand Visibility stellt die Verbindung über den Standard-OAuth-Einverständnisbildschirm von Google her.

## Verbinden von GA4 mit dem Dashboard „Referral Traffic“ {#connect}

Der Verbindungsfluss beginnt im Dashboard [Referral Traffic](/help/dashboards/referral-traffic.md) wie folgt:

1. Öffnen Sie das Dashboard **Referral Traffic** in Adobe Brand Visibility.

1. Öffnen Sie die Registerkarte **Geschäftliche Auswirkungen**.

   ![Referral Traffic, Registerkarte „Geschäftliche Auswirkungen“ mit dem Banner „Verbinden, um geschäftliche Auswirkungen anzuzeigen“](/help/dashboards/assets/referral-traffic-business-impact-connect.png)

1. Wählen Sie **Mit Analytics verbinden** aus, wodurch Sie automatisch zu **Markenverwaltung > Analytics** weitergeleitet werden. Wählen Sie in der Auswahl des Analytics-Anbieters die Option **Google Analytics 4 verbinden** aus.

   ![Auswahl der Analytics Anbieter in der Markenverwaltung mit Adobe Analytics, Google Analytics 4 und Customer Journey Analytics](/help/dashboards/assets/brands-management-analytics-provider-picker.png)

1. Wählen Sie **Konto verbinden** aus. Eine neue Browser-Registerkarte mit dem Google-Anmeldebildschirm wird geöffnet.

1. Melden Sie sich mit dem Google-Konto an, das Zugriff auf die GA4-Eigenschaft hat, mit der Sie eine Verbindung herstellen möchten. Genehmigen Sie die `See and download your Google Analytics data`Berechtigung (`analytics.readonly` Umfang), wenn Google Sie dazu auffordert.

1. Google leitet Sie zurück zu Adobe Brand Visibility, wo die GA4-Eigenschaften aufgeführt sind, auf die Ihr Konto Zugriff hat. Wählen Sie die Eigenschaft zum Verbinden aus und senden Sie diese.

1. Kehren Sie zur Registerkarte „Adobe Brand Visibility“ zurück. Die Registerkarte „Analytics“ erkennt die hergestellte Verbindung automatisch und die GA4-Karte zeigt den Status **Verbunden** an.

### Nach Herstellen der Verbindung {#after-connect}

Nachdem GA4 mit Adobe Brand Visibility verbunden wurde, geschieht Folgendes:

* Adobe Brand Visibility stockt die **letzten vier vollen Kalenderwochen** und die **aktuelle Kalenderwoche bis heute** auf.
* Nach der Aufstockung werden die Daten **täglich** über einen Abruf des **ganzen Vortags** aktualisiert.

>[!NOTE]
>
>Die Aufstockung kann einige Stunden dauern. Das Dashboard „Geschäftliche Auswirkungen“ wird nach und nach mit Daten aufgefüllt, sobald diese eingehen. Sie müssen während der Aufstockung nichts weiter tun.

Wenn Sie die Verbindung erneut herstellen (z. B. um das Google-Konto oder die GA4-Eigenschaft zu wechseln), wird nur die aktuelle Kalenderwoche erneut aufgestockt. Bereits geladene vorherige Wochen bleiben erhalten.

## Funktionsweise {#how-it-works}

### Verbindungsmodell

Die Integration nutzt den standardmäßigen benutzerdelegierten OAuth 2.0-Ablauf von Google. Adobe Brand Visibility speichert ein Aktualisierungs-Token, das auf Ihre ausgewählte GA4-Eigenschaft beschränkt ist. Dieses Token ermöglicht es Adobe Brand Visibility, die GA4 Data API in Ihrem Namen (mit schreibgeschütztem Zugriff) aufzurufen, bis Sie sie in Ihrem Google-Konto widerrufen.

### Identifizierung von LLM-Traffic

Adobe Brand Visibility fordert von GA4 nur die Sitzungen an, die GA4 selbst einer LLM-Plattform zuordnet. Derzeit sind das Sitzungen, deren `sessionSourceMedium` mit `chatgpt`, `gemini.google.com`, `copilot.microsoft.com`, `claude` oder `perplexity` übereinstimmt. Die Liste der unterstützten LLM-Quellen wird von Adobe verwaltet und kann im Laufe der Zeit erweitert werden.

### Aufgenommene Daten {#data-ingested}

Bei jedem täglichen Abruf wird ein aggregierter Bericht abgerufen, der Folgendes enthält:

**Dimensionen**

| GA4-Dimension | Bedeutung |
| --- | --- |
| `date` | Der Tag, an dem die Sitzung stattfand. |
| `landingPage` | Die erste Seite, die Besuchende auf Ihrer Site aufgerufen haben. |
| `countryId` | Das Land der Besuchenden, ermittelt durch die IP-Geolokalisierung von GA4. |
| `deviceCategory` | Mobil / Desktop / Tablet. |
| `sessionSourceMedium` | Quelle/Medium des LLMs gemäß GA4-Zuweisung. |

**Metriken**

| GA4-Metrik | Bedeutung |
| --- | --- |
| `sessions` | Anzahl der Sitzungen im Bucket. |
| `screenPageViews` | Seitenansichten im Bucket. |
| `bounceRate` | Anteil der Sitzungen, die abgebrochen wurden. |
| `totalPurchasers` | Unterschiedliche Kaufende (wenn E-Commerce in GA4 konfiguriert ist). |
| `transactions` | Anzahl der Transaktionen (wenn E-Commerce konfiguriert ist). |
| `purchaseRevenue` | Kaufumsatz (USD). |
| `totalRevenue` | Gesamteinnahmen (USD). |

### Verwendung dieser Daten durch Adobe Brand Visibility

Adobe Brand Visibility verwendet diese Daten, um die Leistung auf Seitenebene, die Quellenaufschlüsselungen, die Länder- und Geräteverteilungen sowie die Zeit-Trends im Dashboard „Geschäftliche Auswirkungen“ auszufüllen. Es werden keine Daten zum Trainieren von Modellen verwendet oder außerhalb Ihres Mandanten weitergegeben.

### Nicht aufgenommene Daten

Keine Benutzerkennungen (Google-Client-ID, IP-Adresse, Geräte-ID), keine Zeilen auf Sitzungsebene, keine Zeilen auf Ereignisebene, keine benutzerdefinierten Dimensionen oder Metriken, die über die oben aufgeführten hinausgehen, und keine GA4-Zielgruppen- oder Segmentdefinitionen.

## Häufig gestellte Fragen {#faq}

F: Ist die GA4-Integration im Rahmen der Testversion verfügbar?

Nein. Die Integration ist nur für Kundinnen und Kunden der kostenpflichtigen Version von Adobe Brand Visibility verfügbar.

F: Muss ich ein Google Cloud-Projekt oder ein Dienstkonto erstellen?

Nein. Die Verbindung erfolgt über eine Standardanmeldung bei Google. Adobe Brand Visibility verwaltet den Google OAuth-Client seitens Adobe. Sie benötigen lediglich ein Google-Konto mit Betrachterzugriff auf die GA4-Eigenschaft.

F: Welche Daten werden erfasst oder gespeichert?

Adobe Brand Visibility arbeitet mit aggregierten Metriken aus der von Ihrer Organisation autorisierten GA4 Data API und nicht mit Rohdaten auf Ereignisebene.

F: Wie werden Daten aufgenommen?

Ihre Organisation autorisiert Adobe Brand Visibility, die GA4 Data API für die ausgewählte Eigenschaft abzufragen. LLM-Quellen zugeordneter Referral Traffic wird über diese API genutzt.

F: Wie oft werden die Daten aktualisiert?

Daten werden **täglich** aktualisiert (ganzer Vortag nach Abschluss der Aufstockung).

F: Werden in Adobe Brand Visibility Rohdaten auf Ereignisebene gespeichert?

Nein. Nur **aggregierte** Metriken werden zum Verständnis von Traffic-Mustern und -Trends verwendet.

F: Werden vollständige URLs, Abfragezeichenfolgen oder Seiteninhalte gespeichert?

Landingpage-Pfade werden als Teil des Standardberichts aufgenommen. Abfragezeichenfolgen und Seiteninhalte werden für diese Integration nicht aufgenommen.

F: Werden Benutzerkennungen (Google Client-ID, IP-Adresse, Geräte-ID) gespeichert?

Nein.

F: Wie lange werden Daten aufbewahrt?

Derzeit werden Daten auf unbestimmte Zeit gespeichert.

F: Werden Daten während der Übertragung und im Ruhezustand verschlüsselt?

Derzeit werden Daten bei der Übertragung verschlüsselt, nicht jedoch im Ruhezustand. Dies kann sich im Rahmen zukünftiger Updates ändern.

F: Werden historische Daten aufgestockt?

Ja. Nach einer erfolgreichen Einrichtung werden die letzten vier vollen Kalenderwochen und die aktuelle Kalenderwoche aufgestockt. Weitere Informationen finden Sie unter [Nach Herstellen der Verbindung](#after-connect).

F: Kann ich die Verbindung trennen oder den Zugriff widerrufen?

Ja, jederzeit. Sie können die Verbindung zu einem anderen Konto oder einer anderen Eigenschaft entweder über die GA4-Karte in Adobe Brand Visibility erneut herstellen oder den Zugriff für Adobe Brand Visibility in Ihrem Google-Konto unter [https://myaccount.google.com/permissions](https://myaccount.google.com/permissions) vollständig widerrufen. Durch Widerrufen des Zugriffs werden neue Datenabrufe gestoppt. Zuvor aufgenommene aggregierte Daten verbleiben in Adobe Brand Visibility.

F: Meine GA4-Eigenschaft ist verbunden, aber die Registerkarte „Geschäftliche Auswirkungen“ ist leer – woran liegt das?

Adobe Brand Visibility ruft nur Sitzungen ab, die GA4 selbst einer unterstützten LLM-Quelle bzw. einem unterstützten LLM-Medium zuordnet (derzeit: ChatGPT, Gemini, Copilot, Claude, Perplexity). Falls Ihre GA4-Eigenschaft im angezeigten Zeitfenster noch keine Verweissitzungen aus einer dieser Quellen aufgezeichnet hat, bleibt das Dashboard leer, selbst wenn die Verbindung ordnungsgemäß funktioniert.
