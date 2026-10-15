---
title: Referral Traffic
description: Erfahren Sie, wie Sie mit dem Dashboard „Referral Traffic“ anzeigen können, wie Besuchende über externe Plattformen, KI-Zitierungen und Referenz-Links auf Ihre Site gelangen.
feature: Referral Traffic
autotag-review: '2026-07-15T18:05:26.973Z'
TQID: 'https://experienceleague.adobe.com/L1Aqqdbs-aPaX0Qj0ekHaQHjx0713gZfY740wIwAtRY'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Brand Visibility
feature_v2:
  - id: e0828736-236a-487b-a478-5a635455eadc
    internal-label: Traffic analytics
subfeature_v2:
  - id: e3c08d81-9e25-4503-9df5-8dd1f489aa99
    internal-label: Referral traffic
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: 3877e274f257e284b62a9623202f0d5b3d5cf059
workflow-type: tm+mt
source-wordcount: '741'
ht-degree: 100%
---

# Referral Traffic

Unter „Referral Traffic“ sehen Sie, wie Besucherinnen und Besucher aus externen Plattformen, KI-Zitierungen und Referenz-Links auf Ihre Site gelangen. Hier werden Traffic-Quellen, Referenzmuster und Konversionsmetriken von externen Websites und Plattformen nachverfolgt und analysiert. So erkennen Sie, welche Quellen, Regionen und Seiten den Traffic mit den meisten Interaktionen fördern. <!--Data is sourced from the CDN logs, a privacy-preserving source that does not capture personal user data.--> Es gibt auch anpassbare Filter, mit denen Sie die angezeigten Daten verfeinern können.

Navigieren Sie zu **Referral Traffic** und wählen Sie die Site aus, für die Sie die LLM-Erkenntnisse zu Referral Traffic anzeigen möchten.

![Referral Traffic – Site-Auswahl (markenorientierte Oberfläche)](/help/assets/brand-centric-experience/referral-traffic-dashboard.png)

>[!NOTE]
>Standardmäßig erstellt dieses Dashboard Traffic-Erkenntnisse aus **CDN-Protokollen**. Wenn Ihre Organisation ein kostenpflichtiges Angebot verwendet, können Sie eine Verbindung zu **Adobe Analytics** oder **Google Analytics 4 (GA4)** herstellen, um Daten hinzuzufügen, die KI-gestützte Auffindbarkeit und Site-Interaktion messen. Diese Daten sind auf der Registerkarte **Geschäftliche Auswirkungen** verfügbar. Bitte beachten Sie, dass die Registerkarte ohne Integration mit Adobe Analytics oder GA4 nicht ausgefüllt wird. Weitere Informationen finden Sie unter [Adobe Analytics-Integration](/help/dashboards/adobe-analytics-integration.md) oder [Google Analytics-Integration](/help/dashboards/google-analytics-integration.md).

<!-- -->

>[!NOTE]
>Sie können auch eine Verbindung mit **Customer Journey Analytics** (CJA) herstellen, um die Registerkarte **Geschäftliche Auswirkungen** auszufüllen, sobald CJA für Ihre Organisation aktiviert wurde. Weitere Informationen finden Sie unter [Customer Journey Analytics-Integration](/help/dashboards/customer-journey-analytics-integration.md).

<!-- ![Referral Page](/help/dashboards/assets/referral-traffic.png)-->

Diese Seite beschreibt Folgendes:

* [Einrichtung](#setup)
* [Filter](#filters)
* [Referenzleistung insgesamt](#overall-performance)
* [Top-Referenz-URLs](#top-referrals)
* [Details zum Referral Traffic](#traffic-details)

## Einrichtung {#setup}

Bei der ersten Anmeldung kann das Dashboard „Referral Traffic“ leer angezeigt werden. Damit Daten angezeigt werden, müssen Sie die CDN-Protokollweiterleitung konfigurieren.

Sie können Informationen zur CDN-Protokollweiterleitung hinzufügen, indem sie zu **Markenverwaltung** navigieren und auf das Label **CDN** klicken.

<!-- **Customer Configuration (classic experience):** Configure [CDN log forwarding](/help/dashboards/customer-configuration.md#cdn-configuration) by selecting **Go To Configuration**.-->

<!--![Referral Setup](/help/dashboards/assets/referral-setup1.png)-->

<!--
1. Select your Source (either CDN logs or AEM Operational Telemetry).
2. Enter a primary contact email.
3. Click **Request activation** to enable data ingestion. Hiding this until confirmation from PM
-->

Nach der Aktivierung wird das Dashboard mit Referral-Traffic-Metriken gefüllt.

## Filter {#filters}

Oben auf der Seite können Sie Filter anwenden, um Ihre Ansicht zu verfeinern. Die ausgewählten Filter wirken sich auf **alle** Abschnitte im Dashboard aus. Sie können Folgendes anpassen:

* **Datumsbereich** – Wählen Sie den Zeitrahmen für die angezeigten Daten aus. Zum Beispiel die letzten 4 Wochen. Sie können den Zeitraum auch mit der Option **Benutzerdefinierte Wochen** anpassen.
* **Plattform** – Wählen Sie eine bestimmte Traffic-Quelle wie Google, OpenAI oder Social Media aus.
* **Seitenabsicht** – Filtern Sie den Referral Traffic nach Benutzerabsicht.
* **Kanalquelle** – Filtern Sie nach der Kanalquelle. Zu den Optionen gehören LLMs, verdiente, bezahlte oder gemischte Referenzkanäle.
* **Gerätetyp** – Analysieren Sie den Traffic anhand des Gerätetyps der Besuchenden, entweder Desktop, Mobilgerät oder alle Geräte.
* **Region** – Zeigen Sie Referenzmuster über verschiedene Regionen hinweg an.

Nachdem Sie den gewünschten Filter ausgewählt haben, klicken Sie auf **Filter anwenden**, um Ihre Auswahl auf das Dashboard anzuwenden.

## Referenzleistung insgesamt {#overall-performance}

Das Dashboard zeigt die Gesamtleistung der Referenzen anhand von Schlüsselmetriken an, darunter die folgenden:

* **Referral Traffic von LLM&#39;s** – Der gesamte Traffic von menschlichen Benutzenden, die auf Zitierungs-Links in KI-generierten Antworten geklickt haben.
* **Einverständnisrate** – Der Prozentsatz der Besuchenden, die eine Einverständnisaufforderung akzeptieren.
* **Absprungrate** – Der Prozentsatz der Sitzungen aus Referenzquellen, die kein Interaktionsereignis hatten.

Neben den oben vorgestellten allgemeinen Leistungsmetriken gibt es drei zusätzliche Panels, die die Traffic-Verteilung auf verschiedene Märkte, Referenzquellen und Seitenabsichtskategorien anzeigen <!-- the **Top Regions** panel breaks down traffic by geography. Meanwhile, the **Top Referral Sources** panel shows the platforms driving the most visits. Trend indicators for the metrics show how these values are changing over time compared to the previous period.-->

<!--
## Top Referral URLs {#top-referrals}

The Top Referral URLs list surfaces your site's most visited pages from referrals.

![Top Referral URLs](/help/dashboards/assets/top-url.png)
-->

## Details zu Referenzquellen und URL-Leistungsanalyse {#traffic-details}

Die Tabellen „Details zu Referenzquellen“ und „URL-Leistungsanalyse“ helfen Ihnen dabei, sowohl das Traffic-Volumen als auch die Traffic-Qualität zu bewerten. Klicken Sie auf die einzelnen Registerkarten, um weitere Details anzuzeigen:

![Details zum Referral Traffic](/help/dashboards/assets/traffic-details.png)

>[!BEGINTABS]

>[!TAB Details zu Referenzquellen]

Die Ansicht „Details zu Referenzquellen“ enthält Traffic, der aus verschiedenen Plattformen wie OpenAI, Microsoft, Google und Perplexity stammt. Sie zeigt Schlüsselmetriken wie Besuche, Absprungrate und Kanaltyp an, damit Sie analysieren können, welche KI- und Suchquellen den meisten interaktiven Traffic auf Ihre Site leiten.

* **Quelle** – Die Quelle des Referral Traffics.
* **Besuche** – Die Gesamtzahl der Besuche für jede Quelle.
* **Absprungrate** – Der Prozentsatz der Sitzungen aus der Referenzquelle, die kein Interaktionsereignis hatten.
* **Kanal** – Der Kanal für die Quelle, entweder verdient, bezahlt oder beides.

>[!TAB URL-Leistungsanalyse]

Die Ansicht „URL-Leistungsanalyse“ listet die leistungsstärksten Seiten auf, basierend auf dem Referral-Traffic-Volumen aus LLMs und anderen Quellen. Metriken wie Traffic, Absprungrate, Einverständnisrate und Seitenabsicht werden hervorgehoben, damit Sie erkennen können, welche Seiten die Besuchenden mit den meisten Interaktionen aus KI-gesteuerten Referenzen anziehen und binden. Die Tabelle verfügt über ein Suchfeld für den schnellen Zugriff auf Themen.

>[!ENDTABS]

In beiden Tabellen können Sie mit der Option **Exportieren** die CSV-Datei der Tabelle herunterladen und die Erkenntnisse mit Ihrem Team teilen oder die Tabellen in das Reporting für Führungskräfte aufnehmen. Darüber hinaus können Sie in beiden Tabellen mit der Schaltfläche **Spalten konfigurieren** anpassen, welche Metriken angezeigt werden.
