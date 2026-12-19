# \FirstTimeSetupApi

All URIs are relative to *https://localhost:8080*

Method | HTTP request | Description
------------- | ------------- | -------------
[**activate_installation**](FirstTimeSetupApi.md#activate_installation) | **POST** /api/v1/setup/complete | Confirm reviewed setup and activate Rivergate
[**configure_initial_access_policy**](FirstTimeSetupApi.md#configure_initial_access_policy) | **POST** /api/v1/setup/access-policy | Configure account creation policy and enabled login methods
[**create_initial_organization**](FirstTimeSetupApi.md#create_initial_organization) | **POST** /api/v1/setup/organization | Create the initial organization and owner binding
[**create_initial_super_administrator**](FirstTimeSetupApi.md#create_initial_super_administrator) | **POST** /api/v1/setup/admin | Create the initial instance-level Super Admin
[**create_installation_setup_session**](FirstTimeSetupApi.md#create_installation_setup_session) | **POST** /api/v1/setup/session | Claim the single expiring setup owner session
[**get_initial_setup_review**](FirstTimeSetupApi.md#get_initial_setup_review) | **GET** /api/v1/setup/review | Read a sanitized review of setup settings
[**get_installation_setup_status**](FirstTimeSetupApi.md#get_installation_setup_status) | **GET** /api/v1/setup/status | Read public installation and onboarding state



## activate_installation

> activate_installation(activate_installation_request, x_csrf_token)
Confirm reviewed setup and activate Rivergate

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**activate_installation_request** | [**ActivateInstallationRequest**](ActivateInstallationRequest.md) |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

 (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## configure_initial_access_policy

> configure_initial_access_policy(configure_initial_access_policy_request, x_csrf_token)
Configure account creation policy and enabled login methods

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**configure_initial_access_policy_request** | [**ConfigureInitialAccessPolicyRequest**](ConfigureInitialAccessPolicyRequest.md) |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

 (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## create_initial_organization

> create_initial_organization(create_initial_organization_request, x_csrf_token)
Create the initial organization and owner binding

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_initial_organization_request** | [**CreateInitialOrganizationRequest**](CreateInitialOrganizationRequest.md) |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

 (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## create_initial_super_administrator

> create_initial_super_administrator(create_initial_super_administrator_request, x_csrf_token)
Create the initial instance-level Super Admin

Requires the active setup cookie, CSRF verifier, an incomplete installation, and a server-side sequential state transition. Password hashes use Argon2id and are never returned.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_initial_super_administrator_request** | [**CreateInitialSuperAdministratorRequest**](CreateInitialSuperAdministratorRequest.md) |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

 (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## create_installation_setup_session

> create_installation_setup_session()
Claim the single expiring setup owner session

Available only before activation. Sets an installation-scoped HttpOnly setup cookie and a separate CSRF verifier cookie.

### Parameters

This endpoint does not need any parameter.

### Return type

 (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_initial_setup_review

> get_initial_setup_review()
Read a sanitized review of setup settings

Requires the active setup session. Passwords, OAuth credentials, and key material are never included.

### Parameters

This endpoint does not need any parameter.

### Return type

 (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_installation_setup_status

> get_installation_setup_status()
Read public installation and onboarding state

Returns only sanitized lifecycle flags. PostgreSQL is authoritative; no setup credentials or provider secrets are returned.

### Parameters

This endpoint does not need any parameter.

### Return type

 (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

