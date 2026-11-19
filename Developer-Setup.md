## Getting your environment set up

1. Install Node.js 22.22.3+ in the 22.x series, 24.15.0+ in the 24.x series, or 26.0.0+.
2. Enable Corepack and activate the repository's pnpm version: `corepack enable` and `corepack prepare pnpm@10.10.0 --activate`.
3. Fork the `alessiobianchini/ng-flex-layout` repo
4. Clone your fork
5. From the root of the project, run `pnpm install --frozen-lockfile`

## Building the library

* To build the library, run `pnpm run build`
* To build the demo-app for production, run `pnpm run build-demo-app`
* To build the Universal app for production, run `pnpm run build:universal-demo-app`
* To build and serve the demo-app, run `pnpm run demo:serve`
* To build and serve the Universal app, run `pnpm run serve:universal-demo-app`

## Integration within your project

Developers should read the [Fast Starts](Fast-Starts) for alternate integration instructions.

### Running tests

* To run unit tests once, run `pnpm test --run`; use `pnpm test` for watch mode.
* To run lint, run `pnpm run lint` (this applies fixes).
