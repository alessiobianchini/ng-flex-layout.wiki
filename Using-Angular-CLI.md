Using Flex-Layout with the the Angular CLI is easy.

## Install the CLI
 
 ```bash
# Global
npm uninstall -g @angular/cli
npm install -g @angular/cli
```

 
## Create a new project
 
```bash
 ng new my-project
```

## Or, use with existing project

```bash
rm -rf node_modules/
npm install
```

The new command creates a project with a build system for your Angular app.

## Install Flex-Layout

```bash
npm install ng-flex-layout @angular/cdk --save
```

>  This installs the most recent npm release of Flex-Layout.

## Usage with Angular Standalone Components (Modern Approach)

With Angular 19+ and Standalone Components, you can import `FlexLayoutModule` directly into your components:

**src/app/app.component.ts**
```typescript
import { Component } from '@angular/core';
import { FlexLayoutModule } from 'ng-flex-layout';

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

## Import the Angular Flex-Layout NgModule (Legacy Approach)
  
**src/app/app.module.ts**
```typescript
import {NgModule} from '@angular/core';
import {FlexLayoutModule} from 'ng-flex-layout';
// other imports 

@NgModule({
  imports: [FlexLayoutModule],
  // ...
})
export class PizzaPartyAppModule {}
```

## Sample Angular Flex-Layout projects

Developers are encouraged to review the live demos and source for the Flex-Layout Demos:

* [Live Demos](https://ng-flex-layout.azurewebsites.net/)
* [Demo Source Code](https://github.com/alessiobianchini/ng-flex-layout/tree/master/projects/apps/demo-app)
