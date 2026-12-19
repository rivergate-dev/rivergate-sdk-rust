# \HoruspkiApi

All URIs are relative to *https://localhost:8080*

Method | HTTP request | Description
------------- | ------------- | -------------
[**bulk_issue_certificates**](HoruspkiApi.md#bulk_issue_certificates) | **POST** /api/v1/organizations/{organization}/projects/{project}/certificate-authorities/{ca}/certificates/bulk | Bulk issue certificates
[**bulk_renew_certificates**](HoruspkiApi.md#bulk_renew_certificates) | **POST** /api/v1/organizations/{organization}/projects/{project}/certificates/bulk-renew | Bulk renew certificates
[**check_certificate_ocsp_status**](HoruspkiApi.md#check_certificate_ocsp_status) | **POST** /api/v1/public/certificate-authorities/{ca}/ocsp | Check certificate OCSP status
[**configure_dns_provider**](HoruspkiApi.md#configure_dns_provider) | **POST** /api/v1/organizations/{organization}/projects/{project}/dns-providers/{providerType} | Configure DNS provider
[**configure_external_caest_enrollment**](HoruspkiApi.md#configure_external_caest_enrollment) | **PUT** /api/v1/organizations/{organization}/projects/{project}/certificate-authorities/{ca}/est | Configure external caest enrollment
[**create_acme_account**](HoruspkiApi.md#create_acme_account) | **POST** /api/v1/organizations/{organization}/projects/{project}/acme/accounts | Create ACME account
[**create_certificate_discovery_target**](HoruspkiApi.md#create_certificate_discovery_target) | **POST** /api/v1/organizations/{organization}/projects/{project}/certificate-discovery/targets | Create certificate discovery target
[**create_intermediate_certificate_authority**](HoruspkiApi.md#create_intermediate_certificate_authority) | **POST** /api/v1/organizations/{organization}/projects/{project}/certificate-authorities/{ca}/intermediates | Create intermediate certificate authority
[**create_offline_intermediate_request**](HoruspkiApi.md#create_offline_intermediate_request) | **POST** /api/v1/organizations/{organization}/projects/{project}/certificate-authorities/{ca}/intermediate-requests | Create offline intermediate request
[**create_root_certificate_authority**](HoruspkiApi.md#create_root_certificate_authority) | **POST** /api/v1/organizations/{organization}/projects/{project}/certificate-authorities | Create root certificate authority
[**delete_certificate_discovery_target**](HoruspkiApi.md#delete_certificate_discovery_target) | **DELETE** /api/v1/organizations/{organization}/projects/{project}/certificate-discovery/targets/{target} | Delete certificate discovery target
[**destroy_certificate_authority_key**](HoruspkiApi.md#destroy_certificate_authority_key) | **POST** /api/v1/organizations/{organization}/projects/{project}/certificate-authorities/{ca}/destroy | Destroy certificate authority key
[**get_acmehttp01_challenge**](HoruspkiApi.md#get_acmehttp01_challenge) | **GET** /.well-known/acme-challenge/{token} | Get acmehttp 01 challenge
[**get_certificate**](HoruspkiApi.md#get_certificate) | **GET** /api/v1/organizations/{organization}/projects/{project}/certificates/{certificate} | Get certificate
[**get_certificate_revocation_list**](HoruspkiApi.md#get_certificate_revocation_list) | **GET** /api/v1/public/certificate-authorities/{ca}/crl | Get certificate revocation list
[**get_public_ca_certificate**](HoruspkiApi.md#get_public_ca_certificate) | **GET** /api/v1/public/certificate-authorities/{ca}/certificate | Get public CA certificate
[**import_external_certificate_authority**](HoruspkiApi.md#import_external_certificate_authority) | **POST** /api/v1/organizations/{organization}/projects/{project}/certificate-authorities/external | Import external certificate authority
[**import_offline_intermediate_certificate**](HoruspkiApi.md#import_offline_intermediate_certificate) | **POST** /api/v1/organizations/{organization}/projects/{project}/ca-signing-requests/{request}/import | Import offline intermediate certificate
[**issue_acme_certificate**](HoruspkiApi.md#issue_acme_certificate) | **POST** /api/v1/organizations/{organization}/projects/{project}/acme/accounts/{account}/dns-providers/{provider}/certificates | Issue ACME certificate
[**issue_acme_certificate_http01_or_tlsalpn01**](HoruspkiApi.md#issue_acme_certificate_http01_or_tlsalpn01) | **POST** /api/v1/organizations/{organization}/projects/{project}/acme/accounts/{account}/certificates | Issue ACME certificate HTTP 01 or tlsalpn 01
[**issue_certificate**](HoruspkiApi.md#issue_certificate) | **POST** /api/v1/organizations/{organization}/projects/{project}/certificate-authorities/{ca}/certificates | Issue certificate
[**list_acme_accounts**](HoruspkiApi.md#list_acme_accounts) | **GET** /api/v1/organizations/{organization}/projects/{project}/acme/accounts | List ACME accounts
[**list_certificate_authorities**](HoruspkiApi.md#list_certificate_authorities) | **GET** /api/v1/organizations/{organization}/projects/{project}/certificate-authorities | List certificate authorities
[**list_certificate_discovery_targets**](HoruspkiApi.md#list_certificate_discovery_targets) | **GET** /api/v1/organizations/{organization}/projects/{project}/certificate-discovery/targets | List certificate discovery targets
[**list_certificates**](HoruspkiApi.md#list_certificates) | **GET** /api/v1/organizations/{organization}/projects/{project}/certificates | List certificates
[**list_dns_providers**](HoruspkiApi.md#list_dns_providers) | **GET** /api/v1/organizations/{organization}/projects/{project}/dns-providers | List DNS providers
[**list_pending_ca_requests**](HoruspkiApi.md#list_pending_ca_requests) | **GET** /api/v1/organizations/{organization}/projects/{project}/ca-signing-requests | List pending CA requests
[**recover_compromised_ca**](HoruspkiApi.md#recover_compromised_ca) | **POST** /api/v1/organizations/{organization}/projects/{project}/certificate-authorities/{ca}/compromise | Recover compromised CA
[**renew_acme_certificate**](HoruspkiApi.md#renew_acme_certificate) | **POST** /api/v1/organizations/{organization}/projects/{project}/acme/accounts/{account}/dns-providers/{provider}/certificates/{certificate}/renew | Renew ACME certificate
[**renew_acme_certificate_http01_or_tlsalpn01**](HoruspkiApi.md#renew_acme_certificate_http01_or_tlsalpn01) | **POST** /api/v1/organizations/{organization}/projects/{project}/acme/accounts/{account}/certificates/{certificate}/renew | Renew ACME certificate HTTP 01 or tlsalpn 01
[**renew_certificate**](HoruspkiApi.md#renew_certificate) | **POST** /api/v1/organizations/{organization}/projects/{project}/certificates/{certificate}/renew | Renew certificate
[**revoke_certificate**](HoruspkiApi.md#revoke_certificate) | **POST** /api/v1/organizations/{organization}/projects/{project}/certificates/{certificate}/revoke | Revoke certificate
[**rollover_acme_account_key**](HoruspkiApi.md#rollover_acme_account_key) | **POST** /api/v1/organizations/{organization}/projects/{project}/acme/accounts/{account}/key-rollover | Rollover ACME account key
[**rollover_intermediate_ca**](HoruspkiApi.md#rollover_intermediate_ca) | **POST** /api/v1/organizations/{organization}/projects/{project}/certificate-authorities/{ca}/rollover | Rollover intermediate CA
[**rollover_root_ca**](HoruspkiApi.md#rollover_root_ca) | **POST** /api/v1/organizations/{organization}/projects/{project}/certificate-authorities/{ca}/rollover-root | Rollover root CA
[**set_certificate_authority_status**](HoruspkiApi.md#set_certificate_authority_status) | **PUT** /api/v1/organizations/{organization}/projects/{project}/certificate-authorities/{ca}/status | Set certificate authority status



## bulk_issue_certificates

> models::HorusBulkCertificateResultSet bulk_issue_certificates(organization, project, ca, horus_bulk_issue_input, x_csrf_token)
Bulk issue certificates

Issues up to 20 CSRs independently and returns one result for each request. The operation is partially successful when some CSR or policy checks fail.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |
**ca** | **String** |  | [required] |
**horus_bulk_issue_input** | [**HorusBulkIssueInput**](HorusBulkIssueInput.md) |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

[**models::HorusBulkCertificateResultSet**](HORUSBulkCertificateResultSet.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## bulk_renew_certificates

> models::HorusBulkCertificateResultSet bulk_renew_certificates(organization, project, horus_bulk_renew_input, x_csrf_token)
Bulk renew certificates

Renews up to 20 certificates independently using replacement CSRs supplied by their key holders.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |
**horus_bulk_renew_input** | [**HorusBulkRenewInput**](HorusBulkRenewInput.md) |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

[**models::HorusBulkCertificateResultSet**](HORUSBulkCertificateResultSet.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## check_certificate_ocsp_status

> std::path::PathBuf check_certificate_ocsp_status(ca, body)
Check certificate OCSP status

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**ca** | **String** |  | [required] |
**body** | **std::path::PathBuf** |  | [required] |

### Return type

[**std::path::PathBuf**](std::path::PathBuf.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/ocsp-request
- **Accept**: application/ocsp-response, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## configure_dns_provider

> models::HorusdnsProvider configure_dns_provider(provider_type, organization, project, horusdns_provider_input, x_csrf_token)
Configure DNS provider

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**provider_type** | **String** |  | [required] |
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |
**horusdns_provider_input** | [**HorusdnsProviderInput**](HorusdnsProviderInput.md) |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

[**models::HorusdnsProvider**](HORUSDNSProvider.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## configure_external_caest_enrollment

> configure_external_caest_enrollment(organization, project, ca, horusest_enrollment_input, x_csrf_token)
Configure external caest enrollment

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |
**ca** | **String** |  | [required] |
**horusest_enrollment_input** | [**HorusestEnrollmentInput**](HorusestEnrollmentInput.md) |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

 (empty response body)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## create_acme_account

> models::HorusacmeAccount create_acme_account(organization, project, horusacme_account_input, x_csrf_token)
Create ACME account

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |
**horusacme_account_input** | [**HorusacmeAccountInput**](HorusacmeAccountInput.md) |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

[**models::HorusacmeAccount**](HORUSACMEAccount.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## create_certificate_discovery_target

> models::HorusCertificateDiscoveryTarget create_certificate_discovery_target(organization, project, create_certificate_discovery_target_request, x_csrf_token)
Create certificate discovery target

Registers an exact host and port for scheduled TLS certificate inspection. The scanner performs a TLS handshake only and sends no application data.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |
**create_certificate_discovery_target_request** | [**CreateCertificateDiscoveryTargetRequest**](CreateCertificateDiscoveryTargetRequest.md) |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

[**models::HorusCertificateDiscoveryTarget**](HORUSCertificateDiscoveryTarget.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## create_intermediate_certificate_authority

> models::HorusCertificateAuthority create_intermediate_certificate_authority(organization, project, ca, horusca_input, x_csrf_token)
Create intermediate certificate authority

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |
**ca** | **String** |  | [required] |
**horusca_input** | [**HoruscaInput**](HoruscaInput.md) |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

[**models::HorusCertificateAuthority**](HORUSCertificateAuthority.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## create_offline_intermediate_request

> models::HoruscaSigningRequest create_offline_intermediate_request(organization, project, ca, horusca_input, x_csrf_token)
Create offline intermediate request

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |
**ca** | **String** |  | [required] |
**horusca_input** | [**HoruscaInput**](HoruscaInput.md) |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

[**models::HoruscaSigningRequest**](HORUSCASigningRequest.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## create_root_certificate_authority

> models::HorusCertificateAuthority create_root_certificate_authority(organization, project, horusca_input, x_csrf_token)
Create root certificate authority

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |
**horusca_input** | [**HoruscaInput**](HoruscaInput.md) |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

[**models::HorusCertificateAuthority**](HORUSCertificateAuthority.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## delete_certificate_discovery_target

> delete_certificate_discovery_target(organization, project, target, x_csrf_token)
Delete certificate discovery target

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |
**target** | **String** |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

 (empty response body)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## destroy_certificate_authority_key

> destroy_certificate_authority_key(organization, project, ca, x_csrf_token)
Destroy certificate authority key

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |
**ca** | **String** |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

 (empty response body)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_acmehttp01_challenge

> String get_acmehttp01_challenge(token)
Get acmehttp 01 challenge

Public, short-lived HTTP-01 key authorization. DNS-01 and TLS-ALPN-01 do not use this endpoint.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**token** | **String** |  | [required] |

### Return type

**String**

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_certificate

> models::HorusCertificate get_certificate(organization, project, certificate)
Get certificate

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |
**certificate** | **String** |  | [required] |

### Return type

[**models::HorusCertificate**](HORUSCertificate.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_certificate_revocation_list

> std::path::PathBuf get_certificate_revocation_list(ca)
Get certificate revocation list

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**ca** | **String** |  | [required] |

### Return type

[**std::path::PathBuf**](std::path::PathBuf.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/pkix-crl, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_public_ca_certificate

> String get_public_ca_certificate(ca)
Get public CA certificate

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**ca** | **String** |  | [required] |

### Return type

**String**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/x-pem-file, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## import_external_certificate_authority

> models::HorusCertificateAuthority import_external_certificate_authority(organization, project, horus_external_ca_input, x_csrf_token)
Import external certificate authority

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |
**horus_external_ca_input** | [**HorusExternalCaInput**](HorusExternalCaInput.md) |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

[**models::HorusCertificateAuthority**](HORUSCertificateAuthority.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## import_offline_intermediate_certificate

> models::HorusCertificateAuthority import_offline_intermediate_certificate(organization, project, request, import_offline_intermediate_certificate_request, x_csrf_token)
Import offline intermediate certificate

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |
**request** | **String** |  | [required] |
**import_offline_intermediate_certificate_request** | [**ImportOfflineIntermediateCertificateRequest**](ImportOfflineIntermediateCertificateRequest.md) |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

[**models::HorusCertificateAuthority**](HORUSCertificateAuthority.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## issue_acme_certificate

> models::HorusCertificate issue_acme_certificate(organization, project, account, provider, horus_issue_input, x_csrf_token)
Issue ACME certificate

DNS-01 issuance uses a configured provider; the API token remains an ANUBIS secret.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |
**account** | **String** |  | [required] |
**provider** | **String** |  | [required] |
**horus_issue_input** | [**HorusIssueInput**](HorusIssueInput.md) |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

[**models::HorusCertificate**](HORUSCertificate.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## issue_acme_certificate_http01_or_tlsalpn01

> models::HorusCertificate issue_acme_certificate_http01_or_tlsalpn01(organization, project, account, horus_issue_input, x_csrf_token)
Issue ACME certificate HTTP 01 or tlsalpn 01

Issues using HTTP-01 or TLS-ALPN-01. HTTP-01 requires public routing of /.well-known/acme-challenge/ to HORUS. TLS-ALPN-01 requires HORUS_TLS_ALPN_ADDR to receive public TCP/443 challenge connections.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |
**account** | **String** |  | [required] |
**horus_issue_input** | [**HorusIssueInput**](HorusIssueInput.md) |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

[**models::HorusCertificate**](HORUSCertificate.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## issue_certificate

> models::HorusCertificate issue_certificate(organization, project, ca, horus_issue_input, x_csrf_token)
Issue certificate

Workload identities may call this operation with certificate.issue permission; CA private keys are never returned.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |
**ca** | **String** |  | [required] |
**horus_issue_input** | [**HorusIssueInput**](HorusIssueInput.md) |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

[**models::HorusCertificate**](HORUSCertificate.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_acme_accounts

> models::ListAcmeAccounts200Response list_acme_accounts(organization, project)
List ACME accounts

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |

### Return type

[**models::ListAcmeAccounts200Response**](listACMEAccounts_200_response.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_certificate_authorities

> models::ListCertificateAuthorities200Response list_certificate_authorities(organization, project)
List certificate authorities

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |

### Return type

[**models::ListCertificateAuthorities200Response**](listCertificateAuthorities_200_response.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_certificate_discovery_targets

> models::ListCertificateDiscoveryTargets200Response list_certificate_discovery_targets(organization, project)
List certificate discovery targets

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |

### Return type

[**models::ListCertificateDiscoveryTargets200Response**](listCertificateDiscoveryTargets_200_response.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_certificates

> models::ListCertificates200Response list_certificates(organization, project)
List certificates

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |

### Return type

[**models::ListCertificates200Response**](listCertificates_200_response.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_dns_providers

> models::ListDnsProviders200Response list_dns_providers(organization, project)
List DNS providers

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |

### Return type

[**models::ListDnsProviders200Response**](listDNSProviders_200_response.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_pending_ca_requests

> models::ListPendingCaRequests200Response list_pending_ca_requests(organization, project)
List pending CA requests

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |

### Return type

[**models::ListPendingCaRequests200Response**](listPendingCARequests_200_response.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## recover_compromised_ca

> recover_compromised_ca(organization, project, ca, x_csrf_token)
Recover compromised CA

Revokes the CA and descendants, revokes their leaf certificates, destroys managed descendant signing keys, and republishes the parent CRL when available. A compromised root still requires out-of-band trust-store replacement.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |
**ca** | **String** |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

 (empty response body)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## renew_acme_certificate

> models::HorusCertificate renew_acme_certificate(organization, project, account, provider, certificate, horus_issue_input, x_csrf_token)
Renew ACME certificate

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |
**account** | **String** |  | [required] |
**provider** | **String** |  | [required] |
**certificate** | **String** |  | [required] |
**horus_issue_input** | [**HorusIssueInput**](HorusIssueInput.md) |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

[**models::HorusCertificate**](HORUSCertificate.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## renew_acme_certificate_http01_or_tlsalpn01

> models::HorusCertificate renew_acme_certificate_http01_or_tlsalpn01(organization, project, account, certificate, horus_issue_input, x_csrf_token)
Renew ACME certificate HTTP 01 or tlsalpn 01

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |
**account** | **String** |  | [required] |
**certificate** | **String** |  | [required] |
**horus_issue_input** | [**HorusIssueInput**](HorusIssueInput.md) |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

[**models::HorusCertificate**](HORUSCertificate.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## renew_certificate

> models::HorusCertificate renew_certificate(organization, project, certificate, horus_issue_input, x_csrf_token)
Renew certificate

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |
**certificate** | **String** |  | [required] |
**horus_issue_input** | [**HorusIssueInput**](HorusIssueInput.md) |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

[**models::HorusCertificate**](HORUSCertificate.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## revoke_certificate

> revoke_certificate(organization, project, certificate, revoke_certificate_request, x_csrf_token)
Revoke certificate

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |
**certificate** | **String** |  | [required] |
**revoke_certificate_request** | [**RevokeCertificateRequest**](RevokeCertificateRequest.md) |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

 (empty response body)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## rollover_acme_account_key

> rollover_acme_account_key(organization, project, account, x_csrf_token)
Rollover ACME account key

Creates a replacement protected key, rolls the registered ACME account key, and retains a recoverable pending key reference across interruptions.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |
**account** | **String** |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

 (empty response body)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## rollover_intermediate_ca

> models::HorusCertificateAuthority rollover_intermediate_ca(organization, project, ca, horusca_input, x_csrf_token)
Rollover intermediate CA

Creates a new intermediate under the same parent and disables issuance from the old intermediate. Previously issued leaf certificates retain their old chain.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |
**ca** | **String** |  | [required] |
**horusca_input** | [**HoruscaInput**](HoruscaInput.md) |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

[**models::HorusCertificateAuthority**](HORUSCertificateAuthority.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## rollover_root_ca

> models::HorusCertificateAuthority rollover_root_ca(organization, project, ca, horusca_input, x_csrf_token)
Rollover root CA

Creates an independent replacement root, links it to the previous root, and disables issuance throughout the old CA hierarchy. Existing certificate chains are unchanged; the operator distributes the replacement root to relying parties out of band. The new root is not cross-signed by the previous one.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |
**ca** | **String** |  | [required] |
**horusca_input** | [**HoruscaInput**](HoruscaInput.md) |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

[**models::HorusCertificateAuthority**](HORUSCertificateAuthority.md)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## set_certificate_authority_status

> set_certificate_authority_status(organization, project, ca, set_certificate_authority_status_request, x_csrf_token)
Set certificate authority status

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization** | **String** |  | [required] |
**project** | **String** |  | [required] |
**ca** | **String** |  | [required] |
**set_certificate_authority_status_request** | [**SetCertificateAuthorityStatusRequest**](SetCertificateAuthorityStatusRequest.md) |  | [required] |
**x_csrf_token** | Option<**String**> | Required for cookie-authenticated mutations; not used with bearer tokens. |  |

### Return type

 (empty response body)

### Authorization

[BrowserSession](../README.md#BrowserSession), [BearerToken](../README.md#BearerToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

