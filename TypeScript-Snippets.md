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

