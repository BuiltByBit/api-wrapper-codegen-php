# # AddonLicense

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**license_id** | **int** |  |
**content_type** | **string** | Always &#x60;addon&#x60;. |
**content_id** | **int** | The ID of the addon this license is for. |
**buyer_id** | **int** |  | [optional]
**purchase_id** | **int** | The purchase which issued this license, or 0 if it was issued manually. | [optional]
**issued_by** | **int** | The ID of the member who issued this license. | [optional]
**issued_at** | **int** |  | [optional]
**active** | **bool** |  | [optional]
**addon** | [**\OpenAPI\Client\Model\Addon**](Addon.md) |  | [optional]
**buyer** | [**\OpenAPI\Client\Model\Member**](Member.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
