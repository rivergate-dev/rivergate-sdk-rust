# ObservabilityOverview

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**sampled_at** | **chrono::DateTime<chrono::FixedOffset>** |  | 
**api** | [**models::ProcessTelemetry**](ProcessTelemetry.md) |  | 
**components** | [**Vec<models::ComponentStatus>**](ComponentStatus.md) |  | 
**pools** | [**models::PoolSnapshot**](PoolSnapshot.md) |  | 
**rotation** | [**models::RotationSnapshot**](RotationSnapshot.md) |  | 
**horus** | [**models::HorusSnapshot**](HORUSSnapshot.md) |  | 
**worker_telemetry_available** | **bool** |  | 
**worker_telemetry** | Option<[**models::WorkerTelemetry**](WorkerTelemetry.md)> |  | [optional]
**active_alerts** | **Vec<String>** |  | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


