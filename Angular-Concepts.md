
## Angular Basic Concepts

### Components
These are portions of the website that have code + html (+ css + tests)

to generate a component, type

`ng generate component some`

the is shortcut for this:

`ng g c some`

there is a command to skip making css files and test files:

`ng g c some -is --skipTests`

to use the component in a parent html, import it first:

`import { SomeComponent } from './some-place/some.component';`

then in the html, you can now use the component as

`<app-name-some></app-name-some>`

Components can have inputs and outputs (we call these event emitters)

For Inputs: Here is a general idea
Inside the code we have an input declaration 
```
@Input: varName
```

Inside the html we put a value to the input variable
```
<app-name-some
varName="some value Ill input"
></app-name-some>
```

For outputs: (no idea yet)


### Services
These are pieces of code that are used again and again throughout the site. Think of it as recurring functions.

To generate a service, type

`ng generate service some`

### Modules
These are collections of components, pipes, services 

Declarations hold
* Components
* Pipes

While Providers hold
* Services

To use a component outside the library, it must be inside the exports of the library.module

To use a service outside the library, it must be inside the providers of the library.module

### Routing Module
This is used to have a component be replaced by different components by utilizing URLs

### Zuul + Angular + Maven
There is very little documentation on Zuul + Maven + Angular so this section will be a benefit to many others
Zuul makes all the routes pass through it, and is able to redirect and "proxy" routes on different ports to make them all on "the same port" by using modified routes. 

Current ports used by the java apps:
- 8080 : keycloak, angular app, zuul service
- 8081: survey service
- 8082: claimant service
- 8083: not used, maybe can be used to deploy external libraries
