### Objective:

To configure Open ID in Operator

### Pre-Steps:

* Configure KeyCloak and Expose it publicly as in: https://github.com/cniackz/public/wiki/How-to-configure-sso-Keycloak-OIDC-in-k8s-with-minio

### Steps:

* Just set the fields in the UI, notice that MINIO_IDENTITY_OPENID_CLAIM_NAME has to match with policy as configured in keycloak:

<img width="1840" alt="Screenshot 2023-08-13 at 7 27 14 AM" src="https://github.com/cniackz/public/assets/6667358/1a1c87fc-fa4b-45df-bc73-556fd2a82ff2">
