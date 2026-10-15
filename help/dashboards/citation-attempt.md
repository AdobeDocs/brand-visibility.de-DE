---
title: Zitierungsversuch
description: Erfahren Sie, wie Vorschläge für Zitierungsversuche Ihnen dabei helfen, Lücken in der Prompt-Bibliothek zu identifizieren, indem Sie Prompts für Seiten empfehlen, die KI-Systeme bereits zitieren.
source-git-commit: ec95f76ba93fe891f748a03772e2bda206c3fd6a
workflow-type: tm+mt
source-wordcount: '433'
ht-degree: 100%
---

# Zitierungsversuch

Vorschläge für Zitierungsversuche helfen Ihnen, Lücken in Ihrer Prompt-Bibliothek zu identifizieren, indem Sie Prompts für Seiten empfehlen, auf die KI-Systeme bereits als potenzielle Zitierungsquellen zugreifen.

Anstatt manuell zu entscheiden, welche Prompts verfolgt werden sollen, analysiert Adobe Brand Visibility die Aktivität des Zitierungsversuchs über das Dashboard „Agent-basierter Traffic“, um Seiten zu identifizieren, die bereits für KI-Systeme relevant sind. Anschließend werden Prompt-Vorschläge generiert, die auf dem Inhalt dieser Seiten basieren. So können Sie Ihre Prompt-Abdeckung dort erweitern, wo es am wichtigsten ist.

## Funktionsweise von Vorschlägen für Zitierungsversuche {#how-it-works}

Adobe Brand Visibility generiert mithilfe eines vierstufigen Workflows Vorschläge für Zitierungsversuche.

### Ermitteln von Seiten mit hohen Signalwerten {#identify-high-signal-pages}

Adobe Brand Visibility analysiert die Aktivität des Zitierungsversuchs, um Seiten zu identifizieren, auf die KI-Systeme beim Generieren von Antworten durchgängig als potenzielle Quellen zugreifen.

Anstatt die Aktivität von einem einzigen Zeitpunkt aus zu betrachten, konzentriert sich die Analyse auf Seiten, die im Laufe der Zeit eine konsistente Zitierungsaktivität zeigen, sodass sichergestellt ist, dass Vorschläge auf einer aussagekräftigen KI-Interaktion basieren.

### Analysieren des Seiteninhalts {#analyze-page-content}

Für jede qualifizierte Seite analysiert Adobe Brand Visibility den Seiteninhalt, um Folgendes zu verstehen:

* Worum es auf der Seite geht.
* Den Typ des Inhalts, z. B. ein Produkt, eine Ressource, ein Support oder eine Hub-Seite.
* Die primäre Absicht der Benutzenden, auf die die Seite eingehen soll.

Diese Informationen helfen dabei, Prompts zu generieren, die den Zweck und den Inhalt der Seite genau widerspiegeln.

### Überprüfen der bestehenden Prompt-Abdeckung {#check-existing-coverage}

Bevor Sie neue Vorschläge generieren, vergleicht Adobe Brand Visibility jede Seite mit Ihrer bestehenden Prompt-Bibliothek.

Wenn die Seite bereits durch eine oder mehrere konfigurierte Prompts angemessen dargestellt wird, werden keine neuen Vorschläge generiert. Seiten, die nicht ausreichend abgedeckt sind, werden als Abdeckungslücken identifiziert und können für neue Prompt-Vorschläge infrage kommen.

### Generieren von Prompt-Vorschlägen {#generate-prompt-suggestions}

Für jede Abdeckungslücke generiert Adobe Brand Visibility Prompts, die auf dem Inhalt der Seite und der vorgesehenen Zielgruppe basieren.

Für die generierten Prompts gilt Folgendes:

* Ihnen liegt der Inhalt der Seite zugrunde.
* Sie wurden auf Qualität und Relevanz geprüft.
* Sie wurden überprüft, um doppelte oder zu ähnliche Prompts zu entfernen.
* Sie sind mit der entsprechenden Kategorie und dem Thema oder der Unterkategorie getaggt.
* Sie werden von einer Erläuterung begleitet, in der beschrieben ist, warum der Prompt empfohlen wurde.

## Überprüfen von Vorschlägen für Zitierungsversuche {#review-suggestions}

Navigieren Sie zu **Prompt-Verwaltung** > **Prompt-Strategie** und wählen Sie den Filter **Zitierungsversuch** aus.

Die Vorschläge sind nach Abdeckungslücke gruppiert und umfassen Folgendes:

* Eine Zusammenfassung, die erklärt, warum die Empfehlung generiert wurde.
* Die Ziel-URL.
* Einen oder mehrere vorgeschlagene Prompts.
* Unterstützende Metadaten, einschließlich:
  * Kategorie
  * Thema
  * Markt
  * Absicht
  * Markenhinweis
  * Begründung

Die Überlegung hilft bei der Erklärung, warum Adobe Brand Visibility die Ziel-URL für die Prompt-Generierung ausgewählt hat.

![Warteschlange der Prompt-Strategie gefiltert nach Zitierungsversuch, mit einer Abdeckungslückenkarte mit Zielgruppen-URL und Begründungsspalte](/help/dashboards/assets/citation-attempt-suggestions.png)
