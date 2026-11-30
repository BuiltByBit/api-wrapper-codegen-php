# # License

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**content_type** | **string** |  |
**content_id** | **int** |  |
**buyer_id** | **int** |  | [optional]
**permanent** | **bool** | Whether or not this license is permanent. | [optional]
**active** | **bool** | Only respected when permanent &#x3D; &#x60;true&#x60;. | [optional]
**start_date** | **int** | Only respected when permanent &#x3D; &#x60;false&#x60;. | [optional]
**end_date** | **int** | Only respected when permanent &#x3D; &#x60;false&#x60;. | [optional]
**unrenewable** | **bool** | Whether or not this license has been marked as unable to be renewed. | [optional]
**resource** | [**\OpenAPI\Client\Model\Resource**](Resource.md) |  | [optional]
**buyer** | [**\OpenAPI\Client\Model\Member**](Member.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
