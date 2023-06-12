
![image](https://github.com/SoftDevIII/isc-03-hermes/assets/100800696/7f044a35-dc21-485a-9623-1bbcb60b2cd4)

## What is it? 
It is JavaScript with syntax for types, i.e. it is a strongly typed programming language that is based on JavaScript.

* It adds additional syntax to JavaScript to allow tighter integration with the editor. Detect errors early in the editor. 
* The code is converted to JavaScript, which runs anywhere JavaScript runs: In a browser, in Node.js, and in your applications. 
* TypeScript understands JavaScript and uses type inference to provide a great tool without additional code.

**A static type checker:**

TypeScript checks a program for errors before execution, and does so based on the types of values, making it a static type checker. 

**For example:**

`const obj = { width: 10, height: 15 };`

`const area = obj.width * obj.heigth;`

`Property 'heigth' does not exist on type '{ width: number; height: number; }'. Did you mean 'height'?`

## What is TypeScript's relationship to JavaScript?

* **Syntax:** It is a strict syntactic superset of JavaScript, which means that any valid JavaScript code is also valid TypeScript code. Syntax refers to the way we write text to form a program. 
* **Types:** TypeScript is a typed superset, which means it adds rules about how different types of values can be used. 
* **Runtime behavior:** It retains the runtime behavior of JavaScript. 

For example, dividing by zero in JavaScript produces Infinity instead of throwing a runtime exception. As a principle, TypeScript never changes the runtime behavior of JavaScript code.

This means that if you pass JavaScript code to TypeScript, it is guaranteed to execute the same way, even if TypeScript thinks the code has type errors.

* **Deleted types:** Once the TypeScript compiler has finished checking the code, it deletes the types to produce the resulting "compiled" code. This means that once the code is compiled, the resulting plain JS code has no type information.

This also means that TypeScript never changes the behavior of your program based on the inferred types. That is, while you may see type errors during compilation, the type system itself has no influence on how your program performs when it runs.

## How to use it?

* Install TypeScript globally or locally within your project using a package manager such as npm or Yarn. 

With the following commands:

`npm install typescript --save-dev`

`yarn add typescript --dev`

`npm install -g typescript`

* Create a TypeScript configuration file (tsconfig.json) in the root of your project to specify compiler options and file inclusion/exclusion rules. 
* Write TypeScript code by adding type annotations, taking advantage of TypeScript features, and organizing the code using modules and classes. 
* Compile TypeScript code to JavaScript using the TypeScript compiler (tsc). This will generate JavaScript files that can run in any JavaScript environment. 

For more detailed instructions, including installation, configuration and code samples, see the official [TypeScript documentation](https://www.typescriptlang.org/).

Other pages that may be useful to you:

[Understanding TypeScript](https://thenewstack.io/what-is-typescript/)

[What is TypeScript](https://codigofacilito.com/articulos/typescript)

[TypeScript Introduction](https://www.w3schools.com/typescript/typescript_intro.php)

[TypeScript: what it is, how it differs from JavaScript and why learn it](https://profile.es/blog/que-es-typescript-vs-javascript/)