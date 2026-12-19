# ListOrganizationKeyMetadata200ResponseItemsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | Option<**String**> |  | [optional]
**organization_id** | Option<**String**> |  | [optional]
**project_id** | Option<**String**> |  | [optional]
**r#type** | Option<**Type**> |  (enum: organization_kek, project_key) | [optional]
**version** | Option<**i32**> |  | [optional]
**status** | Option<**Status**> |  (enum: active, retained, revoked) | [optional]
**parent_key_id** | Option<**String**> |  | [optional]
**parent_key_version** | Option<**i32**> |  | [optional]
**created_at** | Option<**chrono::DateTime<chrono::FixedOffset>**> |  | [optional]
**updated_at** | Option<**chrono::DateTime<chrono::FixedOffset>**> |  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


