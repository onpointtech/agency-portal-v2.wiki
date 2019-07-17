## Coding Standards
### Architecture
- [ ] (Unfinished) More info to be taken and summarized from the angular style guide

https://angular.io/guide/styleguide

* Follow __LIFT__
  - __L__ ocate code quickly
  - __I__ dentify the code at a glance
  - keep the __F__ lattest structure you can
  - and __T__ ry to be __DRY__

* Be __DRY__
  - __D__ on't
  - __R__ epeat
  - __Y__ ourself

* Each file should be less than 400 lines per code
* Each file should serve a single purpose


### Importing
Importing should ideally have the following sequence
1. Import angular modules
2. Import external modules
3. Import user modules
4. Import components
5. Import services, pipes, etc
6. Import models & constants


### Code Structure

A basic code structure will be as follows
1. Importing
2. Input, Outputs
3. Variable Declaration
4. Constructors
5. NgOnInit 
   * to declare the variables' initial value
6. Functions

Here is a sample
```
//---------------------------------------- IMPORT --------------------------------------

//import angular modules (@angular...)
import { ThisModule } from '@angular..';

//import external modules
import { ExternalModule } from 'ngx-...';


//import user-made modules & libraries
import { ExternalModule } from 'here';


//import components
import { ThisComponent } from 'here as well';

//import services, pipes, etc
import { ThisService } from 'here';


 //import models or constants
import { OTHERMODELS } from '../../this place';

//----------------------------------- COMPONENT --------------------------------------


@Component({
...
})
export class SomeComponent {
//------------------------- INPUT OUTPUT VARIABLES INITIALIZATION --------------------

//Input && Output goes first
  @Input() input;
  @Output() output; // this is usually an event emitter

//------------------------------ VARIABLES INITIALIZATION ----------------------------

//Variable declarations goes next
  variable1: number;
  variablesAreCamelCase: any;
  variablesCanGetFrom = OTHERMODELS;

//------------------------------------ CONSTRUCTOR ----------------------------------

//Constructor goes next
  constructor(public variable) { }

//------------------------------------- NG ON INIT ----------------------------------


//NgOnInit goes next
  ngOnInit() {
    this.variable1 = 1;
    //instantiate the variables here
  }

//------------------------------------ FUNCTIONS  SET 1 ----------------------------


//Next set of functions goes next
  function1() {
  }

//------------------------------------ FUNCTIONS  SET 2 ----------------------------


  function2() {
  }

} 
```