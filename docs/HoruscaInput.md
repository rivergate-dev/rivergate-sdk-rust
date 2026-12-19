# HoruscaInput

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **String** |  | 
**common_name** | **String** |  | 
**key_algorithm** | Option<**KeyAlgorithm**> | Signing algorithm for the new CA key. ML-DSA certificates require compatible clients. (enum: ECDSA_P256, ML_DSA_44, ML_DSA_65, ML_DSA_87) | [optional][default to EcdsaP256]
**validity_days** | **i32** |  | 
**path_length** | Option<**i32**> |  | [optional]
**policy** | [**models::HorusPolicy**](HORUSPolicy.md) |  | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


