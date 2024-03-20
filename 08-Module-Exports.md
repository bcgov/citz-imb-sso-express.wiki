# `Module Exports`

These are the functions and types exported by the package.

```JavaScript
import {
  sso, // Initializes the sso service in your express app.
  protectedRoute, // Middleware function used for authentication and authorization.
  hasRoles, // Utility function used to return a boolean if user has specified roles.
} from '@bcgov/citz-imb-sso-express';

// TypeScript Types:
import {
  SSOUser, // Normalized user type for req.user
  OriginalSSOUser, // All user properties from sso
  SSOIdirUser, // User types specific to Idir users.
  SSOBCeIDUser, // User types specific to BCeID users.
  SSOGithubUser, // User types specific to Github users.
  SSOOptions, // Type of optional second parameter for sso()
  ProtectedRouteOptions, // Type of optional second parameter for protectedRoute()
  HasRolesOptions, // Type of optional third parameter for hasRoles()
  IdentityProvider, // Combined type for identity providers.
  IdirIdentityProvider, // Used for more efficient login.
  BceidIdentityProvider, // Used for more efficient login.
  GithubIdentityProvider, // Used for more efficient login.
} from '@bcgov/citz-imb-sso-express';
```

<br />

[Return Home](https://github.com/bcgov/citz-imb-sso-express/wiki)  
[Previous Page - Initialization Options](https://github.com/bcgov/citz-imb-sso-express/wiki/07-Initialization-Options)  
[Next Page - TypeScript Types](https://github.com/bcgov/citz-imb-sso-express/wiki/09-TypeScript-Types)
