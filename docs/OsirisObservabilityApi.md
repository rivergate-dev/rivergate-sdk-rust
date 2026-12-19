# \OsirisObservabilityApi

All URIs are relative to *https://localhost:8080*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_organization_osiris_overview**](OsirisObservabilityApi.md#get_organization_osiris_overview) | **GET** /api/v1/organizations/{organization}/osiris/overview | Read organization-scoped ANUBIS, HORUS and API telemetry



## get_organization_osiris_overview

> models::OrganizationOsirisOverview get_organization_osiris_overview(organization)
Read organization-scoped ANUBIS, HORUS and API telemetry

Requires the observability.read organization action. The server authorizes the principal against the organization before querying tenant-filtered history. Secret values, actor IDs, resource IDs and credentials are never returned.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |

### Return type

[**models::OrganizationOsirisOverview**](OrganizationOSIRISOverview.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

