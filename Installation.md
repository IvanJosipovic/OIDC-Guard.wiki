### Identity Provider Configuration for Cookie Auth

- Register an application with the following settings:
  - Reply Url: https://{hostname}/signin-oidc
  - Scopes: openid profile
  - Grant Type: Authorization Code
- Note down the ClientID and ClientSecret as they will be needed in the Helm Chart

### Configure Helm Values

Download the default [Helm Values](https://raw.githubusercontent.com/IvanJosipovic/OIDC-Guard/main/charts/oidc-guard/values.yaml)

```bash
curl https://raw.githubusercontent.com/IvanJosipovic/OIDC-Guard/main/charts/oidc-guard/values.yaml --output values.yaml
```

Modify the settings to fit your needs

### Install Helm Chart

```bash
helm repo add oidc-guard https://ivanjosipovic.github.io/OIDC-Guard

helm repo update

helm install oidc-guard oidc-guard/oidc-guard --create-namespace --namespace oidc-guard -f values.yaml
```