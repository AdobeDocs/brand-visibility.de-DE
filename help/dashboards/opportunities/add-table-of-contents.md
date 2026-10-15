---
title: Hinzufügen von Inhaltsverzeichnissen
description: Erfahren Sie, wie Adobe Brand Visibility Seiten mit hohem Traffic identifiziert, denen eine klare Navigationsstruktur für AI Agents fehlt, und wie Sie ein Inhaltsverzeichnis mit „Optimize at Edge“ überprüfen und bereitstellen können.
feature: Opportunities
autotag-review: '2026-07-15T16:47:42.882Z'
TQID: 'https://experienceleague.adobe.com/x-7FiZKCLMmEfm1x2lQNtfOd4su1MyGLrcAtLnjpaqw'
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
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 606e5a712a4f501d5ff2491574b595b70fc0e177
workflow-type: tm+mt
source-wordcount: '626'
ht-degree: 100%
---

# Hinzufügen von Inhaltsverzeichnissen

Die Möglichkeit zum Hinzufügen eines Inhaltsverzeichnisses identifiziert Seiten mit hohem Traffic, denen ein klares **Inhaltsverzeichnis** und eine strukturelle Orientierung fehlen, was es AI Agents erschwert, die Seite zu analysieren und Benutzerabfragen den richtigen Abschnitten zuzuordnen. Sie führt ein strukturiertes Inhaltsverzeichnis mit **über Anker verknüpften Überschriften** ein, die die Hauptabschnitte der Seite widerspiegeln. Diese Struktur hilft Agents dabei, relevante Passagen zuverlässiger zu extrahieren, zuzuordnen und zu zitieren.

Für jede betroffene URL können Sie vorgeschlagene Inhaltsverzeichniseinträge überprüfen und dann mit [Optimize at Edge](/help/dashboards/optimize-at-edge/overview.md) bereitstellen, sodass Agent-basierter Traffic einen klareren Navigationskontext erhält, ohne dass Änderungen am Content Management System (CMS) erforderlich sind.

## Wie das Problem dadurch gelöst wird

Fehlerbehebungen werden mithilfe von [Optimize at Edge](/help/dashboards/optimize-at-edge/overview.md) angewendet, was:

- Eine vorgerenderte HTML-Momentaufnahme für AI Agents bereitstellt.
- Der Seite ein Inhaltsverzeichnis hinzufügt.
- Auf CDN-Ebene funktioniert (keine Änderungen am CMS).
- Ausschließlich für KI gilt – ohne Auswirkungen auf menschliche Kundschaft oder SEO-Bots.
- Wird in wenigen Minuten bereitgestellt und ist über die Adobe Brand Visibility-Schnittstelle **vollständig reversibel**.

## Funktionsweise

Adobe Brand Visibility identifiziert Seiten mit hohem Traffic, bei denen ein **Inhaltsverzeichnis** die Navigation von AI Agents durch Überschriften und Abschnitte verbessern würde. Für jede Seite basieren die Vorschläge auf den bereits vorhandenen Überschriften, sodass das Inhaltsverzeichnis die Seitenstruktur widerspiegelt.

Betroffene URLs werden in der Tabelle **URLs mit Vorschlägen** auf der Registerkarte **Aktuelle Vorschläge** angezeigt.

Auf der Registerkarte **Aktuelle Vorschläge** haben Sie für jede URL die folgenden Möglichkeiten:

- **Erweitern Sie die Zeile**, um das vorgeschlagene Inhaltsverzeichnis zu überprüfen (aus den Überschriften der Seite analysiert und als über Anker verknüpfte Einträge dargestellt).
- **Zeigen Sie die Vorschau** für den Vorher-Nachher-Vergleich an.
- Wählen Sie **Als korrigiert markieren** aus, wenn Sie die Möglichkeit außerhalb von Adobe Brand Visibility umgesetzt haben.
- **Ignorieren** Sie nicht relevante Vorschläge.

Vorschläge sind unterteilt in **Aktuelle Vorschläge**, **Korrigierte Vorschläge** und **Ignorierte Vorschläge**, übereinstimmend mit anderen „Optimize at Edge“-Möglichkeiten.

### Bereitstellen der Optimierung

Wenn Sie bereit sind, in Edge zu veröffentlichen, wählen Sie die Inhaltsverzeichnisvorschläge aus, die Sie bereitstellen möchten. Die Fußzeile fasst zusammen, wie viele Elemente ausgewählt sind, und bietet normalerweise die Optionen **Als korrigiert markieren**, **Vorschläge ignorieren** sowie **Optimierungen bereitstellen**.

Klicken Sie auf **Optimierungen bereitstellen**. Im Dialogfeld **In Edge bereitstellen** werden die ausgewählten URLs und Optimierungsdetails aufgeführt. Überprüfen Sie die Liste und wählen Sie anschließend **Bereitstellen** oder **Abbrechen** aus.

Nach einer erfolgreichen Bereitstellung bestätigt **Bereitstellung abgeschlossen**, wie viele Optimierungen live geschaltet wurden. Schließen Sie das Dialogfeld und öffnen Sie **Korrigierte Vorschläge**, um den Status zu überprüfen.

>[!NOTE]
>
>Das Bereitstellen von Optimierungen erfordert den Abschluss des Onboarding-Prozesses „Optimize at Edge“. Falls Sie das Onboarding noch nicht abgeschlossen haben, gelangen Sie durch Klicken auf **Optimierungen bereitstellen** zum Onboarding-Prozess. Ausführliche Informationen zur Funktionsweise von „Optimize at Edge“, zu den unterstützten CDN-Anbietern und zum Onboarding-Prozess finden Sie auf der Seite [Optimize at Edge](/help/dashboards/optimize-at-edge/overview.md).

### Korrigierte Vorschläge und Live anzeigen

Auf der Registerkarte **Korrigierte Vorschläge** wird für bereitgestellte URLs in der Spalte „Status“ **Optimiert** angezeigt. Erweitern Sie eine Zeile, um das bereitgestellte Inhaltsverzeichnis zu überprüfen, verwenden Sie **Details** für Analysen, sofern verfügbar, oder klicken Sie auf **Live anzeigen**, um eine schreibgeschützte Ansicht des **aktuellen Seiteninhalts** zur Überprüfung zu öffnen (einschließlich des eingefügten **Inhaltsverzeichnisses**).

Wenn Sie ein Massen-Rollback durchführen möchten, wählen Sie die optimierten Zeilen über die Kontrollkästchen aus und klicken Sie anschließend in der Kopfzeile auf **Rollback**.

## Rollback

Falls Sie Ihre Meinung ändern, können Sie eine bereitgestellte Optimierung wieder rückgängig machen. Wählen Sie in der Ansicht **Korrigierte Vorschläge** die optimierten Zeilen aus, die Sie zurücksetzen möchten, und klicken Sie anschließend in der Kopfzeile auf **Rollback**.

Im Dialogfeld **Rollback** werden die Vorschläge aufgeführt, die zurückgesetzt werden, zusammen mit einer kurzen Warnung, dass bereitgestellte Optimierungen zurückgesetzt werden. Bestätigen Sie die Liste und klicken Sie anschließend auf **Rollback** oder **Abbrechen**.

Nach Abschluss des Vorgangs wird eine Zusammenfassung **Rollback erfolgreich durchgeführt** angezeigt. Schließen Sie sie, um zum Dashboard zurückzukehren.
