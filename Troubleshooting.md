# (Cookie Auth) Redirect loop after sign-in
If you sign-in and are followed by a redirect loop.
For example, demoapp -> singin -> authorize -> signin-oidc -> demoapp -> singin -> authorize -> signin-oidc -> demoapp

This is likely caused by the cookie domain settings.
Lets say that you have a setup like this:
oidc-guard.domain.com
my-app.domain.com

In this case, you would want the settings.cookie.cookieDomain in the helm values to be "domain.com"