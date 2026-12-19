# SecretRotationRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **String** |  | 
**secret_id** | **String** |  | 
**due_at** | **chrono::DateTime<chrono::FixedOffset>** |  | 
**status** | **Status** |  (enum: pending, completed, cancelled) | 
**completed_version_number** | Option<**i32**> |  | [optional]
**created_at** | **chrono::DateTime<chrono::FixedOffset>** |  | 
**completed_at** | Option<**chrono::DateTime<chrono::FixedOffset>**> |  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


