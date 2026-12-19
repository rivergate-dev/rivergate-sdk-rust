# HorusBulkRenewRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**certificate_id** | **String** |  | 
**csr_pem** | **String** | Replacement PEM CSR. The caller retains its private key. | 
**acme_account_id** | Option<**String**> | Include for ACME certificates. | [optional]
**dns_provider_id** | Option<**String**> | Required for DNS-01; omit for HTTP-01 and TLS-ALPN-01. | [optional]
**challenge_type** | Option<**ChallengeType**> |  (enum: dns-01, http-01, tls-alpn-01) | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


