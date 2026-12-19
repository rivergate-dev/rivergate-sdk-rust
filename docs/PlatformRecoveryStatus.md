# PlatformRecoveryStatus

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**enabled** | Option<**bool**> |  | [optional]
**restore_enabled** | Option<**bool**> |  | [optional]
**tool_ready** | Option<**bool**> |  | [optional]
**backup_interval** | Option<**String**> |  | [optional]
**backup_interval_seconds** | Option<**f64**> |  | [optional]
**retention_count** | Option<**i32**> |  | [optional]
**encryption** | Option<**String**> |  | [optional]
**encryption_key_id** | Option<**String**> |  | [optional]
**required_root_keys** | Option<[**Vec<models::PlatformRecoveryStatusRequiredRootKeysInner>**](PlatformRecoveryStatusRequiredRootKeysInner.md)> |  | [optional]
**latest_backup_at** | Option<**chrono::DateTime<chrono::FixedOffset>**> |  | [optional]
**latest_verified_at** | Option<**chrono::DateTime<chrono::FixedOffset>**> |  | [optional]
**pending_jobs** | Option<**i32**> |  | [optional]
**recovery_notice** | Option<**String**> |  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


