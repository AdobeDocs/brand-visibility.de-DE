---
source-git-commit: cd6e1b8e3b3c77933ec79da49fb81f459ad528f1
workflow-type: tm+mt
source-wordcount: '159'
ht-degree: 100%
---
# Snippets

## Überprüfen des Routing-Status in Adobe Brand Visibility {#verify-routing-status-in-ui}

Der Status des Traffic-Routing kann auch auf der Benutzeroberfläche von Adobe Brand Visibility überprüft werden. Navigieren Sie zu **Kundenkonfiguration** und wählen Sie die Registerkarte **CDN-Konfiguration** aus.

![Bereitstellen von Optimierungen für AI Agents – abgeschlossen](/help/assets/optimize-at-edge/byocdn-CDN-traffic-routed-tick.png)

## Zulassen von „Optimize at Edge“ durch Firewall-Regeln (optional) {#waf-allowlist-setup}

Wenn Ihr CDN eine WAF oder einen Bot Manager verwendet:

* Setzen Sie den `*AdobeEdgeOptimize/1.0*`-Benutzer-Agent in Ihrer WAF oder Ihrem Bot-Manager auf die Zulassungsliste, damit der Service „Optimize at Edge“ Ihre Ursprungsinhalte abrufen kann.
* Wenn Ihre Firewall eine zusätzliche Überprüfung über den Benutzer-Agent hinaus erfordert, generieren Sie ein Geheimnis (z. B. `openssl rand -hex 32`) und:
  * Fügen Sie `x-edgeoptimize-fetcher-key` mit dem Geheimnis in Ihren Routing-Regeln zusammen mit den anderen `x-edgeoptimize-*`-Headern hinzu.
  * Fügen Sie eine WAF- oder Bot-Manager-Regel hinzu, um Anfragen zuzulassen, bei denen `x-edgeoptimize-fetcher-key` mit demselben Geheimnis übereinstimmt.
* „Optimize at Edige“ leitet diesen Header unverändert weiter – Sie haben die volle Kontrolle über den gesamten Schlüssellebenszyklus.

## Zurück zum Überblick {#return-to-overview}

Weitere Informationen zu Optimize at Edge, einschließlich verfügbarer Möglichkeiten, Workflows für die automatische Optimierung und häufig gestellte Fragen, finden Sie unter [Optimize at Edge – Überblick](/help/dashboards/optimize-at-edge/overview.md).
