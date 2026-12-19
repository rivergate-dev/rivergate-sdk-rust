# \ProjectsApi

All URIs are relative to *https://localhost:8080*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_project**](ProjectsApi.md#create_project) | **POST** /api/v1/organizations/{organization}/projects | Create project
[**delete_project**](ProjectsApi.md#delete_project) | **DELETE** /api/v1/organizations/{organization}/projects/{project} | Delete project
[**get_dek_reencryption**](ProjectsApi.md#get_dek_reencryption) | **GET** /api/v1/organizations/{organization}/projects/{project}/dek-reencryptions/{job} | Read DEK re-encryption progress
[**get_project**](ProjectsApi.md#get_project) | **GET** /api/v1/organizations/{organization}/projects/{project} | Get project
[**get_project_key_rotation**](ProjectsApi.md#get_project_key_rotation) | **GET** /api/v1/organizations/{organization}/projects/{project}/key-rotations/{job} | Read project-key rotation status
[**list_dek_reencryption_items**](ProjectsApi.md#list_dek_reencryption_items) | **GET** /api/v1/organizations/{organization}/projects/{project}/dek-reencryptions/{job}/items | List secret versions selected for re-encryption
[**list_projects**](ProjectsApi.md#list_projects) | **GET** /api/v1/organizations/{organization}/projects | List projects
[**start_dek_reencryption**](ProjectsApi.md#start_dek_reencryption) | **POST** /api/v1/organizations/{organization}/projects/{project}/dek-reencryptions | Start fresh-DEK re-encryption for a project
[**start_project_key_rotation**](ProjectsApi.md#start_project_key_rotation) | **POST** /api/v1/organizations/{organization}/projects/{project}/key-rotations | Start or resume the current project-key rewrap job
[**update_project**](ProjectsApi.md#update_project) | **PUT** /api/v1/organizations/{organization}/projects/{project} | Update project



## create_project

> std::collections::HashMap<String, serde_json::Value> create_project(organization, request_body, x_csrf_token)
Create project

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**request_body** | [**std::collections::HashMap<String, serde_json::Value>**](SerdeJson__Value.md) |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

[**std::collections::HashMap<String, serde_json::Value>**](serde_json::Value.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## delete_project

> delete_project(organization, project, x_csrf_token)
Delete project

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

 (empty response body)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_dek_reencryption

> models::DekReencryptionJob get_dek_reencryption(organization, project, job)
Read DEK re-encryption progress

Requires project key-management permission. Returns job identifiers and progress counts only.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |
**job** | **String** |  | [required] |

### Return type

[**models::DekReencryptionJob**](DEKReencryptionJob.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_project

> std::collections::HashMap<String, serde_json::Value> get_project(organization, project)
Get project

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |

### Return type

[**std::collections::HashMap<String, serde_json::Value>**](serde_json::Value.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_project_key_rotation

> models::ProjectKeyRotationJob get_project_key_rotation(organization, project, job)
Read project-key rotation status

Requires project key-management permission. Job state contains key references and progress counts only.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |
**job** | **String** |  | [required] |

### Return type

[**models::ProjectKeyRotationJob**](ProjectKeyRotationJob.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_dek_reencryption_items

> models::DekReencryptionItems list_dek_reencryption_items(organization, project, job, limit, offset)
List secret versions selected for re-encryption

Requires project key-management permission. Returns secret and version identifiers with per-item progress only.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |
**job** | **String** |  | [required] |
**limit** | Option<**i32**> |  |  |[default to 100]
**offset** | Option<**i32**> |  |  |[default to 0]

### Return type

[**models::DekReencryptionItems**](DEKReencryptionItems.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_projects

> models::InlineObject list_projects(organization)
List projects

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |

### Return type

[**models::InlineObject**](inline_object.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## start_dek_reencryption

> models::DekReencryptionJob start_dek_reencryption(organization, project, x_csrf_token, start_dek_reencryption_request)
Start fresh-DEK re-encryption for a project

Requires project key-management permission. With neither version_ids nor dek_ids, snapshots all stored project versions. Supply version_ids to select logical versions directly, or dek_ids to identify every stored version using a compromised DEK; the two selectors cannot be combined. The job items identify affected secrets and versions. Each envelope is replaced using a fresh DEK and the current crypto mode. Logical version IDs and numbers remain stable; plaintext and key material are never returned.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |
**start_dek_reencryption_request** | Option<[**StartDekReencryptionRequest**](StartDekReencryptionRequest.md)> |  |  |

### Return type

[**models::DekReencryptionJob**](DEKReencryptionJob.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## start_project_key_rotation

> models::ProjectKeyRotationJob start_project_key_rotation(organization, project, x_csrf_token)
Start or resume the current project-key rewrap job

Requires project key-management permission. Activates a new project key and asynchronously rewraps historical secret DEKs and customer-managed KMS key versions in durable PostgreSQL batches. Data ciphertext and plaintext are not changed or returned; previous keys are retained.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

[**models::ProjectKeyRotationJob**](ProjectKeyRotationJob.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## update_project

> std::collections::HashMap<String, serde_json::Value> update_project(organization, project, request_body, x_csrf_token)
Update project

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |
**request_body** | [**std::collections::HashMap<String, serde_json::Value>**](SerdeJson__Value.md) |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

[**std::collections::HashMap<String, serde_json::Value>**](serde_json::Value.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

