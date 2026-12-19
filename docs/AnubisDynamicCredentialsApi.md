# \AnubisDynamicCredentialsApi

All URIs are relative to *https://localhost:8080*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_dynamic_credential_lease**](AnubisDynamicCredentialsApi.md#get_dynamic_credential_lease) | **GET** /api/v1/organizations/{organization}/projects/{project}/dynamic-credential-leases/{lease} | Read lease metadata
[**issue_dynamic_credential**](AnubisDynamicCredentialsApi.md#issue_dynamic_credential) | **POST** /api/v1/organizations/{organization}/projects/{project}/dynamic-credential-providers/{provider}/leases | Issue a dynamic credential with a time-limited lease
[**list_dynamic_credential_leases**](AnubisDynamicCredentialsApi.md#list_dynamic_credential_leases) | **GET** /api/v1/organizations/{organization}/projects/{project}/dynamic-credential-leases | List recent project dynamic credential leases
[**list_dynamic_credential_providers**](AnubisDynamicCredentialsApi.md#list_dynamic_credential_providers) | **GET** /api/v1/organizations/{organization}/projects/{project}/dynamic-credential-providers | List dynamic credential providers
[**register_dynamic_credential_provider**](AnubisDynamicCredentialsApi.md#register_dynamic_credential_provider) | **POST** /api/v1/organizations/{organization}/projects/{project}/dynamic-credential-providers | Register a dynamic credential target
[**renew_dynamic_credential**](AnubisDynamicCredentialsApi.md#renew_dynamic_credential) | **POST** /api/v1/organizations/{organization}/projects/{project}/dynamic-credential-leases/{lease}/renew | Rotate the password and extend an active lease
[**revoke_dynamic_credential**](AnubisDynamicCredentialsApi.md#revoke_dynamic_credential) | **DELETE** /api/v1/organizations/{organization}/projects/{project}/dynamic-credential-leases/{lease} | Revoke a lease immediately



## get_dynamic_credential_lease

> models::DynamicCredentialLease get_dynamic_credential_lease(organization, project, lease)
Read lease metadata

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |
**lease** | **String** |  | [required] |

### Return type

[**models::DynamicCredentialLease**](DynamicCredentialLease.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## issue_dynamic_credential

> models::IssuedDynamicCredential issue_dynamic_credential(idempotency_key, organization, project, provider, issue_dynamic_credential_request, x_csrf_token)
Issue a dynamic credential with a time-limited lease

Requires secret-write permission. The generated password is returned once and never stored by Rivergate. Default duration is 3600 seconds and the hard maximum is 86400 seconds. PostgreSQL login expiry is followed by asynchronous role revocation and session termination; Redis ACL users, MongoDB users and MySQL users are asynchronously removed by the worker.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**idempotency_key** | **String** | Caller-generated key for safe operation retries; the same key cannot issue a second credential. | [required] |
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |
**provider** | **String** |  | [required] |
**issue_dynamic_credential_request** | [**IssueDynamicCredentialRequest**](IssueDynamicCredentialRequest.md) |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

[**models::IssuedDynamicCredential**](IssuedDynamicCredential.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_dynamic_credential_leases

> models::DynamicCredentialLeaseItems list_dynamic_credential_leases(organization, project, limit)
List recent project dynamic credential leases

Requires project metadata access. Returns lease lifecycle metadata only; credential passwords are never stored or returned by this operation.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |
**limit** | Option<**i32**> |  |  |[default to 100]

### Return type

[**models::DynamicCredentialLeaseItems**](DynamicCredentialLeaseItems.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_dynamic_credential_providers

> models::DynamicCredentialProviderList list_dynamic_credential_providers(organization, project)
List dynamic credential providers

Requires project metadata access. Provider credentials are never returned.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |

### Return type

[**models::DynamicCredentialProviderList**](DynamicCredentialProviderList.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## register_dynamic_credential_provider

> std::collections::HashMap<String, serde_json::Value> register_dynamic_credential_provider(organization, project, register_dynamic_credential_provider_request, x_csrf_token)
Register a dynamic credential target

Requires project key-management permission. Provider configuration is organization-KEK-wrapped and encrypted at rest. PostgreSQL targets are checked for verified TLS, safe parameter logging, and installed provider functions. Redis targets use ACL users restricted to a key prefix and command allowlist. MongoDB users receive database-scoped read or readWrite roles over verified TLS. MySQL users receive database-scoped SELECT, INSERT, UPDATE and DELETE privileges over verified TLS. Lease expiry and revocation require the Rivergate worker.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |
**register_dynamic_credential_provider_request** | [**RegisterDynamicCredentialProviderRequest**](RegisterDynamicCredentialProviderRequest.md) |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

[**std::collections::HashMap<String, serde_json::Value>**](serde_json::Value.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## renew_dynamic_credential

> models::IssuedDynamicCredential renew_dynamic_credential(idempotency_key, organization, project, lease, issue_dynamic_credential_request, x_csrf_token)
Rotate the password and extend an active lease

Requires secret-write permission from the lease owner. The replacement password is returned once and is never stored by Rivergate.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**idempotency_key** | **String** | Caller-generated key for safe operation retries; the same key cannot issue a second credential. | [required] |
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |
**lease** | **String** |  | [required] |
**issue_dynamic_credential_request** | [**IssueDynamicCredentialRequest**](IssueDynamicCredentialRequest.md) |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

[**models::IssuedDynamicCredential**](IssuedDynamicCredential.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## revoke_dynamic_credential

> models::DynamicCredentialLease revoke_dynamic_credential(idempotency_key, organization, project, lease, x_csrf_token)
Revoke a lease immediately

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**idempotency_key** | **String** | Caller-generated key for safe operation retries; the same key cannot issue a second credential. | [required] |
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |
**lease** | **String** |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

[**models::DynamicCredentialLease**](DynamicCredentialLease.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

