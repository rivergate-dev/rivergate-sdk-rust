# Rivergate Rust SDK

Async typed Rust client for Rivergate ANUBIS, HORUS and OSIRIS APIs. It includes secrets and versions, project KMS, workload identity, dynamic credentials, certificate authorities and certificates, ACME, DNS providers, observability, operations and recovery.

## Install

Add the cloned SDK as a path dependency to `Cargo.toml`:

```toml
rivergate-sdk = { path = "../rivergate-sdk-rust", features = ["rustls"] }
```

## Use

Exchange a projected Kubernetes ServiceAccount JWT or a trusted OIDC workload JWT for the five-minute Rivergate bearer token. Keep that token in memory and use HTTPS outside loopback.

```rust,no_run
use rivergate_sdk::{apis, models};

let mut config = apis::configuration::Configuration::new();
config.base_path = "https://rivergate.example.com".to_owned();

let request = models::ExchangeWorkloadTokenRequest {
    cluster_id: "prod-cluster".to_owned(),
    workload_token: Some(projected_oidc_jwt),
    ..Default::default()
};
let token = apis::authentication_api::exchange_workload_token(&config, Some(request)).await?;
config.bearer_access_token = Some(token.access_token);

let page = apis::anubis_secrets_api::list_secrets(
    &config, "org-id", "project-id", "prod", None, Some(100)
).await?;
# Ok::<(), Box<dyn std::error::Error>>(())
```

For a local HTTP deployment, use only a loopback origin such as `http://127.0.0.1:8080`. Never send workload JWTs or API tokens to a non-loopback HTTP URL. The crate enables TLS certificate verification by default through Rustls.

## Generate from the API contract

`spec/openapi.yaml` is the versioned contract snapshot. To regenerate with the pinned OpenAPI Generator 7.28.0 Docker image, run:

```sh
./generate.sh
```

The source contract lives in [`rivergate/api/openapi.yaml`](https://github.com/rivergate-dev/rivergate/blob/main/api/openapi.yaml).
