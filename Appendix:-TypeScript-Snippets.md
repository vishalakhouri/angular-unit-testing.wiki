# Interface or Classes
* There are **no optional class member variables** in TypeScript
* _Interface_ variables can be optional

      // declaring interface (messaging.model.ts)
      export interface Messaging {
         message: string;
         sender?: any;
         receiver: any;
      }

      // using the interface in another class (another.ts)
      import { Messaging } from './messaging.model';
      
      export clientClass {
        messagingRecipeint: Messaging;
        
        create() {
           messagingRecipeint = { message: 'new message', receiver: { name: 'john', city: 'Melbourne', country: 'AU'}}
        }
      } 

* Use _Interface_ when the requirement is just to have a structure for an object
* Use _Class_ when the requirement is to add behaviour (as methods) for the object

* Typecasting a variable can be done by either using **<InterfaceName>** or using **as** keyword **(as InterfaceName)**


       main() { 
          const object1 = method1(<Messaging>{ message: 'new message', receiver: { name: 'john', city: 'Melbourne', country: 'AU'}});
          const object1 = method1({ message: 'new message', receiver: { name: 'john', city: 'Melbourne', country: 'AU'}} as Messaging);
       }
   
       method1(var1: Messaging) {
           ...
       }


