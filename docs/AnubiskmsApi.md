# \AnubiskmsApi

All URIs are relative to *https://localhost:8080*

Method | HTTP request | Description
------------- | ------------- | -------------
[**confirm_kms_key_destruction**](AnubiskmsApi.md#confirm_kms_key_destruction) | **POST** /api/v1/organizations/{organization}/projects/{project}/kms/keys/{key}/destroy | Confirm delayed key destruction
[**create_kms_key**](AnubiskmsApi.md#create_kms_key) | **POST** /api/v1/organizations/{organization}/projects/{project}/kms/keys | Create a customer managed AES-256-GCM key
[**decrypt_with_kms_key**](AnubiskmsApi.md#decrypt_with_kms_key) | **POST** /api/v1/organizations/{organization}/projects/{project}/kms/keys/{key}/decrypt | Decrypt data using a retained or active key version
[**destroy_kms_key**](AnubiskmsApi.md#destroy_kms_key) | **DELETE** /api/v1/organizations/{organization}/projects/{project}/kms/keys/{key} | Request delayed destruction of a disabled KMS key
[**encrypt_with_kms_key**](AnubiskmsApi.md#encrypt_with_kms_key) | **POST** /api/v1/organizations/{organization}/projects/{project}/kms/keys/{key}/encrypt | Encrypt data using the active KMS key version
[**generate_kms_data_key**](AnubiskmsApi.md#generate_kms_data_key) | **POST** /api/v1/organizations/{organization}/projects/{project}/kms/keys/{key}/data-keys | Generate a DEK and return plaintext and wrapped copies
[**list_kms_keys**](AnubiskmsApi.md#list_kms_keys) | **GET** /api/v1/organizations/{organization}/projects/{project}/kms/keys | List project KMS key metadata
[**rotate_kms_key**](AnubiskmsApi.md#rotate_kms_key) | **POST** /api/v1/organizations/{organization}/projects/{project}/kms/keys/{key}/rotate | Create and activate a new key version
[**set_kms_key_status**](AnubiskmsApi.md#set_kms_key_status) | **PUT** /api/v1/organizations/{organization}/projects/{project}/kms/keys/{key} | Enable or disable a KMS key
[**unwrap_kms_data_key**](AnubiskmsApi.md#unwrap_kms_data_key) | **POST** /api/v1/organizations/{organization}/projects/{project}/kms/keys/{key}/data-keys/decrypt | Unwrap a previously generated DEK



## confirm_kms_key_destruction

> models::KmsKey confirm_kms_key_destruction(organization, project, key, x_csrf_token)
Confirm delayed key destruction

Requires a different key manager from the requester and a completed 24-hour delay. Wrapped key material is then irreversibly cleared.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |
**key** | **String** |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

[**models::KmsKey**](KMSKey.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## create_kms_key

> models::KmsKey create_kms_key(organization, project, create_kms_key_request, x_csrf_token)
Create a customer managed AES-256-GCM key

Requires project key-management permission. The generated key is wrapped by the project's active key before PostgreSQL storage.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |
**create_kms_key_request** | [**CreateKmsKeyRequest**](CreateKmsKeyRequest.md) |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

[**models::KmsKey**](KMSKey.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## decrypt_with_kms_key

> models::DecryptWithKmsKey200Response decrypt_with_kms_key(organization, project, key, decrypt_with_kms_key_request, x_csrf_token)
Decrypt data using a retained or active key version

Requires project key-use permission. Plaintext is returned only after the durable audit event commits.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |
**key** | **String** |  | [required] |
**decrypt_with_kms_key_request** | [**DecryptWithKmsKeyRequest**](DecryptWithKmsKeyRequest.md) |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

[**models::DecryptWithKmsKey200Response**](decryptWithKMSKey_200_response.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## destroy_kms_key

> models::KmsDestructionRequest destroy_kms_key(organization, project, key, x_csrf_token)
Request delayed destruction of a disabled KMS key

Starts a 24-hour destruction delay. A different project key manager must confirm after the delay. Re-enabling the key cancels the request. Requires project key-management permission.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |
**key** | **String** |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

[**models::KmsDestructionRequest**](KMSDestructionRequest.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## encrypt_with_kms_key

> models::KmsEnvelope encrypt_with_kms_key(organization, project, key, kms_encrypt_request, x_csrf_token)
Encrypt data using the active KMS key version

Requires project key-use permission. Plaintext is accepted only in the request body; returned envelope includes the authenticated encryption context.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |
**key** | **String** |  | [required] |
**kms_encrypt_request** | [**KmsEncryptRequest**](KmsEncryptRequest.md) |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

[**models::KmsEnvelope**](KMSEnvelope.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## generate_kms_data_key

> models::KmsDataKey generate_kms_data_key(organization, project, key, x_csrf_token)
Generate a DEK and return plaintext and wrapped copies

Requires project key-use permission. The plaintext key is returned once; Rivergate does not persist it.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |
**key** | **String** |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

[**models::KmsDataKey**](KMSDataKey.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_kms_keys

> models::InlineObject list_kms_keys(organization, project)
List project KMS key metadata

Requires project metadata access. Key material and wrapped key bytes are never returned.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |

### Return type

[**models::InlineObject**](inline_object.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## rotate_kms_key

> models::KmsKey rotate_kms_key(organization, project, key, x_csrf_token)
Create and activate a new key version

The previous version remains available for decrypting existing ciphertext. Requires project key-management permission.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |
**key** | **String** |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

[**models::KmsKey**](KMSKey.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## set_kms_key_status

> models::KmsKey set_kms_key_status(organization, project, key, kms_key_status_request, x_csrf_token)
Enable or disable a KMS key

Disabling prevents new encryption and decryption operations. Requires project key-management permission.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |
**key** | **String** |  | [required] |
**kms_key_status_request** | [**KmsKeyStatusRequest**](KmsKeyStatusRequest.md) |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

[**models::KmsKey**](KMSKey.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## unwrap_kms_data_key

> models::UnwrapKmsDataKey200Response unwrap_kms_data_key(organization, project, key, unwrap_kms_data_key_request, x_csrf_token)
Unwrap a previously generated DEK

Requires project key-use permission and returns plaintext only after the durable audit event commits.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |
**key** | **String** |  | [required] |
**unwrap_kms_data_key_request** | [**UnwrapKmsDataKeyRequest**](UnwrapKmsDataKeyRequest.md) |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

[**models::UnwrapKmsDataKey200Response**](unwrapKMSDataKey_200_response.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

