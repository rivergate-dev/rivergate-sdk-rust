# \PlatformOperationsApi

All URIs are relative to *https://localhost:8080*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_instance_access_policy**](PlatformOperationsApi.md#get_instance_access_policy) | **GET** /api/v1/system/access-policy | Read instance-wide account creation policy
[**get_system_observability_overview**](PlatformOperationsApi.md#get_system_observability_overview) | **GET** /api/v1/system/observability | Read deployment-wide Rivergate service health
[**update_instance_access_policy**](PlatformOperationsApi.md#update_instance_access_policy) | **PUT** /api/v1/system/access-policy | Update instance-wide account creation policy



## get_instance_access_policy

> get_instance_access_policy()
Read instance-wide account creation policy

Restricted to human system administrators. Reports provider availability but no credentials.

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


## get_system_observability_overview

> models::ObservabilityOverview get_system_observability_overview()
Read deployment-wide Rivergate service health

Restricted to Rivergate system administrators. This deployment-level view is separate from organization-scoped OSIRIS dashboards.

### Parameters

This endpoint does not need any parameter.

### Return type

[**models::ObservabilityOverview**](ObservabilityOverview.md)

### Authorization

[BrowserSession](../README.md#BrowserSession)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## update_instance_access_policy

> update_instance_access_policy(update_instance_access_policy_request, x_csrf_token)
Update instance-wide account creation policy

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**update_instance_access_policy_request** | [**UpdateInstanceAccessPolicyRequest**](UpdateInstanceAccessPolicyRequest.md) |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

 (empty response body)

### Authorization

[BrowserSession](../README.md#BrowserSession)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

