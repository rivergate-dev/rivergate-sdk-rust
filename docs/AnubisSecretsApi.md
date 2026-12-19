# \AnubisSecretsApi

All URIs are relative to *https://localhost:8080*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_secret**](AnubisSecretsApi.md#create_secret) | **POST** /api/v1/organizations/{organization}/projects/{project}/environments/{environment}/secrets | Create secret
[**delete_secret**](AnubisSecretsApi.md#delete_secret) | **DELETE** /api/v1/organizations/{organization}/projects/{project}/environments/{environment}/secrets/{secret} | Delete secret
[**delete_secret_rotation_policy**](AnubisSecretsApi.md#delete_secret_rotation_policy) | **DELETE** /api/v1/organizations/{organization}/projects/{project}/environments/{environment}/secrets/{secret}/rotation-policy | Delete secret rotation policy
[**get_secret_metadata**](AnubisSecretsApi.md#get_secret_metadata) | **GET** /api/v1/organizations/{organization}/projects/{project}/environments/{environment}/secrets/{secret} | Get secret metadata
[**get_secret_rotation_policy**](AnubisSecretsApi.md#get_secret_rotation_policy) | **GET** /api/v1/organizations/{organization}/projects/{project}/environments/{environment}/secrets/{secret}/rotation-policy | Get secret rotation policy
[**list_secret_rotation_requests**](AnubisSecretsApi.md#list_secret_rotation_requests) | **GET** /api/v1/organizations/{organization}/projects/{project}/environments/{environment}/secrets/{secret}/rotation-requests | List secret rotation requests
[**list_secret_versions**](AnubisSecretsApi.md#list_secret_versions) | **GET** /api/v1/organizations/{organization}/projects/{project}/environments/{environment}/secrets/{secret}/versions | List secret versions
[**list_secrets**](AnubisSecretsApi.md#list_secrets) | **GET** /api/v1/organizations/{organization}/projects/{project}/environments/{environment}/secrets | List secrets
[**read_current_secret_value**](AnubisSecretsApi.md#read_current_secret_value) | **GET** /api/v1/organizations/{organization}/projects/{project}/environments/{environment}/secrets/{secret}/value | Read current secret value
[**read_secret_version**](AnubisSecretsApi.md#read_secret_version) | **GET** /api/v1/organizations/{organization}/projects/{project}/environments/{environment}/secrets/{secret}/versions/{version} | Read secret version
[**rollback_secret**](AnubisSecretsApi.md#rollback_secret) | **POST** /api/v1/organizations/{organization}/projects/{project}/environments/{environment}/secrets/{secret}/rollback | Rollback secret
[**set_secret_rotation_policy**](AnubisSecretsApi.md#set_secret_rotation_policy) | **PUT** /api/v1/organizations/{organization}/projects/{project}/environments/{environment}/secrets/{secret}/rotation-policy | Set secret rotation policy
[**update_secret**](AnubisSecretsApi.md#update_secret) | **PUT** /api/v1/organizations/{organization}/projects/{project}/environments/{environment}/secrets/{secret} | Update secret



## create_secret

> std::collections::HashMap<String, serde_json::Value> create_secret(organization, project, environment, create_secret_request, x_csrf_token)
Create secret

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |
**environment** | **String** |  | [required] |
**create_secret_request** | [**CreateSecretRequest**](CreateSecretRequest.md) |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

[**std::collections::HashMap<String, serde_json::Value>**](serde_json::Value.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## delete_secret

> delete_secret(organization, project, environment, secret, x_csrf_token)
Delete secret

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |
**environment** | **String** |  | [required] |
**secret** | **String** |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

 (empty response body)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## delete_secret_rotation_policy

> delete_secret_rotation_policy(organization, project, environment, secret, x_csrf_token)
Delete secret rotation policy

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |
**environment** | **String** |  | [required] |
**secret** | **String** |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

 (empty response body)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_secret_metadata

> std::collections::HashMap<String, serde_json::Value> get_secret_metadata(organization, project, environment, secret)
Get secret metadata

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |
**environment** | **String** |  | [required] |
**secret** | **String** |  | [required] |

### Return type

[**std::collections::HashMap<String, serde_json::Value>**](serde_json::Value.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_secret_rotation_policy

> models::SecretRotationPolicy get_secret_rotation_policy(organization, project, environment, secret)
Get secret rotation policy

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |
**environment** | **String** |  | [required] |
**secret** | **String** |  | [required] |

### Return type

[**models::SecretRotationPolicy**](SecretRotationPolicy.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_secret_rotation_requests

> models::ListSecretRotationRequests200Response list_secret_rotation_requests(organization, project, environment, secret)
List secret rotation requests

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |
**environment** | **String** |  | [required] |
**secret** | **String** |  | [required] |

### Return type

[**models::ListSecretRotationRequests200Response**](listSecretRotationRequests_200_response.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_secret_versions

> models::InlineObject list_secret_versions(organization, project, environment, secret, before, limit)
List secret versions

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |
**environment** | **String** |  | [required] |
**secret** | **String** |  | [required] |
**before** | Option<**i32**> |  |  |
**limit** | Option<**i32**> |  |  |

### Return type

[**models::InlineObject**](inline_object.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_secrets

> models::InlineObject list_secrets(organization, project, environment, cursor, limit)
List secrets

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |
**environment** | **String** |  | [required] |
**cursor** | Option<**String**> |  |  |
**limit** | Option<**i32**> |  |  |

### Return type

[**models::InlineObject**](inline_object.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## read_current_secret_value

> models::SecretValue read_current_secret_value(organization, project, environment, secret)
Read current secret value

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |
**environment** | **String** |  | [required] |
**secret** | **String** |  | [required] |

### Return type

[**models::SecretValue**](SecretValue.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## read_secret_version

> models::SecretValue read_secret_version(organization, project, environment, secret, version)
Read secret version

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |
**environment** | **String** |  | [required] |
**secret** | **String** |  | [required] |
**version** | **i32** |  | [required] |

### Return type

[**models::SecretValue**](SecretValue.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## rollback_secret

> std::collections::HashMap<String, serde_json::Value> rollback_secret(organization, project, environment, secret, rollback_secret_request, x_csrf_token)
Rollback secret

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |
**environment** | **String** |  | [required] |
**secret** | **String** |  | [required] |
**rollback_secret_request** | [**RollbackSecretRequest**](RollbackSecretRequest.md) |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

[**std::collections::HashMap<String, serde_json::Value>**](serde_json::Value.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## set_secret_rotation_policy

> models::SecretRotationPolicy set_secret_rotation_policy(organization, project, environment, secret, set_secret_rotation_policy_request, x_csrf_token)
Set secret rotation policy

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |
**environment** | **String** |  | [required] |
**secret** | **String** |  | [required] |
**set_secret_rotation_policy_request** | [**SetSecretRotationPolicyRequest**](SetSecretRotationPolicyRequest.md) |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

[**models::SecretRotationPolicy**](SecretRotationPolicy.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## update_secret

> std::collections::HashMap<String, serde_json::Value> update_secret(organization, project, environment, secret, create_secret_request, x_csrf_token)
Update secret

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |
**environment** | **String** |  | [required] |
**secret** | **String** |  | [required] |
**create_secret_request** | [**CreateSecretRequest**](CreateSecretRequest.md) |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

[**std::collections::HashMap<String, serde_json::Value>**](serde_json::Value.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

