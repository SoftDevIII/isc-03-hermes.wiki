## **React**
It is a JavaScript library for developing user interfaces. React uses elements called components, which are pieces of the user interface. React in addition to using JavaScript, uses HTML being used the structure of the application. In addition, React can use the language to modify and change the appearance of the application. It uses a virtual DOM (Document Object Model) to update and render components based on changes in the state of the application.

## **TypeScript**
TypeScript is a programming language that is a superset of JavaScript. It adds several additional features to JavaScript. It allows developers to write code with an explicit type annotation, which helps fewer bugs to be written during the development process.
Configure typescript in react. To start a project with react you must run the following command:

`npx create-react-app my-app --template typescript`

or:

`yarn create react-app my-app --template typescript`

The following command is used to add typescript to an existing react project:

`npm install --save typescript @types/node @types/react @types/react-dom @types/jest`

or:

`yarn add typescript @types/node @types/react @types/react-dom @types/jest`

## **Vite**
Vite is a build tool and development server created by Evan You, the creator of Vue.js. It is designed to optimize the frontend development experience and focuses on fast, efficient bundling and hot module replacement (HMR). Vite leverages native ES modules in modern browsers, allowing for quick startup times during development. It supports various frontend frameworks such as Vue.js, React, and preact, along with TypeScript and JavaScript.

## **Vitest**
It's a super fast testing framework that requires little configuration. Because Vitest and Vite use the same configuration file, it is simple to integrate Vitest into a Vue application.

Vitest is the unit testing framework built on top of Vite and is an excellent unit test framework with many modern features such as:
* Component testing for Vue, React, Svelte, Lit and more.
* Out-of-the-box TypeScript and JSX support.
* ESM first, top level await.
* Multithreading workers.
* Filtering, timeouts, concurrent for suite and tests.
* Jest-compatible snapshot testing.
* Chai built-in for assertions + Jest expect compatible APIs.
* Designed with a Jest compatible API.

## **ESLint**
ESLint is a widely-used static code analysis tool for JavaScript and TypeScript. It helps developers find and fix code issues, enforce coding style conventions, and maintain code quality. ESLint analyzes code based on a set of configurable rules and provides warnings or errors for potential problems. It can be integrated into popular code editors and build systems, making it a valuable tool for ensuring code quality in JavaScript projects.

## **Prettier**
Prettier is an opinionated code formatter that aims to enforce consistent code formatting across projects. It supports various programming languages, including JavaScript, TypeScript, HTML, CSS, and more. Unlike ESLint, which focuses on code analysis and style rules, Prettier's primary goal is to format the code automatically, ensuring consistent indentation, line breaks, and other formatting conventions. It can be integrated into development workflows and code editors for seamless code formatting.

## **Tailwind CSS**
Tailwind CSS is a utility-first CSS framework that provides a set of low-level utility classes that can be combined to build custom user interfaces. It takes a different approach compared to traditional CSS frameworks like Bootstrap by providing a highly configurable set of utility classes instead of predefined components. This allows developers to rapidly build UIs without writing custom CSS, as the utility classes can be directly applied to HTML elements. Tailwind CSS is known for its flexibility and customization options, making it popular among front-end developers.
Configure Tailwind CSS in react.
- Install Tailwind CSS with the command:
`npm install -D tailwindcss`
- Create "tailwind.config.js" inside the project with the command:
`npx tailwindcss init`
- Add all the paths of your template files in tailwind.config.js by adding: "./src/**/*.{html,js}" at content: [],
- Add in your main CSS file:

`@tailwind base;`

`@tailwind components;`

`@tailwind utilities;`
- Start the Tailwind CLI build process:
`npx tailwindcss -i ./src/input.css -o ./dist/output.css --watch`