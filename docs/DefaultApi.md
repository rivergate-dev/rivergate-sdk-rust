# \DefaultApi

All URIs are relative to *https://localhost:8080*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_open_api_specification**](DefaultApi.md#get_open_api_specification) | **GET** /openapi.yaml | Download this OpenAPI document
[**health_liveness**](DefaultApi.md#health_liveness) | **GET** /health/live | Check whether the API process is alive
[**health_readiness**](DefaultApi.md#health_readiness) | **GET** /health/ready | Check whether PostgreSQL and Redis are ready



## get_open_api_specification

> get_open_api_specification()
Download this OpenAPI document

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


## health_liveness

> health_liveness()
Check whether the API process is alive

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


## health_readiness

> health_readiness()
Check whether PostgreSQL and Redis are ready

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

