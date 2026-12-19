# HorusCertificateAuthority

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **String** |  | 
**organization_id** | **String** |  | 
**project_id** | **String** |  | 
**parent_ca_id** | Option<**String**> |  | [optional]
**replaces_ca_id** | Option<**String**> | Previous intermediate authority replaced by this rollover. | [optional]
**name** | **String** |  | 
**r#type** | **Type** |  (enum: root, intermediate, external) | 
**key_algorithm** | Option<**KeyAlgorithm**> |  (enum: external, ECDSA_P256, ML_DSA_44, ML_DSA_65, ML_DSA_87) | [optional]
**key_provider** | Option<**KeyProvider**> | Provider holding the CA signing key. (enum: external, software, pkcs11) | [optional]
**est_enabled** | **bool** | External CA has an active EST simpleenroll configuration. | 
**certificate_pem** | **String** |  | 
**certificate_chain_pem** | Option<**String**> | PEM certificates ordered from this CA certificate through its parent chain. | [optional]
**path_length** | Option<**i32**> |  | [optional]
**policy** | [**models::HorusPolicy**](HORUSPolicy.md) |  | 
**status** | **Status** |  (enum: active, disabled, revoked, destroyed) | 
**not_after** | Option<**chrono::DateTime<chrono::FixedOffset>**> |  | [optional]
**created_at** | **chrono::DateTime<chrono::FixedOffset>** |  | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


