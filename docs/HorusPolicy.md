# HorusPolicy

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**max_validity_days** | **i32** |  | 
**allowed_dns** | **Vec<String>** |  | 
**allowed_ip_cidrs** | Option<**Vec<String>**> |  | [optional]
**allowed_email_domains** | Option<**Vec<String>**> |  | [optional]
**allow_ip** | Option<**bool**> |  | [optional][default to false]
**allow_email** | Option<**bool**> |  | [optional][default to false]
**allowed_eku** | **Vec<AllowedEku>** |  (enum: server_auth, client_auth, code_signing, email_protection) | 
**required_eku** | Option<**Vec<RequiredEku>**> |  (enum: server_auth, client_auth, code_signing, email_protection) | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


