---
title: Hinzufügen von Zusammenfassungen von Multimedia-Transkripten
description: Erfahren Sie, wie Adobe Brand Visibility Seiten ermittelt, auf denen wichtige Informationen in Videos ohne maschinenlesbaren Text eingebettet sind, und wie Sie KI-generierte Transkript-Zusammenfassungen mit „Optimize at Edge“ überprüfen und bereitstellen können.
feature: Opportunities
autotag-review: '2026-07-15T16:47:13.112Z'
TQID: 'https://experienceleague.adobe.com/lsMTVS4cFaGnhZonULQE4MB31bMdkzxoKA62o4IBcz0'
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
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 606e5a712a4f501d5ff2491574b595b70fc0e177
workflow-type: tm+mt
source-wordcount: '779'
ht-degree: 100%
---

# Hinzufügen von Zusammenfassungen von Multimedia-Transkripten

>[!NOTE]
>
> **Frühzeitiger Zugriff** – „Zusammenfassung von Multimedia-Transkripten hinzufügen“ ist mit frühzeitigem Zugriff verfügbar. Verfügbarkeit, Eignung und Teile des Workflows können sich im Zuge der Weiterentwicklung dieser Funktion noch ändern. Wenden Sie sich bei Fragen zum Zugriff an Ihr Adobe-Accountteam.

Die Möglichkeit „Zusammenfassung von Multimedia-Transkripten hinzufügen“ identifiziert Seiten, auf denen wichtige Informationen in Videos oder anderen Medien enthalten sind, ohne dass Transkripte oder kurze Textzusammenfassungen vorliegen, die AI Agents lesen können. Damit werden **KI-generierte Transkriptzusammenfassungen** eingeführt, die auf dem Medium sowie dem umgebenden Seitenkontext basieren. Sie helfen dabei, wichtige Markeninformationen wiederherzustellen, die andernfalls verloren gingen, indem Multimedia-Inhalte für AI Agents verständlich gemacht werden.

Für jede betroffene URL können Sie den vorgeschlagenen **Inhalts-Patch**, die **Implementierungsdetails** (z. B. Ziel-CSS-Auswahl und -Vorgang) sowie die **Begründung** überprüfen und anschließend mit [Optimize at Edge](/help/dashboards/optimize-at-edge/overview.md) bereitstellen, sodass Agent-basierter Traffic das angereicherte HTML erhält, ohne das Änderungen am Content-Management-System (CMS) erforderlich sind.

## Wie das Problem dadurch gelöst wird

Fehlerbehebungen werden mithilfe von [Optimize at Edge](/help/dashboards/optimize-at-edge/overview.md) angewendet, was:

- Eine vorgerenderte HTML-Momentaufnahme für AI Agents bereitstellt.
- Die Seite im abgerufenen HTML um den Text der Transkriptzusammenfassung anreichert (z. B. in der Nähe des relevanten Inline-Videos).
- Auf CDN-Ebene funktioniert (keine Änderungen am CMS).
- Ausschließlich für KI gilt – ohne Auswirkungen auf menschliche Kundschaft oder SEO-Bots.
- Wird in wenigen Minuten bereitgestellt und ist über die Adobe Brand Visibility-Schnittstelle **vollständig reversibel**.

## Funktionsweise

Adobe Brand Visibility kennzeichnet auf Basis Ihrer Konfiguration und der Seitenstruktur Seiten mit hohem Traffic, auf denen maschinenlesbarer Text für eingebettete Medien fehlt. Betroffene URLs werden in der Tabelle **URLs mit Vorschlägen** auf der Registerkarte **Aktuelle Vorschläge** angezeigt, wo Sie eine Zeile erweitern können, um jeden **Inhalts-Patch**, seine Anwendung und die Gründe für die Empfehlung zu überprüfen.

Für jede Seite haben Sie folgende Möglichkeiten:

**Multimedia-Zusammenfassung** – Strukturierte Zusammenfassungen auf Basis von Videoinhalten.
**Vorschau** – Vorher-Nachher-Vergleich der Seite.

![URLs mit Vorschlägen auf der Registerkarte „Aktuelle Vorschläge“, erweiterte Zeile mit Inhalts-Patch, Implementierungsdetails und Begründung](/help/dashboards/opportunities/assets/add-multimedia-transcript-summaries-expand.png)

In der Tabelle **URLs mit Vorschlägen** werden Seiten aufgeführt, auf denen ein Transkript- oder Zusammenfassungstext die Agent-basierte Auffindbarkeit verbessern würde. Vorschläge sind unterteilt in **Aktuelle Vorschläge**, **Korrigierte Vorschläge** und **Ignorierte Vorschläge**. Für jede URL haben Sie folgende Möglichkeiten:

- **Erweitern Sie die Zeile**, um den **Inhalts-Patch**-Text, die **Implementierungsdetails** (einschließlich des geplanten DOM-Vorgangs und der CSS-Auswahl) sowie die **Begründung** für die Änderung anzuzeigen.
- **Zeigen Sie die Vorschau** für den Vorher-Nachher-Vergleich für Agent-basierten Traffic an.
- Wählen Sie **Als korrigiert markieren** aus, wenn Sie die Möglichkeit außerhalb von Adobe Brand Visibility umgesetzt haben.
- **Ignorieren** Sie nicht relevante Vorschläge.

Sie können den Patch-Text direkt in der Zeile bearbeiten, sofern dies unterstützt wird (Stiftsymbol), und anschließend über die Kontrollkästchen der Zeile auswählen, was bereitgestellt werden soll. Die Fußzeile zeigt an, wie viele Elemente ausgewählt sind, und bietet die Optionen **Als korrigiert markieren**, **Vorschläge ignorieren** sowie **Optimierungen bereitstellen**.

### Bereitstellen der Optimierung

Wenn Sie bereit sind, in Edge zu veröffentlichen, klicken Sie auf **Optimierungen bereitstellen**. Im Dialogfeld **In Edge bereitstellen** werden die URLs, Auswahlen und Vorgänge aufgeführt, die Sie ausführen möchten. Überprüfen Sie die Liste und wählen Sie anschließend **Bereitstellen** oder **Abbrechen** aus.

![Dialogfeld „In Edge bereitstellen“ für Inhalts-Patches zur Zusammenfassung von Multimedia-Transkripten](/help/dashboards/opportunities/assets/add-multimedia-transcript-summaries-deploy-dialog.png)

Nach einer erfolgreichen Bereitstellung bestätigt **Bereitstellung abgeschlossen**, wie viele Optimierungen live geschaltet wurden. Schließen Sie das Dialogfeld und öffnen Sie **Korrigierte Vorschläge**, um den Status zu überprüfen.

![Bestätigung „Bereitstellung abgeschlossen“](/help/dashboards/opportunities/assets/add-multimedia-transcript-summaries-deploy-confirm.png)

>[!NOTE]
>
> Das Bereitstellen von Optimierungen erfordert den Abschluss des Onboarding-Prozesses „Optimize at Edge“. Falls Sie das Onboarding noch nicht abgeschlossen haben, gelangen Sie durch Klicken auf **Optimierungen bereitstellen** zum Onboarding-Prozess. Ausführliche Informationen zur Funktionsweise von „Optimize at Edge“, zu den unterstützten CDN-Anbietern und zum Onboarding-Prozess finden Sie auf der Seite [Optimize at Edge](/help/dashboards/optimize-at-edge/overview.md).

### Korrigierte Vorschläge und Live anzeigen

Auf der Registerkarte **Korrigierte Vorschläge** wird für bereitgestellte URLs in der Spalte „Status“ **Optimiert** angezeigt. Erweitern Sie eine Zeile, um die Live-**Inhalts-Patch**, die **Implementierungsdetails** und die **Begründung** zu überprüfen. Zusätzlich können Sie **Details** für Analysen oder, sofern verfügbar, **Live anzeigen** nutzen, um zu überprüfen, was Agent-basierter Traffic empfängt.

![Korrigierte Vorschläge mit dem Status „Optimiert“, erweitertem Inhalts-Patch und Rollback](/help/dashboards/opportunities/assets/add-multimedia-transcript-summaries-fixed.png)

Um ein Massen-Rollback durchzuführen, wählen Sie die optimierten Zeilen über die Kontrollkästchen aus und klicken Sie anschließend in der Kopfzeile auf **Rollback**.

![Korrigierte Vorschläge mit ausgewählten Zeilen vor dem Rollback](/help/dashboards/opportunities/assets/add-multimedia-transcript-summaries-select-in-fixed.png)

## Rollback

Falls Sie Ihre Meinung ändern, können Sie eine bereitgestellte Optimierung wieder rückgängig machen. Wählen Sie unter **Korrigierte Vorschläge** die Zeilen aus, die Sie zurücksetzen möchten, und klicken Sie anschließend auf **Rollback**.

Im Dialogfeld **Rollback** werden die Vorschläge aufgeführt, die zurückgesetzt werden, zusammen mit einer Warnung, dass bereitgestellte Optimierungen aus dem Live-Pfad für Agent-basierten Traffic entfernt werden. Bestätigen Sie die Eingabe und klicken Sie anschließend auf **Rollback** oder **Abbrechen**.

![Dialogfeld „Rollback“ mit einer Übersicht der zurückzusetzenden Vorschläge](/help/dashboards/opportunities/assets/add-multimedia-transcript-summaries-rollback-dialog.png)

Nach Abschluss des Vorgangs wird eine Zusammenfassung **Rollback erfolgreich durchgeführt** angezeigt. Schließen Sie sie, um zum Dashboard zurückzukehren.

![Rollback abgeschlossen – Rollback erfolgreich durchgeführt](/help/dashboards/opportunities/assets/add-multimedia-transcript-summaries-rollback-confirm.png)

## Ausprobieren in der Demo

Erfahren Sie in der [Frescopa-Demo](https://play.bv.now/org/demo-org) mehr über den Workflow „Zusammenfassung von Multimedia-Transkripten hinzufügen“.
