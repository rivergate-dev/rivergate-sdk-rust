# \PlatformRecoveryApi

All URIs are relative to *https://localhost:8080*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_platform_backup**](PlatformRecoveryApi.md#create_platform_backup) | **POST** /api/v1/system/recovery/backups | Queue an encrypted PostgreSQL and configuration backup
[**get_platform_recovery_status**](PlatformRecoveryApi.md#get_platform_recovery_status) | **GET** /api/v1/system/recovery/ | Read encrypted platform backup and recovery status
[**list_platform_backups**](PlatformRecoveryApi.md#list_platform_backups) | **GET** /api/v1/system/recovery/backups | List encrypted recovery points
[**list_platform_recovery_jobs**](PlatformRecoveryApi.md#list_platform_recovery_jobs) | **GET** /api/v1/system/recovery/jobs | List backup, verification and restore-test jobs
[**run_platform_restore_exercise**](PlatformRecoveryApi.md#run_platform_restore_exercise) | **POST** /api/v1/system/recovery/backups/{backup}/restore-tests | Restore into the configured empty isolated recovery database and verify it
[**verify_platform_backup**](PlatformRecoveryApi.md#verify_platform_backup) | **POST** /api/v1/system/recovery/backups/{backup}/verify | Queue manifest, encryption and PostgreSQL archive verification



## create_platform_backup

> std::collections::HashMap<String, serde_json::Value> create_platform_backup(x_csrf_token)
Queue an encrypted PostgreSQL and configuration backup

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

[**std::collections::HashMap<String, serde_json::Value>**](serde_json::Value.md)

### Authorization

[BrowserSession](../README.md#BrowserSession)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_platform_recovery_status

> models::PlatformRecoveryStatus get_platform_recovery_status()
Read encrypted platform backup and recovery status

System-admin only. Reports key references and fingerprints, never key bytes.

### Parameters

This endpoint does not need any parameter.

### Return type

[**models::PlatformRecoveryStatus**](PlatformRecoveryStatus.md)

### Authorization

[BrowserSession](../README.md#BrowserSession)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_platform_backups

> models::ListPlatformBackups200Response list_platform_backups()
List encrypted recovery points

### Parameters

This endpoint does not need any parameter.

### Return type

[**models::ListPlatformBackups200Response**](listPlatformBackups_200_response.md)

### Authorization

[BrowserSession](../README.md#BrowserSession)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_platform_recovery_jobs

> list_platform_recovery_jobs()
List backup, verification and restore-test jobs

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


## run_platform_restore_exercise

> std::collections::HashMap<String, serde_json::Value> run_platform_restore_exercise(backup, x_csrf_token)
Restore into the configured empty isolated recovery database and verify it

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**backup** | **String** |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

[**std::collections::HashMap<String, serde_json::Value>**](serde_json::Value.md)

### Authorization

[BrowserSession](../README.md#BrowserSession)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## verify_platform_backup

> std::collections::HashMap<String, serde_json::Value> verify_platform_backup(backup, x_csrf_token)
Queue manifest, encryption and PostgreSQL archive verification

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**backup** | **String** |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

[**std::collections::HashMap<String, serde_json::Value>**](serde_json::Value.md)

### Authorization

[BrowserSession](../README.md#BrowserSession)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

