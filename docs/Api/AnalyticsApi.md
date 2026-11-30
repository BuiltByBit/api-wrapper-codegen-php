# OpenAPI\Client\AnalyticsApi

All URIs are relative to https://api.builtbybit.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getV2Analytics()**](AnalyticsApi.md#getV2Analytics) | **GET** /v2/analytics | Fetch a list of analytics definitions |
| [**getV2AnalyticsFunnel()**](AnalyticsApi.md#getV2AnalyticsFunnel) | **GET** /v2/analytics/funnel | Fetch an analytics funnel |
| [**getV2AnalyticsGraph()**](AnalyticsApi.md#getV2AnalyticsGraph) | **GET** /v2/analytics/graph | Fetch analytics graph data |
| [**getV2AnalyticsPie()**](AnalyticsApi.md#getV2AnalyticsPie) | **GET** /v2/analytics/pie | Fetch an analytics pie chart |
| [**getV2AnalyticsSingle()**](AnalyticsApi.md#getV2AnalyticsSingle) | **GET** /v2/analytics/single | Fetch a single analytics value |
| [**getV2AnalyticsTable()**](AnalyticsApi.md#getV2AnalyticsTable) | **GET** /v2/analytics/table | Fetch an analytics table |


## `getV2Analytics()`

```php
getV2Analytics(): \OpenAPI\Client\Model\GetV2Analytics200Response
```

Fetch a list of analytics definitions

### Example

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

### Parameters

This endpoint does not need any parameter.

### Return type

[**\OpenAPI\Client\Model\GetV2Analytics200Response**](../Model/GetV2Analytics200Response.md)

### Authorization

[token](../../README.md#token)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getV2AnalyticsFunnel()`

```php
getV2AnalyticsFunnel($analytic, $period, $filters, $start_date, $end_date): \OpenAPI\Client\Model\GetV2AnalyticsFunnel200Response
```

Fetch an analytics funnel

Only analytics with `funnel` = true are supported.

### Example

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
$analytic = 'analytic_example'; // string | The ID of the analytic to fetch.
$period = 'period_example'; // string | The time period to fetch data over.
$filters = NULL; // array | A set of filters which may be used for the analytic.
$start_date = 'start_date_example'; // string | Only respected when 'period' = 'custom_range', in the format 'YYYY-MM-DD'.
$end_date = 'end_date_example'; // string | Only respected when 'period' = 'custom_range', in the format 'YYYY-MM-DD'.

try {
    $result = $apiInstance->getV2AnalyticsFunnel($analytic, $period, $filters, $start_date, $end_date);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AnalyticsApi->getV2AnalyticsFunnel: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **analytic** | **string**| The ID of the analytic to fetch. | |
| **period** | **string**| The time period to fetch data over. | [optional] |
| **filters** | [**array**](../Model/.md)| A set of filters which may be used for the analytic. | [optional] |
| **start_date** | **string**| Only respected when &#39;period&#39; &#x3D; &#39;custom_range&#39;, in the format &#39;YYYY-MM-DD&#39;. | [optional] |
| **end_date** | **string**| Only respected when &#39;period&#39; &#x3D; &#39;custom_range&#39;, in the format &#39;YYYY-MM-DD&#39;. | [optional] |

### Return type

[**\OpenAPI\Client\Model\GetV2AnalyticsFunnel200Response**](../Model/GetV2AnalyticsFunnel200Response.md)

### Authorization

[token](../../README.md#token)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getV2AnalyticsGraph()`

```php
getV2AnalyticsGraph($analytics, $period, $grouping, $filters, $start_date, $end_date): \OpenAPI\Client\Model\GetV2AnalyticsGraph200Response
```

Fetch analytics graph data

### Example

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
$analytics = NULL; // array | A list of analytic IDs to fetch data for.
$period = 'period_example'; // string | The time period to fetch data over.
$grouping = 'daily'; // string | How data points are grouped over the period.
$filters = NULL; // array | A set of filters which may be used for the analytics.
$start_date = 'start_date_example'; // string | Only respected when 'period' = 'custom_range', in the format 'YYYY-MM-DD'.
$end_date = 'end_date_example'; // string | Only respected when 'period' = 'custom_range', in the format 'YYYY-MM-DD'.

try {
    $result = $apiInstance->getV2AnalyticsGraph($analytics, $period, $grouping, $filters, $start_date, $end_date);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AnalyticsApi->getV2AnalyticsGraph: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **analytics** | [**array**](../Model/.md)| A list of analytic IDs to fetch data for. | [optional] |
| **period** | **string**| The time period to fetch data over. | [optional] |
| **grouping** | **string**| How data points are grouped over the period. | [optional] [default to &#39;daily&#39;] |
| **filters** | [**array**](../Model/.md)| A set of filters which may be used for the analytics. | [optional] |
| **start_date** | **string**| Only respected when &#39;period&#39; &#x3D; &#39;custom_range&#39;, in the format &#39;YYYY-MM-DD&#39;. | [optional] |
| **end_date** | **string**| Only respected when &#39;period&#39; &#x3D; &#39;custom_range&#39;, in the format &#39;YYYY-MM-DD&#39;. | [optional] |

### Return type

[**\OpenAPI\Client\Model\GetV2AnalyticsGraph200Response**](../Model/GetV2AnalyticsGraph200Response.md)

### Authorization

[token](../../README.md#token)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getV2AnalyticsPie()`

```php
getV2AnalyticsPie($analytic, $period, $filters, $start_date, $end_date): \OpenAPI\Client\Model\GetV2AnalyticsPie200Response
```

Fetch an analytics pie chart

Only analytics with `pie` = true are supported.

### Example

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
$analytic = 'analytic_example'; // string | The ID of the analytic to fetch.
$period = 'period_example'; // string | The time period to fetch data over.
$filters = NULL; // array | A set of filters which may be used for the analytic.
$start_date = 'start_date_example'; // string | Only respected when 'period' = 'custom_range', in the format 'YYYY-MM-DD'.
$end_date = 'end_date_example'; // string | Only respected when 'period' = 'custom_range', in the format 'YYYY-MM-DD'.

try {
    $result = $apiInstance->getV2AnalyticsPie($analytic, $period, $filters, $start_date, $end_date);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AnalyticsApi->getV2AnalyticsPie: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **analytic** | **string**| The ID of the analytic to fetch. | |
| **period** | **string**| The time period to fetch data over. | [optional] |
| **filters** | [**array**](../Model/.md)| A set of filters which may be used for the analytic. | [optional] |
| **start_date** | **string**| Only respected when &#39;period&#39; &#x3D; &#39;custom_range&#39;, in the format &#39;YYYY-MM-DD&#39;. | [optional] |
| **end_date** | **string**| Only respected when &#39;period&#39; &#x3D; &#39;custom_range&#39;, in the format &#39;YYYY-MM-DD&#39;. | [optional] |

### Return type

[**\OpenAPI\Client\Model\GetV2AnalyticsPie200Response**](../Model/GetV2AnalyticsPie200Response.md)

### Authorization

[token](../../README.md#token)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getV2AnalyticsSingle()`

```php
getV2AnalyticsSingle($analytics, $period, $filters, $start_date, $end_date): \OpenAPI\Client\Model\GetV2AnalyticsSingle200Response
```

Fetch a single analytics value

### Example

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
$analytics = NULL; // array | A list of analytic IDs to fetch data for.
$period = 'period_example'; // string | The time period to fetch data over.
$filters = NULL; // array | A set of filters which may be used for the analytics.
$start_date = 'start_date_example'; // string | Only respected when 'period' = 'custom_range', in the format 'YYYY-MM-DD'.
$end_date = 'end_date_example'; // string | Only respected when 'period' = 'custom_range', in the format 'YYYY-MM-DD'.

try {
    $result = $apiInstance->getV2AnalyticsSingle($analytics, $period, $filters, $start_date, $end_date);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AnalyticsApi->getV2AnalyticsSingle: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **analytics** | [**array**](../Model/.md)| A list of analytic IDs to fetch data for. | [optional] |
| **period** | **string**| The time period to fetch data over. | [optional] |
| **filters** | [**array**](../Model/.md)| A set of filters which may be used for the analytics. | [optional] |
| **start_date** | **string**| Only respected when &#39;period&#39; &#x3D; &#39;custom_range&#39;, in the format &#39;YYYY-MM-DD&#39;. | [optional] |
| **end_date** | **string**| Only respected when &#39;period&#39; &#x3D; &#39;custom_range&#39;, in the format &#39;YYYY-MM-DD&#39;. | [optional] |

### Return type

[**\OpenAPI\Client\Model\GetV2AnalyticsSingle200Response**](../Model/GetV2AnalyticsSingle200Response.md)

### Authorization

[token](../../README.md#token)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getV2AnalyticsTable()`

```php
getV2AnalyticsTable($analytic, $period, $filters, $start_date, $end_date, $page, $per_page): \OpenAPI\Client\Model\GetV2AnalyticsTable200Response
```

Fetch an analytics table

Only analytics with `table` = true are supported.

### Example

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
$analytic = 'analytic_example'; // string | The ID of the analytic to fetch.
$period = 'period_example'; // string | The time period to fetch data over.
$filters = NULL; // array | A set of filters which may be used for the analytic.
$start_date = 'start_date_example'; // string | Only respected when 'period' = 'custom_range', in the format 'YYYY-MM-DD'.
$end_date = 'end_date_example'; // string | Only respected when 'period' = 'custom_range', in the format 'YYYY-MM-DD'.
$page = 56; // int | The page number/offset to return items for.
$per_page = 25; // int | The number of items per page to return.

try {
    $result = $apiInstance->getV2AnalyticsTable($analytic, $period, $filters, $start_date, $end_date, $page, $per_page);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AnalyticsApi->getV2AnalyticsTable: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **analytic** | **string**| The ID of the analytic to fetch. | |
| **period** | **string**| The time period to fetch data over. | [optional] |
| **filters** | [**array**](../Model/.md)| A set of filters which may be used for the analytic. | [optional] |
| **start_date** | **string**| Only respected when &#39;period&#39; &#x3D; &#39;custom_range&#39;, in the format &#39;YYYY-MM-DD&#39;. | [optional] |
| **end_date** | **string**| Only respected when &#39;period&#39; &#x3D; &#39;custom_range&#39;, in the format &#39;YYYY-MM-DD&#39;. | [optional] |
| **page** | **int**| The page number/offset to return items for. | [optional] |
| **per_page** | **int**| The number of items per page to return. | [optional] [default to 25] |

### Return type

[**\OpenAPI\Client\Model\GetV2AnalyticsTable200Response**](../Model/GetV2AnalyticsTable200Response.md)

### Authorization

[token](../../README.md#token)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
