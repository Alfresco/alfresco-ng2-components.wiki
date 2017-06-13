# Using ADF with Angular CLI

This article provides information on using ADF components with the [Angular CLI](https://cli.angular.io/) version 1.1.1 or later. We are going to build an application that is utilising DataTable (`ng2-alfresco-datatable`) component.

**It is assumed you already have basic experience using Angular CLI and underlying configuration files. Please also note that the versions of the libraries may change over time.**

## Preparing the project

First, create a new web application using Angular CLI:

```sh
ng new adf-app
cd adf-app
```

Next, add the minimum set of dependencies:

```sh
npm install --save material-design-icons material-design-lite
npm install --save-exact ng2-translate@5.0.0
npm install --save-exact rxjs@5.1.0
npm install --save-exact @angular/material@2.0.0-beta.6
```

Now you can install `ng2-alfresco-datatable` and ADF prerequisites:

```sh
npm install --save alfresco-js-api ng2-alfresco-core
npm install --save ng2-alfresco-datatable
```

If you are using the **beta** channel please refer to the following script:

```sh
npm install --save alfresco-js-api@beta ng2-alfresco-core@beta
npm install --save ng2-alfresco-datatable@beta
```

Changes you need to apply to the **.angular-cli.json** file:

```json
{
  "styles": [
    "../node_modules/material-design-lite/dist/material.orange-blue.min.css",
    "../node_modules/material-design-icons/iconfont/material-icons.css"
  ],
  "scripts": [
      "../node_modules/material-design-lite/material.min.js"
  ]
}
```

Changes for **tsconfig.json** file (solves issues with Angular CLI 1.1.1)

```json

"compilerOptions": {
  "paths": {
    "rxjs/*": ["../node_modules/rxjs/*"],
    "@angular/*": ["../node_modules/@angular/*"]
  }
}
```

## Using ADF components

First, change `src/app/app.module.ts` with the following:

```ts

import { CoreModule } from 'ng2-alfresco-core';
import { DataTableModule } from 'ng2-alfresco-datatable';

@NgModule({
  ...
  imports: [
    ...
    CoreModule.forRoot(),
    DataTableModule.forRoot()
  ]
})
```

Now replace the content of the main application component template `src/app/app.component.html` with the following HTML:

```html
<alfresco-datatable [data]="data">
</alfresco-datatable>
```

Next, update the component controller (`src/app/app.component.ts`) code:

```ts
import { ObjectDataTableAdapter } from 'ng2-alfresco-datatable';

@Component({...})
export class AppComponent {
  data = new ObjectDataTableAdapter(
    // data
    [
      { id: 1, name: 'Name 1' },
      { id: 2, name: 'Name 2' }
    ],
    // schema
    [
      {
        type: 'text',
        key: 'id',
        title: 'Id',
        sortable: true
      },
      {
        type: 'text',
        key: 'name',
        title: 'Name',
        cssClass: 'full-width',
        sortable: true
      }
    ]
  );
}
```

## Running web application

There are no special prerequisites for running the generated application, you can use the standard `ng serve` command:

```sh
ng serve --open
```

The command above automatically launches your default system browser once application gets compiled.

## Troubleshooting

If you have an error related to `require` keyword:

```sh
adf-app/node_modules/ng2-alfresco-datatable/src/data/object-datatable-adapter.ts (154,16): Cannot find name 'require'.
```

Upgrade the `ng2-alfresco-datatable` dependency (1.6.0-beta6 or later) or edit the corresponding file and add the following line at the beginning:

```ts
declare var require: any;
```