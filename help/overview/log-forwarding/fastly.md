---
title: Protokollweiterleitung – Fastly
description: Erfahren Sie, wie Sie CDN-Protokolle von Fastly an den S3-Bucket von Adobe für die Erfassung von Daten zu Agent-basiertem Traffic in Adobe Brand Visibility weiterleiten können.
feature: Agentic Traffic
autotag-review: '2026-07-15T17:51:11.580Z'
TQID: 'https://experienceleague.adobe.com/HPUxzfbvA4DtdNmjgTMvVVv-WqtjPcAUeZmg8JdvL-s'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Brand Visibility
feature_v2:
  - id: d1956731-2adb-4bb7-8301-2b239254ac72
    internal-label: Administration
  - id: e0828736-236a-487b-a478-5a635455eadc
    internal-label: Traffic analytics
subfeature_v2:
  - id: d23587d6-14d6-4e3f-9ee1-cc18623832e1
    internal-label: CDN log forwarding
  - id: e06fae5f-830b-4222-a469-b5e148d36465
    internal-label: Agentic traffic
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 606e5a712a4f501d5ff2491574b595b70fc0e177
workflow-type: tm+mt
source-wordcount: '390'
ht-degree: 100%
---

# Protokollweiterleitung: Fastly {#log-forwarding-fastly}

Auf dieser Seite wird erläutert, wie Sie CDN-Protokolle zur Erfassung von Daten zu Agent-basiertem Traffic von Fastly an den S3-Bucket von Adobe weiterleiten. Sie verwenden die Seite „CDN-Konfiguration“ von Adobe Brand Visibility für das Onboarding bei Adobe Brand Visibility. Nachdem der Onboarding-Prozess abgeschlossen ist, führen Sie die auf dieser Seite aufgeführten Schritte aus, um die Protokollweiterleitung in der Fastly-Web-Konsole zu konfigurieren.

## Schritt 1: Onboarding in Adobe Brand Visibility {#step-1}

Auf der Adobe Brand Visibility-Seite [https://abv.adobe.com/](https://abv.adobe.com/):

1. Navigieren Sie zu **Markenverwaltung**.

1. Klicken Sie auf das Label **CDN**.

   ![Markenverwaltung – CDN-Protokollweiterleitung](/help/assets/brand-centric-experience/brands-management-cdn.png)

1. Klicken Sie auf **Erste Schritte**.
1. Klicken Sie neben **KI-Traffic-Erkenntnisse aktivieren** auf **Konfigurieren**.

   ![Konfigurieren](/help/overview/assets/log-forwarding/common/configure.png)
1. Wählen Sie **Fastly (BYOCDN)** aus.

   ![Auswählen von Fastly](/help/overview/assets/log-forwarding/fastly/fastly-select.png)
1. Klicken Sie auf **Integrieren**.

## Schritt 2: Erstellen eines S3-Endpunkts in Fastly {#step-2}

So erstellen Sie einen S3-Endpunkt im **Fastly Control Panel**:

1. Navigieren Sie im Fastly-Dashboard zu **CDN-Services** (nicht zu Compute-Services).
1. Klicken Sie im Bereich **Amazon Web Services S3** auf **Endpunkt erstellen**.
1. Füllen Sie die Felder zum **Erstellen eines Amazon S3-Endpunkts** aus:

| Feld | Beschreibung |
| --- | --- |
| **Name** | Vom Menschen lesbarer Name für den Endpunkt. |
| **Platzierung** | Standard |
| **Protokollformat** | Verwenden Sie die Protokollformatzeichenfolge im Abschnitt **Protokollformatzeichenfolge** unten. |
| **Zeitstempelformat** | `%Y-%m-%dT%H:%M:%S.000` |
| **Bucket-Name** | Kopieren Sie den **Bucket-Namen** von der Adobe Brand Visibility-Konfigurationsseite. ![Bucket-Name](/help/overview/assets/log-forwarding/fastly/fastly-bucket-name.png) |
| **Domain** | Kopieren Sie den **Domain-Namen** von der Adobe Brand Visibility-Konfigurationseite. ![Domain-Name](/help/overview/assets/log-forwarding/fastly/fastly-domain-name.png) |
| **Zugriffsmethode** | **Benutzeranmeldedaten** |
| **Benutzeranmeldedaten** | Kopieren Sie den **Zugriffsschlüssel** und den **Geheimschlüssel** von der Adobe Brand Visibility-Konfigurationsseite. ![Zugriffsschlüssel](/help/overview/assets/log-forwarding/common/access-keys.png) |
| **Zeitraum** | `300` |

**Protokollformatzeichenfolge:**

```json
{ "timestamp": "%{strftime(\{"%Y-%m-%dT%H:%M:%S%z"\}, time.start)}V", "host": "%{if(req.http.Fastly-Orig-Host, req.http.Fastly-Orig-Host, req.http.Host)}V", "url": "%{json.escape(req.url)}V", "request_method": "%{json.escape(req.method)}V", "request_referer": "%{json.escape(req.http.referer)}V", "request_user_agent": "%{json.escape(req.http.User-Agent)}V", "response_status": %{resp.status}V, "response_content_type": "%{json.escape(resp.http.Content-Type)}V", "client_country_code": "%{client.geo.country_name}V", "time_to_first_byte": "%{time.to_first_byte}V" }
```

>[!WARNING]
>
>Passwort-Manager können das Feld **Geheimschlüssel** automatisch mit Ihrem Fastly-Passwort ausfüllen. Wenn die AWS-Integration fehlschlägt, geben Sie den geheimen Schlüssel manuell ein.

Klicken Sie nach Abschluss der oben genannten Schritte auf **Erweiterte Optionen** und legen Sie Folgendes fest:

| Feld | Beschreibung |
| --- | --- |
| **Pfad** | Kopieren Sie **Pfad** von der Adobe Brand Visibility-Konfigurationsseite. ![Pfad](/help/overview/assets/log-forwarding/fastly/fastly-path.png) |
| **Auswählen eines Protokollzeilenformats** | Leer |
| **Komprimierung** | Gzip |
| **Redundanzstufe** | Standard |
| **ACL** | Keine |
| **Server-seitige Verschlüsselung** | Keine |
| **Maximale Bytes** | 0 |

Nach Festlegen der erweiterten Optionen:

1. Klicken Sie auf **Erstellen**, um den Endpunkt zu erstellen.
1. Wählen Sie im Menü **Aktivieren** die Option **Für Produktion aktivieren** aus, um die Bereitstellung durchzuführen.

>[!NOTE]
>
>Fastly streamt Protokolle kontinuierlich an S3, die S3-Website und die API stellt Dateien erst nach Abschluss des Uploads zur Verfügung.

### Beispiel für Protokolleintrag {#example}

Nachfolgend finden Sie eine Beispiel-Formatzeichenfolge für das Senden von Daten an Amazon S3:

```json
{
  "timestamp": "2026-02-10T05:05:36+0000",
  "host": "example.com",
  "url": "/my/path",
  "request_method": "GET",
  "request_referer": "https://example.com/my/other/path",
  "request_user_agent": "Mozilla/5.0 (iPhone; CPU iPhone OS 13_2_3 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/13.0.3 Mobile/15E148 Safari/604.1",
  "response_status": 200,
  "response_content_type": "text/css; charset=utf-8",
  "client_country_code": "argentina",
  "time_to_first_byte": "0.138"
}
```
