# HorusIssueInput

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**csr_pem** | **String** | PEM CSR. The CSR private key remains with the caller. | 
**purpose** | **Purpose** |  (enum: server_auth, client_auth, code_signing, email_protection) | 
**challenge_type** | Option<**ChallengeType**> | Defaults to dns-01 on the DNS-provider route and http-01 on the direct route. (enum: dns-01, http-01, tls-alpn-01) | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


