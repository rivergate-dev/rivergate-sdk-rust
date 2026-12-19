# RegisterDynamicCredentialProviderRequestOneOf3

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**provider_type** | **ProviderType** |  (enum: mysql) | 
**mysql_dsn** | **String** | MySQL connection DSN using verified tls=true and a DYNAMIC_CREDENTIAL_ALLOWED_TARGETS host; encrypted at rest and never returned. | 
**mysql_privileges** | Option<**HashSet<MysqlPrivileges>**> |  (enum: SELECT, INSERT, UPDATE, DELETE) | [optional][default to ["SELECT"]]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


