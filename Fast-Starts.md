### Install from npm

The 22.x package built from the current source requires Angular and Angular CDK
22.3 or later. Choose the CDK version matching your application's Angular
version. For Angular 22:

```terminal
npm install --save ng-flex-layout @angular/cdk@^22.3
```

or with pnpm:

```terminal
pnpm add ng-flex-layout @angular/cdk@^22.3
```

Next, modify your `app.module.ts` to use the `FlexLayoutModule`:

```typescript
import {NgModule}         from '@angular/core';
import {BrowserModule}    from '@angular/platform-browser';
import {FlexLayoutModule} from "ng-flex-layout";

import {DemoAppComponent}          from './demo-app/demo-app';

@NgModule({
  declarations: [DemoAppComponent],
  bootstrap: [DemoAppComponent],
  imports: [
    BrowserModule,
    FlexLayoutModule,
  ]
})
export class DemoAppModule {}
```

----

### 1) Angular CLI + **`npm`** + `ng-flex-layout`

If you are using the Angular CLI to bundle and serve your application (using `ng serve`), run the following command:

```terminal
npm install --save ng-flex-layout @angular/cdk@^22.3
```

Next, modify your `app.module.ts` to use the `FlexLayoutModule`:

```typescript
import {NgModule} from '@angular/core';
import {BrowserModule} from '@angular/platform-browser';
import {FlexLayoutModule} from "ng-flex-layout";

import {DemoAppComponent} from './demo-app/demo-app';

@NgModule({
  declarations: [DemoAppComponent],
  bootstrap: [DemoAppComponent],
  imports: [
    BrowserModule,
    FlexLayoutModule
  ]
})
export class DemoAppModule {}
```

### 2) Angular Standalone Components (Modern Approach)

With Angular 22.3+, you can import the directives or the module directly into your Standalone Components without needing an `NgModule`:

```typescript
import { Component } from '@angular/core';
import { FlexLayoutModule } from 'ng-flex-layout';
// Or import individually: import { DefaultLayoutDirective, DefaultFlexDirective } from 'ng-flex-layout/flex';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [FlexLayoutModule],
  template: `
    <div fxLayout="row" fxLayoutAlign="center center">
      <div fxFlex="50%">I am centered!</div>
    </div>
  `
})
export class AppComponent {}
```

### Local Builds

Developers can, however, easily install this `ng-flex-layout` library using a **local repository build** 
and a directory copy:

```console
pnpm run build
cd dist/releases/flex-layout
npm pack
```
