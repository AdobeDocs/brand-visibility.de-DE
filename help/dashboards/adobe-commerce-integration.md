---
title: Adobe Commerce-Integration
description: Erfahren Sie, wie Sie Adobe Commerce Cloud oder On-Premise, [!DNL Adobe Commerce as a Cloud Service], Adobe Commerce Optimizer oder einen Drittanbieterkatalog mit [!DNL Adobe Brand Visibility] verbinden.
role: Admin, User
recommendations: noCatalog
source-git-commit: d30d8e3a0003dfea811590b3e56868a2b3f1a6cb
workflow-type: tm+mt
source-wordcount: '952'
ht-degree: 2%
---

# Verbinden Ihres Commerce-Katalogs mit [!DNL Adobe Brand Visibility]

Verbinden Sie einen Commerce-Katalog mit [!DNL Adobe Brand Visibility], damit Sie Katalogchancen überprüfen und genehmigte Optimierungen verwalten können. Die Verbindungsschritte hängen davon ab, wo Ihr Katalog verwaltet wird.

## Verbindungspfad auswählen

Verwenden Sie die Aufgabe, die Ihrer Katalogquelle entspricht:

[!DNL Adobe Commerce] in der Cloud-Infrastruktur oder im lokalen Katalog, einem [!DNL Adobe Commerce Optimizer]-Katalog oder einem Drittanbieterkatalog, der in [!DNL Adobe Commerce Optimizer] aufgenommen wird

- [[!DNL Adobe Commerce Cloud] oder eine lokale Bereitstellung oder [!DNL Adobe Commerce as a Cloud Service]](#connect-your-adobe-commerce-cloud-or-on-premises-catalog)
- [[!DNL Adobe Commerce Optimizer]](#connect-your-adobe-commerce-optimizer-or-third-party-commerce-catalog)
- [Commerce-Plattform eines Drittanbieters](https://experienceleague.adobe.com/en/docs/commerce/abv-integration/third-party-commerce/third-party-commerce)

## Allgemeine Voraussetzungen

Bevor Sie einen Katalog verbinden, bestätigen Sie Folgendes:

- Ihre Organisation ist für [!DNL Adobe Brand Visibility] vorgesehen.
- Sie wissen, welche Marke und welche Store-Ansicht verbunden werden sollen, einschließlich der Storefront-URL.
- Katalog- und Storefront-Daten sind über die ausgewählte Commerce-Architektur zugänglich.
- Sie wissen, ob Sie eine Sandbox- oder Produktionsumgebung konfigurieren und der Katalog und [!DNL Adobe Brand Visibility] die vorgesehene Umgebung verwenden.
- Ein Commerce-Administrator kann architekturspezifische Zugriffsdetails angeben. Für [!DNL Adobe Commerce Optimizer] stimmen Sie sich mit Ihrem technischen Kundenbetreuer ab, um die Mandantenverbindung abzuschließen.

## Adobe Commerce Cloud oder On-Premise oder [!DNL Adobe Commerce as a Cloud Service] Katalog verbinden {#connect-your-adobe-commerce-cloud-or-on-premises-catalog}

Konfigurieren Sie eine Store-Ansichtsverbindung, damit [!DNL Adobe Brand Visibility] auf Ihren [!DNL Adobe Commerce]-Katalog zugreifen kann. Halten Sie die Store-Ansicht-URL, Umgebungs-ID, den Website-Code, den Store-Code und den Store-Ansicht-Code bereit.

1. Navigieren Sie in [!DNL Adobe Brand Visibility] in der linken Leiste zu **[!UICONTROL Konfiguration]** > **[!UICONTROL Markenverwaltung]**.
1. Suchen Sie die Marke, die Sie konfigurieren möchten, und klicken Sie dann auf ihr Stiftsymbol.

   ![Markenkarte in der Markenverwaltung mit hervorgehobenem Stiftsymbol](assets/brand-management-edit-icon.png)

1. Klicken Sie auf **[!UICONTROL Verbindungen verwalten]**.
1. Select auf der Registerkarte **[!UICONTROL Commerce]** und klicken dann auf **[!UICONTROL Shop-Ansicht hinzufügen]**.

   ![Commerce-Konfigurationsformular mit den erforderlichen Feldern für Store-Ansicht-URL, Umgebungs-ID, Website-Code, Store-Code und Store-Ansicht-Code](assets/abv-commerce-paas-config.png)

1. Geben Sie die erforderliche **[!UICONTROL Store-Ansicht-URL]** ein.

   Verwenden Sie die URL für die Store-Ansicht. Schließen Sie ein beliebiges Gebietsschema oder Pfadpräfix ein, z. B. `https://brand.example.com/fr/`.

1. Geben Sie die erforderliche **[!UICONTROL Umgebungs-ID]** ein, die die [!DNL Adobe Commerce]-Umgebung identifiziert, mit der sich [!DNL Adobe Brand Visibility] verbindet.

1. Geben Sie den erforderlichen **[!UICONTROL Website-Code]**, **[!UICONTROL Shop-Code]** und **[!UICONTROL Shop-Ansicht-Code]** ein.

   Verwenden Sie die Codes für die Website, den Store und die Store-Ansicht, die Sie verbinden möchten.

1. Geben Sie bei Bedarf den **[!UICONTROL Hostnamen]** für Ihre [!DNL Adobe Commerce]-Instanz ein.

1. Geben Sie bei Bedarf den **[!UICONTROL Adobe Commerce-Endpunkt]** ein. Dies ist die URL Ihrer [!DNL Adobe Commerce]-Instanz.

1. Geben Sie den **[!UICONTROL API-Schlüssel]** ein, der zum Authentifizieren von Anfragen an [!DNL Adobe Commerce] APIs verwendet wird.

   Um den Schlüssel zu kopieren, klicken Sie auf **[!UICONTROL Kopieren]**.

1. Klicken Sie auf **[!UICONTROL Speichern]**.

### Feldbeschreibungen {#commerce-connection-fields}

| Feld | Beschreibung |
| --- | --- |
| [!UICONTROL URL für Store-Ansicht] | Erforderlich. URL, die der Store-Ansicht entspricht, einschließlich beliebiger Gebietsschemata oder Pfadpräfixe. |
| [!UICONTROL Umgebungs-ID] | Erforderlich. Eindeutige Kennung für die Umgebung [!DNL Adobe Commerce], auf die die Verbindung zugreift. |
| [!UICONTROL Website-Code] | Erforderlich. Code für die Website [!DNL Adobe Commerce]. |
| [!UICONTROL Code speichern] | Erforderlich. Code für den [!DNL Adobe Commerce]-Speicher. |
| [!UICONTROL Code für Ansicht speichern] | Erforderlich. Code für die Store-Ansicht [!DNL Adobe Commerce]. |
| [!UICONTROL Hostname] | Hostname Ihrer [!DNL Adobe Commerce]-Instanz. |
| [!UICONTROL Adobe Commerce-Endpunkt] | URL Ihrer [!DNL Adobe Commerce]-Instanz. |
| [!UICONTROL API-Schlüssel] | Authentifizierungsschlüssel für den Zugriff auf [!DNL Adobe Commerce] APIs. |

Um eine Konfiguration für die Store-Ansicht zu entfernen, öffnen Sie den entsprechenden Eintrag und klicken Sie auf **[!UICONTROL Löschen]**.

### Bestätigen der Bereitschaft von Mandanten und Umgebungen

- Stellen Sie sicher, dass verbundene **Sandbox**-Projekte nicht mit **Produktions-** Commerce-Daten gemischt werden, es sei denn, dies ist beabsichtigt.
- **Benutzerrollen** in Experience Cloud und Commerce so abstimmen, dass die Personen, die Bereitstellungsaktionen genehmigen, auf beiden Seiten über die richtigen Berechtigungen verfügen.

Genehmigte Kataloganreicherungen werden direkt auf Ihren [!DNL Adobe Commerce]-Katalog angewendet. Optimize at Edge bietet PDP-Optimierungen für KI-Agenten an der Storefront.

## Adobe Commerce Optimizer oder Commerce-Katalog von Drittanbietern verbinden

Öffnen Sie zunächst die Commerce-Konfiguration und fügen Sie eine Store-Ansicht hinzu. Folgen Sie dann der Registerkarte, die Ihrer Katalogquelle entspricht. Für den Handel mit Drittanbietern bleibt die Plattform eines Drittanbieters die Quelle der Wahrheit, und [!DNL Adobe Commerce Optimizer] stellt den von [!DNL Adobe Brand Visibility] verwendeten Zwischenkatalog bereit.

## Öffnen Sie die Commerce-Konfiguration {#open-commerce-configuration}

Führen Sie diese Schritte für [!DNL Adobe Commerce Optimizer] aus.

1. Navigieren Sie in [!DNL Adobe Brand Visibility] in der linken Leiste zu **[!UICONTROL Konfiguration]** > **[!UICONTROL Markenverwaltung]**.
1. Suchen Sie die Marke, die Sie konfigurieren möchten, und klicken Sie dann auf ihr Stiftsymbol.

   ![Markenkarte in der Markenverwaltung mit hervorgehobenem Stiftsymbol](assets/brand-management-edit-icon.png)

1. Klicken Sie auf **[!UICONTROL Verbindungen verwalten]**.
1. Select auf der Registerkarte **[!UICONTROL Commerce]** und klicken dann auf **[!UICONTROL Shop-Ansicht hinzufügen]**.

   ![Commerce-Konfiguration](assets/abv-commerce-config.png)

1. Geben Sie die **[!UICONTROL URL für die Store-Ansicht]** ein (erforderlich).

   Verwenden Sie die Storefront-URL für diese Store-Ansicht, einschließlich beliebiger Gebietsschemata oder Pfadpräfixe (z. B. `https://brand.example.com/` oder `https://brand.example.com/fr/`).

1. Geben Sie die **[!UICONTROL Umgebungs-ID]** (erforderlich) ein, die die [!DNL Adobe Commerce Optimizer]-Umgebung angibt, mit der [!DNL Adobe Brand Visibility] eine Verbindung herstellen soll.
1. Optional: Legen Sie eine maximale Zeichenanzahl für Produktnamen oder Beschreibungen fest, indem Sie entweder oder beide **[!UICONTROL Maximale Zeichen für Produktnamen begrenzen]** und **[!UICONTROL Maximale Zeichen für Produktbeschreibung begrenzen]** auswählen und dann die Grenzwerte eingeben.

1. Klicken Sie auf **[!UICONTROL Speichern]**, um die Konfiguration zu speichern.

Warten Sie nach dem Speichern, bis **die anfängliche Synchronisierung** oder der Validierungsauftrag abgeschlossen ist, bevor Sie sich auf die Katalog- oder Auditergebnisse für diese Store-Ansicht verlassen.

Um eine Konfiguration für die Store-Ansicht zu entfernen, öffnen Sie diesen Eintrag und klicken Sie auf **[!UICONTROL Löschen]**.

### Feldbeschreibungen

| Feld | Beschreibung |
| --- | --- |
| [!UICONTROL URL für Store-Ansicht] | Die öffentliche URL der Store-Ansicht [!DNL Adobe Brand Visibility] sollte als im Umfang für Katalog- und Audit-Workflows behandelt werden. |
| [!UICONTROL Umgebungs-ID] | Eindeutige Kennung für die Umgebung [!DNL Adobe Commerce], auf die die Verbindung zugreift. |
| Zeichenbeschränkung für Produktname | Optionale maximale Zeichenanzahl für generierte Produktnamen-Vorschläge. |
| Zeichenbeschränkung für Produktbeschreibung | Optionale maximale Zeichenanzahl für generierte Produktbeschreibungsvorschläge. |

### Bestätigen der Bereitschaft von Mandanten und Umgebungen

- Stellen Sie sicher, dass verbundene **Sandbox**-Projekte nicht mit **Produktions-** Commerce-Daten gemischt werden, es sei denn, dies ist beabsichtigt.
- **Benutzerrollen** in Experience Cloud und Commerce so abstimmen, dass die Personen, die Bereitstellungsaktionen genehmigen, auf beiden Seiten über die richtigen Berechtigungen verfügen.

1. Überprüfen Sie, ob der Katalog in [!DNL Adobe Commerce Optimizer] verfügbar und synchronisiert ist.
1. Geben Sie die **[!UICONTROL Store View URL]** für die Storefront ein und klicken Sie auf **[!UICONTROL Speichern]**.
1. Arbeiten Sie mit Ihrem technischen Kundenbetreuer zusammen, um den [!DNL Adobe Commerce Optimizer]-Katalog mit Ihrem [!DNL Adobe Brand Visibility]-Mandanten zu verbinden, und überprüfen Sie dann, ob Katalog- und Storefront-Daten verfügbar sind.

Genehmigte Kataloganreicherungen werden in [!DNL Adobe Commerce Optimizer] als Ebene gespeichert. Optimize at Edge bietet PDP-Optimierungen für KI-Agenten an der Storefront.

## Nächste Schritte

Nachdem Sie Ihre [!DNL Adobe Commerce] in der Cloud oder lokal, [!DNL Adobe Commerce as a Cloud Service], [!DNL Adobe Commerce Optimizer] oder in einem Drittanbieterkatalog mit [!DNL Adobe Brand Visibility] verbunden haben, können Sie die Opportunitys für die Auflistung von Katalogen und Produktseiten entsperren.

- [Gelegenheit zur Kataloganreicherung](./opportunities/enrich-product-catalog.md)
- [Opportunity-Seite mit Produktdetails](./opportunities/enrich-product-detail-pages.md)
