# OpenAPI\Client\ResourcesCreatorAddonsApi

All URIs are relative to https://api.builtbybit.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getV2ResourcesCreatorAddons()**](ResourcesCreatorAddonsApi.md#getV2ResourcesCreatorAddons) | **GET** /v2/resources/creator/addons | Fetch a list of your resources&#39; addons |
| [**getV2ResourcesCreatorAddonsLicenses()**](ResourcesCreatorAddonsApi.md#getV2ResourcesCreatorAddonsLicenses) | **GET** /v2/resources/creator/addons/licenses | Fetch a list of your addons&#39; licenses |
| [**postV2ResourcesCreatorAddonsUpdate()**](ResourcesCreatorAddonsApi.md#postV2ResourcesCreatorAddonsUpdate) | **POST** /v2/resources/creator/addons/update | Post an addon update |


## `getV2ResourcesCreatorAddons()`

```php
getV2ResourcesCreatorAddons($resource_ids, $page, $per_page, $with): \OpenAPI\Client\Model\GetV2ResourcesCreatorAddons200Response
```

Fetch a list of your resources' addons

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: token
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKey('Authorization', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKeyPrefix('Authorization', 'Bearer');


$apiInstance = new OpenAPI\Client\Api\ResourcesCreatorAddonsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$resource_ids = NULL; // array | A comma-separated list of resource IDs to filter on. No filter is applied if empty.
$page = 56; // int | The page number/offset to return items for.
$per_page = 25; // int | The number of items per page to return.
$with = 'with_example'; // string | A comma-separated list of supported 'with hints'. See model & endpoint-level docs for more info.

try {
    $result = $apiInstance->getV2ResourcesCreatorAddons($resource_ids, $page, $per_page, $with);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ResourcesCreatorAddonsApi->getV2ResourcesCreatorAddons: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **resource_ids** | [**array**](../Model/.md)| A comma-separated list of resource IDs to filter on. No filter is applied if empty. | [optional] |
| **page** | **int**| The page number/offset to return items for. | [optional] |
| **per_page** | **int**| The number of items per page to return. | [optional] [default to 25] |
| **with** | **string**| A comma-separated list of supported &#39;with hints&#39;. See model &amp; endpoint-level docs for more info. | [optional] |

### Return type

[**\OpenAPI\Client\Model\GetV2ResourcesCreatorAddons200Response**](../Model/GetV2ResourcesCreatorAddons200Response.md)

### Authorization

[token](../../README.md#token)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getV2ResourcesCreatorAddonsLicenses()`

```php
getV2ResourcesCreatorAddonsLicenses($addon_ids, $buyer_ids, $page, $per_page, $with): \OpenAPI\Client\Model\GetV2ResourcesCreatorAddonsLicenses200Response
```

Fetch a list of your addons' licenses

Only addons of a type which issues licenses are covered. If any addon in `addon_ids` is of a type which doesn't support licenses, the request fails with a 400 `AddonNotLicensable` error. When `addon_ids` is empty, addons of other types are skipped instead.    Addon IDs you don't own are ignored.    Supported 'with' hints:  - See 'AddonLicense' model.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: token
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKey('Authorization', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKeyPrefix('Authorization', 'Bearer');


$apiInstance = new OpenAPI\Client\Api\ResourcesCreatorAddonsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$addon_ids = NULL; // array | A comma-separated list of addon IDs to filter on. All of your licensable addons are included if empty.
$buyer_ids = NULL; // array | A comma-separated list of buyer IDs to filter on. No filter is applied if empty.
$page = 56; // int | The page number/offset to return items for.
$per_page = 25; // int | The number of items per page to return.
$with = 'with_example'; // string | A comma-separated list of supported 'with hints'. See model & endpoint-level docs for more info.

try {
    $result = $apiInstance->getV2ResourcesCreatorAddonsLicenses($addon_ids, $buyer_ids, $page, $per_page, $with);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ResourcesCreatorAddonsApi->getV2ResourcesCreatorAddonsLicenses: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **addon_ids** | [**array**](../Model/.md)| A comma-separated list of addon IDs to filter on. All of your licensable addons are included if empty. | [optional] |
| **buyer_ids** | [**array**](../Model/.md)| A comma-separated list of buyer IDs to filter on. No filter is applied if empty. | [optional] |
| **page** | **int**| The page number/offset to return items for. | [optional] |
| **per_page** | **int**| The number of items per page to return. | [optional] [default to 25] |
| **with** | **string**| A comma-separated list of supported &#39;with hints&#39;. See model &amp; endpoint-level docs for more info. | [optional] |

### Return type

[**\OpenAPI\Client\Model\GetV2ResourcesCreatorAddonsLicenses200Response**](../Model/GetV2ResourcesCreatorAddonsLicenses200Response.md)

### Authorization

[token](../../README.md#token)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `postV2ResourcesCreatorAddonsUpdate()`

```php
postV2ResourcesCreatorAddonsUpdate($post_v2_resources_creator_addons_update_request): \OpenAPI\Client\Model\PostV2ResourcesCreatorAddonsUpdate200Response
```

Post an addon update

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: token
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKey('Authorization', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setApiKeyPrefix('Authorization', 'Bearer');


$apiInstance = new OpenAPI\Client\Api\ResourcesCreatorAddonsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$post_v2_resources_creator_addons_update_request = new \OpenAPI\Client\Model\PostV2ResourcesCreatorAddonsUpdateRequest(); // \OpenAPI\Client\Model\PostV2ResourcesCreatorAddonsUpdateRequest | Creates a new version for the addon. The uploaded file must be encoded using base64 as part of the JSON request body shown below.  The request body (including the base64 encoded file data) cannot exceed 100MB. This roughly equates to a 67MB upload limit for the raw file when taking into account base64 encoding losses.

try {
    $result = $apiInstance->postV2ResourcesCreatorAddonsUpdate($post_v2_resources_creator_addons_update_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ResourcesCreatorAddonsApi->postV2ResourcesCreatorAddonsUpdate: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **post_v2_resources_creator_addons_update_request** | [**\OpenAPI\Client\Model\PostV2ResourcesCreatorAddonsUpdateRequest**](../Model/PostV2ResourcesCreatorAddonsUpdateRequest.md)| Creates a new version for the addon. The uploaded file must be encoded using base64 as part of the JSON request body shown below.  The request body (including the base64 encoded file data) cannot exceed 100MB. This roughly equates to a 67MB upload limit for the raw file when taking into account base64 encoding losses. | [optional] |

### Return type

[**\OpenAPI\Client\Model\PostV2ResourcesCreatorAddonsUpdate200Response**](../Model/PostV2ResourcesCreatorAddonsUpdate200Response.md)

### Authorization

[token](../../README.md#token)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
