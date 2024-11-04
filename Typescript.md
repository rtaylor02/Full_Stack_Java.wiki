# Typescript and Javascript
Typescript = JS with types strongly checked. TS ==> transpiler ==> JS. Browser then executes JS, not TS.

To check type of a variable:   
`if (typeof(x) === 'string') {...}`

# Install Typescript
To install: `npm install -g typescript`  
To check: `tcs --version`


# Types
- boolean
- string
- number
- array
- enum
- (any) ==> not to use in TS (it beats the purpose of TS).

Samples:  
`let x: number = 10;`  
`let s: string = "Hello world";`  
`let b: boolean = true;`  
`let n = 50; // Typescrip immediately infer that it's of type number` 

## Union type
A type that can be 'any' fo the type specified ==> either or
```
let value: string | number;
value = 10; // OK
value = 'some string'; // OK
value = true; // CE
```

```
function lengthOrValue(myParam: number | string): number {
    let result: number = typeof(myParam) === 'number' ? myParam : myParam.length;

    return result;
}

console.log(lengthOrValue(5));
console.log(lengthOrValue('Hello there!!'));
```
Result:
![image](https://github.com/user-attachments/assets/f8e911f1-2d56-47b6-9f07-c71a42616eac)


## Intersection type
A new type that is a combination of the types specified.
Use `&` to specify the types.
![image](https://github.com/user-attachments/assets/29a9cae3-f7cc-4f9f-a558-7d224935ed10)

 
# Object literals
Syntax:  
`{ .. }`

Sample:
![image](https://github.com/user-attachments/assets/c3b2bfd8-6766-421d-a6a7-dfbabad79256)
NOTE: this is anonymous class in Java.

# tsconfig.json
- Stores compiler options and files to be compiled in a typescript project.
- Created at the root of a project and can be nested for modularity
- `--init` to create:
  `tsc --init`  
  ![image](https://github.com/user-attachments/assets/d671c750-cbb9-4000-adbe-810c6cf227bb)
-- To compile all the .ts files and exclude node_modules (because it's really big!), put these 2 lines in ***tsconfig.json***:
  ```
  {
  ...
  "include": ["./**/*.ts"]],
  "exclude": ["node_modules"]
  }
  ```
-- You can then just compile it with `tsc`


# Use of template string (``) and string interpolation (${})  
```
function createGreeting(name: string, id: number): string {
  return 'Welcome ${name}, your id is ${id}'; // ${} is string interpolation ==> dynamically bind a variable value in a string.
}
```  

# Compile and Run
Syntax: 
`tsc <file_name.ts>`  
To compile with specific version of ECMAScript: `tcs --target es2015 hello.ts`  
![image](https://github.com/user-attachments/assets/29dc112f-b0aa-432c-a50c-ede95b3808b4)

This will create .js file that you can run with syntax `node <file_name.js>`:
![image](https://github.com/user-attachments/assets/2a2661ec-a5e4-4d95-b451-90adad74a49d)

![image](https://github.com/user-attachments/assets/7fc066f1-d6d4-4d04-b2e6-66c208dcb4ea)

# Access Modifiers
- public
- private
- protected

# Generics

# Classes & Interfaces
## Interfaces
- Can include ***optional*** members using ***?*** syntax
- Just like in Java mostly: inherit with 'extends', etc
Samples:
![image](https://github.com/user-attachments/assets/3d21f445-746b-43ce-8071-63c835623998)
NOTE: object literal is used on line 8.

![image](https://github.com/user-attachments/assets/9be1cb02-6181-40c7-84e8-6f5bc88fd845)
Result:
![image](https://github.com/user-attachments/assets/37d5725d-9e72-48cc-8e5b-39ad5bf49bfe)
NOTE: `tsc` knows which to compile due to configuration in tsconfig.json (see [above section](#tsconfig.json)).

# Decorators (annotations in Java)





 
