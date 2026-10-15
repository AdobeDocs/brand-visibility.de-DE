---
title: Protokollweiterleitung – CloudFront (AWS-CLI)
description: Leiten Sie CloudFront-CDN-Protokolle mithilfe der AWS-CLI an den S3-Bucket von Adobe weiter, um die Bereitstellung einzurichten und zu betreiben.
feature: Agentic Traffic
autotag-review: '2026-07-15T17:46:48.888Z'
TQID: 'https://experienceleague.adobe.com/g3et1xycA6wCBl6hZ8CPVG9i0IppDN-SashlekY6pNM'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Brand Visibility
feature_v2:
  - id: d1956731-2adb-4bb7-8301-2b239254ac72
    internal-label: Administration
  - id: e0828736-236a-487b-a478-5a635455eadc
    internal-label: Traffic analytics
subfeature_v2:
  - id: d23587d6-14d6-4e3f-9ee1-cc18623832e1
    internal-label: CDN log forwarding
  - id: e69d5a42-0217-4ca5-9396-a9a826a170da
    internal-label: Configuration
  - id: e06fae5f-830b-4222-a469-b5e148d36465
    internal-label: Agentic traffic
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 606e5a712a4f501d5ff2491574b595b70fc0e177
workflow-type: tm+mt
source-wordcount: '381'
ht-degree: 100%
---

# Protokollweiterleitung: CloudFront (AWS-CLI) {#log-forwarding-cloudfront-cli}

Auf dieser Seite wird erläutert, wie Sie CDN-Protokolle zur Erfassung von Daten zu Agent-basiertem Traffic von CloudFront an den S3-Bucket von Adobe weiterleiten. Sie verwenden die Seite „CDN-Konfiguration“ von Adobe Brand Visibility für das Onboarding bei Adobe Brand Visibility. Nachdem der Onboarding-Prozess abgeschlossen ist, führen Sie die auf dieser Seite aufgeführten Schritte mit der [AWS-Befehlszeilenschnittstelle](https://aws.amazon.com/cli/) in [Schritt 2](#step-2-cli) aus.

>[!NOTE]
>
> In diesem Handbuch wird die Konfiguration der Protokollweiterleitung über die [AWS-Befehlszeilenschnittstelle](https://aws.amazon.com/cli/) erläutert. Weitere Informationen zur Konfiguration der Protokollweiterleitung mithilfe der **CloudFront-Benutzeroberfläche** finden Sie unter [Protokollweiterleitung: CloudFront](/help/overview/log-forwarding/cloudfront.md).

## Schritt 1: Onboarding in Adobe Brand Visibility {#step-1}

Auf der Adobe Brand Visibility-Seite [https://abv.adobe.com/](https://abv.adobe.com/):

1. Navigieren Sie zu **Markenverwaltung**.

1. Klicken Sie auf das Label **CDN**.

   ![Markenverwaltung – CDN-Protokollweiterleitung](/help/assets/brand-centric-experience/brands-management-cdn.png)

1. Klicken Sie auf **Erste Schritte**.

   <!-- ![Onboard CDN button](/help/overview/assets/log-forwarding/common/onboard-cdn-button.png)-->

1. Klicken Sie neben **KI-Traffic-Erkenntnisse aktivieren** auf **Konfigurieren**.

   ![Konfigurieren](/help/overview/assets/log-forwarding/common/configure.png)

1. Geben sie Ihre **AWS-Konto**-ID ein.

<!--  ![AWS Account ID](/help/overview/assets/log-forwarding/cloudfront/cloudfront-aws-account.png)-->

1. Wählen Sie **CloudFront (BYOCDN)** aus.

   ![Auswählen von CloudFront](/help/overview/assets/log-forwarding/cloudfront/cloudfront-select.png)

1. Klicken Sie auf **Integrieren**.

<!-- ![Onboard button](/help/overview/assets/log-forwarding/common/onboard-button.png)-->

## Schritt 2: Einrichten der CDN-Protokollweiterleitung mit AWS-CLI {#step-2-cli}

Richten Sie die CDN-Protokollweiterleitung mit AWS-CLI wie folgt ein:

### Konfigurieren Sie die AWS-CLI-Anmeldedaten.

Richten Sie AWS-CLI-Anmeldedaten-MAC ein. Öffnen Sie ~/.aws/credentials und geben Sie die Werte für die folgenden Variablen ein:

```text
[LLMO]
aws_access_key_id=<VALUE_OF_ACCESS_KEY_ID>
aws_secret_access_key=<VALUE_OF_SECRET_KEY>
aws_session_token=<ONLY_IF_USING_SECURITY_TOKEN_SERVICE> ## Optional
```

### Testen der Verbindung

Führen Sie den folgenden Befehl aus, um die Verbindung zu testen:

```bash
aws sts get-caller-identity --profile LLMO
```

Beispiel für eine erfolgreiche Ausgabe:

```bash
aws sts get-caller-identity --profile LLMO
{
    "UserId": "AxxxxxxxxxxxP:user",
    "Account": "012345678912",
    "Arn": "arn:aws:sts::012345678912:assumed-role/klam-master-role-BatlY3dnPVinQLC/user"
}
```

### Initialisieren von Variablen

Ersetzen Sie `REPLACEME123@AdobeOrg` durch Ihre Adobe IMS-Organisations-ID und führen Sie den folgenden Befehl aus. Die Ausgabe-ID dieses Befehls wird als `TRANSFORM_IMS_ID` bezeichnet.

```bash
echo "REPLACEME123@AdobeOrg" | sed 's/@AdobeOrg$//' | tr '[:upper:]' '[:lower:]'
```

Geben Sie die Werte für `CUSTOMER`, `CDN_ID`, `ACCT1` und `TRANSFORM_IMS_ID` gemäß den unten stehenden Richtlinien ein und führen Sie dann Befehle von Ihrem Terminal aus.

```bash
export PROFILE1=LLMO
export REGION1=us-east-1
export CUSTOMER=<CUSTOMER_NAME> ## No Space, user letters,numbers and dash
export CDN_ID=<YOUR_CLOUDFRONT_DISTRIBUTION_ID>
export ACCT1=<YOUR_AWS_ACCOUNT_NUMBER>
export DELIVERY_DEST_ARN=arn:aws:logs:us-east-1:640168421876:delivery-destination:cdn-logs-<TRANSFORM_IMS_ID>  ## Replace TRANSFORM_IMS_ID with the output of the command above
```

<!--Use the **Delivery destination ARN** and org values from the Adobe Brand Visibility CDN configuration page if they differ from the pattern above.-->

### Erstellen der Bereitstellungsquelle

Führen Sie den folgenden Befehl auf dem Terminal aus, auf dem Schritt 3 ausgeführt wurde:

```bash
aws logs put-delivery-source --name llmo-cf-${CUSTOMER}-${CDN_ID} \
  --profile $PROFILE1 --region $REGION1 \
  --resource-arn arn:aws:cloudfront::${ACCT1}:distribution/${CDN_ID} \
  --log-type ACCESS_LOGS
```

>[!IMPORTANT]
>
>Wenn Sie den folgenden Fehler erhalten, suchen Sie nach der vorhandenen Bereitstellungsquelle: *Beim Aufrufen des PutDeliverySource-Vorgangs ist ein Fehler aufgetreten (ConflictException): Diese Ressourcen-ID wurde bereits in einer anderen Bereitstellungsquelle in diesem Konto verwendet.*
>
>Führen Sie diesen Befehl aus, um nach der vorhandenen Bereitstellungsquelle zu suchen:
>
>```bash
>aws logs describe-delivery-sources --region us-east-1 \
>--query "deliverySources[?contains(resourceArns[0], '<CDN DistributionID>')]"
>```
>
>Verwenden Sie im nächsten Befehl den Namen der Bereitstellungsquelle aus den Ergebnissen des obigen Befehls.

### Erstellen der Bereitstellungskonfiguration

```bash
aws logs create-delivery \
  --profile "$PROFILE1" --region "$REGION1" \
  --delivery-source-name "llmo-cf-${CUSTOMER}-${CDN_ID}" \
  --delivery-destination-arn $DELIVERY_DEST_ARN \
  --s3-delivery-configuration '{"suffixPath":"/{yyyy}/{MM}/{dd}/{HH}"}' \
  --record-fields 'date' 'time' 'x-edge-location' 'cs-method' 'cs(Host)' 'cs-uri-stem' 'sc-status' 'cs(Referer)' 'cs(User-Agent)' 'time-to-first-byte' 'sc-content-type' 'x-host-header'
```

&lt;!--Richten Sie `--record-fields` und `--s3-delivery-configuration` an der Feldliste und dem Pfadsuffix aus, die auf der Seite „CDN-Konfiguration“ in Adobe Brand Visibility angezeigt werden, wenn sich die Dokumentation oder die Produktwerte ändern.-->
