---
title: Optimize at Edge – Apache HTTP Server
description: Erfahren Sie, wie Sie Apache HTTP Server (selbst gehosteter Reverse-Proxy) BYOCDN für „Optimize at Edge“ in Adobe Brand Visibility konfigurieren können.
feature: Opportunities
autotag-review: '2026-09-04T18:58:13.878Z'
TQID: 'https://experienceleague.adobe.com/aLGE49Om5xzB82qKeyhnRJADw5uCiKpV2ZQgPXH4Rqg'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Brand Visibility
feature_v2:
  - id: d1956731-2adb-4bb7-8301-2b239254ac72
    internal-label: Administration
subfeature_v2:
  - id: d23587d6-14d6-4e3f-9ee1-cc18623832e1
    internal-label: CDN log forwarding
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: a62895eac19cd3c94377f96db247ad1a834004c5
workflow-type: tm+mt
source-wordcount: '588'
ht-degree: 100%
---

# Apache HTTP Server

Diese Konfiguration gilt, wenn Apache HTTP Server als Reverse-Proxy vor Ihrem Ursprung fungiert (ein selbst gehostetes Setup, **ohne** AEM Dispatcher). Sie leitet den Agent-basierten Traffic (Anfragen von KI-Bots und LLM-Benutzer-Agents) an den Backend-Service von Edge Optimize (`live.edgeoptimize.net`) weiter. Menschliche Besuchende und SEO-Bots werden weiterhin wie gewohnt von Ihrem Ursprung aus unterstützt. Um die Konfiguration zu testen, suchen Sie nach Abschluss der Einrichtung in der Antwort nach dem `x-edgeoptimize-request-id`-Header.

Bei der Integration handelt es sich um einen Satz nativer Apache-`Include`-Dateien, für die kein Code oder Worker bereitgestellt werden muss. Sie laden drei Dateien herunter, legen Ihren API-Schlüssel fest und fügen Ihrem virtuellen Host zwei `Include`-Zeilen hinzu.

**Voraussetzungen**

Stellen Sie vor dem Einrichten der Apache-Routing-Regeln sicher, dass Sie über Folgendes verfügen:

* Apache HTTP Server 2.4 oder höher, wobei diese Module aktiviert sind: `proxy`, `proxy_http`, `ssl`, `rewrite`, `headers`, `env` und `setenvif`.
* Zugriff auf Ihre Apache-Konfiguration (der `<VirtualHost>` für Ihre Website) und die Möglichkeit, Apache neu zu laden.
* Einen API-Schlüssel für Edge Optimize, der von der Adobe Brand Visibility-Benutzeroberfläche abgerufen wurde. Die einzelnen Schritte finden Sie unter [Abrufen Ihrer API-Schlüssel](/help/dashboards/optimize-at-edge/retrieve-api-keys.md#production-api-key).
* (Optional) Weitere Informationen zum Staging-Routing finden Sie unter [Staging-API-Schlüssel](/help/dashboards/optimize-at-edge/retrieve-api-keys.md#staging-api-key-optional).

## Konfiguration

**1. Herunterladen der Konfigurationsdateien**

Laden Sie die drei enthaltenen Edge Optimize-Dateien aus dem [Respository mit Optimize at Edge-Code-Beispielen](https://github.com/adobe/llmo-code-samples/tree/main/optimize-at-edge/apache) herunter und legen Sie sie in einem Verzeichnis auf Ihrem Apache-Server ab (z. B. `conf/oae/`):

| File | Zweck |
|------|---------|
| `oae-routing.conf` | Erkennt KI-Bots, fügt die Edge Optimize-Header ein, leitet HTML-Seitenanfragen an das Backend weiter und richtet die Cache-Isolierung und das Failover ein. |
| `oae-failover.conf` | Gibt die ursprüngliche Anfrage an Ihren Ursprung zurück, wenn Edge Optimize einen Fehler zurückgibt. |
| `domains.conf` | Aktiviert „Optimize at Edge“ pro Domain und speichert Ihren API-Schlüssel. |

Sie müssen `oae-routing.conf` oder `oae-failover.conf` nicht ändern – verwenden Sie sie unverändert.

**2. Aktivieren Ihrer Domain und Festlegen des API-Schlüssels (`domains.conf`)**

Bearbeiten Sie `domains.conf` und fügen Sie pro zu aktivierender Domain eine Zeile hinzu. Ersetzen Sie den Host durch Ihre Domain und `YOUR_API_KEY` durch den Schlüssel von der Adobe Brand Visibility-Benutzeroberfläche. Nicht aufgeführte Domains werden unverändert an den Ursprung weitergeleitet, sodass Sie jeweils nur eine Domain aktivieren können.

```
SetEnvIfExpr "%{HTTP_HOST} =~ m#(?i)^(www\.)?example\.com(:\d+)?$#" OAE_DOMAIN_ENABLED=1 OAE_API_KEY=YOUR_API_KEY
```

**3. Einfügen der Dateien in Ihren virtuellen Host**

Fügen Sie die beiden `Include`-Zeilen zu Ihrem vorhandenen `<VirtualHost *:443>` hinzu. Die Routing-Datei wird **vor** Ihren Rewrite- und `ProxyPass`-Regeln eingefügt, die Failover-Datei **danach**. Im folgenden Beispiel sind die mit `#NEWLINE` gekennzeichneten Zeilen die einzigen Zeilen, die Sie für „Optimize at Edge“ hinzufügen – alles andere (`ServerName`, `ProxyPass` und der Rest) ist Ihre bestehende, unveränderte Konfiguration.

```
Define OAE_CONF_DIR conf/oae                       #NEWLINE  directory holding the OAE include files

<VirtualHost *:443>
    ServerName www.example.com

    Include "${OAE_CONF_DIR}/oae-routing.conf"     #NEWLINE  OAE routing — BEFORE your Rewrite & ProxyPass rules

    # --- your existing rewrite rules and ProxyPass to origin ---
    ProxyPass        "/" "https://www.example.com/"
    ProxyPassReverse "/" "https://www.example.com/"

    Include "${OAE_CONF_DIR}/oae-failover.conf"    #NEWLINE  OAE failover — AFTER your ProxyPass rules
</VirtualHost>
```

**4. Erneutes Laden von Apache**

Überprüfen Sie die Konfiguration und laden Sie Apache neu, um die Änderungen anzuwenden.

>[!NOTE]
>
>Bot-optimierte und menschliche Reaktionen werden automatisch in separaten Cache-Einträgen gespeichert (die Routing-Datei legt `Vary: x-edgeoptimize-config` fest). Wenn Ihr Apache bereits `mod_cache` verwendet, stellen Sie sicher, dass `CacheQuickHandler Off` vorhanden ist, sodass die Cache-Suche ausgeführt wird, nachdem die Edge Optimize-Header festgelegt wurden.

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
| `x-edgeoptimize-fo` | Nur vorhanden, wenn Failover stattgefunden hat (Wert: `1`) | Abwesend |

{{verify-routing-status-in-ui}}

{{return-to-overview}}
