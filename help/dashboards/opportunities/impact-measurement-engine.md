---
title: Aufprallmessgerät
description: Erfahren Sie, wie die Impact Measurement-Engine die Auswirkungen von Optimierungen in der Praxis validiert, die über Opportunity Workspace bereitgestellt werden.
source-git-commit: d06acac997675bce05c7e314f9a5a3916343f065
workflow-type: tm+mt
source-wordcount: '769'
ht-degree: 0%

---


# Aufprallmessgerät

Die Impact Measurement-Engine validiert, ob eine Optimierung, die über Opportunity Workspace bereitgestellt wird, Ihre KI-Sichtbarkeit tatsächlich verbessert hat, indem sie eine bereitgestellte Empfehlung in ein messbares, verifiziertes Ergebnis verwandelt hat.

Bei unterstützten Opportunity-Typen wie &quot;**Content-Sichtbarkeit wiederherstellen** misst die Impact Measurement-Engine automatisch die Optimierungsleistung und zeigt die wichtigsten Ergebnisse in Opportunity Workspace auf. Wenn eine geeignete Optimierung bereitgestellt wird, führt Adobe Brand Visibility Folgendes aus:

1. Erfasst die Grundleistung vor der Bereitstellung der Optimierung.
1. Stellt die Optimierung für die ausgewählten URLs bereit.
1. Misst die Leistung über einen festen Evaluierungszeitraum.
1. Vergleicht die Ergebnisse vor und nach der Optimierung.
1. Erzeugt eine Auswirkungsanalyse in Opportunity Workspace.

Dieser Workflow bietet ein durchgängiges Optimierungserlebnis - von der Empfehlung bis hin zur messbaren Wirkung - bei minimalem manuellen Aufwand.

![Strategiekarte in Opportunity Workspace mit den wichtigsten Ergebnissen und dem Optimierungsprozess für eine abgeschlossene Recovery-Content-Sichtbarkeit-Strategie](/help/dashboards/opportunities/assets/impact-measurement-engine-overview.png)

![Leistungszusammenfassung mit Werten für Baseline, Nachoptimierung und Änderung zusammen mit einem Diagramm zur Entwicklung der Zitationsrate](/help/dashboards/opportunities/assets/impact-measurement-engine-performance-summary.png)

![Detailanalyse mit Content-Sichtbarkeit-Metriken und Aufschlüsselung der Eingabeaufforderung nach Leistung](/help/dashboards/opportunities/assets/impact-measurement-engine-detailed-analysis.png)

![Tabelle mit den besten URLs und Aufschlüsselung der neuen URLs nach Plattform](/help/dashboards/opportunities/assets/impact-measurement-engine-top-url-performers.png)

## Häufig gestellte Fragen

**Wie lange dauern Optimierungsmessungen?**

Wiederherstellen von Content-Sichtbarkeit-Experimenten in der Regel in etwa zwei Wochen abgeschlossen. Während dieser Zeit bewertet die Impact Measurement Engine kontinuierlich die bereitgestellte Optimierung, bevor sie die Impact-Analyse generiert.

**Wie sollte ich URLs für die Optimierung auswählen?**

Für aussagekräftige Ergebnisse empfehlen wir, mindestens 20 URLs aus dem Filter *URLs mit hoher Auswirkung* in jeder -Bereitstellung einzubeziehen. Der Filter *URLs mit hoher*&quot; identifiziert Seiten, die am ehesten von der Optimierung profitieren. Für die Recovery-Content-Sichtbarkeit sind dies Seiten, die KI-Agenten nur schwer lesen können und die über ausreichend Agentendatenverkehr für eine zuverlässige Messung verfügen.

Eine größere Stichprobengröße trägt dazu bei, die natürliche Variabilität von KI-Reaktionen zu berücksichtigen, und liefert zuverlässigere Ergebnisse. Für Testkunden empfehlen wir, die maximal 50 URLs in einer einzigen Bereitstellung bereitzustellen, sofern dies möglich ist.

**Muss ich den Filter für URLs mit hoher Auswirkung verwenden, um Optimierungen bereitzustellen?**

Nein. Sie können beliebige Seiten optimieren. Bereitstellungen mit *URLs mit hoher Auswirkung* qualifizieren sich jedoch eher für die Auswirkungsmessung und liefern aussagekräftige Ergebnisse.

**Wie misst die Impact Measurement Engine die Optimierung?**

Wenn Sie eine unterstützte Opportunity wie die Wiederherstellungs-Content-Sichtbarkeit bereitstellen, generiert die Impact Measurement-Engine automatisch einen dedizierten Satz von Messungsaufforderungen, die auf die ausgewählten URLs zugeschnitten sind. Diese Eingabeaufforderungen messen die aktuelle Leistung der Seiten, bevor sie optimiert werden, und werden dann während des Zeitraums nach der Optimierung erneut ausgeführt, um Änderungen in KI-Antworten zu quantifizieren.

**Wo kann ich die Messaufforderungen anzeigen? Werden diese für mein Prompt-Kontingent angerechnet?**

Für das Experiment verwendete Messaufforderungen sind in der entsprechenden Strategie in Opportunity Workspace verfügbar. Diese Eingabeaufforderungen werden speziell für das Experiment erstellt und bleiben nur während des Messzeitraums aktiv.

Um eine unvoreingenommene Bewertung sicherzustellen, werden sie von Ihrer Eingabeaufforderungsbibliothek getrennt aufbewahrt, nicht auf Ihr Eingabeaufforderungskontingent angerechnet und werden nach Ablauf des Messzeitraums automatisch eingestellt. Dadurch wird sichergestellt, dass Ihre fortlaufenden Markenpräsenz-Metriken von den Experimenten nicht beeinflusst werden.

**Welche Einblicke bietet die Impact Measurement Engine?**

Bei Bereitstellungen von Recover Content-Sichtbarkeit meldet die Impact Measurement-Engine hauptsächlich Änderungen an der Zitationsrate und Content-Sichtbarkeit sowie zusätzliche Einblicke wie leistungsstärkste URLs, neu zitierte URLs und Eingabeaufforderungen, die eine verbesserte Leistung zeigten. Diese Einblicke sind in der entsprechenden in Opportunity Workspace erstellten Strategie verfügbar.

**Bietet die Auswirkungsanalyse Einblicke in jede URL in der Bereitstellung?**

Nein. Jede ausgewählte Seite wird optimiert. Die Impact Measurement Engine kann jedoch nur Seiten messen, die über ausreichende Daten verfügen, um zuverlässige Ergebnisse zu liefern. Die Analyse verwendet eine repräsentative Teilmenge Ihrer bereitgestellten URLs, um die Gesamtwirkung der Optimierung widerzuspiegeln.

**Könnte die Saisonabhängigkeit die Analyseergebnisse beeinflussen?**

Nein. Die Impact Measurement Engine bewertet einen festen Satz von Messaufforderungen vor und nach der Bereitstellung und stellt so einen Vergleich zwischen Äpfeln und Äpfeln sicher. Während die Saisonabhängigkeit Metriken wie den Website-Traffic oder die Beliebtheit der Seite beeinflussen kann, hat sie keinen Einfluss auf die Zitationsrate oder die Verbesserungen der Content-Sichtbarkeit, die von der Wirkungsanalyse gemeldet wurden.

**Warum wird für meine Bereitstellung keine Auswirkungsanalyse angezeigt?**

Die Wirkungsanalyse wird nur für geeignete Bereitstellungen generiert. Um qualifiziert zu sein, sollte eine Bereitstellung:

* Schließen Sie mindestens 20 URLs aus dem Filter &quot;*URLs“*
* Für eine unterstützte Opportunity sein, z. B. Wiederherstellen einer Content-Sichtbarkeit.

Wenn diese Kriterien nicht erfüllt sind, sind Ihre Seiten weiterhin optimiert, aber es wird möglicherweise keine Folgenabschätzung erstellt.

**Kann ich meine Seiten während des Messzeitraums bearbeiten?**

Es wird empfohlen, während des Messzeitraums zusätzliche Inhaltsänderungen an den Seiten zu vermeiden, die in der Bereitstellung enthalten sind. Wenn Sie diese Seiten unverändert lassen, können Sie sicherstellen, dass jede gemessene Verbesserung mit Sicherheit der bereitgestellten Optimierung zugeschrieben werden kann.
