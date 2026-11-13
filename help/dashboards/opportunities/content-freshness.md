---
title: Inhaltsaktualität
description: Erfahren Sie, wie Adobe Brand Visibility veraltete informative Blog-Beiträge erkennt und Sie dabei unterstützt, aktualisierte Öffnungsabsätze zu überprüfen und bereitzustellen.
feature: Opportunities
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Brand Visibility
feature_v2:
  - id: e1b649f0-0a61-46e4-9082-64d5cb2576c6
    internal-label: Opportunities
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
source-git-commit: a21d531c6f1d460368819b3f6610006208b0fbea
workflow-type: tm+mt
source-wordcount: '1487'
ht-degree: 0%
---

# Inhaltsaktualität

Suchmaschinen und KI-Antwortmaschinen bevorzugen aktuelle Inhalte. Wenn ein informativer Blogpost monatelang ohne Aktualisierung erscheint, kann er in Such-Ranglisten abrutschen, seltener in KI-generierten Antworten zitiert werden und weniger Referral Traffic an Ihre Website senden. Content Freshness findet Ihre veralteten Informations-Blog-Beiträge und gibt jedem eine Aktualisierung mit GEO-Verbesserungen, zum Beispiel mit dem Ziel-Keyword und einem relevanten Produkt-Link, ohne die Bedeutung des Beitrags zu ändern. Es unterstützt sowohl SEO (Ranking in traditioneller Suche) als auch GEO (generative Engine-Optimierung: wird von KI-Antwort-Engines zitiert).

## Anforderungen für die Verwendung der Inhaltsfrische

Die Inhaltsaktualisierung ist derzeit für Kunden verfügbar, **(alle drei** der folgenden Anforderungen erfüllen:

- **Website-Größe:** Ihre Website hat weniger als 10.000 Seiten.
- **Geschäftstyp** Sie betreiben ein Nicht-E-Commerce-Unternehmen.
- **Blog-Inhalt:** Ihre Website enthält einen Blog.

Diese Anforderungen bestimmen die Eignung für die Aktualisierung des Inhalts. Innerhalb einer geeigneten Website konzentrieren sich die Vorschläge wie unten beschrieben auf informative Blog-Seiten.

>[!NOTE]
>
>Die -Bereitstellung ist nur für geeignete Vorschläge auf Sites verfügbar, die für die Adobe Experience Manager as a Cloud Service-Bereitstellung konfiguriert sind. Sie müssen über die erforderlichen Berechtigungen verfügen, um den betroffenen Inhalt zu aktualisieren.

## Welche Seiten im Fokus stehen

Adobe Brand Visibility klassifiziert die Seiten Ihrer Site nach Suchabsicht, sodass der Aufwand dorthin geht, wo er die größte Wirkung hat. Content Freshness konzentriert sich auf informative Blog-Seiten: Beiträge, die geschrieben werden, um eine Frage zu beantworten oder ein Thema zu erklären. Dies sind die Seiten, auf die sich Personen und KI-Antwort-Engines wenden, um Informationen zu erhalten, sodass es für die Sichtbarkeit wichtig ist, sie aktuell zu halten. Produktseiten, Landingpages und Hilfeseiten wie Autoren- und Kategorielisten sind nicht enthalten.

## Wie wird eine veraltete Seite zur Optimierung ausgewählt?

1. **Finde das letzte echte Update.** Adobe Brand Visibility liest mehrere „Zuletzt aktualisiert“-Signale, die Ihre Site veröffentlicht, um das zuverlässigste Datum zu ermitteln:
   - Daten auf der Seite selbst: strukturierte Daten (schema.org dateModified), Meta-Tags und sichtbare „Aktualisiert am“-Daten im Textkörper des Beitrags. Datumsangaben in Seitenleisten, Listen verwandter Beiträge und Fußzeilen werden ignoriert.
   - Das Datum der letzten Änderung, das Ihr Webserver meldet.
   - Das Datum der letzten Mod in Ihrer XML-Sitemap.

   Adobe Brand Visibility verwendet die zuverlässigste verfügbare Quelle. Wenn diese Quelle mehr als ein Datum anzeigt, wird das älteste verwendet, sodass veraltete Inhalte durch eine kleine Änderung an anderer Stelle auf der Seite nicht ausgeblendet werden. Wenn auf einer Seite nur das ursprüngliche Veröffentlichungsdatum angezeigt wird, wird dieses Datum verwendet.
2. **Site-weite erneute Veröffentlichungen ignorieren.** Wenn der Großteil Ihrer Site anscheinend gleichzeitig aktualisiert wurde (mindestens 70 % der Seiten in Ihrer Sitemap innerhalb desselben 30-Tage-Fensters), bedeutet dies in der Regel eine erneute Veröffentlichung oder Migration in CMS und keine echten Inhaltsaktualisierungen. In diesem Fall werden die Daten des Servers und der Sitemap beiseite gelegt, sodass veraltete Seiten durch eine Massenveröffentlichung nicht neu angezeigt werden können.
3. **Veraltete Seiten kennzeichnen.** Eine Seite gilt als veraltet, wenn ihre letzte echte Aktualisierung mehr als 90 Tage alt ist. Seiten ohne überhaupt ein Datum werden nicht gekennzeichnet, es sei denn, ihre Daten werden durch eine Site-weite erneute Veröffentlichung gelöscht. Diese Seiten werden weiterhin gekennzeichnet, sodass sie überprüft werden.
4. **Zu aktualisierende Elemente auswählen.** Adobe Brand Visibility aktualisiert den ersten Absatz des Beitrags, der den Kontext für Leser, Suchmaschinen und KI-Antwortmaschinen festlegt.

## Formen jeder Aktualisierung

- **Primäres Keyword:** Adobe Brand Visibility gruppiert Ihre Seiten basierend auf den von ihnen bereitgestellten Suchen in Themenclustern. Der Cluster, zu dem ein Beitrag gehört, liefert sein primäres Keyword, sodass die Aktualisierung das Thema verstärkt, für das die Seite bereits relevant ist. Markennamen (die Ihrer oder der Ihrer Konkurrenten) und qualitativ minderwertige Begriffe werden herausgefiltert. Wenn ein Beitrag nicht zu einem Themencluster gehört, wird er übersprungen, anstatt ein erratenes Keyword zu geben.
- **Suchabsicht:** Auf Konversionsseiten, wie z. B. Produkt- und Landingpages, ist ein aktualisierter Eröffnungsabsatz nicht das, was die Nadel bewegt, sodass diese Seiten nicht aktualisiert werden. Content Freshness konzentriert sich stattdessen auf informative Blog-Seiten. Dort entspricht der aktuelle Inhalt dem, was Suchende und KI-Antwort-Engines erwarten, und der hinzugefügte Produkt-Link führt die Leser zu den Seiten, die konvertieren.
- **Interner Produkt-Link:** Adobe Brand Visibility fügt einen Link aus dem aktualisierten Absatz zu einer Ihrer relevanten Produkt- oder Service-Seiten hinzu und verbindet so informativen Inhalt mit den konvertierenden Seiten. Zuerst wählt er den Link nach Themenpassung, dann „Geschäftswert“ und „Suchbedarf“ und dann wie natürlich der Link im Satz zu lesen ist. Wenn der Absatz bereits auf eine geeignete Produktseite verweist, wird dieser Link beibehalten. Jeder Link ist als relevant gekennzeichnet oder muss überprüft werden.

## Gelieferte Komponenten

Ein aktualisierter einleitender Absatz, der Sätze, Stimme, Länge, Fakten und vorhandene Links enthält und nur das primäre Keyword und den Produktlink hinzufügt. Es folgt den Richtlinien Ihrer Marke, wenn sie bereitgestellt werden und die Sprache, die Sie bereits verwenden, nie als Problem behandelt wird.

Jede Aktualisierung wird automatisch überprüft, bevor Sie sie sehen. Es muss sicher sein, im Einklang mit den Fakten im Original, auf dem Thema und behalten Sie alle Ihre ursprünglichen Links. Es wird auch auf Keyword-Verwendung, Schreibqualität, Treue zum Original und Link-Passform bewertet. Bei einer nicht vollständigen Aktualisierung wird ein weiterer Versuch unternommen. Jeder Vorschlag zeigt Folgendes:

- Eine Qualitätsstufe: **Autokorrektur bereit** (kann unverändert bereitgestellt werden) oder **Muss überprüft werden** (sollte vor der Bereitstellung sorgfältig geprüft werden). Aktualisierungen, die nicht der Qualitätsleiste entsprechen, werden nie angezeigt. Ein Vorschlag ist nur dann „autofix-fähig“, wenn sein Produktlink relevant ist und er bei jeder Kennzahl ganz oben punktet. Ein Vorschlag ohne Produkt-Link kann höchstens zu „Überprüfung erforderlich“ führen.
- Der Link zum Produkt und seine Kennzeichnung (relevant oder muss überprüft werden).
- Das primäre Keyword und das aktuelle Such-Ranking der Seite dafür.

Die Vorschläge werden nach der Suchanfrage nach dem Thema (zuerst am höchsten) und dann nach der Zeit seit der letzten Aktualisierung (zuerst am ältesten) priorisiert, sodass Ihre größten Chancen oben angezeigt werden.

## Überprüfen und bereitstellen

Für jeden Vorschlag haben Sie folgende Möglichkeiten:

- **Bearbeiten vor der Bereitstellung** Sie können den aktualisierten Absatz vor der Bereitstellung anpassen. Ihre Bearbeitung wird zusammen mit dem ursprünglichen Vorschlag gespeichert. Um Ihre Site zu schützen, kann eine Bearbeitung nur Text und die vorgeschlagenen Links enthalten. Bereitstellen bleibt für eine Bearbeitung deaktiviert, die nicht sicher angewendet werden kann, z. B. wenn sie zu lang ist, andere Formatierungen enthält oder der Vorschlag seit der Bearbeitung neu generiert wurde.
- **In AEM as a Cloud Service bereitstellen** Es können sowohl Vorschläge für „Autofix-bereit“ als auch für „Erforderliche Überprüfung“ bereitgestellt werden. Adobe Brand Visibility nimmt die kleinstmögliche Änderung in AEM vor, testet sie auf einer Kopie Ihrer Site und bestätigt, dass der aktualisierte Text auf der gerenderten Seite angezeigt wird, bevor er auf Ihre Live-Site angewendet wird.

## Bereitstellen der Optimierung

Mit der Inhaltsaktualisierung werden genehmigte Aktualisierungen direkt auf Ihren Seiteninhalt in Adobe Experience Manager angewendet. Dadurch wird das Inhaltsfeld aktualisiert, das den ersten Absatz enthält, sodass die Aktualisierung Teil Ihres erstellten Inhalts wird und nicht zu einer separaten Version, die am Edge bereitgestellt wird.

Die -Bereitstellung ist nur für geeignete Vorschläge auf Sites verfügbar, die für die Adobe Experience Manager as a Cloud Service-Bereitstellung konfiguriert sind. Sie müssen über die erforderlichen Berechtigungen verfügen, um den betroffenen Inhalt zu aktualisieren.

1. Wählen Sie die Vorschläge aus, die Sie anwenden möchten.
2. Wählen **Optimierungen bereitstellen** aus.
3. Überprüfen Sie die ausgewählten Aktualisierungen im Dialogfeld für die Bereitstellungsprüfung.
4. Wählen Sie **Bereitstellung an der Quelle** aus, um die Aktualisierungen zu übermitteln.

>[!NOTE]
>
>Durch das Bereitstellen einer Inhaltsaktualisierungsoptimierung wird die Authoring-Umgebung von AEM aktualisiert. Die Änderungen werden nicht automatisch auf Ihrer Live-Site veröffentlicht.

### Überprüfen der Änderungen in AEM

Überprüfen Sie das Bereitstellungsergebnis für jeden ausgewählten Vorschlag. Wenn ein Vorschlag nicht angewendet werden konnte, überprüfen Sie den gemeldeten Grund, bevor Sie es erneut versuchen. Die Auswahl mehrerer Vorschläge bedeutet nicht, dass jede Aktualisierung erfolgreich bereitgestellt wurde.

Öffnen Sie nach erfolgreicher Bereitstellung die betroffene Seite in der AEM-Autoreninstanz. Überprüfen Sie den aktualisierten einleitenden Absatz im Kontext der vollständigen Seite, einschließlich des Wortlauts, der Verwendung der Keywords und aller Produkt- oder Service-Links.

### Veröffentlichen des aktualisierten Inhalts

Wenn Sie mit der Aktualisierung zufrieden sind, befolgen Sie Ihren üblichen AEM-Workflow zur Überprüfung, Genehmigung und Veröffentlichung.

Bis zur Veröffentlichung des aktualisierten Inhalts verbleibt die Aktualisierung in der Authoring-Umgebung. Nach der Veröffentlichung wird er Teil der öffentlichen Seite. Source-Inhaltsaktualisierungen sind sowohl für Personen als auch für KI-Agenten verfügbar, anstatt auf KI-Agenten beschränkt zu sein.

Öffnen Sie die öffentliche Seite, um zu bestätigen, dass der aktualisierte Absatz sichtbar ist. Es kann einige Zeit dauern, bis Suchmaschinen und KI-Antwortmaschinen das veröffentlichte Update finden.

### Wiederherstellen einer Aktualisierung

Durch das Zurücksetzen einer Aktualisierung wird der vorherige Inhalt in AEM Author wiederhergestellt. Überprüfen Sie den wiederhergestellten Absatz, bevor Sie ihn veröffentlichen.

Wenn die Aktualisierung bereits veröffentlicht wurde, veröffentlichen Sie die wiederhergestellten Inhalte über Ihren üblichen AEM-Workflow, sodass die Änderung auch auf der Live-Site angezeigt wird. Beim Wiederherstellen von Inhalten allein in der Autoreninstanz wird die veröffentlichte Seite nicht aktualisiert.
