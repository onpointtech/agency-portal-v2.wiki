## How to develop the agency portal angular app

### Component generation

Run `ng generate component component-name` to generate a new component. 
You can also use `ng generate directive|pipe|service|class|guard|interface|enum|module`.

In generating components you can opt to remove some portions of the component.
* Adding `-is`  removes the app.componentname.component.css file.
* Adding `--skipTests` removes the app.componentname.component.spec.ts.

Sample code:
`ng generate component readme-window -is --skipTests` creates only two files
* app.readme-window.component.ts
* app.readme-window.component.html
* may also use the shortcut `ng g c readme-window -is --skipTests`

### Running tests

- [ ] This isn't implemented yet.

Run `ng test` to execute the unit tests via [Karma](https://karma-runner.github.io).

Run `ng e2e` to execute the end-to-end tests via [Protractor](http://www.protractortest.org/).


***

### Building your own module / library of components, services, etc
Basic idea:
1. create your own library
   + may opt to put a prefix
2. create your components
3. export the components in the module of the library
4. build the library, do an npm install
5. import the module to the project you are using
6. edit the components
   + may opt to build continuously 
   + if you choose the build continuously and you break it, you need to build it twice (first to unlink, second is to build again), also need to run ng serve again

#### 1. Create your own project
In your terminal type
`ng generate library library-name`
+ You can add a prefix by putting `-p prefixWord`
+ All components made in this library will have the prefixWord before it (using it in selector)
+ In using a component, say we call it  _rain-maker_, the parent component will call it in the html by using _<prefixWord-rain-maker></prefixWord-rain-maker>_
+ Sample use will be `ng generate library library-name -p prefixWord`

#### 2. Create your components for your library
In your terminal type
`ng generatecomponent component-name --project=library-name`
+ for a smaller component you can remove the css and spec.ts by using `-is --skipTests`
+ It will look like `ng generate component component-name --project=library-name -is --skipTests`

#### 3. Export the components in the module of the library
Navigate to `dist/library-name/lib/library-name.module.ts`

You should see your component imported and inside the declarations.
__Imported:__
`import { SomeComponent } from './some-place/some.component';`

__Inside the declarations:__
```... 
@NgModule({  
  declarations:[  
...
     SomeComponent
  ],
  ...
  ```
__Inside the exports:__
You should not find your component yet, you need to explicitly add it there. Modify it to be like this

from this
```
  exports:[  
...
AnotherComponent
  ]

```
to this
```
  exports:[  
...
    AnotherComponent,
    SomeComponent
  ]

```
#### 4. Build the library and do an npm install
We have to build the library every time we edit it.
This should build the library
`ng build library-name`

This next line should install the npm modules needed for the library
`npm install dist/library-name`

#### 5. Import the library to your project
- [ ] (Unfinished) needs update and verification
First navigate to your src/app-name/app-name.module.ts

We need to do three things here
1) import the library to your modules
   + Add on top `import { LibraryNameModule } from 'library-name';`
2) put the components you will use in the declarations
```
... 
@NgModule({  
  declarations:[  
...
     SomeComponent
  ],
  ...
```
3)  put the library name in your imports
```
  imports:[  
...
    LibraryNameModule
  ]
```
#### 6. Editing the components live
We will assume you are doing an ng serve while the app is importing a component that is being edited
Instead of our usual build library we will use the `--watch` to have the changes compiled live

`ng build library-name --watch`

#### Errors
+ if you make an edit to the components, and this edit doesnt compile to the library. You'll find the app that imports this library to not work. To fix this
+ Run `ng build library-name --watch` once to unlink the library to the main app
+ Run `ng build library-name --watch` a second time to finally build it
+ Run `ng serve` to your app. You're done. 
+ This error doesn't happen if you save code that works.

### Building your own app in a library

Run `ng generate application app-name --prefix appn`

You continue normal app development in angular. And use number 6 above, to see how to build components live.

### How to build an external library and send it through html

#### How to build the external library for the first time
1. make an app to be external
   - run `ng new appname`
2. make a component
   - run `ng g c new-component`
3. add the angular elements npm by running
   - ` ng add @angular/elements `
4. inside the app-module.ts
   - add the `import { createCustomElement } from '@angular/elements' ;`
   - inside the ngModules add `  entryComponents: [SimpleClaimantProfileComponent],`
   - insert a constructor with the following and add an ngDoBootstrap function
```
  constructor(injector:Injector) {
    //turn a component into a custom element
    const custom = createCustomElement(YourComponent, {injector: injector});

    //sets the selector for the new custom component
    customElements.define('app-your', custom);
  }

  ngDoBootstrap() {}
```  
5. Create a folder called preview (store the test html and to store the .js that is going to be created)
6. Inside app-module.ts of the web component
   - remove the AppComponent inside the declarations
   - remove the bootstrap[]...
7. Remove the following files inside the web component
   - app.component (.ts, css, html, spec.ts)
8. run `npm run build` this only needs to be done on the first build
9. create a script called `custombuild.sh` inside the root folder with the following

``` 
#!/bin/sh
ng build external-app --prod --output-hashing=none && cat dist/external-app/runtime-es2015.js dist/external-app/polyfills-es2015.js dist/external-app/scripts.js dist/external-app/main-es2015.js > preview/externalapp.js 
```
10. Run the script (might need bash such as git bash on windows) `./custombuild.sh`
    - During the next builds, you only need to keep running this script (also you need git bash or bash terminal, doesnt work on command prompt).

#### How to build the external library the following times
10. Run the script (might need bash such as git bash on windows) `./custombuild.sh`
    - During the next builds, you only need to keep running this script (also you need git bash or bash terminal, doesnt work on command prompt).


#### How to send the external library through html
11. Open the root folder and run `http-server "path of the made js file" -p 9000`
12. Inside the app-module.ts where you'll import the web component add the following 
``` 
import { NgModule, APP_INITIALIZER, CUSTOM_ELEMENTS_SCHEMA } from '@angular/core';
...

schemas: [ CUSTOM_ELEMENTS_SCHEMA ]

```
13. Inside index.html of the app that will import the web component add
`<script src="link made by the http-server"></script>`