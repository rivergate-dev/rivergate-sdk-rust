# HoruscaSigningRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **String** |  | 
**parent_ca_id** | **String** |  | 
**name** | **String** |  | 
**common_name** | **String** |  | 
**key_algorithm** | **KeyAlgorithm** |  (enum: ECDSA_P256, ML_DSA_44, ML_DSA_65, ML_DSA_87) | 
**csr_pem** | **String** | PKCS#10 CSR; it contains the public key only. | 
**path_length** | Option<**i32**> |  | [optional]
**validity_days** | **i32** |  | 
**policy** | [**models::HorusPolicy**](HORUSPolicy.md) |  | 
**status** | **Status** |  (enum: pending) | 
**created_at** | **chrono::DateTime<chrono::FixedOffset>** |  | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


