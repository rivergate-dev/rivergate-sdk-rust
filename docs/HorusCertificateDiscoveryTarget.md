# HorusCertificateDiscoveryTarget

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **String** |  | 
**name** | **String** |  | 
**host** | **String** |  | 
**port** | **i32** |  | 
**server_name** | **String** |  | 
**scan_status** | **ScanStatus** |  (enum: pending, scanned, failed) | 
**certificate_status** | Option<**String**> |  | [optional]
**certificate_fingerprint** | Option<**String**> |  | [optional]
**certificate_pem** | Option<**String**> |  | [optional]
**certificate_chain_pem** | Option<**String**> |  | [optional]
**not_after** | Option<**chrono::DateTime<chrono::FixedOffset>**> |  | [optional]
**last_scan_at** | Option<**chrono::DateTime<chrono::FixedOffset>**> |  | [optional]
**last_error** | Option<**String**> |  | [optional]
**created_at** | **chrono::DateTime<chrono::FixedOffset>** |  | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


