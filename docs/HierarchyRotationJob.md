# HierarchyRotationJob

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **String** |  | 
**scope** | **Scope** |  (enum: organization) | 
**organization_id** | Option<**String**> |  | [optional]
**from_key_id** | Option<**String**> |  | [optional]
**from_key_version** | Option<**i32**> |  | [optional]
**to_key_id** | **String** |  | 
**to_key_version** | **i32** |  | 
**status** | **Status** |  (enum: running, completed) | 
**processed** | **i64** |  | 
**total** | **i64** |  | 
**created_at** | **chrono::DateTime<chrono::FixedOffset>** |  | 
**updated_at** | **chrono::DateTime<chrono::FixedOffset>** |  | 
**completed_at** | Option<**chrono::DateTime<chrono::FixedOffset>**> |  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


