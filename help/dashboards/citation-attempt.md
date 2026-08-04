---
title: Zitierungsversuch
description: Erfahren Sie, wie Vorschläge für Zitierversuche Ihnen dabei helfen, Lücken in der Eingabeaufforderungsbibliothek zu identifizieren, indem Sie Eingabeaufforderungen für Seiten empfehlen, die KI-Systeme bereits zitieren.
source-git-commit: ec95f76ba93fe891f748a03772e2bda206c3fd6a
workflow-type: tm+mt
source-wordcount: '433'
ht-degree: 2%

---


# Zitierungsversuch

Vorschläge für Zitationsversuche helfen Ihnen, Lücken in Ihrer Eingabeaufforderungsbibliothek zu identifizieren, indem Sie Aufforderungen für Seiten empfehlen, auf die KI-Systeme bereits als potenzielle Zitationsquellen zugreifen.

Anstatt manuell zu entscheiden, welche Eingabeaufforderungen verfolgt werden sollen, analysiert Adobe Brand Visibility die Aktivität des Zitierversuchs über das Dashboard für den Agentenverkehr, um Seiten zu identifizieren, die bereits für KI-Systeme relevant sind. Anschließend werden Eingabeaufforderungsvorschläge generiert, die auf dem Inhalt dieser Seiten basieren. So können Sie Ihre Eingabeaufforderungsabdeckung dort erweitern, wo es am wichtigsten ist.

## Funktionsweise von Vorschlägen für Zitierversuche {#how-it-works}

Adobe Brand Visibility generiert mithilfe eines vierstufigen Workflows Vorschläge für Zitierversuche.

### Identifizieren von Seiten mit hohem Signal {#identify-high-signal-pages}

Adobe Brand Visibility analysiert die Aktivität des Zitierversuchs, um Seiten zu identifizieren, auf die KI-Systeme beim Generieren von Antworten durchgängig als potenzielle Quellen zugreifen.

Anstatt sich die Aktivität von einem einzigen Zeitpunkt aus anzusehen, konzentriert sich die Analyse auf Seiten, die im Laufe der Zeit eine konsistente Zitataktivität zeigen, sodass sichergestellt ist, dass Vorschläge auf einer aussagekräftigen KI-Interaktion basieren.

### Analysieren des Seiteninhalts {#analyze-page-content}

Für jede qualifizierte Seite analysiert Adobe Brand Visibility den Seiteninhalt, um Folgendes zu verstehen:

* Worum es auf der Seite geht.
* Der Typ des Inhalts, z. B. ein Produkt, eine Ressource, ein Support oder eine Hub-Seite.
* Die Absicht des primären Benutzers, auf die die Seite antworten soll.

Diese Informationen helfen dabei, Eingabeaufforderungen zu generieren, die den Zweck und Inhalt der Seite genau widerspiegeln.

### Überprüfen der bestehenden Eingabeaufforderungsabdeckung {#check-existing-coverage}

Bevor Sie neue Vorschläge generieren, vergleicht Adobe Brand Visibility jede Seite mit Ihrer bestehenden Eingabeaufforderungsbibliothek.

Wenn die Seite bereits durch eine oder mehrere konfigurierte Eingabeaufforderungen angemessen dargestellt wird, werden keine neuen Vorschläge generiert. Seiten, die nicht ausreichend abgedeckt sind, werden als Abdeckungslücken identifiziert und können für neue sofortige Vorschläge infrage kommen.

### Eingabeaufforderungsvorschläge generieren {#generate-prompt-suggestions}

Für jede Abdeckungslücke generiert Adobe Brand Visibility Eingabeaufforderungen, die auf dem Inhalt der Seite und der vorgesehenen Zielgruppe basieren.

Die generierten Eingabeaufforderungen sind:

* Im Seiteninhalt geerdet
* Auf Qualität und Relevanz geprüft.
* Kontrollkästchen aktiviert, um doppelte oder zu ähnliche Eingabeaufforderungen zu entfernen.
* Mit der entsprechenden Kategorie und dem entsprechenden Thema oder der entsprechenden Unterkategorie versehen.
* Zusammen mit einer Erläuterung, warum die Eingabeaufforderung empfohlen wurde.

## Vorschläge für Zitierversuche überprüfen {#review-suggestions}

Navigieren Sie zu **Eingabeaufforderungsverwaltung** > **Eingabeaufforderungsstrategie** und wählen Sie den Filter **Zitierungsversuch** aus.

Die Vorschläge sind nach Abdeckungslücke gruppiert und umfassen:

* Eine Zusammenfassung, die erklärt, warum die Empfehlung generiert wurde.
* Die Ziel-URL.
* Eine oder mehrere empfohlene Eingabeaufforderungen.
* Unterstützende Metadaten, einschließlich:
  * Kategorie
  * Thema
  * Markt
  * Absicht
  * Markenhinweis
  * Begründung

Die Überlegung hilft zu erklären, warum Adobe Brand Visibility die Ziel-URL für die Erzeugung einer Eingabeaufforderung ausgewählt hat.

![Warteschlange der Aufforderungsstrategie gefiltert nach Zitierungsversuch, mit einer Abdeckungslückenkarte mit Zielgruppen-URL und Argumentationsspalte](/help/dashboards/assets/citation-attempt-suggestions.png)
