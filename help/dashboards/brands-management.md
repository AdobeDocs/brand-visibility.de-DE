---
title: Markenverwaltung
description: Erfahren Sie, wie Sie mit Brands Management Marken erstellen, Märkte konfigurieren, URLs und Verbindungen verwalten und Eingabeaufforderungen organisieren können.
source-git-commit: 298beffb28570abcd06cc760fa624826d8a6809d
workflow-type: tm+mt
source-wordcount: '1121'
ht-degree: 3%

---


# Markenverwaltung

Brands Management ist der zentrale Ort, an dem Sie die von Ihnen in Adobe Brand Visibility überwachten Marken konfigurieren und verwalten. Von hier aus können Sie Marken erstellen, die Märkte konfigurieren, in denen Ihre Marke überwacht wird, Websites und Aliase verwalten, Eingabeaufforderungen organisieren und andere Marken in Ihrem Markt verfolgen.

Jede Markenpräsenz, Prompt-Strategie, Prompt-Bibliothek und Opportunity in Adobe Brand Visibility ist mit einer Marke verknüpft.

![Seitenauflistung für Brands Management für aktive und ausstehende Marken](/help/dashboards/assets/brands-management-overview.png)

## Marke erstellen {#create-a-brand}

Eine Marke stellt das Unternehmen, das Produkt oder die Organisation dar, das bzw. die Sie in KI-generierten Antworten überwachen möchten.

Während der Testphase erstellen Sie im Rahmen des Onboarding eine einzige Marke. Erweiterte Editionen unterstützen die Erstellung und Verwaltung mehrerer Marken aus Brands Management.

So erstellen Sie eine Marke:

1. Navigieren Sie **Konfiguration** > **Markenverwaltung**.
1. Wählen Sie **Marke erstellen** aus.
1. Geben Sie den Markennamen ein.
1. Geben Sie optional eine Beschreibung ein.
1. Branche auswählen.
1. Verknüpfen Sie die Marke mit einer Website.
1. Wählen Sie **Erstellen** aus.

Sie können eine Marke auch als **Ausstehend** speichern, bevor Sie sie aktivieren, wenn dies eine zusätzliche Überprüfung erfordert.

![Der Assistent „Marke hinzufügen“ zeigt den Schritt „Grundlagen“ mit Markenname, Beschreibung und Branche](/help/dashboards/assets/brands-management-create-brand.png)

## Konfigurieren von Märkten {#configure-markets}

Märkte definieren, wo Adobe Brand Visibility Ihren Markenpräsenz misst.

Jeder Markt umfasst:

* Land oder Region
* Sprache
* Website

Sie können für jede Marke mehrere Märkte konfigurieren, um das Erscheinungsbild Ihrer Marke über verschiedene Regionen und Sprachen hinweg zu überwachen.

Mit Enhanced Editions können Sie bei der Erstellung eines Marktes optional auch eine Reihe von Eingabeaufforderungen hinzufügen, die von Semrush unterstützt werden.

![Fügen Sie einen Marktdialog mit Land, Sprache, Markt-Site und einer Option zum Hinzufügen von Semrush-gestützten Eingabeaufforderungen hinzu](/help/dashboards/assets/brands-management-configure-markets.png)

## Marken-URLs verwalten {#manage-brand-urls}

Verwenden Sie die Registerkarte **URLs**, um die mit Ihrer Marke verknüpften Websites zu verwalten.

Marken-URLs bestimmen, welche Websites Adobe Brand Visibility Ihrer Marke zuordnet, wenn Sie das Markenpräsenz überwachen und Erkenntnisse gewinnen.

Jede URL weist einen der folgenden Status auf:

| Status | Beschreibung |
|---|---|
| **eingebunden** | Die Domain wurde bei Adobe Brand Visibility registriert. Adobe Brand Visibility kann den Inhalt der Site analysieren, Optimierungsmöglichkeiten vor Ort generieren und CDN-basierte Funktionen wie Agenten-Traffic und Referral Traffic verbinden. |
| **Site nicht registriert** | Die URL ist nur zum Nachverfolgen der Zitate mit der Marke verknüpft. Adobe Brand Visibility analysiert den Inhalt der Site nicht und generiert keine Onsite-Gelegenheiten, bis die Domain integriert wurde. |

### URL hinzufügen {#add-a-url}

Fügen Sie eine URL hinzu, um Ihrer Marke eine zusätzliche Website zuzuordnen.

Durch Hinzufügen einer URL kann Adobe Brand Visibility Zitate und Erwähnungen für diese Website als Teil Ihres Markenpräsenz erkennen. Wenn Sie jedoch nur eine URL hinzufügen **wird** Domain für die Inhaltsanalyse integriert.

Beispiele dafür sind:

* Regionale Websites
* Produkt-Websites
* Microsites
* Social-Media-Profile
* Quellen für Earned Content

### Onboarding einer Domain {#onboard-a-domain}

Beim Onboarding einer Domain wird sie bei Adobe Brand Visibility für die Inhaltsanalyse und -optimierung registriert.

Wenn eine Domain integriert wird, kann Adobe Brand Visibility:

* Crawlen und Analyse des Inhalts Ihrer Website.
* Generieren von Optimierungsmöglichkeiten vor Ort.
* CDN-Protokollweiterleitung verbinden.
* Surface Agent Traffic und Referral Traffic Insights.
* Messung der Wirkung von bereitgestellten Optimierungen.

Während der **Testversion** integrieren Sie **eine Domain** als Teil des Aktivierungs- und Onboarding-Prozesses der Testversion. Diese Domain wird während des gesamten Testzeitraums zur primären Website für die Inhaltsanalyse verwendet.

Im **erweiterten Erlebnis** können Sie zusätzliche Domains über die Registerkarte **URLs** integrieren. Wenn eine URL **Site nicht registriert** anzeigt, müssen Sie die Domain integrieren, um Onsite-Analyse- und -Optimierungsfunktionen zu entsperren.

>[!NOTE]
>
>Eine URL kann mit einer Marke verknüpft werden, ohne integriert zu werden. In diesem Zustand verwendet Adobe Brand Visibility die URL für das Zitat-Tracking, aber Onsite-Analysen, Optimierungsmöglichkeiten und CDN-basierte Funktionen sind erst verfügbar, wenn die Domain integriert wurde.

## Verwalten von Verbindungen {#manage-connections}

Nachdem eine Domain integriert wurde, können Sie zusätzliche Verbindungen für diese URL konfigurieren.

So verwalten Sie Verbindungen:

1. Navigieren Sie **Konfiguration** > **Markenverwaltung**.
1. Wählen Sie eine Marke.
1. Öffnen Sie die Registerkarte **URLs**.
1. Wählen Sie eine integrierte URL aus.
1. Klicken Sie **Verbindungen verwalten**.

Die verfügbaren Verbindungen hängen von der ausgewählten URL ab.

![Eingegliederte URL-Zeile mit hervorgehobener Schaltfläche „Verbindungen verwalten“](/help/dashboards/assets/brands-management-manage-connections-button.png)

![Dialogfeld „Verbindungen verwalten“ mit den Registerkarten „CDN-Konfiguration“, &quot;Google Search Console“ und „Analytics“](/help/dashboards/assets/brands-management-manage-connections-modal.png)

### CDN-Konfiguration {#cdn-configuration}

Konfigurieren Sie Ihr CDN, um Website-Analysen und KI-Traffic-Funktionen zu aktivieren.

Auf der Registerkarte CDN-Konfiguration haben Sie folgende Möglichkeiten:

* Stellen Sie sicher, dass Adobe Brand Visibility auf Ihre öffentlichen Seiten zugreifen kann.
* Konfigurieren Sie die CDN-Protokollweiterleitung, um Agent Traffic und Referral Traffic-Einblicke zu aktivieren.
* Konfigurieren Sie das Routing, um Edge-basierte Optimierungsbereitstellungen zu unterstützen. Weitere [&#x200B; finden Sie unter &quot;](/help/dashboards/optimize-at-edge/overview.md) bei Edge&quot;.

Verbindungsstatus und Setup-Fortschritt werden für jede Funktion angezeigt. Weitere Informationen finden Sie unter [BYOCDN-Protokollweiterleitung](/help/overview/log-forwarding/log-forwarding-overview.md).

### Google Search Console {#google-search-console}

Verbinden Sie die Google-Suchkonsole, um Adobe Brand Visibility mit Suchleistungsdaten anzureichern.

Nach dem Verbinden Ihres Kontos kann Adobe Brand Visibility die Metriken der Google-Suchkonsole verwenden, um zusätzlichen Kontext für Optimierungsmöglichkeiten und Suchleistung bereitzustellen. Weitere Informationen finden Sie unter [Google Search Console](/help/dashboards/customer-configuration.md#google-console).

### Analytics {#analytics}

Verbinden Sie Ihren Analytics-Anbieter, um die geschäftlichen Auswirkungen von KI-gesteuertem Traffic zu messen.

Zu den unterstützten Anbietern gehören:

* [Adobe Analytics](/help/dashboards/adobe-analytics-integration.md)
* [Google Analytics 4](/help/dashboards/google-analytics-integration.md)

Analytics-Integrationen ermöglichen das Reporting über Referral Traffic, Interaktionen, Konversionen und Umsätze, die dem KI-generierten Traffic zugeordnet werden.

## Verwalten von Aliassen {#manage-aliases}

Aliase stellen alternative Namen für Ihre Marke dar, die in KI-generierten Antworten angezeigt werden können.

Sie können beispielsweise Abkürzungen, Produktnamen oder häufig verwendete Markenvarianten als Aliase konfigurieren. Erwähnungen dieser Aliase werden beim Berechnen des Markenpräsenz der übergeordneten Marke zugeordnet.

![Registerkarte „Markenalias“ ohne konfigurierte Aliase](/help/dashboards/assets/brands-management-aliases.png)

## Kategorien verwalten {#manage-categories}

Kategorien organisieren Eingabeaufforderungen für eine Marke über ihre Märkte hinweg. Sie bieten eine konsistente Möglichkeit, verwandte Eingabeaufforderungen unabhängig vom Markt, in dem sie verfolgt werden, zu organisieren, zu filtern und Berichte dazu zu erstellen.

Jede Kategorie enthält eine Sammlung von Eingabeaufforderungen, die nach einem gemeinsamen Design gruppiert sind.

* In der **Testversion** werden Eingabeaufforderungen unter &quot;**&quot;**.
* In der **erweiterten** werden **Themen** in **Unterkategorien** umbenannt, was eine flexiblere Organisationsstruktur bietet und gleichzeitig die Beziehung zu Kategorien aufrechterhält.

Verwenden Sie die Registerkarte **Kategorien** für Folgendes:

* Kategorien erstellen und verwalten
* Erstellen und verwalten Sie Themen (Testversion) oder Unterkategorien (Erweitert).
* Zeigt die Anzahl der Eingabeaufforderungen an, die jeder Kategorie zugewiesen wurden.
* Zeigt die Märkte an, in denen Eingabeaufforderungen in der Kategorie verfolgt werden.

### Erstellen einer Kategorie {#create-a-category}

So erstellen Sie eine Kategorie:

1. Navigieren Sie **Konfiguration** > **Markenverwaltung**.
1. Wählen Sie die Marke aus, die Sie verwalten möchten.
1. Öffnen Sie die Registerkarte **Kategorien**.
1. Wählen Sie **Kategorie hinzufügen** aus.
1. Geben Sie einen Kategorienamen ein.
1. Speichern Sie Ihre Änderungen.

>[!NOTE]
>
>Kategorien sind sowohl in der Testversion als auch in den erweiterten Erlebnissen verfügbar. In der verbesserten Version **Themen** in &quot;**&quot;**. Vorhandene Themen werden beibehalten und werden nach dem Upgrade in der entsprechenden Kategorie als Unterkategorien angezeigt.

![Verwalten Sie Ihre Registerkarte Kategorien mit einer Liste von Kategorien, sofortiger Zählung und Märkten](/help/dashboards/assets/brands-management-categories.png)

## Andere Marken tracken {#track-other-brands}

Sie können zusätzliche Marken konfigurieren, um den Kontext für Ihren Markenpräsenz bereitzustellen.

Geben Sie für jede verfolgte Marke Folgendes an:

* Markenname
* Website

Das Tracking anderer Marken ermöglicht es Markenpräsenz, Ihre Leistung mit anderen Marken im selben Markt zu vergleichen.

![Registerkarte „Tracking anderer Marken“ mit Optionen zum Hochladen einer CSV-Datei oder Hinzufügen einer anderen Marke](/help/dashboards/assets/brands-management-track-other-brands.png)
