This page is a guide to help you use the development branch.

- [Anatomy of the project](#anatomy-of-the-project)
- [Development branch](#development-branch)
- [Build the Components](#build-the-components)
- [Test the components](#test-the-components)
- [Start the demo-shell](#start-the-demo-shell)

## Anatomy of the project

| Name | Description |
| --- | --- |
|  :file_folder: [demo-shell-ng2](https://github.com/Alfresco/alfresco-ng2-components/tree/master/demo-shell-ng2) |  Demo project principally used to test components| 
|  :file_folder: [ng2-components](https://github.com/Alfresco/alfresco-ng2-components/tree/master/ng2-components) |  Components folder. All the ADF components are here| 
|  :file_folder: [scripts](https://github.com/Alfresco/alfresco-ng2-components/tree/master/scripts)        |  Script that will help you to develop ADF [go to this page for more information]| (https://github.com/Alfresco/alfresco-ng2-components/blob/master/scripts/README.md)| 

## Development branch

In order to develop new features or fix bugs you need to create a new branch starting from the Development branch. For more information about the Branching Strategy [refer to this page
](https://github.com/Alfresco/alfresco-ng2-components/wiki/Branching-Strategy) 

## Build the Components

The ng2-components are strictly related to the [alfresco-js-api](https://github.com/Alfresco/alfresco-js-api) to understand the relationship between these two projects please [refer to this page](https://github.com/Alfresco/alfresco-ng2-components/wiki/Versioning-system-between-components-and-alfresco-js-api).

To build the ng2-components using the development branch of the [alfresco-js-api](https://github.com/Alfresco/alfresco-js-api) you can use the following script present in the [scripts folder](https://github.com/Alfresco/alfresco-ng2-components/tree/master/scripts):

```sh
./npm-build-all.sh -gitjsapi development
```

This script inside ***npm-build-all.sh*** install the node_modules necessary to build all the components using the development version of the [alfresco-js-api](https://github.com/Alfresco/alfresco-js-api). For more details about all the possible option available with ***npm-build-all.sh*** please refer to this [readme](https://github.com/Alfresco/alfresco-ng2-components/tree/master/scripts/README.md):

### Build single component

You can also build a single component. In order to build it perform the below :

```sh
cd ng2-components/ng2-[COMPONET_TO_BUILD]
npm install
npm run build
```

## Test the components 

To run the tests on all the ng2-components using the development branch of the  [alfresco-js-api](https://github.com/Alfresco/alfresco-js-api) you can use the following script present in the [scripts folder](https://github.com/Alfresco/alfresco-ng2-components/tree/master/scripts):

```sh
./npm-build-all.sh -t -gitjsapi development
```

### Test single component

You can also test a single component. In order to build it perform the below :

```sh
./npm-build-all.sh -t "COMPONENT_NAME" -gitjsapi development
```

or you can 

```sh
cd ng2-components/ng2-[COMPONET_TO_BUILD]
npm install
npm run test
```

## Start the demo-shell

To run the demo-shell using the development branch of the  [alfresco-js-api](https://github.com/Alfresco/alfresco-js-api) you can use the following script present in the [scripts folder](https://github.com/Alfresco/alfresco-ng2-components/tree/master/scripts):

```sh
./start.sh -dev -gitjsapi development
```


