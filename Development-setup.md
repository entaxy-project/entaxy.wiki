## Running the build on your local machine

node version: `v10.5.0`
npm version: `6.4.1`

### First time setup

1. Make sure `npm` is installed: https://www.npmjs.com/get-npm
2. Make sure git is installed: https://git-scm.com/book/en/v2/Getting-Started-Installing-Git
3. Pull the code:
```
git clone git@github.com:twg/qa-entaxy.git
```
4. Fetch package dependencies:
```
npm install
```
### Launching the dev server
1. Run
```
npm start
```
2. Open http://localhost:3000/

### Enable CORS on localhost 
Blockstack login will NOT work unless CORS is enabled on localhost. Browsers block this by default so
in order to make this work locally you can install a browser extension to override this setting

Install the extension [Allow-Control-Allow-Origin: *](https://chrome.google.com/webstore/detail/allow-control-allow-origi/nlfbmbojpeacfghkpbjhddihlkkiljbi) make sure it is enabled an add `http://localhost:3000/*` to the whitelist.

Note: this is only require when running the app on localhost. The staging and production servers already have CORS enabled.

***

## Running tests
Use one of these
```sh
npm run test  # single run no coverage
npm run test:coverage # single run with coverage
npm run test:watch # interactive tests + coverage
```

## Lint
So that we don't have to keep talking about code style anymore.
```
npm run lint
```

## Editor configuration

See http://editorconfig.org