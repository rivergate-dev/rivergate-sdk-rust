# \OrganizationsApi

All URIs are relative to *https://localhost:8080*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_organization**](OrganizationsApi.md#create_organization) | **POST** /api/v1/organizations | Create organization
[**get_organization**](OrganizationsApi.md#get_organization) | **GET** /api/v1/organizations/{organization} | Get organization
[**get_organization_key_rotation**](OrganizationsApi.md#get_organization_key_rotation) | **GET** /api/v1/organizations/{organization}/key-rotations/{job} | Read organization-key rotation status
[**grant_member**](OrganizationsApi.md#grant_member) | **POST** /api/v1/organizations/{organization}/members | Grant member
[**grant_policy_binding**](OrganizationsApi.md#grant_policy_binding) | **POST** /api/v1/organizations/{organization}/policies | Grant policy binding
[**list_members**](OrganizationsApi.md#list_members) | **GET** /api/v1/organizations/{organization}/members | List members
[**list_organization_audit_events**](OrganizationsApi.md#list_organization_audit_events) | **GET** /api/v1/organizations/{organization}/audit | List security audit events for an organization
[**list_organization_key_metadata**](OrganizationsApi.md#list_organization_key_metadata) | **GET** /api/v1/organizations/{organization}/keys | List non-secret key metadata for an organization
[**list_organizations**](OrganizationsApi.md#list_organizations) | **GET** /api/v1/organizations | List organizations
[**list_policy_bindings**](OrganizationsApi.md#list_policy_bindings) | **GET** /api/v1/organizations/{organization}/policies | List policy bindings
[**revoke_member**](OrganizationsApi.md#revoke_member) | **DELETE** /api/v1/organizations/{organization}/members/{principal} | Revoke member
[**revoke_policy_binding**](OrganizationsApi.md#revoke_policy_binding) | **DELETE** /api/v1/organizations/{organization}/policies/{binding} | Revoke policy binding
[**start_organization_key_rotation**](OrganizationsApi.md#start_organization_key_rotation) | **POST** /api/v1/organizations/{organization}/key-rotations | Start or resume organization KEK rewrapping
[**update_organization**](OrganizationsApi.md#update_organization) | **PUT** /api/v1/organizations/{organization} | Update organization



## create_organization

> std::collections::HashMap<String, serde_json::Value> create_organization(create_organization_request, x_csrf_token)
Create organization

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_organization_request** | [**CreateOrganizationRequest**](CreateOrganizationRequest.md) |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

[**std::collections::HashMap<String, serde_json::Value>**](serde_json::Value.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_organization

> std::collections::HashMap<String, serde_json::Value> get_organization(organization)
Get organization

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |

### Return type

[**std::collections::HashMap<String, serde_json::Value>**](serde_json::Value.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_organization_key_rotation

> models::HierarchyRotationJob get_organization_key_rotation(organization, job)
Read organization-key rotation status

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**job** | **String** |  | [required] |

### Return type

[**models::HierarchyRotationJob**](HierarchyRotationJob.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## grant_member

> grant_member(organization, grant_member_request, x_csrf_token)
Grant member

The machine role is membership-only and grants no actions. Machine identities must use this role and receive separate narrow scoped policies. Human identities cannot use the machine role.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**grant_member_request** | [**GrantMemberRequest**](GrantMemberRequest.md) |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

 (empty response body)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## grant_policy_binding

> std::collections::HashMap<String, serde_json::Value> grant_policy_binding(organization, grant_policy_binding_request, x_csrf_token)
Grant policy binding

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**grant_policy_binding_request** | [**GrantPolicyBindingRequest**](GrantPolicyBindingRequest.md) |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

[**std::collections::HashMap<String, serde_json::Value>**](serde_json::Value.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_members

> models::InlineObject list_members(organization)
List members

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


## list_organization_audit_events

> models::ListOrganizationAuditEvents200Response list_organization_audit_events(organization, before, limit)
List security audit events for an organization

Requires organization audit-read permission. Each successful read is itself recorded in the system audit chain. No secret values are included.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**before** | Option<**i32**> | Return events with a lower sequence number than this cursor. |  |
**limit** | Option<**i32**> |  |  |[default to 50]

### Return type

[**models::ListOrganizationAuditEvents200Response**](listOrganizationAuditEvents_200_response.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_organization_key_metadata

> models::ListOrganizationKeyMetadata200Response list_organization_key_metadata(organization)
List non-secret key metadata for an organization

Requires organization key-management permission. Wrapped key bytes and plaintext key material are never returned.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |

### Return type

[**models::ListOrganizationKeyMetadata200Response**](listOrganizationKeyMetadata_200_response.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_organizations

> models::InlineObject list_organizations()
List organizations

### Parameters

This endpoint does not need any parameter.

### Return type

[**models::InlineObject**](inline_object.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_policy_bindings

> models::InlineObject list_policy_bindings(organization, scope_type, scope_id)
List policy bindings

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**scope_type** | Option<**String**> |  |  |
**scope_id** | Option<**String**> |  |  |

### Return type

[**models::InlineObject**](inline_object.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## revoke_member

> revoke_member(organization, principal, x_csrf_token)
Revoke member

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**principal** | **String** |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

 (empty response body)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## revoke_policy_binding

> revoke_policy_binding(organization, binding, x_csrf_token)
Revoke policy binding

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**binding** | **String** |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

 (empty response body)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## start_organization_key_rotation

> models::HierarchyRotationJob start_organization_key_rotation(organization, x_csrf_token)
Start or resume organization KEK rewrapping

Requires organization key-management permission. Activates a new organization KEK and asynchronously rewraps retained project keys and provider configuration keys. Secret ciphertext and plaintext are unchanged; previous KEKs remain retained.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

[**models::HierarchyRotationJob**](HierarchyRotationJob.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## update_organization

> std::collections::HashMap<String, serde_json::Value> update_organization(organization, update_organization_request, x_csrf_token)
Update organization

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**update_organization_request** | [**UpdateOrganizationRequest**](UpdateOrganizationRequest.md) |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

[**std::collections::HashMap<String, serde_json::Value>**](serde_json::Value.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

