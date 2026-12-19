# \AuthenticationApi

All URIs are relative to *https://localhost:8080*

Method | HTTP request | Description
------------- | ------------- | -------------
[**change_local_administrator_password**](AuthenticationApi.md#change_local_administrator_password) | **POST** /auth/local/password | Change local administrator password
[**complete_oidc_login**](AuthenticationApi.md#complete_oidc_login) | **GET** /auth/oidc/callback | OIDC provider callback
[**configure_oidc_provider**](AuthenticationApi.md#configure_oidc_provider) | **PUT** /auth/oidc/provider | Configure OIDC provider
[**configure_workload_trust**](AuthenticationApi.md#configure_workload_trust) | **PUT** /auth/workload/clusters/{cluster} | Configure explicit issuer and JWKS trust for a workload trust ID
[**create_api_token**](AuthenticationApi.md#create_api_token) | **POST** /auth/tokens | Create a personal API token; its value is returned once
[**disable_workload_identity_mapping**](AuthenticationApi.md#disable_workload_identity_mapping) | **DELETE** /auth/workload/clusters/{cluster}/mappings/{mapping} | Disable a workload mapping and revoke its active Rivergate tokens
[**disable_workload_trust**](AuthenticationApi.md#disable_workload_trust) | **DELETE** /auth/workload/clusters/{cluster} | Disable a workload trust ID and reject its token exchanges
[**exchange_workload_token**](AuthenticationApi.md#exchange_workload_token) | **POST** /auth/workload/token-exchange | Exchange a trusted workload OIDC JWT for a five-minute Rivergate token
[**get_browser_session**](AuthenticationApi.md#get_browser_session) | **GET** /auth/session | Get the current browser identity
[**get_oidc_provider_configuration**](AuthenticationApi.md#get_oidc_provider_configuration) | **GET** /auth/oidc/provider | Get OIDC provider configuration
[**get_oidc_sign_in_status**](AuthenticationApi.md#get_oidc_sign_in_status) | **GET** /auth/oidc/status | Check whether browser OIDC sign-in is configured
[**grant_oidc_system_administrator**](AuthenticationApi.md#grant_oidc_system_administrator) | **POST** /auth/identities/{principal}/system-admin | Grant OIDC system administrator
[**list_api_tokens**](AuthenticationApi.md#list_api_tokens) | **GET** /auth/tokens | List the current user's token metadata
[**list_rivergate_identities**](AuthenticationApi.md#list_rivergate_identities) | **GET** /auth/identities | List rivergate identities
[**list_workload_mappings**](AuthenticationApi.md#list_workload_mappings) | **GET** /auth/workload/clusters/{cluster}/mappings | List exact workload identity mappings
[**list_workload_trust**](AuthenticationApi.md#list_workload_trust) | **GET** /auth/workload/clusters | List configured workload issuer trust
[**login_local_administrator**](AuthenticationApi.md#login_local_administrator) | **POST** /auth/local/login | Sign in with the local bootstrap or explicitly activated recovery account
[**logout_browser_session**](AuthenticationApi.md#logout_browser_session) | **POST** /auth/logout | Logout browser session
[**map_workload_identity**](AuthenticationApi.md#map_workload_identity) | **POST** /auth/workload/clusters/{cluster}/mappings | Map an exact OIDC subject or Kubernetes ServiceAccount UID to a machine principal
[**revoke_api_token**](AuthenticationApi.md#revoke_api_token) | **DELETE** /auth/tokens/{token} | Revoke API token
[**set_oidc_identity_status**](AuthenticationApi.md#set_oidc_identity_status) | **PUT** /auth/identities/{principal}/status | Set OIDC identity status
[**start_oidc_login**](AuthenticationApi.md#start_oidc_login) | **GET** /auth/oidc/login | Start browser OIDC sign-in



## change_local_administrator_password

> change_local_administrator_password(change_local_administrator_password_request, x_csrf_token)
Change local administrator password

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**change_local_administrator_password_request** | [**ChangeLocalAdministratorPasswordRequest**](ChangeLocalAdministratorPasswordRequest.md) |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

 (empty response body)

### Authorization

[BrowserSession](../README.md#BrowserSession)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## complete_oidc_login

> complete_oidc_login()
OIDC provider callback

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


## configure_oidc_provider

> configure_oidc_provider(configure_oidc_provider_request, x_csrf_token)
Configure OIDC provider

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**configure_oidc_provider_request** | [**ConfigureOidcProviderRequest**](ConfigureOidcProviderRequest.md) |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

 (empty response body)

### Authorization

[BrowserSession](../README.md#BrowserSession)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## configure_workload_trust

> configure_workload_trust(cluster, configure_workload_trust_request, x_csrf_token)
Configure explicit issuer and JWKS trust for a workload trust ID

HTTPS issuer and JWKS URLs only. Supports Kubernetes, cloud provider OIDC and other JWT workloads. Updating trust revokes previously issued workload tokens for that ID.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**cluster** | **String** |  | [required] |
**configure_workload_trust_request** | [**ConfigureWorkloadTrustRequest**](ConfigureWorkloadTrustRequest.md) |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

 (empty response body)

### Authorization

[BrowserSession](../README.md#BrowserSession)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## create_api_token

> models::CreateApiToken201Response create_api_token(create_api_token_request, x_csrf_token)
Create a personal API token; its value is returned once

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_api_token_request** | [**CreateApiTokenRequest**](CreateApiTokenRequest.md) |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

[**models::CreateApiToken201Response**](createAPIToken_201_response.md)

### Authorization

[BrowserSession](../README.md#BrowserSession)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## disable_workload_identity_mapping

> disable_workload_identity_mapping(cluster, mapping, x_csrf_token)
Disable a workload mapping and revoke its active Rivergate tokens

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**cluster** | **String** |  | [required] |
**mapping** | **String** |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

 (empty response body)

### Authorization

[BrowserSession](../README.md#BrowserSession)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## disable_workload_trust

> disable_workload_trust(cluster, x_csrf_token)
Disable a workload trust ID and reject its token exchanges

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**cluster** | **String** |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

 (empty response body)

### Authorization

[BrowserSession](../README.md#BrowserSession)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## exchange_workload_token

> models::WorkloadToken exchange_workload_token(exchange_workload_token_request)
Exchange a trusted workload OIDC JWT for a five-minute Rivergate token

Rivergate validates the exact configured issuer, JWKS signature, audience and time bounds. Authorization requires an active exact OIDC subject mapping or a Kubernetes namespace, ServiceAccount name and UID mapping. The exchange is durably audited before the opaque token is returned. TokenReview is not used. The legacy service_account_token field remains supported for Kubernetes clients.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**exchange_workload_token_request** | Option<[**ExchangeWorkloadTokenRequest**](ExchangeWorkloadTokenRequest.md)> |  | [required] |

### Return type

[**models::WorkloadToken**](WorkloadToken.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_browser_session

> models::GetBrowserSession200Response get_browser_session()
Get the current browser identity

### Parameters

This endpoint does not need any parameter.

### Return type

[**models::GetBrowserSession200Response**](getBrowserSession_200_response.md)

### Authorization

[BrowserSession](../README.md#BrowserSession)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_oidc_provider_configuration

> get_oidc_provider_configuration()
Get OIDC provider configuration

### Parameters

This endpoint does not need any parameter.

### Return type

 (empty response body)

### Authorization

[BrowserSession](../README.md#BrowserSession)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_oidc_sign_in_status

> models::GetOidcSignInStatus200Response get_oidc_sign_in_status()
Check whether browser OIDC sign-in is configured

### Parameters

This endpoint does not need any parameter.

### Return type

[**models::GetOidcSignInStatus200Response**](getOIDCSignInStatus_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## grant_oidc_system_administrator

> grant_oidc_system_administrator(principal, x_csrf_token)
Grant OIDC system administrator

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**principal** | **String** |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

 (empty response body)

### Authorization

[BrowserSession](../README.md#BrowserSession)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_api_tokens

> models::ListApiTokens200Response list_api_tokens()
List the current user's token metadata

### Parameters

This endpoint does not need any parameter.

### Return type

[**models::ListApiTokens200Response**](listAPITokens_200_response.md)

### Authorization

[BrowserSession](../README.md#BrowserSession)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_rivergate_identities

> list_rivergate_identities()
List rivergate identities

### Parameters

This endpoint does not need any parameter.

### Return type

 (empty response body)

### Authorization

[BrowserSession](../README.md#BrowserSession)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_workload_mappings

> list_workload_mappings(cluster)
List exact workload identity mappings

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**cluster** | **String** |  | [required] |

### Return type

 (empty response body)

### Authorization

[BrowserSession](../README.md#BrowserSession)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_workload_trust

> list_workload_trust()
List configured workload issuer trust

### Parameters

This endpoint does not need any parameter.

### Return type

 (empty response body)

### Authorization

[BrowserSession](../README.md#BrowserSession)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## login_local_administrator

> login_local_administrator(login_local_administrator_request)
Sign in with the local bootstrap or explicitly activated recovery account

The initial password must be changed before privileged requests. After OIDC administrator handoff, login is available only during an operator activated recovery window.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**login_local_administrator_request** | [**LoginLocalAdministratorRequest**](LoginLocalAdministratorRequest.md) |  | [required] |

### Return type

 (empty response body)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## logout_browser_session

> logout_browser_session(x_csrf_token)
Logout browser session

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

 (empty response body)

### Authorization

[BrowserSession](../README.md#BrowserSession)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## map_workload_identity

> map_workload_identity(cluster, map_workload_identity_request, x_csrf_token)
Map an exact OIDC subject or Kubernetes ServiceAccount UID to a machine principal

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**cluster** | **String** |  | [required] |
**map_workload_identity_request** | Option<[**MapWorkloadIdentityRequest**](MapWorkloadIdentityRequest.md)> |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

 (empty response body)

### Authorization

[BrowserSession](../README.md#BrowserSession)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## revoke_api_token

> revoke_api_token(token, x_csrf_token)
Revoke API token

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**token** | **String** | Token identifier, not the token value | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

 (empty response body)

### Authorization

[BrowserSession](../README.md#BrowserSession)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## set_oidc_identity_status

> set_oidc_identity_status(principal, set_oidc_identity_status_request, x_csrf_token)
Set OIDC identity status

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**principal** | **String** |  | [required] |
**set_oidc_identity_status_request** | [**SetOidcIdentityStatusRequest**](SetOidcIdentityStatusRequest.md) |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

 (empty response body)

### Authorization

[BrowserSession](../README.md#BrowserSession)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## start_oidc_login

> start_oidc_login()
Start browser OIDC sign-in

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

