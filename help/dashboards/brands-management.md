---
title: Markenverwaltung
description: Erfahren Sie, wie Sie mit der Markenverwaltung Marken erstellen, Märkte konfigurieren, URLs und Verbindungen verwalten und Prompts organisieren können.
source-git-commit: ec33d042e340f9fceaaf10721fce2681b4fe09a5
workflow-type: tm+mt
source-wordcount: '2907'
ht-degree: 39%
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
>Benutzerdefinierte Tags stehen nur zahlenden Adobe Brand Visibility-Kunden zur Verfügung.

Mit benutzerdefinierten Tags können Sie die Eingabeaufforderungen in Ihrer Eingabeaufforderungsbibliothek mit eigenen Begriffen beschriften. Sie können dann über die Kategorie und Unterkategorie, die jede Eingabeaufforderung bereits hat, hinaus Gruppen von Eingabeaufforderungen finden, filtern und verwalten, die für Ihr Team von Bedeutung sind.

Sie können Tags für jede Marke in „Markenverwaltung **erstellen und**. Sie können sie Eingabeaufforderungen entweder in der **Eingabeaufforderungsbibliothek** oder während Sie neue Eingabeaufforderungen aus **Sichtbarkeitsübersicht**, **Eingabeaufforderungssuche** und **Marktvergleich** verfolgen.

### Was sind benutzerdefinierte Tags? {#what-are-custom-tags}

Ein benutzerdefiniertes Tag ist eine Beschriftung, die Sie definieren und an Eingabeaufforderungen anhängen. Jede Eingabeaufforderung kann mehrere Tags enthalten, und dasselbe Tag kann in mehreren Eingabeaufforderungen verwendet werden.

Tags können zwei Ebenen haben:

* **Tag**: eine Kennzeichnung der obersten Ebene, z. B. „Produktlinie“.
* **Unter-Tag**: ein Etikett, das unter einem Tag verschachtelt ist, z. B. „Product line“ › „Espresso“ und „Product line“ › „Cold brew“.

Tags gehören zu einer Marke. Wenn Sie ein Tag erstellen, wählen Sie die Markenmärkte (Land und Sprache) aus, in denen es verfügbar ist.

#### Benutzerdefinierte Tags im Vergleich zu Kategorien {#custom-tags-compared-with-categories}

Nachfolgend finden Sie einen kurzen Vergleich zwischen Kategorien und benutzerdefinierten Tags:

|  | Kategorie und Unterkategorie | Benutzerdefinierte Tags |
|---|---|---|
| **Zweck** | Eingabeaufforderungen nach einem gemeinsamen Fokusbereich gruppieren. | Beschriftung wird nach jeder Dimension gefragt, die Ihr Team benötigt. |
| **Erforderlich** | Jede Eingabeaufforderung hat eine Kategorie. Die Unterkategorie ist optional. | Optional. |
| **Wie viele pro Eingabeaufforderung** | Eine Kategorie und höchstens eine Unterkategorie. | Mehrere Tags pro Eingabeaufforderung |
| **Wo Sie sie verwalten** | Registerkarte **Kategorien** in der Markenverwaltung. | Registerkarte **Tags** in Brands Management. |

Verwenden Sie benutzerdefinierte Tags für Folgendes:

* Die Gruppenaufforderungen entsprechen den Anforderungen Ihres Teams (unabhängig von der Kategorie).
* Filtern Sie die Eingabeaufforderungsbibliothek nach den Eingabeaufforderungen, die zu einer bestimmten Gruppe gehören.
* Wenden Sie eine Kennzeichnung auf mehrere Eingabeaufforderungen gleichzeitig an oder entfernen Sie sie.
* Halten Sie die Bedingungen Ihrer Organisation ein, wenn Sie Eingabeaufforderungen als CSV importieren oder exportieren.
* Beschriftung neuer Eingabeaufforderungen, während Sie sie verfolgen, damit sie von Anfang an organisiert sind.

### Funktionsweise von benutzerdefinierten Tags {#how-custom-tags-work}

* Ein Administrator erstellt die Tags und untergeordneten Tags für eine Marke in **Brands Management**.
* Benutzende weisen Eingabeaufforderungen in der **Eingabeaufforderungsbibliothek“ Tags**: eine Eingabeaufforderung nach der anderen, entweder als Massenimport oder durch CSV-Import.
* Wenn Sie neue Eingabeaufforderungen über **Sichtbarkeitsübersicht**, **Eingabeaufforderungssuche** oder **Marktvergleich** verfolgen, können Sie im selben Dialogfeld Tags hinzufügen.
* In der Eingabeaufforderungsbibliothek zeigt die Spalte **Tags** die Tags jeder Eingabeaufforderung an, und der Filter **Tags** grenzt die Liste auf Eingabeaufforderungen ein, die die von Ihnen ausgewählten Tags enthalten.

Beachten Sie beim Arbeiten mit benutzerdefinierten Tags Folgendes:

* Um Tags zu erstellen, zu bearbeiten oder zu löschen, gehen **zu** > **Markenverwaltung**, öffnen Sie eine Marke und wählen Sie die Registerkarte **Tags** aus.
* Um Tags Eingabeaufforderungen zuzuweisen und nach Tag zu filtern, navigieren Sie zu **Eingabeaufforderungs-Management** > **Eingabeaufforderungsbibliothek**.

Sie benötigen die Berechtigung zum Bearbeiten der Markenkonfiguration, um Tags verwalten oder die Tags bei Eingabeaufforderungen ändern zu können. Benutzende ohne Berechtigung können Tags sehen, sie jedoch nicht ändern.

### Verwalten von Tags in Brands Management {#manage-tags-in-brands-management}

Auf **Registerkarte** Tags“ werden alle Tags für die Marke aufgelistet. Für jedes Tag zeigt die Tabelle:

* **Name**: der Tag-Name. Erweitern Sie ein Tag, um seine untergeordneten Tags anzuzeigen.
* **Prompts**: die Anzahl der Eingabeaufforderungen, die das -Tag verwenden. Bei einem Tag mit untergeordneten Tags enthält dies Eingabeaufforderungen mit untergeordneten Tags.
* **Märkte**: die Märkte, in denen das Tag verfügbar ist.
* **Aktionen**: Bearbeiten oder Löschen des Tags.

Verwenden Sie das Suchfeld über der Tabelle, um ein Tag anhand des Namens zu finden.

![Registerkarte „Tags“ in Brands Management mit einer Liste der Tags und untergeordneten Tags mit sofortiger Zählung, Märkten und Bearbeitungs- und Löschaktionen](/help/dashboards/assets/brands-management-tags-tab.png)

#### Erstellen eines Tags {#create-a-tag}

So erstellen Sie ein Tag:

1. Navigieren Sie **Konfiguration** > **Markenverwaltung**.
1. Wählen Sie das Bearbeitungssymbol für die Marke aus.
1. Wählen Sie die Registerkarte **Tags** aus.
1. Wählen Sie **Tag hinzufügen** aus.
1. Geben **in &quot;**&quot; den Tag-Namen ein.
1. Wählen **unter &quot;**&quot; die Märkte aus, in denen das Tag verfügbar sein soll. **Alle Märkte** ist standardmäßig ausgewählt.
1. Belassen Sie **Übergeordnetes Tag** auf **Ohne (Tag der obersten Ebene)**.
1. Klicken Sie auf **Speichern**.

![Das Dialogfeld „Tag hinzufügen“ mit dem Namen „Product line“, allen ausgewählten Märkten und ohne übergeordnetes Tag](/help/dashboards/assets/brands-management-tags-add-tag.png)

#### Erstellen eines Untertags {#create-a-sub-tag}

Führen Sie die Schritte aus, um ein Tag zu erstellen, und **Sie unter „Übergeordnetes Tag** das Tag aus, zu dem das neue Untertag gehört.

![Das Dialogfeld „Tag hinzufügen“ mit dem Namen Espresso und der ausgewählten Produktlinie als übergeordnetes Tag](/help/dashboards/assets/brands-management-tags-add-sub-tag.png)

#### Tag-Namensregeln {#tag-name-rules}

Beachten Sie beim Hinzufügen eines Tag-Namens die folgenden Regeln:

* Ein Name kann bis zu 100 Zeichen lang sein.
* Namen können Buchstaben, Zahlen, Leerzeichen und die folgenden Zeichen enthalten: `. & - $ + ' # , ?`
* Jedes andere Zeichen wird durch ein Leerzeichen ersetzt. Wenn sich der Name ändert, wird im Dialogfeld angezeigt, wie er gespeichert wird, z. B. `Will be saved as "Espresso Ristretto"`.
* Einige Namen sind für integrierte Eingabeaufforderungsbeschriftungen reserviert und können nicht verwendet werden: Kategorie, Tag, Absicht, Herkunft, Typ und Quelle.

#### Bearbeiten eines Tags {#edit-a-tag}

So bearbeiten Sie ein Tag:

1. Klicken Sie auf **Registerkarte** Tags“ auf das Bearbeitungssymbol neben dem Tag.
1. Ändern Sie **Name**, das **Märkte** oder das **Übergeordnete Tag**.
1. Klicken Sie auf **Speichern**.

Sie können ein untergeordnetes Tag in ein anderes übergeordnetes Tag verschieben oder es zu einem Tag der obersten Ebene machen, indem Sie **Ohne (Tag der obersten Ebene) auswählen**. Ein Tag mit Untertags kann nicht unter ein anderes Tag verschoben werden.

Wenn Sie ein Tag umbenennen, werden die Benutzer, die es verwenden, aufgefordert, das Tag beizubehalten und den neuen Namen anzuzeigen.

>[!IMPORTANT]
>
>Wenn Sie einen Markt in **Märkte** löschen, werden das Tag und seine untergeordneten Tags dauerhaft in diesem Markt gelöscht. Bei Eingabeaufforderungen in diesem Markt geht das Tag verloren. Adobe Brand Visibility bittet Sie, dies zu bestätigen, bevor Sie den Markt entfernen.

![Das Dialogfeld „Tag bearbeiten“ zeigt einen Namen an, der durch einen Schrägstrich ersetzt wird](/help/dashboards/assets/brands-management-tags-edit-tag.png)

#### Tag löschen {#delete-a-tag}

So löschen Sie ein Tag:

1. Klicken Sie auf **Registerkarte** Tags“ auf das Löschsymbol neben dem Tag.
1. Überprüfen Sie die Bestätigungsnachricht. Es werden die Märkte, aus denen das Tag gelöscht wird, alle untergeordneten Tags, die damit gelöscht werden, und die Anzahl der Eingabeaufforderungen, die es verwenden, aufgelistet.
1. Wählen Sie **Löschen** aus.

Wenn Sie ein Tag löschen, wird es aus allen Eingabeaufforderungen entfernt, die es verwenden. Die Eingabeaufforderungen selbst werden nicht gelöscht und sie behalten ihre anderen Tags bei. Beim Löschen eines Tags werden auch alle untergeordneten Tags gelöscht.

![Bestätigungsdialogfeld zum Löschen des Tags, in dem der Markt und die Anzahl der Aufforderungen, die das Tag verwenden, aufgelistet sind](/help/dashboards/assets/brands-management-tags-delete-tag.png)

### Zuweisen von Tags in der Eingabeaufforderungsbibliothek {#assign-tags-in-the-prompt-library}

Um Tags in der Eingabeaufforderungsbibliothek zuzuweisen, gehen Sie zu **Eingabeaufforderungsverwaltung** > **Eingabeaufforderungsbibliothek** und wählen Sie die Marke und den Markt aus. Die Spalte **Tags** zeigt die Tags bei jeder Eingabeaufforderung an. Wenn eine Eingabeaufforderung mehr Tags enthält, als in die Spalte passen, wählen Sie **+ mehr aus** um alle Tags anzuzeigen.

![Bibliothek mit einer Tag-Spalte, einem Tag-Filter und den Schaltflächen „Tags zuweisen“ und „Tags entfernen“](/help/dashboards/assets/brands-management-tags-prompt-library.png)

#### Tags zu einer Eingabeaufforderung hinzufügen {#add-tags-to-one-prompt}

So fügen Sie einer Eingabeaufforderung Tags hinzu:

1. Wählen Sie in der Eingabeaufforderungszeile &quot;**&quot;**.
1. Suchen **in &quot;**&quot; nach einem Tag und wählen Sie es aus. Wiederholen Sie diesen Vorgang, um weitere Tags hinzuzufügen.
1. Um ein Tag zu entfernen, wählen Sie das **x** auf seiner Beschriftung aus.
1. Klicken Sie auf **Speichern**.

Sie können Tags auch hinzufügen, wenn Sie eine Eingabeaufforderung mit &quot;**hinzufügen“**.

![Dialogfeld „Eingabeaufforderung bearbeiten“ mit dem Feld „Tags“ und zwei ausgewählten Tags](/help/dashboards/assets/brands-management-tags-edit-prompt.png)

#### Erstellen eines Tags bei der Bearbeitung einer Eingabeaufforderung {#create-a-tag-while-you-edit-a-prompt}

Wenn das benötigte Tag noch nicht vorhanden ist, können Sie es erstellen, ohne das Dialogfeld verlassen zu müssen:

1. Wählen **unter &quot;**&quot; **Tag erstellen** aus.
1. Geben Sie im Bedienfeld **Neues**&quot; einen **Namen** ein und wählen Sie für ein Untertag ein **Übergeordnetes Tag**.
1. Wählen Sie **Tag erstellen** aus. Das neue Tag wird der Eingabeaufforderung hinzugefügt.

Ein auf diese Weise erstelltes Tag ist im aktuellen Markt verfügbar. Um sie in anderen Märkten verfügbar zu machen, bearbeiten Sie sie in **Brands Management**.

![Das Dialogfeld „Eingabeaufforderung bearbeiten“ mit geöffnetem Bedienfeld „Neues Tag“](/help/dashboards/assets/brands-management-tags-create-tag-inline.png)

#### Bei vielen Eingabeaufforderungen Tags hinzufügen oder entfernen {#add-or-remove-tags-on-many-prompts}

Verwenden Sie **Tags zuweisen** und **Tags entfernen** um die Tags in vielen Eingabeaufforderungen in einem Schritt zu ändern.

1. Eingabeaufforderungen auswählen:
   * Um bestimmte Eingabeaufforderungen zu ändern, aktivieren Sie deren Kontrollkästchen. Die Schaltflächen zeigen an, wie viele Eingabeaufforderungen ausgewählt sind, z. B. **Tags zuweisen (4)**.
   * Um jede Eingabeaufforderung in der aktuellen Ansicht zu ändern, aktivieren Sie keine Kontrollkästchen. Die Änderung gilt für alle Eingabeaufforderungen, die mit Ihrer aktuellen Suche und Ihren aktuellen Filtern übereinstimmen.
1. Wählen Sie **Tags zuweisen** oder **Tags entfernen** aus.
1. Das Dialogfeld bestätigt, für wie viele Eingabeaufforderungen die Änderung gilt. Wählen Sie die Tags aus, die hinzugefügt oder entfernt werden sollen.
1. Wählen Sie **Zuweisen** oder **Entfernen** aus.

Wenn die Aktualisierung abgeschlossen ist, zeigt das Dialogfeld an, wie viele Eingabeaufforderungen aktualisiert, unverändert oder fehlgeschlagen sind, und listet alle fehlgeschlagenen Eingabeaufforderungen mit dem Grund auf. Wenn die gesamte Aktualisierung fehlschlägt, wählen Sie **Erneut versuchen** aus.

![Dialogfeld „Tags zuweisen“ mit einem für vier Eingabeaufforderungen ausgewählten Tag](/help/dashboards/assets/brands-management-tags-assign-tags.png)

![Das Dialogfeld „Tags aktualisiert“ zeigt die Anzahl der Eingabeaufforderungen, die aktualisiert, nicht geändert und fehlgeschlagen wurden](/help/dashboards/assets/brands-management-tags-assign-tags-result.png)

#### Eingabeaufforderungen nach Tag filtern {#filter-prompts-by-tag}

So filtern Sie Eingabeaufforderungen nach Tag:

1. Öffnen Sie in der Eingabeaufforderungsbibliothek den Filter **Tags**.
1. Wählen Sie mindestens ein Tag aus.

Die Liste zeigt Eingabeaufforderungen an, die **eines** der ausgewählten Tags enthalten. Wenn Sie ein Tag mit untergeordneten Tags auswählen, enthält die Liste auch Eingabeaufforderungen, die mit diesen untergeordneten Tags getaggt sind. Um ein Tag aus dem Filter zu entfernen, wählen Sie das **x** auf seiner Beschriftung aus.

#### Importieren und Exportieren von Tags mit CSV {#import-and-export-tags-with-csv}

* **CSV exportieren** enthält eine **Tags**-Spalte mit den Tags jeder Eingabeaufforderung.
* **CSV importieren** liest eine optionale Spalte **Tags**. Die anderen Spalten sind **prompt** und **category** (erforderlich) und **subcategory** (optional).

In der Spalte **Tags**:

* Trennen Sie Tags mit einem Semikolon (`;`).
* Schreiben Sie ein Unter-Tag als `Tag > Sub-tag`.

Beispiel: `Product line > Espresso; Campaign > Holiday 2026`

Wenn ein Tag in der Datei noch nicht vorhanden ist, wird es beim Import erstellt.

### Tags zuweisen, wenn Sie Eingabeaufforderungen verfolgen {#assign-tags-when-you-track-prompts}

Wenn Sie ein Thema aus **Sichtbarkeitsübersicht**, **Promptforschung** oder **Marktvergleich)**, können Sie die neuen Eingabeaufforderungen im selben Schritt taggen. Sie müssen die Eingabeaufforderungsbibliothek anschließend nicht mehr öffnen, um sie mit Tags zu versehen.

1. Öffnen Sie **Sichtbarkeitsübersicht**, **Prompt Research** oder **Market Comparison**.
1. Wählen Sie in einer Themen- oder Eingabeaufforderungszeile &quot;**&quot;**.

   ![Tabelle mit Marktvergleichsthemen mit einer Schaltfläche „Verfolgen“ in jeder Zeile](/help/dashboards/assets/brands-management-tags-market-comparison-track.png)

1. Wählen Sie im Dialogfeld die hinzuzufügenden Eingabeaufforderungen aus und wählen Sie dann **Marke**, **Markt**, **Sprache** und **Kategorie**. Das Feld **Tags** wird angezeigt, nachdem Sie die Marke und den Markt ausgewählt haben.
1. Wählen **unter** ein oder mehrere Tags aus. Sie können auch **Tag erstellen** auswählen, um ein neues Tag zu erstellen.
1. Wählen Sie **Eingabeaufforderungen hinzufügen** aus.

![Fügen Sie ein Thema zum Konfigurationsdialogfeld hinzu, wobei das Feld Tags und ein Tag ausgewählt sind](/help/dashboards/assets/brands-management-tags-track-dialog.png)

Beachten Sie diese Punkte:

* Die ausgewählten Tags werden auf **alle** Eingabeaufforderungen angewendet, die Sie in diesem Schritt hinzufügen. Um zu verschiedenen Eingabeaufforderungen unterschiedliche Tags hinzuzufügen, verfolgen Sie diese entweder separat oder ändern Sie die Tags später in der Eingabeaufforderungsbibliothek.
* Tags sind marken- und markenspezifisch. Wenn Sie die Marke oder den Markt im Dialogfeld ändern, werden die ausgewählten Tags gelöscht.
* Wenn eine Eingabeaufforderung, die Sie nachverfolgen, bereits in Ihrer Eingabeaufforderungsbibliothek vorhanden ist, werden ihre Tags durch die Tags ersetzt, die Sie im Dialogfeld auswählen. Wenn Sie keine Tags auswählen, werden die vorhandenen benutzerdefinierten Tags entfernt.

### Benutzerdefinierte Tag-Beschränkungen {#custom-tag-limits}

| Beschränkung | Wert |
|---|---|
| Länge des Tag-Namens | 100 Zeichen |
| Tag-Ebenen | Tag und eine Untertag-Ebene |
| Tags pro Eingabeaufforderung | 50, einschließlich der Kategorie und Unterkategorie der Eingabeaufforderung |
| Tags in einem Eingabeaufforderung-Bibliotheksfilter | 50 |

Weitere Informationen zur Eingabeaufforderungsbibliothek finden Sie unter [Eingabeaufforderungsbibliothek](/help/dashboards/prompt-management.md#prompt-library).

## Tracken anderer Marken {#track-other-brands}

Sie können zusätzliche Marken konfigurieren, um den Kontext für Ihren Markenpräsenz bereitzustellen.

Geben Sie für jede getrackte Marke Folgendes an:

* Markenname
* Website

Das Tracking anderer Marken ermöglicht es der Markenpräsenz, Ihre Leistung mit anderen Marken im selben Markt zu vergleichen.

![Registerkarte „Tracking anderer Marken“ mit Optionen zum Hochladen einer CSV-Datei oder Hinzufügen einer anderen Marke](/help/dashboards/assets/brands-management-track-other-brands.png)
