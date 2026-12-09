---
title: Optimierungsmöglichkeiten
description: Erfahren Sie, wie Sie mit dem Dashboard „Möglichkeiten“ automatisch erkennen können, wie Ihre Site verbessert werden kann, um die Markensichtbarkeit zu erhöhen.
feature: Opportunities
autotag-review: '2026-07-15T18:08:26.657Z'
TQID: 'https://experienceleague.adobe.com/nEVOXJiQZIqfs2Q-tpA3DeiBNwpZAjhMSyIVuNlACdM'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Brand Visibility
feature_v2:
  - id: e1b649f0-0a61-46e4-9082-64d5cb2576c6
    internal-label: Opportunities
  - id: ef4e63f5-cb4d-462d-bf9a-1f617edf2a3a
    internal-label: Optimize at edge
subfeature_v2:
  - id: bbfc1b77-44c5-4fe8-b65f-ec160fe0d021
    internal-label: Content optimization
  - id: a6256a78-8814-462c-9627-86699b39cee1
    internal-label: Commerce
  - id: e0ec491f-fe51-42b6-801c-1c0dfcc0e64f
    internal-label: Technical GEO
  - id: fe92ae96-fc87-4fea-96a0-adc06310d4f4
    internal-label: Offsite
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: a37190f4b75d5cedb2269669429357324bbbc08c
workflow-type: tm+mt
source-wordcount: '1586'
ht-degree: 86%
---

# Optimierungsmöglichkeiten

Optimierungsmöglichkeiten sind automatisch ermittelte Erkenntnisse und geben an, wo Ihre Website und Ihre externe Präsenz verbessert werden können, um die Markensichtbarkeit in der KI-Suche zu erhöhen.

Zu diesen Optimierungen gehören Fehlerbehebungen auf der Seite (Hinzufügen strukturierter Inhalte, Kanoniken oder Zusammenfassungen), technische Anpassungen (Aufheben der Blockierung von KI-Crawlern oder Beheben von Fehlern) und die Beeinflussung von Inhalten auf autoritativen Websites von Drittanbietern. Wenn Sie diese Optimierungsmöglichkeiten berücksichtigen, wird Ihre Marke genau repräsentiert und mit höherer Wahrscheinlichkeit in generativen Antworten zitiert.

<!--![Optimization opportunities](/help/dashboards/assets/oport.png)-->

## Dashboard „Möglichkeiten“

Die im Dashboard dargestellten Optimierungsmöglichkeiten werden basierend auf Player-Lücken, Trend-Themen und Leistungsdaten priorisiert und als Liste dargestellt. Sie können über das Suchfeld nach einer bestimmten Möglichkeit suchen. Außerdem werden Möglichkeiten nach Tags gruppiert und Sie können direkt auf ein Tag klicken, um alle unter diesem Tag gruppierten Möglichkeiten anzuzeigen.

Wenn Sie auf **Details** klicken, wird ein separates Fenster geöffnet, in dem weitere Informationen und zusätzliche Anleitungen bereitgestellt werden.

## Unterstützte Möglichkeiten

Nachfolgend finden Sie eine Tabelle der derzeit unterstützten Möglichkeiten:

| Möglichkeit | Typ | Identifizierte Probleme | Korrekturvorschläge |
|---------|----------|----------|----------|
| [Hinzufügen LLM-freundlicher Zusammenfassungen](/help/dashboards/opportunities/add-llm-friendly-summaries.md) | Inhalt (Onsite) | Identifiziert Seiten mit hohem Traffic, denen prägnante Zusammenfassungen und strukturierte Kernaussagen auf Seiten- oder Abschnittsebene fehlen, was es AI Agents erschwert, diese zu erfassen und Markenaussagen zu interpretieren. Zeigt betroffene URLs an und wo Zusammenfassungen empfohlen werden. | Überprüfen Sie KI-generierte Zusammenfassungen und Kernpunkte, die auf vorhandenen Inhalten basieren, und stellen Sie diese mit „Optimize at Edge“ am CDN-Edge bereit, damit AI Agents einen klareren, leicht erfassbaren Kontext erhalten. |
| [Hinzufügen relevanter häufig gestellter Fragen](/help/dashboards/opportunities/add-relevant-faqs.md) | Inhalt (Onsite) | Identifiziert Seiten mit hohem Traffic, denen auf Ihren Prompt-Satz abgestimmte, strukturierte Inhalte zu häufig gestellten Fragen fehlen, was es AI Agents erschwert, Benutzerfragen Ihren Seiten zuzuordnen. Zeigt betroffene URLs an und wo häufig gestellte Fragen empfohlen werden. | Überprüfen Sie KI-generierte, auf die Absicht abgestimmte Inhalte zu häufig gestellten Fragen, die auf vorhandenem Seitenmaterial basieren, und stellen Sie diese mit „Optimize at Edge“ am CDN-Edge bereit, damit AI Agents einen klareren Kontext zu häufig gestellten Fragen erhalten. |
| [Hinzufügen von Zusammenfassungen von Multimedia-Transkripten](/help/dashboards/opportunities/add-multimedia-transcript-summaries.md) | Inhalt (Onsite) | Identifiziert Seiten, bei denen Schlüsselinformationen in Videos oder anderen Medien eingebettet sind, ohne dass maschinenlesbare Transkripte oder Zusammenfassungen vorliegen. Dies erschwert es AI Agents, diese Inhalte zu verwenden. Zeigt betroffene URLs und empfohlenen Text an. | Überprüfen Sie KI-generierte Transkript-Zusammenfassungen, die auf den Medien und der Seite basieren, und stellen Sie diese mit „Optimize at Edge“ am CDN-Edge bereit, damit AI Agents maschinenlesbaren Text erhalten (z. B in der Nähe des relevanten Videos). |
| [Durch robots.txt blockierter Traffic](/help/dashboards/opportunities/traffic-blocked-by-robots.md) | Technische GEO | Analysiert die robots.txt-Datei auf Regeln, die AI Agents selektiv von Inhalten ausschließen, die ansonsten öffentlich zugänglich sind. Meldet betroffenen URLs und blockierten Agents. | Aktualisieren Sie die robots.txt-Datei, um den Zugriff für unterstützte KI-Crawler bei Bedarf zuzulassen. |
| [Fehler im Zusammenhang mit Agent-basiertem Traffic](/help/dashboards/opportunities/agentic-traffic-errors.md) | Technische GEO | Überwacht CDN-Protokolle auf 404-, 403- und 5xx-Fehlerantworten, die an AI Agents zurückgegeben werden. Meldet betroffene URLs und die Gesamtanzahl der fehlerhaften Treffer. | Korrigieren Sie fehlerhafte Links, aktualisieren Sie Berechtigungen und beheben Sie Server-seitige Probleme, sodass wichtige Inhalte 200-Antworten zurückgeben. |
| [Vereinfachen komplexer Inhalte](/help/dashboards/opportunities/simplify-complex-content.md) | Inhalt (Onsite) | Identifiziert Seiten mit hohem Traffic, bei denen dichter oder komplexer Text unter den Schwellenwerten für die Lesbarkeit liegt, was es für AI Agents erschwert, Schlüsselinformationen zu interpretieren. Zeigt betroffene URLs an und wo vereinfachter Text empfohlen wird. | Überprüfen Sie KI-generierten, verbesserten Text, der auf bestehenden Seiteninhalten basiert, und stellen Sie diesen mit „Optimize at Edge“ am CDN-Edge bereit, damit AI Agents klarere, leicht erfassbare Passagen erhalten. |
| [Content-Sichtbarkeit wiederherstellen](/help/dashboards/opportunities/recover-content-visibility.md) | Technische GEO | Kennzeichnet Seiten, auf denen kritische Inhalte vor AI Agents verborgen sind. Zeigt betroffene URLs und erwartete Inhalte an, die sichtbar gemacht werden können. | Rendern Sie die Seiten mit „Optimize at Edge“ auf der CDN-Ebene vorab, damit mehr Inhalt für AI Agents ohne JavaScript-Ausführung verfügbar ist. |
| [Hinzufügen von Inhaltsverzeichnissen](/help/dashboards/opportunities/add-table-of-contents.md) | Technische GEO | Erkennt Seiten, denen eine klare strukturelle Organisation oder Orientierung bietende Überschriften fehlen, was es AI Agents erschwert, Inhalte zu analysieren und Benutzeranfragen zuzuordnen. Zeigt betroffene URLs an und wo ein strukturiertes Inhaltsverzeichnis empfohlen wird. | Überprüfen Sie das vorgeschlagene strukturierte Inhaltsverzeichnis mit über Anker verknüpften Überschriften, die die Hauptabschnitte der Seite widerspiegeln, und stellen Sie es mit „Optimize at Edge“ am CDN-Edge bereit, sodass ein Inhaltsverzeichnis in das HTML eingefügt wird. Dies verbessert die Seitenstruktur, damit Modelle relevante Abschnitte einfacher extrahieren, zuordnen und zitieren können. |
| [Wikipedia-Analyse](/help/dashboards/opportunities/wikipedia-analysis.md) | Offsite | Analysiert die Wikipedia-Seite Ihres Unternehmens im Vergleich zur Branchenkonkurrenz hinsichtlich Referenzen, Abschnitten, Inhaltslänge, Bildern und Vollständigkeit der Infobox. Ermittelt konkrete Lücken, bei denen Ihre Seite unter Branchen-Benchmarks fällt. | Lesen Sie die KI-generierten strategischen Empfehlungen, um Ihre Wikipedia-Präsenz zu verbessern, unter anderem durch Hinzufügen von Referenzen, Anreichern der Infobox, Erweitern von Abschnitten und Verbessern der Artikelqualität. |
| [Analyse der Sichtbarkeit und Reputation zitierter YouTube-Quellen](/help/dashboards/opportunities/youtube-sentiment-analysis.md) | Offsite, Social Media und Community | Analysiert YouTube-Videos, die von KI-Engines für Ihr Prompt-Set zur Markenpräsenz zitiert werden. Diese Möglichkeit misst, wie Ihre Marke erwähnt, dargestellt und mit anderen Marken auf dem Markt über Markenerwähnung, Sentiment, Share of Voice und wiederkehrende Themen verglichen wird. Wird nur angezeigt, wenn YouTube-Videos als Zitate erkannt werden. | Überprüfen Sie priorisierte Empfehlungen, um zu stärken, wie Ihre Marke in den Videos, die die KI zitiert, mit vorgeschlagenen Aktionen und den verantwortlichen Teams angezeigt wird. |
| [Analyse der Sichtbarkeit und Reputation zitierter Reddit-Quellen](/help/dashboards/opportunities/reddit-sentiment-analysis.md) | Offsite, Social Media und Community | Analysiert Reddit-Threads, die von KI-Engines für Ihr Prompt-Set zur Markenpräsenz zitiert werden. Diese Möglichkeit misst, wie Ihre Marke erwähnt, dargestellt und mit anderen Marken auf dem Markt über Markenerwähnung, Sentiment, Share of Voice und wiederkehrende Themen verglichen wird. Erscheint nur, wenn Reddit-Threads als Zitate erkannt werden. | Überprüfen Sie priorisierte Empfehlungen, um zu stärken, wie Ihre Marke in den von der KI zitierten Videos angezeigt wird, einschließlich empfohlener Maßnahmen und der zuständigen Teams. |
| [Zitierte LinkedIn-Sichtbarkeits- und Reputationsanalyse](/help/dashboards/opportunities/linkedin-sentiment-analysis.md) | Offsite, Social Media und Community | Analysiert LinkedIn-Beiträge und -Artikel, die von KI-Engines für das Markenpräsenz-Eingabeaufforderungsset zitiert werden. Diese Möglichkeit misst, wie Ihre Marke erwähnt, dargestellt und mit anderen Marken auf dem Markt über Markenerwähnung, Sentiment, Share of Voice und wiederkehrende Themen verglichen wird. Erscheint nur, wenn LinkedIn-Beiträge oder -Artikel als Zitate erkannt werden. | Überprüfen Sie priorisierte Empfehlungen, um zu stärken, wie Ihre Marke in den von der KI zitierten Beiträgen angezeigt wird, mit empfohlenen Aktionen und den verantwortlichen Teams. |
| [Analyse der Sichtbarkeit und Reputation zitierter Web-Quellen](/help/dashboards/opportunities/cited-sentiment-analysis.md) | Offsite, Social Media und Community | Analysiert die Web-Seiten, die KI-Engines am häufigsten für Ihr Prompt-Set zur Markenpräsenz zitieren. Es wird geprüft, ob diese Seiten Ihre Marke umfassend und positiv darstellen und wo Sie Zitate entweder korrigieren, verbessern oder verdienen können. Bewertet Markenerwähnung, Share of Voice und wiederkehrende Themen auf den von höchster Autorität zitierten Seiten. | Überprüfen Sie priorisierte Empfehlungen, um zu stärken, wie Ihre Marke auf den von der KI zitierten Seiten angezeigt wird, einschließlich empfohlener Maßnahmen und der zuständigen Teams. |
| [Produktkatalog anreichern](/help/dashboards/opportunities/enrich-product-catalog.md) | Inhalte (Onsite), Adobe Commerce | Identifiziert Commerce-Katalogprodukte, deren Namen oder Beschreibungen zu generisch, technisch kompakt oder zweideutig sind, als dass LLMs sie interpretieren könnten. Zeigt ausgewertete PDPs, den Kontext des Agent-basierten Traffics sowie KI-generierte narrative Anreicherungen an. | Überprüfen und bearbeiten Sie vorgeschlagene Produktnamen und -beschreibungen und stellen Sie dann Optimierungen bereit, um Aktualisierungen direkt in Ihrem Adobe Commerce-Katalog zu veröffentlichen (mit Rollback über „Korrigierte Vorschläge“). |
| [Anreichern von Produktdetailseiten](/help/dashboards/opportunities/enrich-product-detail-pages.md) | Technische GEO, Adobe Commerce | Vergleicht für Adobe Commerce-Storefronts die vollständigen Katalogdaten mit den Daten, auf die AI Agents auf der jeweiligen Produktdetailseite zugreifen können. Zeigt Produktdetailseiten auf, bei denen Varianten, Spezifikationen, Attribute und zugehörige Katalogfelder im für Agents sichtbaren HTML fehlen, priorisiert nach Agent-basiertem Traffic. | Hebt wiederherstellbare Kataloginformationen hervor, die in der Agent-Ansicht fehlen, und erläutert, warum diese für die LLM-gestützte Produktsuche wichtig sind; Bereitstellung mit „Optimize at Edge“, um Agent-basiertem Traffic am CDN-Edge eine vollständig vorab gerenderte, KI-freundliche HTML-Momentaufnahme bereitzustellen, sodass AI Agents umfangreichen Produktkontext aus Ihrem Katalog erhalten, ohne dass CMS- oder Katalogänderungen erforderlich sind. |
| [H1- und Meta-Tags](/help/dashboards/opportunities/h1-meta-tags.md) | Inhalt (Onsite) | kennzeichnet Seiten, bei denen im Zusammenhang mit ihrer Überschrift H1 der größte Verbesserungsbedarf besteht. Dabei werden verschiedene Aspekte überprüft, z. B. Seitentitel, Metabeschreibung, fehlende Tags, zu lange oder zu kurze Tags, Fehlen eines primären Keywords oder Seiten, die mehrere H1s enthalten. Zeigt die betroffenen URLs, das aktuelle Ranking und den Agent-Traffic an. | Überprüfen und bearbeiten Sie KI-generierte Neuschreibungen der H1-, Titel- und Meta-Beschreibungen und stellen Sie sie dann an der Quelle in AEM as a Cloud Service oder Edge Delivery Services bereit. |
| [Inhalt frisch](/help/dashboards/opportunities/content-freshness.md) | Inhalt (Onsite) | kennzeichnet veraltete informative Blog-Posts, deren letztes echtes Update älter als 90 Tage ist, was ihre Such-Ranglisten reduzieren kann und wie oft KI-Antwort-Engines sie zitieren. Zeigt betroffene URLs, Primärschlüsselwörter und aktuelle Rankings an. | Überprüfen und bearbeiten Sie KI-generierte Aktualisierungen des einleitenden Absatzes, einschließlich des Primärschlüsselworts und eines entsprechenden Produkt-Links, und stellen Sie sie dann an der Quelle auf AEM as a Cloud Service bereit. |

## Arbeitsbereich „Möglichkeiten“

Sobald Sie sich entscheiden, eine Möglichkeit zu nutzen,
Im [Arbeitsbereich „Möglichkeiten“](/help/dashboards/opportunities/opportunity-workspace.md) können Sie die daraus resultierende Optimierungsinitiative planen, umsetzen und nachverfolgen. Hier werden verwandte Möglichkeiten zusammengefasst, sodass Sie mit der Engine zur Wirkungsmessung die Eigentümerschaft zuweisen, den Fortschritt überwachen und Ergebnisse messen können.

## Automatische Optimierung {#auto-optimization}

Die automatische Optimierung ermöglicht die Bereitstellung empfohlener Optimierungen mit einem Klick und reduziert so den manuellen Aufwand und die Time-to-Value. Optimierungen können entweder an der Inhaltsquelle oder am CDN-Edge angewendet werden. Die Edge-basierte automatische Optimierung ist derzeit für ausgewählte Möglichkeiten als Early Access verfügbar. Weitere Informationen finden Sie auf der Seite [Optimize at Edge](/help/dashboards/optimize-at-edge/overview.md).

<!--
### Recover Content Visibility Opportunity {#recover-contet}

As stated above, the content visibility opportunity, flags pages where key content is lost for AI agents due to client-side rendering. For each identified page, it shows you exactly which content is missing from the AI agent view, helping you pinpoint visibility gaps. It's also supported by an edge-based pre-rendering capability that can serve more HTML content to agentic traffic without requiring Content Management System (CMS) changes. This functionality is currently in Early Access and requires setup from the Adobe Brand Visibility team. Please contact `llmo-at-edge@adobe.com` to activate the content visibility opportunity.
-->

### Weitere Tools

Die [LLM-Sichtbarkeitsprüfung](https://chromewebstore.google.com/detail/is-your-webpage-citable/jbjngahjjdgonbeinjlepfamjdmdcbcc)
ist eine Chrome-Erweiterung, mit der Sie genau sehen können, auf welche Teile Ihrer Web-Seiteninhalte LLMs zugreifen können und was ihnen verborgen bleibt. Dieses Tool wurde als kostenloses und eigenständiges Diagnose-Tool entwickelt und erfordert keine Produktlizenz oder Einrichtung. Mit einem einzigen Klick können Benutzende die Maschinenlesbarkeit jeder Site bewerten und vergleichen, was AI Agents angezeigt wird und was menschlichen Benutzenden angezeigt wird. Außerdem bietet das Tool eine Schätzung, in welchem Umfang Inhalte mithilfe von Adobe Brand Visibility sichtbar gemacht werden könnten.

<!--
| Detect Missing Hreflang | Content (Onsite)| Flags pages missing hreflang attributes. Provides affected URLs and expected coverage by language/region.| Implement hreflang tags to indicate correct localized versions. |
| Detect Missing Canonicals | Content (Onsite) | Scans for pages without canonical tags or with conflicting tags. Lists affected URLs and duplicates. | Add canonical tags pointing to the preferred version of each page. Ensure consistent usage across variants. |
-->
