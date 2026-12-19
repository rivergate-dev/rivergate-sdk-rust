# RegisterDynamicCredentialProviderRequestOneOf2

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**provider_type** | **ProviderType** |  (enum: mongodb) | 
**uri** | **String** | MongoDB administrative connection URI for a deployment supporting createUser, updateUser and dropUser. Must use verified TLS and match DYNAMIC_CREDENTIAL_ALLOWED_TARGETS. Encrypted at rest and never returned. | 
**mongo_database** | **String** |  | 
**mongo_roles** | **HashSet<MongoRoles>** |  (enum: read, readWrite) | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


