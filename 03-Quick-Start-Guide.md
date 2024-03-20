# `Quick Start Guide`

### `1. Initialize with Express App` 

Add import for `sso` to the file that defines the express app.  
Add `sso(app);` below the definition of the express app, where `app` is defined by `express()`.

```JavaScript
// ESModule import (preferred).
import { sso } from '@bcgov/citz-imb-sso-express';

// CommonJS import.
const { sso } = require('@bcgov/citz-imb-sso-express');
```

#### `Example:`

```JavaScript
import express, { Application } from 'express';
import { sso } from '@bcgov/citz-imb-sso-express';

// Define Express App.
const app = express();

// Initialize sso(app: Application, options?: SSOOptions).
sso(app);
```

### `2. Add Environment Variables` 

Add the required environment variables from the [Environment Variables] section.

<br />

[Return Home](https://github.com/bcgov/citz-imb-sso-express/wiki)  
[Previous Page - Installing the Package](https://github.com/bcgov/citz-imb-sso-express/wiki/02-Installing-the-Package)  
[Next Page - Environment Variables](https://github.com/bcgov/citz-imb-sso-express/wiki/04-Environment-Variables)

<!-- Link References -->
[Environment Variables]: https://github.com/bcgov/citz-imb-sso-express/wiki/04-Environment-Variables