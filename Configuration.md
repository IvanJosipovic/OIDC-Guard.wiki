## Configure Ingress

Use this approach if you configure oidc-guard as a dedicated endpoint

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: ingress
  annotations:
    nginx.ingress.kubernetes.io/auth-url: https://oidc-guard.company.com/auth?aud=22222222-2222-2222-2222-222222222222&aud=33333333-3333-3333-3333-333333333333
    nginx.ingress.kubernetes.io/auth-signin: https://oidc-guard.company.com/signin
spec:
```

## Configure Ingress JWT Only
To only validate JWT, you can remove the `nginx.ingress.kubernetes.io/auth-signin` annotation.
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: ingress
  annotations:
    nginx.ingress.kubernetes.io/auth-url: https://oidc-guard.company.com/auth?aud=22222222-2222-2222-2222-222222222222&aud=33333333-3333-3333-3333-333333333333
spec:
```


## Helm Values
https://github.com/IvanJosipovic/OIDC-Guard/blob/main/charts/oidc-guard/values.yaml#L17C1-L98C11