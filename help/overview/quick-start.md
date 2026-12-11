---
title: Schnellstart
description: Erfahren Sie, wie Sie das Onboarding für Ihren Markennamen und Ihre Domain durchführen, Ihre Testversion aktivieren und das Setup für Adobe Brand Visibility (ehemals LLM Optimizer) abschließen.
feature: Quickstart, Onboarding
autotag-review: '2026-07-15T18:07:16.514Z'
TQID: 'https://experienceleague.adobe.com/Hp5j1st4fkfiBVKTTL-eHQX6Ovmw61-2hX2g1T8Ui8Y'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Brand Visibility
feature_v2:
  - id: a080bb92-ba2a-4e53-ba60-f5184d1a9e9a
    internal-label: Getting started
  - id: d1956731-2adb-4bb7-8301-2b239254ac72
    internal-label: Administration
subfeature_v2:
  - id: d23587d6-14d6-4e3f-9ee1-cc18623832e1
    internal-label: CDN log forwarding
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: f7c00d6696d5b660bc5563a4e8d1fcfc9e534998
workflow-type: tm+mt
source-wordcount: '1366'
ht-degree: 83%
---

# Schnellstart

Um mit Adobe Brand Visibility zu beginnen, schließen Sie den Onboarding-Prozess ab. Passen Sie dann Kategorien, Themen und Prompts an, konfigurieren Sie die CDN-Protokollweiterleitung und öffnen Sie die [Dashboards](/help/dashboards/dashboards-overview.md), um umfassendere Erkenntnisse zu erhalten.

>[!NOTE]
>
>LLM Optimizer wurde zu Adobe Brand Visibility weiterentwickelt und kombiniert die Optimierungsfunktionen von Adobe mit der Marktintelligenz von Semrush in einem einzigen Workflow. Kundinnen und Kunden können jetzt nahtlos von Erkenntnissen darüber, wo KI-Sichtbarkeitslücken bestehen, zur Priorisierung von Möglichkeiten und zur Bereitstellung von Optimierungen wechseln, die die Markensichtbarkeit verbessern.


## Markenorientierte Oberfläche {#brand-centric-experience}

Standardmäßig beginnen Nutzende in einer fokussierten, markenorientierten Oberfläche mit einer Onboarding-gesteuerten Einrichtung. In dieser Benutzeroberfläche beginnt jede Organisation mit einer aktiven Marke und zusätzlichen vorgeschlagenen Marken, aus denen ausgewählt werden kann. <!--Existing Adobe Brand Visibility customers will shift to this Brand Centric experience gradually.-->

## Onboarding – Überblick

Der Onboarding-Prozess beginnt mit dem Onboarding Ihrer Domain und Ihres Markennamens. Im Folgenden werden die einzelnen Schritte des Onboarding-Prozesses beschrieben zusammen mit hilfreichen Tipps dazu, wie Sie so schnell wie möglich mit der Arbeit mit Adobe Brand Visibility beginnen können.

### Zulassen des Zugriffs von Adobe Brand Visibility auf öffentliche Seiten

Um präzise Inhalte und technische Empfehlungen bereitstellen zu können, benötigt Adobe Brand Visibility Zugriff auf Ihre öffentlich zugänglichen Seiten. Dies wird durch eine sichere interne Crawler (Spacecat/1.0-Benutzeragent) und den Content AI-Service erreicht.

Der Content AI-Service analysiert öffentlich verfügbare Inhalte und erstellt eine Wissensdatenbank, in der Funktionen wie häufig gestellte Fragen, markenbezogene Fragen, Faktenüberprüfung und Inhaltsempfehlungen zusammengefasst sind.

#### Konfigurationsanforderungen

* Fügen Sie den Benutzeragenten `Spacecat/1.0` der Zulassungsliste in der Datei robots.txt Ihrer Site oder den Traffic-Verwaltungsregeln für Bots hinzu.
* Ändern Sie die IP-Adressen und CIDR-Bereiche, die unten in Ihrer CDN-, Firewall- oder Bot-Traffic-Management-Konfiguration aufgeführt sind, um Adobe Brand Visibility-Services den Zugriff auf Ihre öffentlichen Seiten zu ermöglichen.
* Stellen Sie sicher, dass öffentlich zugängliche Seiten nicht auf Domain- oder CDN-Ebene blockiert werden. Durch eingeschränkten Zugriff kann Adobe Brand Visibility daran gehindert werden, Inhalte zu analysieren und Einblicke sowie Optimierungsempfehlungen zu generieren.

#### IP-Adressen für die Zulassungsliste

Um sicherzustellen, dass Adobe Brand Visibility auf Ihre öffentlich zugänglichen Inhalte zugreifen kann, ändern Sie die folgenden IP-Adressen und CIDR-Bereiche:

* `18.232.5.47`
* `3.94.219.54`
* `34.205.100.249`
* `44.218.57.115`
* `54.87.205.187`
* `20.14.237.169`
* `20.14.237.68`
* `20.14.237.145`
* `20.14.237.180`
* `52.138.118.227`
* `4.152.82.80/28`
* `4.153.64.32/28`
* `4.152.81.16/28`
* `4.152.81.32/28`
* `4.152.81.48/28`
* `4.152.81.64/28`
* `4.152.81.80/28`
* `4.152.81.96/28`
* `4.152.81.112/28`
* `4.152.81.128/28`
* `4.152.81.144/28`
* `4.152.81.160/28`
* `4.152.81.176/28`
* `4.152.81.192/28`
* `4.152.81.208/28`
* `4.152.81.224/28`
* `4.152.81.240/28`

#### Fehlerbehebung bei Zugriffsproblemen

Wenn die Content-Sichtbarkeit im Dashboard unten angezeigt wird oder die erwarteten Empfehlungen fehlen, überprüfen Sie, ob Adobe Brand Visibility Zugriff auf Ihre öffentlich zugänglichen Seiten hat.Eingeschränkter Zugriff ist eine häufige Ursache einer unvollständigen Indizierung und kann sich auf Funktionen wie FAQ-Gelegenheiten, die Prüfung von Markenansprüchen und Inhaltsempfehlungen auswirken.

Stellen Sie außerdem sicher, dass der `Spacecat/1.0`-Benutzeragent und die oben aufgeführten IP-Adressen gemäß den entsprechenden Zugriffssteuerungskonfigurationen Ihrer Website zulässig sind.

## Schritt 1: Durchführen des Onboardings für Ihren Markennamen und Ihre Domain {#step-1-onboard-your-domain}

Um mit Adobe Brand Visibility zu beginnen, aktivieren Sie zunächst Ihre Testversion (falls zutreffend) und führen Sie das Onboarding für Ihren Markennamen und Ihre Domain durch.

### Aktivieren der Testversion

Der Aktivierungsfluss unterscheidet sich je nach Adobe-Produkt.

#### AEM Cloud-Kundschaften

Um Ihre Testversion zu aktivieren, haben Sie als AEM Cloud-Kundschaft folgende Möglichkeiten:

* Navigieren Sie zu [Experience Hub](https://experienceleague.adobe.com/de/docs/experience-manager-cloud-service/content/experience-hub/experience-hub) und aktivieren Sie Adobe Brand Visibility mithilfe der Karte „Produktankündigung“. Nachdem Sie **Adobe Brand Visibility ausprobieren** ausgewählt haben, werden Sie zu [https://abv.adobe.com](https://abv.adobe.com) weitergeleitet. Melden Sie sich über IMS an und geben Sie dann eine Domain und einen Markennamen ein, um den Onboarding-Prozess zu starten.
* Oder navigieren Sie direkt zu [https://abv.adobe.com](https://abv.adobe.com) und melden Sie sich an.

![Adobe Brand Visibility – Testversion](/help/overview/assets/llm-trial.png)

#### Adobe Analytics und Adobe Customer Journey Analytics

Für Kundinnen und Kunden von Adobe Analytics und Adobe Customer Journey Analytics wird auf der Startseite von Experience Cloud ein Banner eingeblendet.

![Experience Cloud-Startseite mit dem Banner Adobe Brand Visibility-Testversion starten](/help/overview/assets/experience-cloud-llmo-trial-banner.png)

Sie können Ihre Testversion auf eine der folgenden Arten aktivieren:

* Wählen Sie im Banner **Adobe Brand Visibility-Testversion starten** aus.
* Oder navigieren Sie direkt zu [https://abv.adobe.com](https://abv.adobe.com) und melden Sie sich an.

Sobald die Testversion aktiv ist, fahren Sie mit dem Onboarding Ihres Markennamens und Ihrer Domain fort.

>[!NOTE]
>
> * **Kostenlose Testversion:** Kundinnen und Kunden von AEM Cloud sowie Adobe Analytics/Customer Journey Analytics können die kostenlose Testversion von Adobe Brand Visibility verwenden.
> * **Kundinnen und Kunden, die die Testversion am oder nach dem 1. April 2026 aktivieren**, können bis zu 100 Prompts und eine Domain verwenden und Optimierungen für bis zu 50 URLs für einen einzelnen Möglichkeitstyp bereitstellen.
> * **Kundschaften, die die Testversion vor dem 1. April 2026 aktivierten**, haben gemäß der bestehenden Bedingungen weiterhin Zugriff auf bis zu 200 Prompts.
>
>Die Verwendung über die enthaltenen Limits hinaus erfordert eine separate Lizenzvereinbarung. Der Zugriff wird „wie besehen“ und „wie verfügbar“ bereitgestellt und kann von Adobe jederzeit geändert, eingeschränkt oder entfernt werden. Weitere Informationen erhalten Sie von Ihrem Konto-Support.

#### Durchführen des Onboardings für Ihren Markennamen und Ihre Domain

Führen Sie das Onboarding für Ihren Markennamen und Ihre Domain durch, um mit der Verwendung von Adobe Brand Visibility zu beginnen.

1. Geben Sie Ihren Markennamen und die zugehörige Domain ein.

   * Dies sollte die Haupt-Domain sein, in der Sie Inhalte analysieren und optimieren möchten.

1. Schließen Sie das Onboarding ab.

   * Nach der Übermittlung beginnt Adobe Brand Visibility mit der Analyse Ihrer Domain und der Generierung von Erkenntnissen.

>[!NOTE]
>Neu hinzugefügte Prompts werden in der [Ansicht „Markensichtbarkeit“](/help/dashboards/brand-visibility-overview.md) erst angezeigt, wenn die Verarbeitung abgeschlossen ist.

>[!NOTE]
>Die von Ihnen angegebene Domain wird von allen Mitarbeitenden Ihres Unternehmens verwendet und kann nicht geändert werden.

Während der Onboarding-Phase wird eine kleine Gruppe von Kategorien, Themen und Prompts generiert. Markenpräsenz-Analysen zu diesen Prompts stehen kurz nach dem Onboarding Ihrer Site zur Verfügung.

Die Möglichkeit, Optimierungen auf Edge-Architektur bereitzustellen, ist ebenfalls verfügbar. Weitere Informationen finden Sie unter [Optimize at Edge – Häufig gestellte Fragen](/help/dashboards/optimize-at-edge/overview.md#frequently-asked-questions).

Konfigurieren Sie außerdem die [CDN-Protokollweiterleitung](#step-4) für die Traffic-Analyse. Adobe Brand Visibility benötigt Markenpräsenzdaten und Erkenntnisse von Agent-basiertem und Referral Traffic, um Möglichkeiten zu identifizieren und präskriptive Empfehlungen zur Verbesserung der KI-Sichtbarkeit zu geben.

### Nicht-AEM Cloud-Kundschaft

Nachdem Ihre Organisation der Geschäftsvereinbarung zugestimmt hat, wird das Onboarding in Adobe Brand Visibility mit der von Ihrer Organisation ausgewählten Domain durchgeführt. Wenn das Onboarding abgeschlossen ist, melden Sie sich unter [https://abv.adobe.com](https://abv.adobe.com) an.

## Schritt 2: Anpassen der Kategorien, Themen und Prompts {#step-2-customize-categories-topics-and-prompts}

Nach dem Onboarding der Site können Sie die Markenpräsenz-Analyse auf Basis der kleinen Gruppe von Prompts anzeigen, die während der Onboarding-Phase automatisch generiert wurden. Ab diesem Zeitpunkt können Sie Kategorien, Themen und Prompts für Ihre Marke anpassen.

### Kategorien, Themen und Prompts der markenorientierten Oberfläche

Sie können Kategorien, Themen und Prompts wie folgt hinzufügen:

* **Kategorien** – Navigieren Sie zu **Markenverwaltung** und klicken Sie auf **Kategorien**. Kategorien werden auf globaler Ebene definiert und gelten für alle Marken in der Markenverwaltung.

  ![Markenverwaltung mit Kategorien in der Navigation](/help/assets/brand-centric-experience/llmo-app-shell.png)

* **Themen und Prompts** – Navigieren Sie zu **Prompt-Verwaltung**, um Themen und Prompts zu erstellen, einschließlich der Prompts für eine bestimmte Marke.

>[!NOTE]
>Der genaue Wortlaut der von Ihnen genutzten Prompts für LLMs ist nicht öffentlich verfügbar, da die Prompts von den LLMs nicht offengelegt werden.

>[!NOTE]
>
> Weitere Informationen zum Einrichten von Kategorien, Themen und Prompts finden Sie auf der Seite [Best Practices bei der Konfiguration von Kategorien, Themen und Prompts](/help/overview/best-practices-topics-prompts.md).

## Schritt 3: Markenpräsenz-Erkenntnisse

Nachdem Ihre Domain integriert wurde, erhalten Sie in der Ansicht „Markenpräsenz“ erste Erkenntnisse basierend auf den beim Onboarding automatisch generierten Prompts Sobald Sie Ihre eigenen Kategorien, Themen und Prompts angepasst haben, löst Adobe Brand Visibility automatisch die Markenpräsenz-Analyse anhand der von Ihnen angegebenen Prompts aus. Die Ergebnisse sind innerhalb von 24 Stunden verfügbar.

Navigieren Sie zu **Markenpräsenz** und wählen Sie über das Dropdown-Menü „Marke“ eine Marke aus, für die Sie die Markenpräsenz anzeigen möchten. Mit diesem Erlebnis können Sie auch die Markensichtbarkeit auf einer Ebene für **alle Marken** anzeigen.

## Schritt 4: Bereitstellen von Informationen für die CDN-Protokollweiterleitung {#step-4}

Um Erkenntnisse zu Agent-basiertem Traffic und Referral Traffic zu erhalten, registrieren Sie die CDN-Protokollweiterleitung, damit Adobe Brand Visibility Ihre Zugriffsprotokolle lesen kann.

### CDN-Protokollweiterleitung

Sie können Informationen zur CDN-Protokollweiterleitung unter **Markenverwaltung** wie folgt hinzufügen: Öffnen Sie **Markenverwaltung** und klicken Sie auf das Label **CDN**.

![Markenverwaltung – CDN-Protokollweiterleitung](/help/assets/brand-centric-experience/brands-management-cdn.png)

>[!NOTE]
>Einzelheiten zur Protokollweiterleitung bei Verwendung eines kundenseitig verwalteten CDN (BYOCDN) finden Sie unter [BYOCDN-Protokollweiterleitung – Überblick](/help/overview/log-forwarding/log-forwarding-overview.md)


## Schritt 5: Erkunden der Dashboards und Einleiten von Maßnahmen

Nachdem Sie die Informationen zur CDN-Protokollweiterleitung angegeben haben, können Sie im Navigationsbereich auf der linken Seite auf das gewünschte Dashboard zugreifen.

* Zeigen Sie die [Ansicht „Markensichtbarkeit“](/help/dashboards/brand-visibility-overview.md) an und zeigen Sie Ihre Sichtbarkeitsberwertung an und verfolgen Sie die Leistung im Vergleich zu anderen Marken.
* Zeigen Sie die Dashboards [Agent-basierter Traffic](/help/dashboards/agentic-traffic.md) und [Referral Traffic](/help/dashboards/referral-traffic.md) an, nachdem die CDN-Protokollweiterleitung konfiguriert wurde.
* [Möglichkeiten](/help/dashboards/opportunities-overview.md) nutzen, um Verbesserungen für Inhalte und technische Aspekte zu identifizieren.
* Daten exportieren und mit Ihrem Team zusammenarbeiten oder Ihre Kolleginnen und Kollegen zur Verwendung des Produkts einladen.

Um die Funktionen von Adobe Brand Visibility vollständig zu verstehen, sollten Sie sich alle verfügbaren [Dashboards](/help/dashboards/dashboards-overview.md) genau ansehen.

