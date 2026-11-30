# builtbybit/api-wrapper-codegen-php

All operations not tagged 'free' require an active [Ultimate](https://builtbybit.com/account/ultimate) subscription or invite-only permissions.

V2 documentation: https://builtbybit.com/wiki/api-v2/ \\
OAuth2 documentation: https://builtbybit.com/wiki/oauth2/

For more information, please visit [https://builtbybit.com/ticket](https://builtbybit.com/ticket).

## Installation & Usage

### Requirements

PHP 7.4 and later.
Should also work with PHP 8.0.

### Composer

To install the bindings via [Composer](https://getcomposer.org/), add the following to `composer.json`:

```json
{
  "repositories": [
    {
      "type": "vcs",
      "url": "https://github.com/BuiltByBit/api-wrapper-codegen-php.git"
    }
  ],
  "require": {
    "BuiltByBit/api-wrapper-codegen-php": "*@dev"
  }
}
```

Then run `composer install`

### Manual Installation

Download the files and include `autoload.php`:

```php
<?php
require_once('/path/to/builtbybit/api-wrapper-codegen-php/vendor/autoload.php');
```

## Getting Started

Please follow the [installation procedure](#installation--usage) and then run the following:

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



// Configure API key authorization: token
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKey('Authorization', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKeyPrefix('Authorization', 'Bearer');


$apiInstance = new OpenAPI\Client\Api\AnalyticsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getV2Analytics();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AnalyticsApi->getV2Analytics: ', $e->getMessage(), PHP_EOL;
}

```

## API Endpoints

All URIs are relative to *https://api.builtbybit.com*

Class | Method | HTTP request | Description
------------ | ------------- | ------------- | -------------
*AnalyticsApi* | [**getV2Analytics**](docs/Api/AnalyticsApi.md#getv2analytics) | **GET** /v2/analytics | Fetch a list of analytics definitions
*AnalyticsApi* | [**getV2AnalyticsFunnel**](docs/Api/AnalyticsApi.md#getv2analyticsfunnel) | **GET** /v2/analytics/funnel | Fetch an analytics funnel
*AnalyticsApi* | [**getV2AnalyticsGraph**](docs/Api/AnalyticsApi.md#getv2analyticsgraph) | **GET** /v2/analytics/graph | Fetch analytics graph data
*AnalyticsApi* | [**getV2AnalyticsPie**](docs/Api/AnalyticsApi.md#getv2analyticspie) | **GET** /v2/analytics/pie | Fetch an analytics pie chart
*AnalyticsApi* | [**getV2AnalyticsSingle**](docs/Api/AnalyticsApi.md#getv2analyticssingle) | **GET** /v2/analytics/single | Fetch a single analytics value
*AnalyticsApi* | [**getV2AnalyticsTable**](docs/Api/AnalyticsApi.md#getv2analyticstable) | **GET** /v2/analytics/table | Fetch an analytics table
*DeploymentsApi* | [**postV2DeploymentsUpgrade**](docs/Api/DeploymentsApi.md#postv2deploymentsupgrade) | **POST** /v2/deployments/upgrade | Upgrade a short-lived token
*EventsApi* | [**getV2Events**](docs/Api/EventsApi.md#getv2events) | **GET** /v2/events | Fetch a list of pending events
*EventsApi* | [**postV2EventsComplete**](docs/Api/EventsApi.md#postv2eventscomplete) | **POST** /v2/events/complete | Mark events as complete
*HealthApi* | [**getV2Health**](docs/Api/HealthApi.md#getv2health) | **GET** /v2/health | Retrieve a health status
*MembersApi* | [**getV2MembersSelf**](docs/Api/MembersApi.md#getv2membersself) | **GET** /v2/members/self | Fetch self member information
*Oauth2Api* | [**getOauth2Token**](docs/Api/Oauth2Api.md#getoauth2token) | **POST** /oauth2/token | Request an access token using an existing grant
*Oauth2Api* | [**getOauth2TokenRevoke**](docs/Api/Oauth2Api.md#getoauth2tokenrevoke) | **POST** /oauth2/token/revoke | Revoke an existing access or refresh token
*ResourcesCreatorApi* | [**getV2ResourcesCreatorLicenses**](docs/Api/ResourcesCreatorApi.md#getv2resourcescreatorlicenses) | **GET** /v2/resources/creator/licenses | Fetch a list of your resources&#39; licenses
*ResourcesCreatorApi* | [**getV2ResourcesCreatorPurchases**](docs/Api/ResourcesCreatorApi.md#getv2resourcescreatorpurchases) | **GET** /v2/resources/creator/purchases | Fetch a list of your resources&#39; purchases
*ResourcesCreatorApi* | [**getV2ResourcesCreatorResources**](docs/Api/ResourcesCreatorApi.md#getv2resourcescreatorresources) | **GET** /v2/resources/creator/resources | Fetch a list of your resources
*ResourcesCreatorApi* | [**getV2ResourcesCreatorReviews**](docs/Api/ResourcesCreatorApi.md#getv2resourcescreatorreviews) | **GET** /v2/resources/creator/reviews | Fetch a list of your resources&#39; reviews
*ResourcesCreatorApi* | [**getV2ResourcesCreatorStores**](docs/Api/ResourcesCreatorApi.md#getv2resourcescreatorstores) | **GET** /v2/resources/creator/stores | Fetch a list of your stores
*ResourcesCreatorApi* | [**getV2ResourcesCreatorUpdates**](docs/Api/ResourcesCreatorApi.md#getv2resourcescreatorupdates) | **GET** /v2/resources/creator/updates | Fetch a list of your resource&#39;s updates
*ResourcesCreatorApi* | [**getV2ResourcesCreatorVersions**](docs/Api/ResourcesCreatorApi.md#getv2resourcescreatorversions) | **GET** /v2/resources/creator/versions | Fetch a list of your resources&#39; versions
*ResourcesCreatorApi* | [**postV2ResourcesCreatorApiAssetsUpdate**](docs/Api/ResourcesCreatorApi.md#postv2resourcescreatorapiassetsupdate) | **POST** /v2/resources/creator/api-assets/update | Post an API asset update
*ResourcesCreatorApi* | [**postV2ResourcesCreatorUpdate**](docs/Api/ResourcesCreatorApi.md#postv2resourcescreatorupdate) | **POST** /v2/resources/creator/update | Post a resource update
*ResourcesCreatorAddonsApi* | [**getV2ResourcesCreatorAddons**](docs/Api/ResourcesCreatorAddonsApi.md#getv2resourcescreatoraddons) | **GET** /v2/resources/creator/addons | Fetch a list of your resources&#39; addons
*ResourcesCreatorAddonsApi* | [**getV2ResourcesCreatorAddonsLicenses**](docs/Api/ResourcesCreatorAddonsApi.md#getv2resourcescreatoraddonslicenses) | **GET** /v2/resources/creator/addons/licenses | Fetch a list of your addons&#39; licenses
*ResourcesCreatorAddonsApi* | [**postV2ResourcesCreatorAddonsUpdate**](docs/Api/ResourcesCreatorAddonsApi.md#postv2resourcescreatoraddonsupdate) | **POST** /v2/resources/creator/addons/update | Post an addon update
*ResourcesCreatorBatchApi* | [**getV2ResourcesCreatorBatch**](docs/Api/ResourcesCreatorBatchApi.md#getv2resourcescreatorbatch) | **GET** /v2/resources/creator/batch | Fetch a list of your batches edits
*ResourcesCreatorBatchApi* | [**postV2ResourcesCreatorBatch**](docs/Api/ResourcesCreatorBatchApi.md#postv2resourcescreatorbatch) | **POST** /v2/resources/creator/batch | Submit a new batch edit
*ResourcesCreatorBundlesApi* | [**getV2ResourcesCreatorBundles**](docs/Api/ResourcesCreatorBundlesApi.md#getv2resourcescreatorbundles) | **GET** /v2/resources/creator/bundles | Fetch a list of your bundles
*ResourcesCreatorBundlesApi* | [**getV2ResourcesCreatorBundlesEntries**](docs/Api/ResourcesCreatorBundlesApi.md#getv2resourcescreatorbundlesentries) | **GET** /v2/resources/creator/bundles/entries | Fetch a list of your bundle entries
*ResourcesCreatorCouponsApi* | [**getV2ResourcesCreatorCoupons**](docs/Api/ResourcesCreatorCouponsApi.md#getv2resourcescreatorcoupons) | **GET** /v2/resources/creator/coupons | Fetch a list of your coupons
*ResourcesCreatorCouponsApi* | [**getV2ResourcesCreatorCouponsEntries**](docs/Api/ResourcesCreatorCouponsApi.md#getv2resourcescreatorcouponsentries) | **GET** /v2/resources/creator/coupons/entries | Fetch a list of your coupon entries
*ResourcesCreatorCouponsApi* | [**postV2ResourcesCreatorCoupons**](docs/Api/ResourcesCreatorCouponsApi.md#postv2resourcescreatorcoupons) | **POST** /v2/resources/creator/coupons | Create a new coupon
*ResourcesCreatorSaleEventsApi* | [**getV2ResourcesCreatorSaleEvents**](docs/Api/ResourcesCreatorSaleEventsApi.md#getv2resourcescreatorsaleevents) | **GET** /v2/resources/creator/sale-events | Fetch a list of your sale events
*ResourcesCreatorSaleEventsApi* | [**getV2ResourcesCreatorSaleEventsEntries**](docs/Api/ResourcesCreatorSaleEventsApi.md#getv2resourcescreatorsaleeventsentries) | **GET** /v2/resources/creator/sale-events/entries | Fetch a list of your sale event entries
*ResourcesDiscoverApi* | [**getResourcesDiscoverCategories**](docs/Api/ResourcesDiscoverApi.md#getresourcesdiscovercategories) | **GET** /v2/resources/discover/categories | Fetch a list of categories
*ResourcesDiscoverApi* | [**getResourcesDiscoverResources**](docs/Api/ResourcesDiscoverApi.md#getresourcesdiscoverresources) | **GET** /v2/resources/discover/resources | Fetch a list of resources
*ResourcesDiscoverApi* | [**getV2ResourcesDiscoverDownloadDirectInitiate**](docs/Api/ResourcesDiscoverApi.md#getv2resourcesdiscoverdownloaddirectinitiate) | **GET** /v2/resources/discover/download/direct/initiate | Initiate a direct download request
*ResourcesDiscoverApi* | [**getV2ResourcesDiscoverDownloadDirectPoll**](docs/Api/ResourcesDiscoverApi.md#getv2resourcesdiscoverdownloaddirectpoll) | **GET** /v2/resources/discover/download/direct/status | Fetch the status of a direct download request
*ResourcesDiscoverApi* | [**getV2ResourcesDiscoverDownloadPlan**](docs/Api/ResourcesDiscoverApi.md#getv2resourcesdiscoverdownloadplan) | **GET** /v2/resources/discover/download/plan | Fetch a download plan
*ResourcesDiscoverApi* | [**getV2ResourcesDiscoverDownloadPlanBatch**](docs/Api/ResourcesDiscoverApi.md#getv2resourcesdiscoverdownloadplanbatch) | **GET** /v2/resources/discover/download/plan/batch | Batch fetch download plans
*ResourcesDiscoverApi* | [**getV2ResourcesDiscoverLicenses**](docs/Api/ResourcesDiscoverApi.md#getv2resourcesdiscoverlicenses) | **GET** /v2/resources/discover/licenses | Fetch a list of the user&#39;s licenses
*ResourcesDiscoverCartApi* | [**getV2ResourcesDiscoverCartView**](docs/Api/ResourcesDiscoverCartApi.md#getv2resourcesdiscovercartview) | **GET** /v2/resources/discover/cart/view | View the user&#39;s cart items
*ResourcesDiscoverCartApi* | [**postV2ResourcesDiscoverCartAdd**](docs/Api/ResourcesDiscoverCartApi.md#postv2resourcesdiscovercartadd) | **POST** /v2/resources/discover/cart/add | Add items to a user&#39;s cart
*ResourcesDiscoverCartApi* | [**postV2ResourcesDiscoverCartCheckout**](docs/Api/ResourcesDiscoverCartApi.md#postv2resourcesdiscovercartcheckout) | **POST** /v2/resources/discover/cart/checkout | Initiate a checkout of a user&#39;s cart
*ResourcesDiscoverCartApi* | [**postV2ResourcesDiscoverCartCouponAdd**](docs/Api/ResourcesDiscoverCartApi.md#postv2resourcesdiscovercartcouponadd) | **POST** /v2/resources/discover/cart/coupon/add | Add a coupon to the user&#39;s cart
*ResourcesDiscoverCartApi* | [**postV2ResourcesDiscoverCartCouponRemove**](docs/Api/ResourcesDiscoverCartApi.md#postv2resourcesdiscovercartcouponremove) | **POST** /v2/resources/discover/cart/coupon/remove | Remove a coupon from the user&#39;s cart
*ResourcesDiscoverCartApi* | [**postV2ResourcesDiscoverCartRemove**](docs/Api/ResourcesDiscoverCartApi.md#postv2resourcesdiscovercartremove) | **POST** /v2/resources/discover/cart/remove | Remove an item from the user&#39;s cart
*ResourcesEmbedApi* | [**getV2ResourcesEmbedDownloadInitiate**](docs/Api/ResourcesEmbedApi.md#getv2resourcesembeddownloadinitiate) | **GET** /v2/resources/embed/download/initiate | Initiate a download request
*ResourcesEmbedApi* | [**getV2ResourcesEmbedDownloadStatus**](docs/Api/ResourcesEmbedApi.md#getv2resourcesembeddownloadstatus) | **GET** /v2/resources/embed/download/status | Fetch the status of a download request
*ResourcesEmbedApi* | [**getV2ResourcesEmbedLatest**](docs/Api/ResourcesEmbedApi.md#getv2resourcesembedlatest) | **GET** /v2/resources/embed/latest | Fetches the latest versions &amp; license information

## Models

- [Addon](docs/Model/Addon.md)
- [AddonLicense](docs/Model/AddonLicense.md)
- [Analytic](docs/Model/Analytic.md)
- [AnalyticColumns1](docs/Model/AnalyticColumns1.md)
- [AnalyticFiltersValue](docs/Model/AnalyticFiltersValue.md)
- [AnalyticGraphData](docs/Model/AnalyticGraphData.md)
- [AnalyticGraphDataPeriod](docs/Model/AnalyticGraphDataPeriod.md)
- [AnalyticGraphDataPoint](docs/Model/AnalyticGraphDataPoint.md)
- [AnalyticPeriod](docs/Model/AnalyticPeriod.md)
- [Batch](docs/Model/Batch.md)
- [Bundle](docs/Model/Bundle.md)
- [BundleEntry](docs/Model/BundleEntry.md)
- [CartItem](docs/Model/CartItem.md)
- [CartSummary](docs/Model/CartSummary.md)
- [Category](docs/Model/Category.md)
- [Coupon](docs/Model/Coupon.md)
- [CouponEntry](docs/Model/CouponEntry.md)
- [DownloadPlan](docs/Model/DownloadPlan.md)
- [DownloadPlanAction](docs/Model/DownloadPlanAction.md)
- [DownloadPlanNotice](docs/Model/DownloadPlanNotice.md)
- [DownloadRequest](docs/Model/DownloadRequest.md)
- [DownloadStatus](docs/Model/DownloadStatus.md)
- [Event](docs/Model/Event.md)
- [Filter](docs/Model/Filter.md)
- [FilterChoice](docs/Model/FilterChoice.md)
- [FilterValue](docs/Model/FilterValue.md)
- [GetOauth2Token200Response](docs/Model/GetOauth2Token200Response.md)
- [GetOauth2TokenRevoke200Response](docs/Model/GetOauth2TokenRevoke200Response.md)
- [GetResourcesDiscoverCategories200Response](docs/Model/GetResourcesDiscoverCategories200Response.md)
- [GetResourcesDiscoverCategories200ResponseData](docs/Model/GetResourcesDiscoverCategories200ResponseData.md)
- [GetResourcesDiscoverResources200Response](docs/Model/GetResourcesDiscoverResources200Response.md)
- [GetResourcesDiscoverResources200ResponseData](docs/Model/GetResourcesDiscoverResources200ResponseData.md)
- [GetResourcesDiscoverResources4XXResponse](docs/Model/GetResourcesDiscoverResources4XXResponse.md)
- [GetResourcesDiscoverResources4XXResponseError](docs/Model/GetResourcesDiscoverResources4XXResponseError.md)
- [GetV2Analytics200Response](docs/Model/GetV2Analytics200Response.md)
- [GetV2Analytics200ResponseData](docs/Model/GetV2Analytics200ResponseData.md)
- [GetV2AnalyticsFunnel200Response](docs/Model/GetV2AnalyticsFunnel200Response.md)
- [GetV2AnalyticsFunnel200ResponseData](docs/Model/GetV2AnalyticsFunnel200ResponseData.md)
- [GetV2AnalyticsFunnel200ResponseDataStepsInner](docs/Model/GetV2AnalyticsFunnel200ResponseDataStepsInner.md)
- [GetV2AnalyticsGraph200Response](docs/Model/GetV2AnalyticsGraph200Response.md)
- [GetV2AnalyticsPie200Response](docs/Model/GetV2AnalyticsPie200Response.md)
- [GetV2AnalyticsPie200ResponseData](docs/Model/GetV2AnalyticsPie200ResponseData.md)
- [GetV2AnalyticsPie200ResponseDataSlicesInner](docs/Model/GetV2AnalyticsPie200ResponseDataSlicesInner.md)
- [GetV2AnalyticsSingle200Response](docs/Model/GetV2AnalyticsSingle200Response.md)
- [GetV2AnalyticsSingle200ResponseData](docs/Model/GetV2AnalyticsSingle200ResponseData.md)
- [GetV2AnalyticsSingle200ResponseDataPeriod](docs/Model/GetV2AnalyticsSingle200ResponseDataPeriod.md)
- [GetV2AnalyticsTable200Response](docs/Model/GetV2AnalyticsTable200Response.md)
- [GetV2AnalyticsTable200ResponseData](docs/Model/GetV2AnalyticsTable200ResponseData.md)
- [GetV2Events200Response](docs/Model/GetV2Events200Response.md)
- [GetV2Events200ResponseData](docs/Model/GetV2Events200ResponseData.md)
- [GetV2Health200Response](docs/Model/GetV2Health200Response.md)
- [GetV2MembersSelf200Response](docs/Model/GetV2MembersSelf200Response.md)
- [GetV2MembersSelf200ResponseData](docs/Model/GetV2MembersSelf200ResponseData.md)
- [GetV2ResourcesCreatorAddons200Response](docs/Model/GetV2ResourcesCreatorAddons200Response.md)
- [GetV2ResourcesCreatorAddons200ResponseData](docs/Model/GetV2ResourcesCreatorAddons200ResponseData.md)
- [GetV2ResourcesCreatorAddonsLicenses200Response](docs/Model/GetV2ResourcesCreatorAddonsLicenses200Response.md)
- [GetV2ResourcesCreatorAddonsLicenses200ResponseData](docs/Model/GetV2ResourcesCreatorAddonsLicenses200ResponseData.md)
- [GetV2ResourcesCreatorBatch200Response](docs/Model/GetV2ResourcesCreatorBatch200Response.md)
- [GetV2ResourcesCreatorBatch200ResponseData](docs/Model/GetV2ResourcesCreatorBatch200ResponseData.md)
- [GetV2ResourcesCreatorBundles200Response](docs/Model/GetV2ResourcesCreatorBundles200Response.md)
- [GetV2ResourcesCreatorBundles200ResponseData](docs/Model/GetV2ResourcesCreatorBundles200ResponseData.md)
- [GetV2ResourcesCreatorBundlesEntries200Response](docs/Model/GetV2ResourcesCreatorBundlesEntries200Response.md)
- [GetV2ResourcesCreatorBundlesEntries200ResponseData](docs/Model/GetV2ResourcesCreatorBundlesEntries200ResponseData.md)
- [GetV2ResourcesCreatorCoupons200Response](docs/Model/GetV2ResourcesCreatorCoupons200Response.md)
- [GetV2ResourcesCreatorCoupons200ResponseData](docs/Model/GetV2ResourcesCreatorCoupons200ResponseData.md)
- [GetV2ResourcesCreatorCouponsEntries200Response](docs/Model/GetV2ResourcesCreatorCouponsEntries200Response.md)
- [GetV2ResourcesCreatorCouponsEntries200ResponseData](docs/Model/GetV2ResourcesCreatorCouponsEntries200ResponseData.md)
- [GetV2ResourcesCreatorLicenses200Response](docs/Model/GetV2ResourcesCreatorLicenses200Response.md)
- [GetV2ResourcesCreatorLicenses200ResponseData](docs/Model/GetV2ResourcesCreatorLicenses200ResponseData.md)
- [GetV2ResourcesCreatorPurchases200Response](docs/Model/GetV2ResourcesCreatorPurchases200Response.md)
- [GetV2ResourcesCreatorPurchases200ResponseData](docs/Model/GetV2ResourcesCreatorPurchases200ResponseData.md)
- [GetV2ResourcesCreatorResources200Response](docs/Model/GetV2ResourcesCreatorResources200Response.md)
- [GetV2ResourcesCreatorResources200ResponseData](docs/Model/GetV2ResourcesCreatorResources200ResponseData.md)
- [GetV2ResourcesCreatorReviews200Response](docs/Model/GetV2ResourcesCreatorReviews200Response.md)
- [GetV2ResourcesCreatorReviews200ResponseData](docs/Model/GetV2ResourcesCreatorReviews200ResponseData.md)
- [GetV2ResourcesCreatorSaleEvents200Response](docs/Model/GetV2ResourcesCreatorSaleEvents200Response.md)
- [GetV2ResourcesCreatorSaleEvents200ResponseData](docs/Model/GetV2ResourcesCreatorSaleEvents200ResponseData.md)
- [GetV2ResourcesCreatorSaleEventsEntries200Response](docs/Model/GetV2ResourcesCreatorSaleEventsEntries200Response.md)
- [GetV2ResourcesCreatorSaleEventsEntries200ResponseData](docs/Model/GetV2ResourcesCreatorSaleEventsEntries200ResponseData.md)
- [GetV2ResourcesCreatorStores200Response](docs/Model/GetV2ResourcesCreatorStores200Response.md)
- [GetV2ResourcesCreatorStores200ResponseData](docs/Model/GetV2ResourcesCreatorStores200ResponseData.md)
- [GetV2ResourcesCreatorUpdates200Response](docs/Model/GetV2ResourcesCreatorUpdates200Response.md)
- [GetV2ResourcesCreatorUpdates200ResponseData](docs/Model/GetV2ResourcesCreatorUpdates200ResponseData.md)
- [GetV2ResourcesCreatorVersions200Response](docs/Model/GetV2ResourcesCreatorVersions200Response.md)
- [GetV2ResourcesCreatorVersions200ResponseData](docs/Model/GetV2ResourcesCreatorVersions200ResponseData.md)
- [GetV2ResourcesDiscoverCartView200Response](docs/Model/GetV2ResourcesDiscoverCartView200Response.md)
- [GetV2ResourcesDiscoverCartView200ResponseData](docs/Model/GetV2ResourcesDiscoverCartView200ResponseData.md)
- [GetV2ResourcesDiscoverDownloadDirectInitiate200Response](docs/Model/GetV2ResourcesDiscoverDownloadDirectInitiate200Response.md)
- [GetV2ResourcesDiscoverDownloadDirectInitiate200ResponseData](docs/Model/GetV2ResourcesDiscoverDownloadDirectInitiate200ResponseData.md)
- [GetV2ResourcesDiscoverDownloadDirectPoll200Response](docs/Model/GetV2ResourcesDiscoverDownloadDirectPoll200Response.md)
- [GetV2ResourcesDiscoverDownloadDirectPoll200ResponseData](docs/Model/GetV2ResourcesDiscoverDownloadDirectPoll200ResponseData.md)
- [GetV2ResourcesDiscoverDownloadPlan200Response](docs/Model/GetV2ResourcesDiscoverDownloadPlan200Response.md)
- [GetV2ResourcesDiscoverDownloadPlan200ResponseData](docs/Model/GetV2ResourcesDiscoverDownloadPlan200ResponseData.md)
- [GetV2ResourcesDiscoverDownloadPlanBatch200Response](docs/Model/GetV2ResourcesDiscoverDownloadPlanBatch200Response.md)
- [GetV2ResourcesDiscoverDownloadPlanBatch200ResponseData](docs/Model/GetV2ResourcesDiscoverDownloadPlanBatch200ResponseData.md)
- [GetV2ResourcesDiscoverDownloadPlanBatch200ResponseDataPlansInner](docs/Model/GetV2ResourcesDiscoverDownloadPlanBatch200ResponseDataPlansInner.md)
- [GetV2ResourcesDiscoverDownloadPlanBatch200ResponseDataPlansInnerError](docs/Model/GetV2ResourcesDiscoverDownloadPlanBatch200ResponseDataPlansInnerError.md)
- [GetV2ResourcesDiscoverLicenses200Response](docs/Model/GetV2ResourcesDiscoverLicenses200Response.md)
- [GetV2ResourcesDiscoverLicenses200ResponseData](docs/Model/GetV2ResourcesDiscoverLicenses200ResponseData.md)
- [GetV2ResourcesEmbedDownloadInitiate200Response](docs/Model/GetV2ResourcesEmbedDownloadInitiate200Response.md)
- [GetV2ResourcesEmbedDownloadInitiate200ResponseData](docs/Model/GetV2ResourcesEmbedDownloadInitiate200ResponseData.md)
- [GetV2ResourcesEmbedDownloadStatus200Response](docs/Model/GetV2ResourcesEmbedDownloadStatus200Response.md)
- [GetV2ResourcesEmbedDownloadStatus200ResponseData](docs/Model/GetV2ResourcesEmbedDownloadStatus200ResponseData.md)
- [GetV2ResourcesEmbedLatest200Response](docs/Model/GetV2ResourcesEmbedLatest200Response.md)
- [GetV2ResourcesEmbedLatest200ResponseData](docs/Model/GetV2ResourcesEmbedLatest200ResponseData.md)
- [License](docs/Model/License.md)
- [ListStats](docs/Model/ListStats.md)
- [Member](docs/Model/Member.md)
- [PostV2DeploymentsUpgrade200Response](docs/Model/PostV2DeploymentsUpgrade200Response.md)
- [PostV2DeploymentsUpgrade200ResponseData](docs/Model/PostV2DeploymentsUpgrade200ResponseData.md)
- [PostV2DeploymentsUpgrade200ResponseDataPreauthorize](docs/Model/PostV2DeploymentsUpgrade200ResponseDataPreauthorize.md)
- [PostV2DeploymentsUpgradeRequest](docs/Model/PostV2DeploymentsUpgradeRequest.md)
- [PostV2EventsComplete200Response](docs/Model/PostV2EventsComplete200Response.md)
- [PostV2EventsCompleteRequest](docs/Model/PostV2EventsCompleteRequest.md)
- [PostV2ResourcesCreatorAddonsUpdate200Response](docs/Model/PostV2ResourcesCreatorAddonsUpdate200Response.md)
- [PostV2ResourcesCreatorAddonsUpdate200ResponseData](docs/Model/PostV2ResourcesCreatorAddonsUpdate200ResponseData.md)
- [PostV2ResourcesCreatorAddonsUpdateRequest](docs/Model/PostV2ResourcesCreatorAddonsUpdateRequest.md)
- [PostV2ResourcesCreatorAddonsUpdateRequestFile](docs/Model/PostV2ResourcesCreatorAddonsUpdateRequestFile.md)
- [PostV2ResourcesCreatorApiAssetsUpdate200Response](docs/Model/PostV2ResourcesCreatorApiAssetsUpdate200Response.md)
- [PostV2ResourcesCreatorApiAssetsUpdate200ResponseData](docs/Model/PostV2ResourcesCreatorApiAssetsUpdate200ResponseData.md)
- [PostV2ResourcesCreatorApiAssetsUpdateRequest](docs/Model/PostV2ResourcesCreatorApiAssetsUpdateRequest.md)
- [PostV2ResourcesCreatorApiAssetsUpdateRequestFile](docs/Model/PostV2ResourcesCreatorApiAssetsUpdateRequestFile.md)
- [PostV2ResourcesCreatorBatch200Response](docs/Model/PostV2ResourcesCreatorBatch200Response.md)
- [PostV2ResourcesCreatorBatch200ResponseData](docs/Model/PostV2ResourcesCreatorBatch200ResponseData.md)
- [PostV2ResourcesCreatorBatchRequest](docs/Model/PostV2ResourcesCreatorBatchRequest.md)
- [PostV2ResourcesCreatorBatchRequestChangesInner](docs/Model/PostV2ResourcesCreatorBatchRequestChangesInner.md)
- [PostV2ResourcesCreatorCoupons200Response](docs/Model/PostV2ResourcesCreatorCoupons200Response.md)
- [PostV2ResourcesCreatorCoupons200ResponseData](docs/Model/PostV2ResourcesCreatorCoupons200ResponseData.md)
- [PostV2ResourcesCreatorCouponsRequest](docs/Model/PostV2ResourcesCreatorCouponsRequest.md)
- [PostV2ResourcesCreatorUpdate200Response](docs/Model/PostV2ResourcesCreatorUpdate200Response.md)
- [PostV2ResourcesCreatorUpdate200ResponseData](docs/Model/PostV2ResourcesCreatorUpdate200ResponseData.md)
- [PostV2ResourcesCreatorUpdateRequest](docs/Model/PostV2ResourcesCreatorUpdateRequest.md)
- [PostV2ResourcesCreatorUpdateRequestFile](docs/Model/PostV2ResourcesCreatorUpdateRequestFile.md)
- [PostV2ResourcesCreatorUpdateRequestUpdate](docs/Model/PostV2ResourcesCreatorUpdateRequestUpdate.md)
- [PostV2ResourcesDiscoverCartAdd2XXResponse](docs/Model/PostV2ResourcesDiscoverCartAdd2XXResponse.md)
- [PostV2ResourcesDiscoverCartAddRequest](docs/Model/PostV2ResourcesDiscoverCartAddRequest.md)
- [PostV2ResourcesDiscoverCartCheckout200Response](docs/Model/PostV2ResourcesDiscoverCartCheckout200Response.md)
- [PostV2ResourcesDiscoverCartCheckout200ResponseData](docs/Model/PostV2ResourcesDiscoverCartCheckout200ResponseData.md)
- [PostV2ResourcesDiscoverCartCouponAdd200Response](docs/Model/PostV2ResourcesDiscoverCartCouponAdd200Response.md)
- [PostV2ResourcesDiscoverCartCouponAddRequest](docs/Model/PostV2ResourcesDiscoverCartCouponAddRequest.md)
- [PostV2ResourcesDiscoverCartCouponRemove200Response](docs/Model/PostV2ResourcesDiscoverCartCouponRemove200Response.md)
- [PostV2ResourcesDiscoverCartCouponRemoveRequest](docs/Model/PostV2ResourcesDiscoverCartCouponRemoveRequest.md)
- [PostV2ResourcesDiscoverCartRemove200Response](docs/Model/PostV2ResourcesDiscoverCartRemove200Response.md)
- [PostV2ResourcesDiscoverCartRemoveRequest](docs/Model/PostV2ResourcesDiscoverCartRemoveRequest.md)
- [Price](docs/Model/Price.md)
- [Purchase](docs/Model/Purchase.md)
- [Resource](docs/Model/Resource.md)
- [ResourceFilterValuesValue](docs/Model/ResourceFilterValuesValue.md)
- [Review](docs/Model/Review.md)
- [RichText](docs/Model/RichText.md)
- [SaleEvent](docs/Model/SaleEvent.md)
- [SaleEventEntry](docs/Model/SaleEventEntry.md)
- [Store](docs/Model/Store.md)
- [Update](docs/Model/Update.md)
- [Version](docs/Model/Version.md)

## Authorization

Authentication schemes defined for the API:
### basic

- **Type**: HTTP basic authentication

### token

- **Type**: API key
- **API key parameter name**: Authorization
- **Location**: HTTP header


### oauth2

- **Type**: `OAuth`
- **Flow**: `accessCode`
- **Authorization URL**: `https://builtbybit.com/account/external/authorize`
- **Scopes**: N/A

## Tests

To run the tests, use:

```bash
composer install
vendor/bin/phpunit
```

## Author



## About this package

This PHP package is automatically generated by the [OpenAPI Generator](https://openapi-generator.tech) project:

- API version: `v2`
- Build package: `org.openapitools.codegen.languages.PhpClientCodegen`
