[![Lifecycle:Experimental](https://img.shields.io/badge/Lifecycle-Experimental-339999)](Redirect-URL)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)

![NPM](https://img.shields.io/badge/NPM-%23CB3837.svg?style=for-the-badge&logo=npm&logoColor=white)
[![NodeJS](https://img.shields.io/badge/Node.js_20-43853D?style=for-the-badge&logo=node.js&logoColor=white)](NodeJS)
[![Typescript](https://img.shields.io/badge/TypeScript_5-007ACC?style=for-the-badge&logo=typescript&logoColor=white)](Typescript)
[![Express](https://img.shields.io/badge/Express.js-404D59?style=for-the-badge)](Express)

# `Introduction`

This npm package offers an integration solution for Express applications requiring authentication through the B.C. government's Single Sign-On SSO ([CSS]) service. It abstracts the complexity of handling SSO protocols manually. By using this package, developers can quickly implement authentication and authorization in their Express applications to meet B.C. government security standards.

<br />

- Built for a NodeJS:20 Express API.
- For [CSS] Gold Standard with usecase set as `Browser Login and Service Account`.
- Works with Vanilla JavaScript or TypeScript 5. [![JavaScript](https://img.shields.io/badge/-F7DF1E?logo=javascript&logoColor=000)](https://www.javascript.com/) [![TypeScript](https://img.shields.io/badge/-3178C6?logo=typescript&logoColor=ffffff)](https://www.typescriptlang.org/)  
- For use with [@bcgov/citz-imb-sso-react]

<br />

> [!IMPORTANT] 
> These packages complement, rather than replicate, Common Hosted Single Sign-On ([CSS]) or it's [example apps].  
> They allow our own applications to integrate with the Common Hosted Single Sign-On ([CSS]) Service, providing us access to it's user management capabilities.  
> They are developed and maintained by the [CITZ IMB Common Code] team, separate from the Common Hosted Single Sign-On ([CSS]) team.  
> See why we made these packages at [Purpose and Benefits of This Package].

> [!TIP]
> If you don't have an SSO integration check out [SSO Integration Settings].

---

### `Links and Stats`

[GitHub Repository] - See how we developed the package.  
[NPM Package] - Install the package.  

[![GitHub release](https://img.shields.io/github/v/release/bcgov/citz-imb-sso-express.svg)](https://GitHub.com/bcgov/citz-imb-sso-express/releases/)  
[![Npm package total downloads](https://badgen.net/npm/dt/@bcgov/citz-imb-sso-express)](https://www.npmjs.com/package/@bcgov/citz-imb-sso-express)  
[![GitHub stars](https://img.shields.io/github/stars/bcgov/citz-imb-sso-express.svg?style=social&label=Star&maxAge=2592000)](https://GitHub.com/bcgov/citz-imb-sso-express/stargazers/)  

<br />

[Return Home](https://github.com/bcgov/citz-imb-sso-express/wiki)  
[Next Page - Installing the Package](https://github.com/bcgov/citz-imb-sso-express/wiki/02-Installing-the-Package)

<!-- Link References -->
[CSS]: https://bcgov.github.io/sso-requests
[@bcgov/citz-imb-sso-react]: https://github.com/bcgov/citz-imb-sso-react
[GitHub Repository]: https://github.com/bcgov/citz-imb-sso-express
[NPM Package]: https://www.npmjs.com/package/@bcgov/citz-imb-sso-express
[example apps]: https://github.com/bcgov/keycloak-example-apps
[CITZ IMB Common Code]: mailto:citz.codemvp@gov.bc.ca?subject=SSO%20Packages%20Support
[Purpose and Benefits of This Package]: https://github.com/bcgov/citz-imb-sso-express/wiki/Purpose-and-Benefits-of-This-Package
[SSO Integration Settings]: https://github.com/bcgov/citz-imb-sso-express/wiki/11-SSO-Integration-Settings