# \SecretsApi

All URIs are relative to *https://localhost:8080*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_secret_retention_policy**](SecretsApi.md#get_secret_retention_policy) | **GET** /api/v1/organizations/{organization}/projects/{project}/secret-retention | Read project secret retention policy
[**set_secret_retention_policy**](SecretsApi.md#set_secret_retention_policy) | **PUT** /api/v1/organizations/{organization}/projects/{project}/secret-retention | Configure project secret retention



## get_secret_retention_policy

> models::SecretRetentionPolicy get_secret_retention_policy(organization, project)
Read project secret retention policy

Requires project key-management permission. The default retention is 90 days when no project override is configured.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |

### Return type

[**models::SecretRetentionPolicy**](SecretRetentionPolicy.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## set_secret_retention_policy

> models::SecretRetentionPolicy set_secret_retention_policy(organization, project, set_secret_retention_policy_request, x_csrf_token)
Configure project secret retention

Requires project key-management permission. Soft-deleted secret metadata and ciphertext become eligible for live-database purge after this many days. Purged data may still exist in database backups until their retention period expires.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |
**set_secret_retention_policy_request** | [**SetSecretRetentionPolicyRequest**](SetSecretRetentionPolicyRequest.md) |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

[**models::SecretRetentionPolicy**](SecretRetentionPolicy.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

