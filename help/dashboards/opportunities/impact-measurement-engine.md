---
title: Engine zur Wirkungsmessung
description: Erfahren Sie, wie die Engine zur Wirkungsmessung die über den Arbeitsbereich „Möglichkeiten“ bereitgestellten Auswirkungen von Optimierungen in der Praxis validiert.
source-git-commit: a3f5600ea4cd3644b6210c9594eb0fa25c512f9e
workflow-type: tm+mt
source-wordcount: '813'
ht-degree: 69%
---

# Engine zur Wirkungsmessung

Die Engine zur Wirkungsmessung validiert, ob eine Optimierung, die über den Arbeitsbereich „Möglichkeiten“ bereitgestellt wird, Ihre KI-Sichtbarkeit tatsächlich verbessert hat, indem sie eine bereitgestellte Empfehlung in ein messbares, verifiziertes Ergebnis verwandelt hat.

Für unterstützte Opportunity-Typen wie **Content-Sichtbarkeit wiederherstellen, Inhaltsverzeichnis hinzufügen und LLM-freundliche Zusammenfassungen hinzufügen** misst die Impact Measurement-Engine automatisch die Optimierungsleistung und zeigt die wichtigsten Ergebnisse in Opportunity Workspace auf. Wenn eine geeignete Optimierung bereitgestellt wird, führt Adobe Brand Visibility Folgendes aus:

1. Erfasst die Grundleistung vor der Bereitstellung der Optimierung.
1. Stellt die Optimierung für die ausgewählten URLs bereit.
1. Misst die Leistung über einen festen Evaluierungszeitraum.
1. Vergleicht die Ergebnisse vor und nach der Optimierung.
1. Erzeugt eine Auswirkungsanalyse im Arbeitsbereich „Möglichkeiten“.

Dieser Workflow bietet ein durchgängiges Optimierungserlebnis – von der Empfehlung bis hin zur messbaren Wirkung – bei minimalem manuellen Aufwand. [Sehen Sie sich die exemplarische Vorgehensweise &#x200B;](https://experienceleague.adobe.com/de/docs/brand-visibility-learn/tutorials/measurement/how-does-the-impact-measurement-engine-work).

![Strategiekarte im Arbeitsbereich „Möglichkeiten“ mit den wichtigsten Ergebnissen und dem Optimierungsprozess für eine abgeschlossene Strategie des Typs „Content-Sichtbarkeit wiederherstellen“](/help/dashboards/opportunities/assets/impact-measurement-engine-overview.png)

![Leistungszusammenfassung mit Werten für Baseline, Nachoptimierung und Änderung zusammen mit einem Diagramm zur Entwicklung der Zitierungsrate](/help/dashboards/opportunities/assets/impact-measurement-engine-performance-summary.png)

![Detailanalyse mit Metriken zur Content-Sichtbarkeit und Aufschlüsselung der Prompt-Leistung](/help/dashboards/opportunities/assets/impact-measurement-engine-detailed-analysis.png)

![Tabelle der URLs mit der besten Leistung und Aufschlüsselung der neu zitierten URLs nach Plattform](/help/dashboards/opportunities/assets/impact-measurement-engine-top-url-performers.png)

## Häufig gestellte Fragen

**Wie viel Zeit benötigen Optimierungsmessungen?**

Experimente zur Wiederherstellung der Content-Sichtbarkeit sind in der Regel nach ca. zwei Wochen abgeschlossen. Während dieser Zeit bewertet die Engine zur Wirkungsmessung kontinuierlich die bereitgestellte Optimierung, bevor die Auswirkungsanalyse generiert wird.

**Wie sollte ich URLs für die Optimierung auswählen?**

Für aussagekräftige Ergebnisse empfehlen wir, mindestens 20 URLs aus dem Filter *URLs mit hohem Potenzial* in jeder -Bereitstellung einzuschließen. Der Filter *URLs mit hohem Potenzial* identifiziert Seiten, die am ehesten von der Optimierung profitieren. Für die Option „Content-Sichtbarkeit wiederherstellen“ sind dies Seiten, die AI Agents nur schwer lesen können und die über ausreichend Agent-basierten Traffic für eine zuverlässige Messung verfügen.

Eine größere Stichprobe trägt dazu bei, die natürliche Variabilität von KI-Reaktionen zu berücksichtigen, und liefert zuverlässigere Ergebnisse. Kundinnen und Kunden mit Testversion empfehlen wir, die maximal 50 URLs möglichst in einer einzigen Bereitstellung bereitzustellen.

**Muss ich den Filter „URLs mit hoher Wirkung“ verwenden, um Optimierungen bereitzustellen?**

Nein. Sie können beliebige Seiten optimieren. Bereitstellungen mit *URLs mit hohem Potenzial* qualifizieren sich jedoch eher für die Auswirkungsmessung und liefern aussagekräftige Ergebnisse.

**Wie misst die Engine zur Wirkungsmessung die Optimierung?**

Wenn Sie eine unterstützte Möglichkeit wie „Content-Sichtbarkeit wiederherstellen“ bereitstellen, generiert die Engine zur Wirkungsmessung automatisch einen dedizierten Satz von Mess-Prompts, die auf die ausgewählten URLs zugeschnitten sind. Diese Eingabeaufforderungen messen die aktuelle Leistung der Seiten, bevor sie optimiert werden, und werden dann während des Zeitraums nach der Optimierung erneut ausgeführt, um Änderungen in KI-Antworten zu quantifizieren.

**Wo kann ich die Mess-Prompts anzeigen? Werden diese auf mein Prompt-Kontingent angerechnet?**

Für das Experiment verwendete Mess-Prompts sind in der entsprechenden Strategie in Arbeitsbereich „Möglichkeiten“ verfügbar. Diese Prompts werden speziell für das Experiment erstellt und bleiben nur während des Messzeitraums aktiv.

Um eine unvoreingenommene Bewertung sicherzustellen, werden diese von Ihrer Eingabeaufforderungsbibliothek getrennt aufbewahrt, nicht auf Ihr Eingabeaufforderungskontingent angerechnet und werden nach Ablauf des Messzeitraums automatisch eingestellt. Dadurch wird sichergestellt, dass Ihre fortlaufenden Markenpräsenzmetriken von den Experimenten nicht beeinflusst werden.

**Welche Erkenntnisse bietet die Engine zur Wirkungsmessung?**

Bei unterstützten Opportunitys meldet die Impact Measurement-Engine in erster Linie Änderungen der Zitationsrate zusammen mit zusätzlichen Einblicken wie leistungsstärksten URLs, neu zitierten URLs und Eingabeaufforderungen, die eine verbesserte Leistung zeigten. Diese Erkenntnisse sind in der entsprechenden im Arbeitsbereich „Möglichkeiten“ erstellten Strategie verfügbar.

**Bietet die Auswirkungsanalyse Erkenntnisse zu jeder URL in der Bereitstellung?**

Nein. Jede ausgewählte Seite wird optimiert. Die Engine zur Wirkungsmessung kann jedoch nur Seiten messen, die über ausreichende Daten verfügen, um zuverlässige Ergebnisse zu liefern. Bei der Analyse wird eine repräsentative Teilmenge Ihrer bereitgestellten URLs verwendet, um die Gesamtwirkung der Optimierung widerzuspiegeln.

**Könnte die Saisonabhängigkeit die Analyseergebnisse beeinflussen?**

Nein. Die Engine zur Wirkungsmessung bewertet einen festen Satz von Mess-Prompts vor und nach der Bereitstellung und ermöglicht so einen Vergleich unter gleichen Bedingungen. Während die Saisonabhängigkeit Metriken wie den Website-Traffic oder die Beliebtheit der Seite beeinflussen kann, hat sie keinen Einfluss auf die Zitierungsrate oder die Verbesserungen der Content-Sichtbarkeit, die von der Wirkungsanalyse gemeldet wurden.

**Warum wird für meine Bereitstellung keine Wirkungsanalyse angezeigt?**

Die Wirkungsanalyse wird nur für geeignete Bereitstellungen generiert. Um qualifiziert zu sein, sollte eine Bereitstellung:

* Schließen Sie mindestens 20 URLs aus dem Filter *URLs mit hohem Potenzial* in eine einzelne -Bereitstellung ein.
* Eine unterstützte Opportunity finden, z. B. Wiederherstellen der Content-Sichtbarkeit, Hinzufügen des Inhaltsverzeichnisses und Hinzufügen von LLM-freundlichen Zusammenfassungen.

Wenn diese Kriterien nicht erfüllt sind, werden Ihre Seiten weiterhin optimiert, aber die entsprechende Strategie mit Wirkungsanalyse wird möglicherweise nicht in Opportunity Workspace generiert.

**Kann ich meine Seiten während des Messzeitraums bearbeiten?**

Es wird empfohlen, während des Messzeitraums zusätzliche Inhaltsänderungen an den Seiten zu vermeiden, die in der Bereitstellung enthalten sind. Wenn Sie diese Seiten unverändert lassen, können Sie sicherstellen, dass jede gemessene Verbesserung mit Sicherheit der bereitgestellten Optimierung zugeschrieben werden kann.
