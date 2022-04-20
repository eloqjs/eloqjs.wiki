Add **@eloqjs/core** dependency to your project:

```bash
// npm
npm install --save --save-exact @eloqjs/core@dev

// yarn
yarn add --exact @eloqjs/core@dev
```

> We should fix the `package.json` to the exact version that we develop with to avoid updating with breaking changes
> since package is auto published.

## Installing the API plugin

Add **@eloqjs/api** dependency to your project:

```bash
// npm
npm install --save --save-exact @eloqjs/api@dev

// yarn
yarn add --exact @eloqjs/api@dev
```

> We should fix the `package.json` to the exact version that we develop with to avoid updating with breaking changes
> since package is auto published.

### Setting up Axios

```js
import axios from 'axios'

import ELOQJS from '@eloqjs/core'
import ELOQJSAPI, { AxiosHttpClient } from '@eloqjs/api'

ELOQJS.use(ELOQJSAPI, { httpClient: new AxiosHttpClient(axios) })
```