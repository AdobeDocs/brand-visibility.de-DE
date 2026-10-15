---
title: Optimize at Edge - Azure Front Door (BYOCDN)
description: Erfahren Sie, wie Sie Azure Front Door BYOCDN für „Optimize at Edge“ in Adobe Brand Visibility konfigurieren.
feature: Opportunities
autotag-review: '2026-07-15T17:40:54.797Z'
TQID: 'https://experienceleague.adobe.com/fe-kultqzWQdRdcUjzfNs21UpL6m5zcoAmaQyMMv5kk'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Brand Visibility
feature_v2:
  - id: d1956731-2adb-4bb7-8301-2b239254ac72
    internal-label: Administration
  - id: e1b649f0-0a61-46e4-9082-64d5cb2576c6
    internal-label: Opportunities
  - id: ef4e63f5-cb4d-462d-bf9a-1f617edf2a3a
    internal-label: Optimize at edge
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
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 606e5a712a4f501d5ff2491574b595b70fc0e177
workflow-type: tm+mt
source-wordcount: '770'
ht-degree: 100%
---

# Azure Front Door (BYOCDN)

Diese Konfiguration leitet den Agent-basierten Traffic (Anfragen von KI-Bots und LLM-Benutzer-Agents) an den Backend-Service von Edge Optimize (`live.edgeoptimize.net`) weiter. Menschliche Besuchende und SEO-Bots werden weiterhin wie gewohnt von Ihrem Ursprung aus unterstützt. Um die Konfiguration zu testen, suchen Sie nach Abschluss der Einrichtung in der Antwort nach dem `x-edgeoptimize-request-id`-Header.

Azure Front Door führt keinen benutzerdefinierten Code in Edge aus. Das Routing wird über einen **Regelsatz** gemeinsam mit einer dedizierten **Ursprungsgruppe** für Edge Optimize konfiguriert. Das Failover erfolgt über die prioritätsbasierten Integritätsprüfungen der Ursprungsgruppe von Azure Front Door.

**Voraussetzungen**

Stellen Sie vor dem Einrichten der Azure Front Door-Routing-Regeln sicher, dass Sie über Folgendes verfügen:

* Zugriff auf Ihr Azure Front Door-Profil.
* Einen API-Schlüssel für Edge Optimize, der von der Adobe Brand Visibility-Benutzeroberfläche abgerufen wurde. Die einzelnen Schritte finden Sie unter [Abrufen Ihrer API-Schlüssel](/help/dashboards/optimize-at-edge/retrieve-api-keys.md#production-api-key).
* (Optional) Weitere Informationen zum Staging-Routing finden Sie unter [Staging-API-Schlüssel](/help/dashboards/optimize-at-edge/retrieve-api-keys.md#staging-api-key-optional).

## Schritt 1: Erstellen einer Ursprungsgruppe für Edge Optimize

Ihr Azure Front Door-Profil verfügt bereits über eine standardmäßige Ursprungsgruppe, die auf Ihren Ursprung verweist. Erstellen Sie eine **neue** Ursprungsgruppe für Edge Optimize:

* **Name:** `edge-optimize-origin-group`
* **Ursprünge (prioritätsbasiertes Failover):**
  * **Priorität 1** – `live.edgeoptimize.net`(Ursprungs-Host-Header: `live.edgeoptimize.net`)
  * **Priorität 2** – Ihr Domain-Endpunkt (z. B. `www.example.com`). Dies dient dem Failover: Wenn Edge Optimize nicht betriebsbereit ist, werden Anfragen an Ihre Domain weitergeleitet, die erneut in Azure Front Door eingehen und über Ihren standardmäßigen Ursprung bedient werden.
* **Integritätsprüfungen:** **Aktiviert**
  * Pfad: `/health/<your-domain>` (beispielsweise `/health/www.example.com`)
  * Protokoll: HTTPS
  * Intervall: 225 Sekunden
* **Sitzungaffinität:** **Deaktiviert**
* **Validierung des Zertifikatbetreffnamens:** **Aktiviert**

![Edge Optimize-Ursprungsgruppe mit zwei prioritätsbasierten Ursprüngen und Integritätsprüfungen](/help/assets/optimize-at-edge/azure-front-door-origin-group.png)

>[!NOTE]
>
>Die Ursprungsgruppe `edge-optimize-origin-group` zeigt eine Warnung **Nicht verknüpft** im Portal an. Dies ist zu erwarten – es wird über eine Routen-Überschreibung per Regelsatz referenziert und nicht direkt über eine Route.

## Schritt 2: Konfigurieren Ihrer Route

Normalerweise wird eine standardmäßige Route zusammen mit Ihrem Azure Front Door-Profil erstellt. Der Regelsatz (Schritt 3) überschreibt die Ursprungsgruppe für den Agent-basierten Traffic, sodass keine separate Route für Edge Optimize erforderlich ist.

## Schritt 3: Erstellen des Regelsatzes

Gehen Sie zu **Regelsätze** > **Regelsatz hinzufügen** und geben Sie ihm den Namen `EORouting`. Fügen Sie drei Regeln in dieser Reihenfolge hinzu.

![Regelsatz „EORouting“ mit den Regeln zum Entfernen von Headern und zum Bot-Routing](/help/assets/optimize-at-edge/azure-front-door-ruleset-routing.png)

### Regel 1: StripIncomingEOHeaders01

Entfernt eingehende Edge Optimize-Header, um Spoofing zu verhindern. Keine Bedingungen – gilt für alle Anfragen. Auswertung beenden: **Aus**.

**Aktionen** – Anfrage-Header löschen für:

* `x-edgeoptimize-url`
* `x-edgeoptimize-config`
* `x-edgeoptimize-api-key`
* `x-edgeoptimize-fetcher-key`

### Regel 2: EOGPTBotRootGET03

Leitet Bot-Anfragen auf HTML-Seitenpfaden an Edge Optimize weiter. Auswertung stoppen: **Ein**.

**Bedingungen** (alle müssen übereinstimmen):

* Anfragemethode: **Gleich** `GET`
* Anfragepfad: **RegEx** `(^$|^.*/$|(^|.*/)[^./]+$|^.*\.html$)` (stimmt mit dem Site-Stammverzeichnis, Pfaden mit der Endung `/`, Seitenpfaden ohne Dateiendung und `.html`-Pfaden überein)
* Benutzer-Agent: **Enthält beliebige von** `chatgpt-user`, `gptbot`, `oai-searchbot`, `adobeedgeoptimize-ai`, `perplexitybot`, `perplexity-user`, `claudebot`, `claude-user`, `claude-searchbot`. Legen Sie die Zeichenfolgenumwandlung auf **in Kleinbuchstaben** fest.
* `x-edgeoptimize-monitor`: **Enthält nicht** `1`
* `x-edgeoptimize-request`: **enthält keine von** `failover`, `1`

**Aktionen**:

* Anfrage-Header überschreiben `x-edgeoptimize-url` = `/{url_path}?{query_string}`
* Anfrage-Header überschreiben `x-edgeoptimize-config` = `LLMCLIENT=TRUE;`
* Anfrage-Header überschreiben `x-edgeoptimize-api-key` = `YOUR_API_KEY`
* Anfrage-Header überschreiben `x-edgeoptimize-monitor` = `1`
* Routen-Konfiguration überschreiben: Ursprungsgruppe → `edge-optimize-origin-group`, Weiterleitungsprotokoll → Übereinstimmung mit eingehender Anfrage, Caching → **Deaktiviert**

### Regel 3: HealthProbeRewrite03

Schreibt Anfragen zu Azure Front Door-Integritätstests neu, sodass sie Ihren Ursprung als `/` anstelle von `/health/<domain>` erreichen. Dadurch kann Azure Front Door die Verfügbarkeit von Edge Optimize überwachen, ohne dass ein dedizierter Integritätsendpunkt an Ihrem Ursprung erforderlich ist. Auswertung stoppen: **Ein**.

![Neuschreibungsregel für Integritätsprüfungen](/help/assets/optimize-at-edge/azure-front-door-ruleset-healthprobe.png)

**Bedingungen** (alle müssen übereinstimmen):

* Pfad der Anfrage-URL:**Beginnt mit** `/health/`
* `x-fd-healthprobe`: **Enthält** `1`

**Aktionen**:

* URL-Neuschreibung – Quellmuster: `/health/`, Ziel: `/`
* Antwort-Header überschreiben `custom-origin-health` = `routed` (Diagnose – kann nach der Überprüfung entfernt werden)
* Anfrage-Header anhängen `user-agent` = ` AdobeEdgeOptimize/1.0` (führendes Leerzeichen hinzufügen – Azure Front Door hängt den Wert unverändert an)
* Routen-Konfiguration überschreiben: Ursprungsgruppe → `default-origin-group`, Weiterleitungsprotokoll → Übereinstimmung mit eingehender Anfrage, Caching → **Deaktiviert**

## Schritt 4: Verknüpfen des Regelsatzes mit der Route

Öffnen Sie Ihre Route, scrollen Sie nach unten zum Abschnitt **Regeln** und wählen Sie den Regelsatz `EORouting` aus der Dropdown-Liste aus. Wenn Sie bereits über Regelsätze verfügen, verwenden Sie **Nach ganz oben verschieben**, um `EORouting` an Position **#1** zu platzieren. Die „Optimize at Edge“-Regeln erfassen nur Agent-basierten Traffic und Loopback-Anfragen für Edge Optimize – der gesamte andere Traffic wird unbeeinflusst an Ihre anderen Regeln weitergeleitet. Speichern Sie die Änderungen und warten Sie auf die Übertragung (ca. 20 Minuten).

## Zulassen von „Optimize at Edge“ durch Firewall-Regeln (optional)

{{waf-allowlist-setup}}

## Überprüfen des Setups

Stellen Sie nach Abschluss des Setups sicher, dass Bot-Traffic an Edge Optimize weitergeleitet wird und dass der menschliche Traffic nicht betroffen ist.

**1. Testen des Bot-Traffics (sollte optimiert werden)**

Simulieren Sie eine KI-Bot-Anfrage mithilfe eines Agent-basierten Benutzer-Agents:

```
curl -svo /dev/null https://www.example.com/page.html \
  --header "user-agent: chatgpt-user"
```

Eine erfolgreiche Antwort enthält den `x-edgeoptimize-request-id`-Header, der bestätigt, dass die Anfrage über Edge Optimize weitergeleitet wurde:

```
< HTTP/2 200
< x-edgeoptimize-request-id: 50fce12d-0519-4fc6-af78-d928785c1b85
```

**2. Testen des menschlichen Traffics (sollte NICHT betroffen sein)**

Simulieren Sie eine normale menschliche Browser-Anfrage:

```
curl -svo /dev/null https://www.example.com/page.html \
  --header "user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36"
```

Die Antwort sollte **nicht** den `x-edgeoptimize-request-id`-Header enthalten. Der Seiteninhalt und die Antwortzeit sollten nach der Aktivierung von „Optimize at Edge“ unverändert bleiben.

**3. So lassen sich die beiden Szenarien voneinander unterscheiden**

| Kopfzeile | Bot-Traffic (optimiert) | Menschlicher Traffic (nicht betroffen) |
|---|---|---|
| `x-edgeoptimize-request-id` | Vorhanden – enthält eine eindeutige Anfrage-ID | Abwesend |

{{verify-routing-status-in-ui}}

{{return-to-overview}}
