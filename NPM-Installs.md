## Install Latest NPM Release

The 22.x package built from the current source requires Angular and Angular CDK
22.3 or later. Install a CDK version matching your application's Angular version.
For Angular 22:

```bash
npm install --save ng-flex-layout@latest @angular/cdk@^22.3
```

or:

```bash
pnpm add ng-flex-layout@latest @angular/cdk@^22.3
```

> For recent fixes and code merges that have **not yet been released to npm**, prefer installing from a local build.

### Install from a Local Build (unreleased changes)

From the `ng-flex-layout` repository:

```bash
pnpm install
pnpm run build
cd dist/releases/flex-layout
npm pack
```

Then, in your app:

```bash
npm install /path/to/ng-flex-layout-<version>.tgz
```

----

> Developers may need to first clear their existing `node_modules` directory using:
```bash
rm -rf node_modules/
npm install
```
