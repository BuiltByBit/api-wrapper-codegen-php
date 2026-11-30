# # Analytic

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**label** | **string** |  | [optional]
**desc** | **string** |  | [optional]
**graph** | **bool** | Whether or not this analytic can be requested via the /v2/analytics/graph endpoint. | [optional]
**single** | **bool** | Whether or not this analytic can be requested via the /v2/analytics/single endpoint. | [optional]
**table** | **bool** | Whether or not this analytic can be requested via the /v2/analytics/table endpoint. | [optional]
**pie** | **bool** | Whether or not this analytic can be requested via the /v2/analytics/pie endpoint. | [optional]
**funnel** | **bool** | Whether or not this analytic can be requested via the /v2/analytics/funnel endpoint. | [optional]
**columns** | [**array<string,\OpenAPI\Client\Model\AnalyticColumns1>**](AnalyticColumns1.md) | The columns of a table analytic, keyed by column ID. Empty for analytics which don&#39;t support tables. | [optional]
**filters** | [**array<string,\OpenAPI\Client\Model\AnalyticFiltersValue>**](AnalyticFiltersValue.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
