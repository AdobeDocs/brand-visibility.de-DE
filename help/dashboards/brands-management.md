---
title: Markenverwaltung
description: Erfahren Sie, wie Sie mit der Markenverwaltung Marken erstellen, Märkte konfigurieren, URLs und Verbindungen verwalten und Prompts organisieren können.
source-git-commit: ec33d042e340f9fceaaf10721fce2681b4fe09a5
workflow-type: ht
source-wordcount: '2907'
ht-degree: 100%
---

# Markenverwaltung

Die Markenverwaltung ist der zentrale Ort, an dem Sie die von Ihnen in Adobe Brand Visibility überwachten Marken konfigurieren und verwalten können. Von hier aus können Sie Marken erstellen, die Märkte konfigurieren, in denen Ihre Marke überwacht wird, Websites und Aliasse verwalten, Prompts organisieren und andere Marken in Ihrem Markt verfolgen.

Jede Markenpräsenz, Prompt-Strategie, Prompt-Bibliothek und Möglichkeit in Adobe Brand Visibility ist mit einer Marke verknüpft.

![Seite „Markenverwaltung“, auf der aktive und ausstehende Marken aufgelistet sind](/help/dashboards/assets/brands-management-overview.png)

## Erstellen einer Marke {#create-a-brand}

Eine Marke stellt das Unternehmen, das Produkt oder die Organisation dar, das bzw. die Sie in KI-generierten Antworten überwachen möchten.

Während der Testphase erstellen Sie im Rahmen des Onboardings eine einzige Marke. Erweiterte Editionen unterstützen die Erstellung und Verwaltung mehrerer Marken über die Markenverwaltung.

So erstellen Sie eine Marke:

1. Navigieren Sie zu **Konfiguration** > **Markenverwaltung**.
1. Wählen Sie **Marke erstellen** aus.
1. Geben Sie den Markennamen ein.
1. Geben Sie optional eine Beschreibung ein.
1. Wählen Sie die Branche aus.
1. Verknüpfen Sie die Marke mit einer Website.
1. Wählen Sie **Erstellen** aus.

Sie können eine Marke auch als **Ausstehend** speichern, bevor Sie sie aktivieren, wenn diese eine zusätzliche Überprüfung erfordert.

![Der Assistent „Marke hinzufügen“ zeigt den Schritt „Grundlagen“ mit Markenname, Beschreibung und Branche](/help/dashboards/assets/brands-management-create-brand.png)

## Konfigurieren von Märkten {#configure-markets}

Märkte definieren, wo Adobe Brand Visibility Ihre Markenpräsenz misst.

Jeder Markt umfasst Folgendes:

* Land oder Region
* Sprache
* Website

Sie können für jede Marke mehrere Märkte konfigurieren, um das Erscheinungsbild Ihrer Marke über verschiedene Regionen und Sprachen hinweg zu überwachen.

Mit erweiterten Editionen können Sie bei der Erstellung eines Marktes optional ein von Semrush bereitgestelltes Starter-Set mit Prompts hinzuzufügen.

![Fügen Sie ein Marktdialogfeld mit Land, Sprache, Markt-Site und einer Option zum Hinzufügen von Semrush bereitgestellten Prompts hinzu](/help/dashboards/assets/brands-management-configure-markets.png)

## Verwalten von Marken-URLs {#manage-brand-urls}

Verwenden Sie die Registerkarte **URLs**, um die mit Ihrer Marke verknüpften Websites zu verwalten.

Marken-URLs bestimmen, welche Websites Adobe Brand Visibility Ihrer Marke zuordnet, wenn die Markenpräsenz überwacht und Erkenntnisse gewonnen werden.

Jede URL weist einen der folgenden Status auf:

| Status | Beschreibung |
|---|---|
| **Onboarding abgeschlossen** | Die Domain wurde bei Adobe Brand Visibility registriert. Adobe Brand Visibility kann den Inhalt der Site analysieren, Optimierungsmöglichkeiten vor Ort generieren und CDN-basierte Funktionen wie Agent-basierten Traffic und Referral Traffic verbinden. |
| **Site nicht registriert** | Die URL ist nur zum Tracking der Zitierungen mit der Marke verknüpft. Adobe Brand Visibility analysiert den Inhalt der Site nicht und generiert keine Onsite-Möglichkeiten, bis das Onboarding der Domain abgeschlossen wurde. |

### Hinzufügen einer URL {#add-a-url}

Fügen Sie eine URL hinzu, um Ihrer Marke eine zusätzliche Website zuzuordnen.

Durch Hinzufügen einer URL kann Adobe Brand Visibility Zitierungen und Erwähnungen für diese Website als Teil Ihrer Markenpräsenz erkennen. Wenn Sie jedoch nur eine URL hinzufügen, wird die Domain **nicht** zur Inhaltsanalyse integriert.

Beispiele dafür sind:

* Regionale Websites
* Produkt-Websites
* Microsites
* Social-Media-Profile
* Verdiente Inhaltsquellen

### Onboarding einer Domain {#onboard-a-domain}

Beim Onboarding einer Domain wird sie bei Adobe Brand Visibility für die Inhaltsanalyse und -optimierung registriert.

Wenn eine Domain integriert wird, kann Adobe Brand Visibility Folgendes durchführen:

* Crawlen und Analysieren des Website-Contents.
* Generieren von Optimierungsmöglichkeiten vor Ort.
* Verbinden der CDN-Protokollweiterleitung.
* Anzeigen von Erkenntnissen aus Agent-basiertem Traffic und Referral Traffic.
* Messen der Auswirkung von bereitgestellten Optimierungen.

Während der **Testversion** integrieren Sie **eine Domain** als Teil des Aktivierungs- und Onboarding-Prozesses der Testversion. Diese Domain wird während des gesamten Testzeitraums zur primären Website, die für die Inhaltsanalyse verwendet wird.

Im **erweiterten Erlebnis** können Sie zusätzliche Domains über die Registerkarte **URLs** integrieren. Wenn eine URL **Site nicht registriert** anzeigt, müssen Sie die Domain integrieren, um Onsite-Analyse- und -Optimierungsfunktionen zu entsperren.

>[!NOTE]
>
>Eine URL kann mit einer Marke verknüpft werden, ohne integriert zu werden. In diesem Zustand verwendet Adobe Brand Visibility die URL für das Tracking von Zitierungen, aber Onsite-Analysen, Optimierungsmöglichkeiten und CDN-basierte Funktionen sind erst verfügbar, wenn die Domain integriert wurde.

## Verwalten von Verbindungen {#manage-connections}

Nachdem eine Domain integriert wurde, können Sie zusätzliche Verbindungen für diese URL konfigurieren.

So verwalten Sie Verbindungen:

1. Navigieren Sie zu **Konfiguration** > **Markenverwaltung**.
1. Wählen Sie eine Marke aus.
1. Öffnen Sie die Registerkarte **URLs**.
1. Wählen Sie eine integrierte URL aus.
1. Klicken Sie auf **Verbindungen verwalten**.

Die verfügbaren Verbindungen richten sich nach der ausgewählten URL.

![Zeile mit der integrierten URL mit hervorgehobener Schaltfläche „Verbindungen verwalten“](/help/dashboards/assets/brands-management-manage-connections-button.png)

![Dialogfeld „Verbindungen verwalten“ mit den Registerkarten „CDN-Konfiguration“, „Google Search Console“ und „Analyse“](/help/dashboards/assets/brands-management-manage-connections-modal.png)

### CDN-Konfiguration {#cdn-configuration}

Konfigurieren Sie Ihr CDN, um Website-Analysen und KI-Traffic-Funktionen zu aktivieren.

Auf der Registerkarte „CDN-Konfiguration“ haben Sie folgende Möglichkeiten:

* Stellen Sie sicher, dass Adobe Brand Visibility auf Ihre öffentlichen Seiten zugreifen kann.
* Konfigurieren Sie die CDN-Protokollweiterleitung, um Erkenntnisse aus Agent-basiertem Traffic und Referral Traffic zu aktivieren.
* Konfigurieren Sie das Routing, um Edge-basierte Optimierungsbereitstellungen zu unterstützen. Weitere Informationen finden Sie unter [Optimize at Edge](/help/dashboards/optimize-at-edge/overview.md).

Verbindungsstatus und Setup-Fortschritt werden für jede Funktion angezeigt. Weitere Informationen finden Sie unter [BYOCDN-Protokollweiterleitung](/help/overview/log-forwarding/log-forwarding-overview.md).

### Google Search Console {#google-search-console}

Verbinden Sie Google Search Console, um Adobe Brand Visibility mit Suchleistungsdaten anzureichern.

Nach dem Verbinden Ihres Kontos kann Adobe Brand Visibility die Metriken von Google Search Console verwenden, um zusätzlichen Kontext für Optimierungsmöglichkeiten und Suchleistung bereitzustellen. Weitere Informationen finden Sie unter [Google Search Console](/help/dashboards/customer-configuration.md#google-console).

### Analytics {#analytics}

Verbinden Sie Ihren Analytics-Anbieter, um die geschäftlichen Auswirkungen von KI-gesteuertem Traffic zu messen.

Zu den unterstützten Anbietern gehören:

* [Adobe Analytics](/help/dashboards/adobe-analytics-integration.md)
* [Google Analytics 4](/help/dashboards/google-analytics-integration.md)

Analytics-Integrationen ermöglichen die Erstellung von Berichten zu Referral Traffic, Interaktionen, Konversionen und Umsätzen, die dem KI-generierten Traffic zugeordnet werden.

## Verwalten von Aliassen {#manage-aliases}

Aliasse stellen alternative Namen für Ihre Marke dar, die in KI-generierten Antworten angezeigt werden können.

Sie können beispielsweise Abkürzungen, Produktnamen oder häufig verwendete Markenvarianten als Aliasse konfigurieren. Erwähnungen dieser Aliasse werden beim Berechnen der Markenpräsenz der übergeordneten Marke zugeordnet.

![Registerkarte „Markenaliasse“ ohne konfigurierte Aliasse](/help/dashboards/assets/brands-management-aliases.png)

## Verwalten von Kategorien {#manage-categories}

Kategorien dienen dazu, Prompts für eine Marke in all ihren Märkten zu organisieren. Sie bieten eine konsistente Möglichkeit, verwandte Prompts unabhängig vom Markt, in dem sie getrackt werden, zu organisieren, zu filtern und Berichte dazu zu erstellen.

Jede Kategorie enthält eine Sammlung von Prompts, die nach einem gemeinsamen Thema gruppiert sind.

* Im **Testerlebnis** werden Prompts unter **Themen** organisiert.
* Im **erweiterten Erlebnis** werden **Themen** in **Unterkategorien** umbenannt, wodurch eine flexiblere Organisationsstruktur entsteht, während die Beziehung zu den Kategorien erhalten bleibt.

Verwenden Sie die Registerkarte **Kategorien** für Folgendes:

* Erstellen und Verwalten von Kategorien.
* Erstellen und Verwalten von Themen (Testversion) oder Unterkategorien (erweitert).
* Anzeigen der Anzahl der Prompts, die jeder Kategorie zugewiesen wurden.
* Anzeigen der Märkte, in denen Prompts in der Kategorie getrackt werden.

### Erstellen einer Kategorie {#create-a-category}

So erstellen Sie eine Kategorie:

1. Navigieren Sie zu **Konfiguration** > **Markenverwaltung**.
1. Wählen Sie die Marke aus, die Sie verwalten möchten.
1. Öffnen Sie die Registerkarte **Kategorien**.
1. Wählen Sie **Kategorie hinzufügen** aus.
1. Geben Sie einen Kategorienamen ein.
1. Speichern Sie Ihre Änderungen.

>[!NOTE]
>
>Kategorien sind sowohl in der Testversion als auch in den erweiterten Erlebnissen verfügbar. Im erweiterten Erlebnis werden **Themen** in **Unterkategorien** umbenannt. Vorhandene Themen werden beibehalten und werden nach dem Upgrade in der entsprechenden Kategorie als Unterkategorien angezeigt.

![Verwalten Sie Ihre Registerkarte „Kategorien“ mit einer Liste von Kategorien, der Prompt-Anzahl und Märkten](/help/dashboards/assets/brands-management-categories.png)

## Verwalten benutzerdefinierter Tags {#manage-custom-tags}

>[!IMPORTANT]
>
>Benutzerdefinierte Tags stehen nur zahlender Adobe Brand Visibility-Kundschaft zur Verfügung.

Mit benutzerdefinierten Tags können Sie die Prompts in Ihrer Prompt-Bibliothek mit eigenen Begriffen kennzeichnen. Anschließend können Sie Gruppen von Prompts, die für Ihr Team wichtig sind, finden, filtern und verwalten – über die Kategorie und Unterkategorie hinaus, die jeder Prompt bereits hat.

Sie können für jede Marke in der **Markenverwaltung** Tags erstellen und pflegen. Sie weisen die Tags den Prompts entweder in der **Prompt-Bibliothek** oder beim Tracken neuer Prompts über **Überblick über die Sichtbarkeit**, **Prompt-Recherche** und **Marktvergleich** zu.

### Was sind benutzerdefinierte Tags? {#what-are-custom-tags}

Ein benutzerdefiniertes Tag ist ein Label, das Sie definieren und an Prompts anhängen. Jeder Prompt kann mehrere Tags haben und dasselbe Tag kann für mehrere Prompts verwendet werden.

Tags können zwei Ebenen haben:

* **Tag**: ein Label der obersten Ebene, z. B. „Produktlinie“.
* **Untergeordnetes Tag**: ein Label, das unter einem Tag verschachtelt ist, z. B. „Produktlinie“ › „Espresso“ und „Produktlinie“ › „Cold Brew“.

Tags gehören zu einer Marke. Beim Erstellen eines Tags wählen Sie die Märkte der Marke (Land und Sprache) aus, in denen es verfügbar ist.

#### Benutzerdefinierte Tags im Vergleich zu Kategorien {#custom-tags-compared-with-categories}

Nachfolgend finden Sie einen kurzen Vergleich zwischen Kategorien und benutzerdefinierten Tags:

|  | Kategorie und Unterkategorie | Benutzerdefinierte Tags |
|---|---|---|
| **Zweck** | Prompts nach einem gemeinsamen Fokusbereich gruppieren. | Prompts nach beliebigen Dimensionen kennzeichnen, die Ihr Team benötigt. |
| **Erforderlich** | Jeder Prompt hat eine Kategorie. Die Unterkategorie ist optional. | Optional. |
| **Anzahl pro Prompt** | Eine Kategorie und höchstens eine Unterkategorie. | Mehrere Tags pro Prompt. |
| **Wo Sie sie verwalten** | Registerkarte **Kategorien** in der Markenverwaltung. | Registerkarte **Tags** in der Markenverwaltung. |

Verwenden Sie benutzerdefinierte Tags für Folgendes:

* Gruppieren von Prompts nach den Anforderungen Ihres Teams (unabhängig von ihrer Kategorie).
* Filtern der Prompt-Bibliothek nach den Prompts, die zu einer bestimmten Gruppe gehören.
* Anwenden oder Entfernen eines Labels bei mehreren Prompts gleichzeitig.
* Beibehalten der Begriffe Ihrer Organisation beim Importieren oder Exportieren von Prompts als CSV.
* Kennzeichnen neuer Prompts beim Tracken, damit sie von Anfang an organisiert sind.

### Funktionsweise von benutzerdefinierten Tags {#how-custom-tags-work}

* Die Administration erstellt die Tags und untergeordneten Tags für eine Marke in der **Markenverwaltung**.
* Benutzende weisen Prompts in der **Prompt-Bibliothek** Tags zu: einzeln pro Prompt, per Massenvorgang oder über einen CSV-Import.
* Wenn Sie neue Prompts über **Überblick über die Sichtbarkeit**, **Prompt-Recherche** oder **Marktvergleich** tracken, können Sie im selben Dialogfeld Tags hinzufügen.
* In der Prompt-Bibliothek zeigt die Spalte **Tags** die Tags jedes Prompts an und der Filter **Tags** grenzt die Liste auf Prompts mit den von Ihnen ausgewählten Tags ein.

Beachten Sie beim Arbeiten mit benutzerdefinierten Tags Folgendes:

* Um Tags zu erstellen, zu bearbeiten oder zu löschen, navigieren Sie zu **Konfiguration** > **Markenverwaltung**, öffnen Sie eine Marke und wählen Sie die Registerkarte **Tags** aus.
* Um Prompts Tags zuzuweisen und nach Tag zu filtern, navigieren Sie zu **Prompt-Verwaltung** > **Prompt-Bibliothek**.

Sie benötigen die Berechtigung zum Bearbeiten der Markenkonfiguration, um Tags zu verwalten oder die Tags von Prompts zu ändern. Benutzende ohne Berechtigung können Tags sehen, sie jedoch nicht ändern.

### Verwalten von Tags in der Markenverwaltung {#manage-tags-in-brands-management}

Auf der Registerkarte **Tags** werden alle Tags für die Marke aufgelistet. Für jedes Tag zeigt die Tabelle Folgendes:

* **Name**: der Name des Tags. Erweitern Sie ein Tag, um seine untergeordneten Tags anzuzeigen.
* **Prompts**: die Anzahl der Prompts, die das Tag verwenden. Bei einem Tag mit untergeordneten Tags umfasst dies auch Prompts, die mit den untergeordneten Tags versehen sind.
* **Märkte**: die Märkte, in denen das Tag verfügbar ist.
* **Aktionen**: Bearbeiten oder Löschen des Tags.

Verwenden Sie das Suchfeld über der Tabelle, um ein Tag anhand des Namens zu finden.

![Registerkarte „Tags“ in der Markenverwaltung mit einer Liste der Tags und untergeordneten Tags mit Prompt-Anzahl, Märkten sowie Aktionen zum Bearbeiten und Löschen](/help/dashboards/assets/brands-management-tags-tab.png)

#### Erstellen eines Tags {#create-a-tag}

So erstellen Sie ein Tag:

1. Navigieren Sie zu **Konfiguration** > **Markenverwaltung**.
1. Wählen Sie das Bearbeitungssymbol für die Marke aus.
1. Wählen Sie die Registerkarte **Tags** aus.
1. Wählen Sie **Tag hinzufügen** aus.
1. Geben Sie unter **Name** den Tag-Namen ein.
1. Wählen Sie unter **Märkte** die Märkte aus, in denen das Tag verfügbar sein soll. **Alle Märkte** ist standardmäßig ausgewählt.
1. Belassen Sie **Übergeordnetes Tag** auf **Kein (Tag der obersten Ebene)**.
1. Klicken Sie auf **Speichern**.

![Dialogfeld „Tag hinzufügen“ mit dem Namen „Produktlinie“, Auswahl aller Märkte und ohne übergeordnetes Tag](/help/dashboards/assets/brands-management-tags-add-tag.png)

#### Erstellen eines untergeordneten Tags {#create-a-sub-tag}

Befolgen Sie die Schritte zum Erstellen eines Tags und wählen Sie unter **Übergeordnetes Tag** das Tag aus, zu dem das neue untergeordnete Tag gehört.

![Dialogfeld „Tag hinzufügen“ mit dem Namen „Espresso“ und „Produktlinie“ als ausgewähltem übergeordnetem Tag](/help/dashboards/assets/brands-management-tags-add-sub-tag.png)

#### Regeln für Tag-Namen {#tag-name-rules}

Beachten Sie beim Hinzufügen eines Tag-Namens die folgenden Regeln:

* Ein Name kann bis zu 100 Zeichen lang sein.
* Namen können Buchstaben, Zahlen, Leerzeichen und die folgenden Zeichen enthalten: `. & - $ + ' # , ?`
* Jedes andere Zeichen wird durch ein Leerzeichen ersetzt. Wenn sich der Name dadurch ändert, wird im Dialogfeld angezeigt, wie er gespeichert wird, z. B. `Will be saved as "Espresso Ristretto"`.
* Einige Namen sind für integrierte Prompt-Labels reserviert und können nicht verwendet werden: „category“, „tag“, „intent“, „origin“, „type“ und „source“.

#### Bearbeiten eines Tags {#edit-a-tag}

So bearbeiten Sie ein Tag:

1. Wählen Sie auf der Registerkarte **Tags** das Bearbeitungssymbol neben dem Tag aus.
1. Ändern Sie **Name**, **Märkte** oder **Übergeordnetes Tag**.
1. Klicken Sie auf **Speichern**.

Sie können ein untergeordnetes Tag unter ein anderes übergeordnetes Tag verschieben oder es zu einem Tag der obersten Ebene machen, indem Sie **Kein (Tag der obersten Ebene)** auswählen. Ein Tag mit untergeordneten Tags kann nicht unter ein anderes Tag verschoben werden.

Wenn Sie ein Tag umbenennen, behalten die Prompts, die es verwenden, das Tag bei und zeigen den neuen Namen an.

>[!IMPORTANT]
>
>Wenn Sie die Auswahl eines Marktes unter **Märkte** aufheben, werden das Tag und seine untergeordneten Tags in diesem Markt dauerhaft gelöscht. Prompts in diesem Markt verlieren das Tag. Adobe Brand Visibility fordert Sie zur Bestätigung auf, bevor der Markt entfernt wird.

![Dialogfeld „Tag bearbeiten“ mit einem Namen, bei dem beim Speichern ein Schrägstrich durch ein Leerzeichen ersetzt wird](/help/dashboards/assets/brands-management-tags-edit-tag.png)

#### Löschen eines Tags {#delete-a-tag}

So löschen Sie ein Tag:

1. Wählen Sie auf der Registerkarte **Tags** das Löschsymbol neben dem Tag aus.
1. Überprüfen Sie die Bestätigungsmeldung. Darin werden die Märkte, aus denen das Tag gelöscht wird, alle untergeordneten Tags, die mit ihm gelöscht werden, und die Anzahl der Prompts, die es verwenden, aufgeführt.
1. Klicken Sie auf **Löschen**.

Wenn Sie ein Tag löschen, wird es aus allen Prompts entfernt, die es verwenden. Die Prompts selbst werden nicht gelöscht und behalten ihre anderen Tags. Beim Löschen eines Tags werden auch alle untergeordneten Tags gelöscht.

![Bestätigungsdialogfeld zum Löschen des Tags, in dem der Markt und die Anzahl der Prompts, die das Tag verwenden, aufgelistet sind](/help/dashboards/assets/brands-management-tags-delete-tag.png)

### Zuweisen von Tags in der Prompt-Bibliothek {#assign-tags-in-the-prompt-library}

Um Tags in der Prompt-Bibliothek zuzuweisen, navigieren Sie zu **Prompt-Verwaltung** > **Prompt-Bibliothek** und wählen Sie die Marke und den Markt aus. In der Spalte **Tags** werden die Tags jedes Prompts angezeigt. Wenn ein Prompt mehr Tags hat, als in die Spalte passen, wählen Sie **+ weitere** aus, um alle anzuzeigen.

![Prompt-Bibliothek mit der Spalte „Tags“, dem Filter „Tags“ und den Schaltflächen „Tags zuweisen“ und „Tags entfernen“](/help/dashboards/assets/brands-management-tags-prompt-library.png)

#### Hinzufügen von Tags zu einem Prompt {#add-tags-to-one-prompt}

So fügen Sie einem bestimmten Prompt Tags hinzu:

1. Wählen Sie in der Zeile des Prompts **Bearbeiten** aus.
1. Suchen Sie unter **Tags** nach einem Tag und wählen Sie es aus. Wiederholen Sie diesen Vorgang, um weitere Tags hinzuzufügen.
1. Um ein Tag zu entfernen, wählen Sie das **x** auf seinem Label aus.
1. Klicken Sie auf **Speichern**.

Sie können Tags auch hinzufügen, wenn Sie mit **Prompt hinzufügen** einen Prompt erstellen.

![Dialogfeld „Prompt bearbeiten“ mit dem Feld „Tags“ und zwei ausgewählten Tags](/help/dashboards/assets/brands-management-tags-edit-prompt.png)

#### Erstellen eines Tags beim Bearbeiten eines Prompts {#create-a-tag-while-you-edit-a-prompt}

Wenn das benötigte Tag noch nicht vorhanden ist, können Sie es erstellen, ohne das Dialogfeld verlassen zu müssen:

1. Wählen Sie unter **Tags** die Option **Tag erstellen** aus.
1. Geben Sie im Panel **Neues Tag** einen Wert für **Name** ein und wählen Sie für ein untergeordnetes Tag unter **Übergeordnetes Tag** ein Tag aus.
1. Wählen Sie **Tag erstellen** aus. Das neue Tag wird dem Prompt hinzugefügt.

Ein auf diese Weise erstelltes Tag ist im aktuellen Markt verfügbar. Um es in anderen Märkten verfügbar zu machen, bearbeiten Sie es in der **Markenverwaltung**.

![Dialogfeld „Prompt bearbeiten“ mit geöffnetem Panel „Neues Tag“](/help/dashboards/assets/brands-management-tags-create-tag-inline.png)

#### Hinzufügen oder Entfernen von Tags bei vielen Prompts {#add-or-remove-tags-on-many-prompts}

Verwenden Sie **Tags zuweisen** und **Tags entfernen**, um die Tags vieler Prompts in einem Schritt zu ändern.

1. Wählen Sie die Prompts aus:
   * Um bestimmte Prompts zu ändern, aktivieren Sie deren Kontrollkästchen. Die Schaltflächen zeigen an, wie viele Prompts ausgewählt sind, z. B. **Tags zuweisen (4)**.
   * Um alle Prompts in der aktuellen Ansicht zu ändern, aktivieren Sie keine Kontrollkästchen. Die Änderung gilt für alle Prompts, die Ihrer aktuellen Suche und Ihren aktuellen Filtern entsprechen.
1. Wählen Sie **Tags zuweisen** oder **Tags entfernen** aus.
1. Im Dialogfeld wird bestätigt, für wie viele Prompts die Änderung gilt. Wählen Sie die Tags aus, die hinzugefügt oder entfernt werden sollen.
1. Wählen Sie **Zuweisen** oder **Entfernen** aus.

Nach Abschluss der Aktualisierung wird im Dialogfeld angezeigt, wie viele Prompts aktualisiert wurden, unverändert geblieben oder fehlgeschlagen sind, und alle fehlgeschlagenen Prompts werden mit dem Grund aufgelistet. Wenn die gesamte Aktualisierung fehlschlägt, wählen Sie **Erneut versuchen** aus.

![Dialogfeld „Tags zuweisen“ mit einem ausgewählten Tag für 4 Prompts](/help/dashboards/assets/brands-management-tags-assign-tags.png)

![Dialogfeld „Tags aktualisiert“ mit der Anzahl der aktualisierten, unveränderten und fehlgeschlagenen Prompts](/help/dashboards/assets/brands-management-tags-assign-tags-result.png)

#### Filtern von Prompts nach Tag {#filter-prompts-by-tag}

So filtern Sie Prompts nach Tag:

1. Öffnen Sie in der Prompt-Bibliothek den Filter **Tags**.
1. Wählen Sie mindestens ein Tag aus.

Die Liste zeigt Prompts an, die **mindestens eines** der ausgewählten Tags haben. Wenn Sie ein Tag mit untergeordneten Tags auswählen, enthält die Liste auch Prompts, die mit diesen untergeordneten Tags versehen sind. Um ein Tag aus dem Filter zu entfernen, wählen Sie das **x** auf seinem Label aus.

#### Importieren und Exportieren von Tags mit CSV {#import-and-export-tags-with-csv}

* **CSV exportieren** umfasst eine Spalte **tags** mit den Tags jedes Prompts.
* **CSV importieren** liest eine optionale Spalte **tags**. Die anderen Spalten sind **prompt** und **category** (erforderlich) und **subcategory** (optional).

In der Spalte **tags**:

* Trennen Sie Tags mit einem Semikolon (`;`).
* Schreiben Sie ein untergeordnetes Tag als `Tag > Sub-tag`.

Beispiel: `Product line > Espresso; Campaign > Holiday 2026`

Wenn ein Tag in der Datei noch nicht vorhanden ist, wird es beim Import erstellt.

### Zuweisen von Tags beim Tracken von Prompts {#assign-tags-when-you-track-prompts}

Wenn Sie ein Thema über **Überblick über die Sichtbarkeit**, **Prompt-Recherche** oder **Marktvergleich** tracken, können Sie die neuen Prompts im selben Schritt mit Tags versehen. Sie müssen anschließend nicht mehr die Prompt-Bibliothek öffnen, um sie mit Tags zu versehen.

1. Öffnen Sie **Überblick über die Sichtbarkeit**, **Prompt-Recherche** oder **Marktvergleich**.
1. Wählen Sie in einer Themen- oder Prompt-Zeile **Verfolgen** aus.

   ![Thementabelle unter „Marktvergleich“ mit der Schaltfläche „Verfolgen“ in jeder Zeile](/help/dashboards/assets/brands-management-tags-market-comparison-track.png)

1. Wählen Sie im Dialogfeld die hinzuzufügenden Prompts und dann **Marke**, **Markt**, **Sprache** und **Kategorie** aus. Das Feld **Tags** wird angezeigt, nachdem Sie die Marke und den Markt ausgewählt haben.
1. Wählen Sie unter **Tags** mindestens ein Tag aus. Sie können auch **Tag erstellen** auswählen, um ein neues Tag zu erstellen.
1. Wählen Sie **Prompts hinzufügen** aus.

![Dialogfeld „Thema zur Konfiguration hinzufügen“ mit dem Feld „Tags“ und einem ausgewählten Tag](/help/dashboards/assets/brands-management-tags-track-dialog.png)

Beachten Sie Folgendes:

* Die ausgewählten Tags werden auf **alle** Prompts angewendet, die Sie in diesem Schritt hinzufügen. Um Prompts unterschiedliche Tags zuzuweisen, tracken Sie sie entweder separat oder ändern Sie ihre Tags später in der Prompt-Bibliothek.
* Tags sind marken- und marktspezifisch. Wenn Sie die Marke oder den Markt im Dialogfeld ändern, wird die Auswahl der Tags aufgehoben.
* Wenn sich ein Prompt, den Sie tracken, bereits in Ihrer Prompt-Bibliothek befindet, werden seine Tags durch die Tags ersetzt, die Sie im Dialogfeld auswählen. Wenn Sie keine Tags auswählen, werden seine vorhandenen benutzerdefinierten Tags entfernt.

### Beschränkungen für benutzerdefinierte Tags {#custom-tag-limits}

| Beschränkung | Wert |
|---|---|
| Länge des Tag-Namens | 100 Zeichen |
| Tag-Ebenen | Tag und eine Ebene untergeordneter Tags |
| Tags pro Prompt | 50, einschließlich der Kategorie und Unterkategorie des Prompts |
| Tags in einem Filter der Prompt-Bibliothek | 50 |

Weitere Informationen zur Prompt-Bibliothek finden Sie unter [Prompt-Bibliothek](/help/dashboards/prompt-management.md#prompt-library).

## Tracken anderer Marken {#track-other-brands}

Sie können zusätzliche Marken konfigurieren, um den Kontext für Ihren Markenpräsenz bereitzustellen.

Geben Sie für jede getrackte Marke Folgendes an:

* Markenname
* Website

Das Tracking anderer Marken ermöglicht es der Markenpräsenz, Ihre Leistung mit anderen Marken im selben Markt zu vergleichen.

![Registerkarte „Tracking anderer Marken“ mit Optionen zum Hochladen einer CSV-Datei oder Hinzufügen einer anderen Marke](/help/dashboards/assets/brands-management-track-other-brands.png)
