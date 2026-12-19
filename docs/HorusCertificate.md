# HorusCertificate

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **String** |  | 
**organization_id** | **String** |  | 
**project_id** | **String** |  | 
**ca_id** | **String** |  | 
**serial_number** | **String** |  | 
**certificate_pem** | **String** |  | 
**certificate_chain_pem** | Option<**String**> | PEM certificates ordered from the issued certificate through its issuer chain. | [optional]
**subject** | **serde_json::Value** |  | 
**dns_names** | Option<**Vec<String>**> |  | [optional]
**ip_addresses** | Option<**Vec<String>**> |  | [optional]
**email_addresses** | Option<**Vec<String>**> |  | [optional]
**purpose** | **String** |  | 
**owner_principal_id** | Option<**String**> |  | [optional]
**status** | **Status** |  (enum: active, revoked, expired, superseded) | 
**not_before** | **chrono::DateTime<chrono::FixedOffset>** |  | 
**not_after** | **chrono::DateTime<chrono::FixedOffset>** |  | 
**revoked_at** | Option<**chrono::DateTime<chrono::FixedOffset>**> |  | [optional]
**revocation_reason** | Option<**i32**> |  | [optional]
**supersedes_certificate_id** | Option<**String**> |  | [optional]
**provenance** | Option<**Provenance**> |  (enum: internal, kubernetes, acme, external) | [optional]
**acme_account_id** | Option<**String**> |  | [optional]
**created_at** | Option<**chrono::DateTime<chrono::FixedOffset>**> |  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


