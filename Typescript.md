# Typescript and Javascript
Typescript = JS with types strongly checked. TS ==> transpiler ==> JS. Browser then executes JS, not TS.

To check type of a variable:   
`if (typeof(x) === 'string') {...}`

# Types
- boolean
- string
- number
- array
- enum

Samples:  
`let x: number = 10;`  
`let s: string = "Hello world";`  
`let b: boolean = true;`  
`let n = 50; // Typescrip immediately infer that it's of type number`  

## Use of template string (``) and string interpolation (${})  
```
function createGreeting(name: string, id: number): string {
  return 'Welcome ${name}, your id is ${id}'; // ${} is string interpolation ==> dynamically bind a variable value in a string.
}
```  

## Compile and Run
Syntax: 
`tsc <file_name>`  
![image](https://github.com/user-attachments/assets/29dc112f-b0aa-432c-a50c-ede95b3808b4)

This will create .js file that you can run with syntax `node <file_name.js>`:
![image](https://github.com/user-attachments/assets/2a2661ec-a5e4-4d95-b451-90adad74a49d)

![image](https://github.com/user-attachments/assets/7fc066f1-d6d4-4d04-b2e6-66c208dcb4ea)

# Access Modifiers
- public
- private
- protected

# Generics

# Interfaces

# Decorators (annotations in Java)





 
