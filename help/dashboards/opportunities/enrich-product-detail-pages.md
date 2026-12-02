---
title: Anreichern von Produktdetailseiten
description: Erfahren Sie, wie Adobe Brand Visibility Produktseiten identifiziert, bei denen Katalogdaten vor AI Agents verborgen sind, und wie Sie diese Sichtbarkeit mithilfe von Edge-basierter Optimierung und Produktkatalogerkenntnissen auf Basis von Adobe Commerce wiederherstellen können.
feature: Opportunities
autotag-review: '2026-07-15T17:50:18.330Z'
TQID: 'https://experienceleague.adobe.com/UINqU57uqqbNJE3cV6zK56hxCcAmRrMMv-esNEfxqKI'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Brand Visibility
feature_v2:
  - id: e1b649f0-0a61-46e4-9082-64d5cb2576c6
    internal-label: Opportunities
  - id: ef4e63f5-cb4d-462d-bf9a-1f617edf2a3a
    internal-label: Optimize at edge
subfeature_v2:
  - id: a6256a78-8814-462c-9627-86699b39cee1
    internal-label: Commerce
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 2d7e602237eaca26edfca66190c0afac2302bcbe
workflow-type: tm+mt
source-wordcount: '1234'
ht-degree: 98%
---

# Anreichern von Produktdetailseiten

AI Agents können nur Produkte empfehlen, die sie vollständig verstehen. Auf den meisten Commerce-Storefronts sind Produktseiten für die menschliche Kundschaft gestaltet. Diese Produkte nutzen daher von JavaScript gerenderte Registerkarten, erweiterbare Bedienfelder, Einkaufsassistenten, interaktive Modalfenster und Links, um Produktvarianten, technische Daten und Funktionen anzuzeigen. AI Agents analysieren Produktdetailseiten nicht bis in die letzte Ebene. Dadurch bleiben diese wertvollen Produktdaten für die LLM-Crawler der KI-gestützten Produktsuche unsichtbar, selbst wenn sie für die menschliche Kundschaft vollständig sichtbar sind.

Die Möglichkeit zum Anreichern von Produktdetailseiten identifiziert Produktseiten in Ihrem Adobe Commerce-Katalog, die diese Sichtbarkeitslücke aufweisen. Basierend auf dem Adobe Commerce-Katalog vergleicht sie die für AI Agents auf der Storefront zugänglichen Informationen mit den vollständigen Produktdaten in Ihrem Katalog. So werden alle Attribute, Varianten und tiefergehenden Produkteigenschaften angezeigt, die in der Ansicht des AI Agents fehlen.

Auf einen Blick werden die folgenden Schlüsselmetriken angezeigt:

- **Produktseiten** – Die Liste aller Produktdetailseiten, bei denen eine Sichtbarkeitslücke für Katalogdaten identifiziert wurde.
- **Agent-basierter Traffic** – Die Gesamtzahl der Besuche und Interaktionen auf einer Site, die von autonomen AI Agents (wie LLM-gestützten Assistenten oder Bots) im Auftrag der Kundschaft initiiert und gesteuert werden, um Inhalte zu entdecken, abzurufen oder mit ihnen zu interagieren.

![Dashboard „Produktdetailseiten anreichern“](/help/dashboards/opportunities/assets/enrich-product-detail-pages-overview.png)

Diese Möglichkeit kann mithilfe von [Optimize at Edge](https://experienceleague.adobe.com/de/docs/llm-optimizer/using/resources/optimize-at-edge/overview#what-is-optimize-at-edge) optimiert werden. Die Optimierungen werden ausschließlich für AI Agents bereitgestellt und haben keinerlei Auswirkungen auf die menschliche Kundschaft (reine Bot-Bereitstellung). Sie werden auf CDN-Ebene angewendet, ohne dass Änderungen am CMS oder Katalog erforderlich sind, und können innerhalb von Minuten ohne Einbindung von Entwicklungs-Teams wirksam werden, was eine schnelle, risikoarme Bereitstellung für große Produktkataloge ermöglicht.

## Funktionsweise

Der Katalog-Agent für Adobe Commerce liest Ihre vollständigen Produktkatalogdaten aus, einschließlich Varianten, tiefergehender Produktbeziehungen, Attribute, Facetten, Kategoriemetadaten und aller Produkteigenschaften. Anschließend gleicht er diese Daten mit den Informationen ab, die für AI Agents auf der entsprechenden Storefront-PDP tatsächlich zugänglich sind. Seiten, bei denen Katalogdaten vor KI-Crawlern verborgen sind, werden in der Tabelle **URLs mit Vorschlägen** angezeigt, priorisiert nach dem Volumen des Agent-basierten Traﬃcs.

Für jede betroffene Produktseite bietet Adobe Brand Visibility Folgendes:

- **Vorschau der KI-Analyse** – Eine vollständige Liste aller Kataloginformationen, die in der Ansicht des AI Agents fehlen, sowie die Begründung, warum diese für die LLM-gestützte Produktsuche wichtig sind, einschließlich einer Aufstellung wiederherstellbarer Datenpunkte wie Produktvarianten, Größenangaben, Materialspezifikationen, Kompatibilitätsdetails und mehr.

Die Korrektur erfolgt mit [Optimize at Edge](https://experienceleague.adobe.com/de/docs/llm-optimizer/using/resources/optimize-at-edge/overview#what-is-optimize-at-edge), der Edge-basierten Bereitstellungsfunktion von Adobe, die eine vollständig vorgerenderte, KI-freundliche HTML-Momentaufnahme für LLM-Benutzer-Agents auf CDN-Ebene bereitstellt. Dadurch werden alle zuvor verborgenen Katalogdaten (einschließlich Produktvarianten, technischer Spezifikationen und Funktionsdetails) wiederhergestellt, ohne Eingriffe in Ihren Commerce-Katalog oder die für die menschliche Kundschaft sichtbare Storefront-Benutzeroberfläche.

![Tabelle „URLs mit Vorschlägen“](/help/dashboards/opportunities/assets/enrich-product-detail-pages-suggestions.png)

## URLs mit Vorschlägen

Die Tabelle **URLs mit Vorschlägen** führt alle identifizierten Produktseiten auf, die von einer Optimierung profitieren. Für jede Produkt-URL haben Sie folgende Möglichkeiten:

- **Vorschau**, um die KI-Analyse anzuzeigen, einschließlich der fehlenden Kataloginformationen und warum diese für die KI-gestützte Auffindbarkeit wichtig sind
- **Als korrigiert markieren**, sobald die Optimierung bereitgestellt und überprüft wurde
- **Ignorieren** Sie Vorschläge, die für Ihre Merchandising-Strategie nicht relevant sind

Die Vorschläge sind in drei Ansichten unterteilt: **Aktuelle Vorschläge**, **Korrigierte Vorschläge** und **Ignorierte Vorschläge**. Sobald ein Vorschlag bereitgestellt wurde, wird er in den Bereich „Behobene Vorschläge“ verschoben – mit dem Status **Optimiert** und der Aktion **Live anzeigen**, um zu überprüfen, dass die Anreicherung für den Agent-basierten Traffic live ist. Korrigierte Vorschläge können jederzeit rückgängig gemacht werden.

## Bereitstellen der Optimierung

Nachdem Sie die Vorschläge überprüft und die zu optimierenden Produktseiten ausgewählt haben, klicken Sie auf **Optimierungen bereitstellen**, um die Anreicherung am CDN-Edge zu veröffentlichen. Ein Bestätigungsdialogfeld **In Edge bereitstellen** zeigt die ausgewählten Produkt-URLs, den Optimierungstyp und die angewendete Anreicherung an. Nach der Bereitstellung wird auf einem Bestätigungsbildschirm angezeigt, welche Produktseiten erfolgreich optimiert wurden.

Die Optimierung wird ausschließlich über die CDN-Edge-Ebene für KI-Benutzer-Agents bereitgestellt. Die menschliche Kundschaft sieht weiterhin exakt das gewohnte Storefront-Erlebnis, ohne Änderungen am PDP-Design, der Seitenleistung oder dem Markenerlebnis.

>[!NOTE]
>
>Das Bereitstellen von Optimierungen erfordert (1) das Verbinden von Adobe Brand Visibility mit Adobe Commerce und (2) das Abschließen des Onboarding-Prozesses für „Optimize at Edge“.

Wenn Ihre Commerce-Instanz noch nicht mit Adobe Brand Visibility verbunden ist, werden Sie zur Einrichtung der Verbindung weitergeleitet, bevor Anreicherungen angewendet werden können. [Erfahren Sie mehr](../adobe-commerce-integration.md) darüber, wie Sie Adobe Commerce in Cloud oder Adobe Commerce Optimizer mit Adobe Brand Visibility verbinden.

Falls Sie das Onboarding noch nicht abgeschlossen haben, gelangen Sie durch Klicken auf **Optimierungen bereitstellen** zum Onboarding-Prozess. Ausführliche Informationen zur Funktionsweise von „Optimize at Edge“, zu den unterstützten CDN-Anbietern und zum Onboarding-Prozess finden Sie auf der Seite [Optimize at Edge](https://experienceleague.adobe.com/de/docs/llm-optimizer/using/resources/optimize-at-edge/overview#what-is-optimize-at-edge).

![Dialogfeld „In Edge bereitstellen“](/help/dashboards/opportunities/assets/enrich-product-detail-pages-deploy.png)

## Ausprobieren in der Demo

Probieren Sie die Möglichkeit „Produktdetailseiten anreichern“ in der Frescopa-Demoumgebung aus.

[Sehen Sie sich die Demo „Produktdetailseiten anreichern“ in der Frescopa-Demo an](https://play.bv.now/org/demo-org/opportunities/commerce-product-page-enrichment/4e8b0428-0893-4864-a00e-fc1d77fb3372?siteId=9ae8877a-bbf3-407d-9adb-d6a72ce3c5e3)

## Häufig gestellte Fragen

**Warum sind meine Produktkatalogdaten für AI Agents nicht sichtbar?**

Commerce-Storefronts sind für die menschliche Kundschaft konzipiert. Produkteigenschaften, Varianten, Größenoptionen, Materialdetails und andere technische Spezifikationen werden häufig über JavaScript-gesteuerte Interaktionen wie Registerkarten, ausblendbare Bedienfelder, Popup-Modale, Links und Einkaufsassistenten dargestellt. AI Agents analysieren die Produktdetailseite nicht bis in die letzte Ebene, sodass all diese Daten für LLM-Crawler unsichtbar sind, selbst wenn sie in Ihrem Produktkatalog vollständig vorhanden sind. Das führt dazu, dass AI Agents Produktempfehlungen auf der Grundlage nur eines Bruchteils der tatsächlich verfügbaren Produktinformationen aussprechen.

**Welche Arten von Produktdaten werden durch diese Optimierung wiederhergestellt?**

Der Katalog-Agent stellt alle in Ihrem Adobe Commerce-Katalog verfügbaren Produktinformationen wieder her, die auf der Storefront für AI Agents derzeit nicht zugänglich sind. Dazu gehören Produkteigenschaften, Produktbeziehungen, Varianten (Größen, Farben, Konfigurationen), technische Spezifikationen und Attribute, Kompatibilitätsdetails, Kategoriemetadaten und Facettenwerte.

**Wirkt sich diese Optimierung auf die menschliche Kundschaft, SEO-Bots oder die Storefront-Leistung aus?**

Nein. „Optimize at Edge“ zielt ausschließlich auf KI-Benutzer-Agents ab. Die menschliche Kundschaft und SEO-Bots erhalten die ursprüngliche Produktseite exakt wie bisher, ohne Änderungen am Nutzungserlebnis, der Ladezeit der Seite oder dem Storefront-Design.

**Muss ich meinen Commerce-Katalog oder mein CMS anpassen oder Entwickelnde einbeziehen?**

Nein. Die Optimierung wird auf CDN-Edge-Ebene angewendet und erfordert keine Änderungen an Ihrem Adobe Commerce-Katalog, keine Code-Bereitstellungen und keine Entwicklerbeteiligung. Nach dem Onboarding von „Optimize at Edge“ können Sie Anreicherungen innerhalb von Minuten direkt über die Adobe Brand Visibility-Oberfläche bereitstellen und zurücksetzen.

**Was passiert, wenn sich meine Produktdaten nach der Bereitstellung ändern?**

Für die Möglichkeit „Produktdetailseiten anreichern“ verwendet Adobe Brand Visibility niedrige Cache-TTL-Einstellungen, sodass jede Produktaktualisierung in Ihrem Commerce-Katalog innerhalb von Minuten eine Aktualisierung auslöst. AI Agents erhalten somit immer die aktuellsten verfügbaren Produktdaten.
