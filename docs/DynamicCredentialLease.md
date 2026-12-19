# DynamicCredentialLease

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **String** |  | 
**organization_id** | **String** |  | 
**project_id** | **String** |  | 
**provider_id** | **String** |  | 
**principal_id** | **String** |  | 
**status** | **Status** |  (enum: provisioning, active, renewing, revoke_pending, revoked, expired, failed) | 
**expires_at** | **chrono::DateTime<chrono::FixedOffset>** |  | 
**created_at** | **chrono::DateTime<chrono::FixedOffset>** |  | 
**updated_at** | **chrono::DateTime<chrono::FixedOffset>** |  | 
**revoked_at** | Option<**chrono::DateTime<chrono::FixedOffset>**> |  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


