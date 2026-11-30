# # Resource

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**resource_id** | **int** |  | [optional]
**title** | **string** |  | [optional]
**summary** | **string** |  | [optional]
**url** | **string** |  | [optional]
**referrer_url** | **string** |  | [optional]
**referrer_rate** | **int** |  | [optional]
**creator_id** | **int** |  | [optional]
**category_id** | **int** |  | [optional]
**published_at** | **int** |  | [optional]
**last_updated_at** | **int** |  | [optional]
**purchase_count** | **int** |  | [optional]
**download_count** | **int** |  | [optional]
**cover_image_url** | **string** |  | [optional]
**carousel_image_urls** | **string[]** |  | [optional]
**review_count** | **int** |  | [optional]
**review_average** | **float** |  | [optional]
**list_price** | [**\OpenAPI\Client\Model\Price**](Price.md) |  | [optional]
**final_price** | [**\OpenAPI\Client\Model\Price**](Price.md) |  | [optional]
**sale_entry** | [**\OpenAPI\Client\Model\SaleEventEntry**](SaleEventEntry.md) |  | [optional]
**creator** | [**\OpenAPI\Client\Model\Member**](Member.md) |  | [optional]
**latest_version** | [**\OpenAPI\Client\Model\Version**](Version.md) |  | [optional]
**reviews** | [**\OpenAPI\Client\Model\Review[]**](Review.md) |  | [optional]
**description** | [**\OpenAPI\Client\Model\RichText**](RichText.md) |  | [optional]
**category** | [**\OpenAPI\Client\Model\Category**](Category.md) |  | [optional]
**addons** | **array<string,\OpenAPI\Client\Model\Addon[]>** |  | [optional]
**dependencies** | [**\OpenAPI\Client\Model\RichText**](RichText.md) |  | [optional]
**filter_values** | [**array<string,\OpenAPI\Client\Model\ResourceFilterValuesValue>**](ResourceFilterValuesValue.md) | Keyed by filter field ID. Single-choice and text fields hold a string; multi-choice fields hold a list of the selected choice keys. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
