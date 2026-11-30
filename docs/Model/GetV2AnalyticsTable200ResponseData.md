# # GetV2AnalyticsTable200ResponseData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**rows** | **array<string,mixed>[]** | The page of rows, each keyed by column ID. | [optional]
**generating** | **bool** | Whether the data is still being generated, in which case the rows may be incomplete. | [optional]
**columns** | [**array<string,\OpenAPI\Client\Model\AnalyticColumns1>**](AnalyticColumns1.md) | The columns of a table analytic, keyed by column ID. Empty for analytics which don&#39;t support tables. | [optional]
**label** | **string** |  | [optional]
**period** | [**\OpenAPI\Client\Model\AnalyticPeriod**](AnalyticPeriod.md) |  | [optional]
**stats** | [**\OpenAPI\Client\Model\ListStats**](ListStats.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
