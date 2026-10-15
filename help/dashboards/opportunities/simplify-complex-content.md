---
title: Vereinfachen komplexer Inhalte
description: Erfahren Sie, wie Adobe Brand Visibility fehlerfrei Seiten mit hohem Traffic und textlastigen Inhalten identifiziert, die für AI Agents schwer zu interpretieren sind, und wie Sie vereinfachte Texte mit „Optimize at Edge“ überprüfen und bereitstellen können.
feature: Opportunities
autotag-review: '2026-07-15T18:04:55.581Z'
TQID: 'https://experienceleague.adobe.com/uMK9qeAGMNrtvR0TYbeg8SIOKlwKf4L5NIE9ZgsJaUw'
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
source-wordcount: '789'
ht-degree: 100%
---

# Vereinfachen komplexer Inhalte

Die Möglichkeit zum Vereinfachen komplexer Inhalte identifiziert Seiten mit hohem Traffic, auf denen dichter oder komplexer Text es AI Agents erschwert, Schlüsselinformationen zu interpretieren. Es werden klarere, besser lesbare Versionen des vorhandenen Textes bereitgestellt, während der ursprüngliche Sinn erhalten bleibt. Dies hilft Agents dabei, wichtige Informationen verlässlicher zu analysieren, zusammenzufassen und zu extrahieren.

Für jede betroffene URL können Sie Vorschläge unter **Verbesserter Text** überprüfen, sie über **Vorschau** vergleichen und sie anschließend mit [Optimize at Edge](/help/dashboards/optimize-at-edge/overview.md) bereitstellen, sodass Agent-basierter Traffic klareres HTML erhält, ohne dass Änderungen am Content-Management-System (CMS) erforderlich sind.

## Wie das Problem dadurch gelöst wird

Fehlerbehebungen werden mithilfe von [Optimize at Edge](/help/dashboards/optimize-at-edge/overview.md) angewendet, was:

- Eine vorgerenderte HTML-Momentaufnahme für AI Agents bereitstellt.
- Die für Agents sichtbare Seite so aktualisiert, dass komplexe Passagen durch **verbesserten Text**, der an die Live-Seite angepasst ist, ersetzt oder ergänzt werden.
- Auf CDN-Ebene funktioniert (keine Änderungen am CMS).
- Ausschließlich für KI gilt – ohne Auswirkungen auf menschliche Kundschaft oder SEO-Bots.
- Wird in wenigen Minuten bereitgestellt und ist über die Adobe Brand Visibility-Schnittstelle **vollständig reversibel**.

## Funktionsweise

Adobe Brand Visibility identifiziert Seiten mit hohem Agent-basiertem Traffic, deren Inhalte Schwellenwerte für die Lesbarkeit unterschreiten, und schlägt anschließend Überarbeitungen des Texts vor. Für jede Seite steht Ihnen Folgendes zur Verfügung:

**Verbesserter Text** – vereinfachter Inhalt, der auf dem basiert, was bereits auf der Seite vorhanden ist.
**Vorschau** – ein Vorher-Nachher-Vergleich für Agent-basierten Traffic.

Betroffene URLs werden in der Tabelle **URLs mit Vorschlägen** auf der Registerkarte **Aktuelle Vorschläge** angezeigt, wo Sie eine Zeile erweitern können, um jede Empfehlung zu überprüfen.

![URLs mit Vorschlägen auf der Registerkarte „Aktuelle Vorschläge“, erweiterte Zeile mit „Verbesserter Text“ und „Vorschau“](/help/dashboards/opportunities/assets/simplify-complex-content-expand.png)

In der Tabelle **URLs mit Vorschlägen** werden Seiten aufgeführt, auf denen vereinfachte Inhalte das Agent-basierte Verständnis unterstützen würden. Vorschläge sind unterteilt in **Aktuelle Vorschläge**, **Korrigierte Vorschläge** und **Ignorierte Vorschläge**. Für jede URL haben Sie folgende Möglichkeiten:

- **Erweitern Sie die Zeile**, um die Vorschläge unter **Verbesserter Text** für diese Seite anzuzeigen.
- **Zeigen Sie die Vorschau** für den Vorher-Nachher-Vergleich für Agent-basierten Traffic an.
- Wählen Sie **Als korrigiert markieren** aus, wenn Sie die Möglichkeit außerhalb von Adobe Brand Visibility umgesetzt haben.
- **Ignorieren** Sie nicht relevante Vorschläge.

**Ansichten** enthalten **Aktuelle Vorschläge**, **Korrigierte Vorschläge** (Status **Optimiert** bei Bereitstellung) und **Ignorierte Vorschläge**. Sie können die Live-Bereitstellung über **Live anzeigen** unter **Korrigierte Vorschläge** überprüfen und jederzeit zurücksetzen.

Wählen Sie die URLs oder Zeileneinträge mit **verbessertem Text**, die Sie veröffentlichen möchten, über die Kontrollkästchen aus und verwenden Sie anschließend **Als korrigiert markieren**, **Vorschläge ignorieren** oder **Optimierungen bereitstellen** in der Kopfzeile **Möglichkeitsplan**. In der Demo-UI werden auch die Auswahlzahl und die entsprechenden Aktionen für die Liste angezeigt.

![Möglichkeitsplan, Aktuelle Vorschläge, erweiterte Zeile und „Optimierungen bereitstellen“ in der Plankopfzeile](/help/dashboards/opportunities/assets/simplify-complex-content-select.png)

### Bereitstellen der Optimierung

Wenn Sie bereit sind, in Edge zu veröffentlichen, klicken Sie auf **Optimierungen bereitstellen**. Im Dialogfeld **In Edge bereitstellen** werden die ausgewählten URLs und Optimierungsdetails aufgeführt. Überprüfen Sie die Liste und wählen Sie anschließend **Bereitstellen** oder **Abbrechen** aus.

![Dialogfeld „In Edge bereitstellen“](/help/dashboards/opportunities/assets/simplify-complex-content-deploy-dialog.png)

Nach einer erfolgreichen Bereitstellung bestätigt **Bereitstellung abgeschlossen**, wie viele Optimierungen live geschaltet wurden, und weist darauf hin, dass AI Agents Zeit benötigen können, um die Aktualisierung zu indexieren. Schließen Sie das Dialogfeld und öffnen Sie **Korrigierte Vorschläge**, um den Status zu überprüfen.

![Bestätigung „Bereitstellung abgeschlossen“](/help/dashboards/opportunities/assets/simplify-complex-content-deploy-confirm.png)

>[!NOTE]
>
>Das Bereitstellen von Optimierungen erfordert den Abschluss des Onboarding-Prozesses „Optimize at Edge“. Falls Sie das Onboarding noch nicht abgeschlossen haben, gelangen Sie durch Klicken auf **Optimierungen bereitstellen** zum Onboarding-Prozess. Ausführliche Informationen zur Funktionsweise von „Optimize at Edge“, zu den unterstützten CDN-Anbietern und zum Onboarding-Prozess finden Sie auf der Seite [Optimize at Edge](/help/dashboards/optimize-at-edge/overview.md).

### Korrigierte Vorschläge und Live anzeigen

Auf der Registerkarte **Korrigierte Vorschläge** wird für bereitgestellte URLs in der Spalte „Status“ **Optimiert** angezeigt. Erweitern Sie eine Zeile, um den bereitgestellten **verbesserten Text** sowie die Anweisungen zu überprüfen.

![Korrigierte Vorschläge mit dem Status „Optimiert“, erweitertem vereinfachten Text, „Live anzeigen“ und „Details“](/help/dashboards/opportunities/assets/simplify-complex-content-fixed.png)

Klicken Sie in der Zeile auf **Live anzeigen**, um eine schreibgeschützte Ansicht des **Inhalts der aktuellen Seite** zur Überprüfung zu öffnen (einschließlich vereinfachter Passagen, sofern angewendet). Verwenden Sie **Details** für die Analyse.

![Live anzeigen – Inhalt der aktuellen Seite einschließlich vereinfachtem Text für Agents](/help/dashboards/opportunities/assets/simplify-complex-content-view-live.png)

Wenn Sie ein Massen-Rollback durchführen möchten, wählen Sie die optimierten Zeilen über die Kontrollkästchen aus und klicken Sie anschließend in der Kopfzeile auf **Rollback**.

![Korrigierte Vorschläge mit erweiterter bereitgestellter Zeile, Status „Optimiert“ und „Rollback“ in der Kopfzeile](/help/dashboards/opportunities/assets/simplify-complex-content-rollback.png)

## Rollback

Falls Sie Ihre Meinung ändern, können Sie eine bereitgestellte Optimierung wieder rückgängig machen. Wählen Sie in der Ansicht **Korrigierte Vorschläge** die optimierten Zeilen aus, die Sie zurücksetzen möchten, und klicken Sie anschließend in der Kopfzeile auf **Rollback**.

Im Dialogfeld **Rollback** werden die Vorschläge aufgeführt, die zurückgesetzt werden, zusammen mit einer kurzen Warnung, dass bereitgestellte Optimierungen zurückgesetzt werden. Bestätigen Sie die Liste und klicken Sie anschließend auf **Rollback** oder **Abbrechen**.

![Dialogfeld „Rollback“ mit Vorschlägen zum Zurücksetzen](/help/dashboards/opportunities/assets/simplify-complex-content-rollback-dialog.png)

Nach Abschluss des Vorgangs wird eine Zusammenfassung **Rollback erfolgreich durchgeführt** angezeigt. Schließen Sie sie, um zum Dashboard zurückzukehren.

![Rollback abgeschlossen – Rollback erfolgreich durchgeführt](/help/dashboards/opportunities/assets/simplify-complex-content-rollback-confirm.png)

## Ausprobieren in der Demo

Erfahren Sie in der [Frescopa-Demo](https://play.bv.now/org/demo-org) mehr über den Workflow zum Vereinfachen komplexer Inhalte.
