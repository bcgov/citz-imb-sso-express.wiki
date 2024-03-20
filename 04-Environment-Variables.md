# `Environment Variables`

Ensure the following environment variables are defined on the container.

```ENV
FRONTEND_URL= # URL of the frontend application.
BACKEND_URL= # URL of the backend application.

SSO_CLIENT_ID= # SSO client_id
SSO_CLIENT_SECRET= # SSO client_secret
SSO_AUTH_SERVER_URL= # SSO auth URL, see example below.
# https://dev.loginproxy.gov.bc.ca/auth/realms/standard/protocol/openid-connect

DEBUG= # (optional) Set to 'true' to get useful debug statements in api console.
VERBOSE_DEBUG= # (optional) Set to 'true' to get extra details from DEBUG.
SM_LOGOUT_URL= # (optional) Site minder logout url, see default value below.
# https://logontest7.gov.bc.ca/clp-cgi/logoff.cgi
```

<br />

[Return Home](https://github.com/bcgov/citz-imb-sso-express/wiki)  
[Previous Page - Quick Start Guide](https://github.com/bcgov/citz-imb-sso-express/wiki/03-Quick-Start-Guide)  
[Next Page - Protecting a Route](https://github.com/bcgov/citz-imb-sso-express/wiki/05-Protecting-a-Route)