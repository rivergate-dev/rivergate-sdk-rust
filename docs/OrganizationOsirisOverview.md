# OrganizationOsirisOverview

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**sampled_at** | **chrono::DateTime<chrono::FixedOffset>** |  | 
**api** | [**std::collections::HashMap<String, models::OrganizationRequestSummary>**](OrganizationRequestSummary.md) |  | 
**usage_trend** | [**Vec<models::OrganizationDailyUsage>**](OrganizationDailyUsage.md) |  | 
**anubis** | [**std::collections::HashMap<String, models::OrganizationOperationSummary>**](OrganizationOperationSummary.md) |  | 
**horus** | [**std::collections::HashMap<String, models::OrganizationOperationSummary>**](OrganizationOperationSummary.md) |  | 
**authorities** | [**Vec<models::OrganizationAuthorityHealth>**](OrganizationAuthorityHealth.md) |  | 
**expiring_authorities** | **i32** | Registered non-revoked CA certificates expiring within 30 days. | 
**expired_authorities** | **i32** | Registered non-revoked CA certificates past their not-after date. | 
**certificate_status** | [**models::OrganizationCertificateStatusHealth**](OrganizationCertificateStatusHealth.md) |  | 
**expired_certificates** | **i32** |  | 
**expiry_timeline** | [**Vec<models::CertificateExpiryBucket>**](CertificateExpiryBucket.md) |  | 
**events** | [**Vec<models::OrganizationTelemetryEvent>**](OrganizationTelemetryEvent.md) |  | 
**components** | [**Vec<models::ComponentStatus>**](ComponentStatus.md) |  | 
**alerts** | **Vec<String>** |  | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


