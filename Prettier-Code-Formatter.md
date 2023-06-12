![image](https://github.com/SoftDevIII/isc-03-hermes/assets/100800696/36e5c118-bef0-4cc2-857d-329f5ecbcd90)

## What is it? 
It is a code formatter, compatible with many languages, with support for: 
* JavaScript (including experimental functions) 
* JSX 
* Angular 
* Vue 
* Flow 
* TypeScript 
* CSS, Less and SCSS 
* HTML 
* Ember/Handlebars 
* JSON 
* GraphQL 
* Markdown, including GFM and MDX 
* YAML 

It integrates with most editors and helps us to tidy up our code to make it more readable and consistent. 
It helps us to arrange our code so that it is easier to read(readable) and consistent. It is designed to automatically format code according to a predefined set of rules. 
It removes all original styling* and ensures that all code outputted conforms to a consistent style. It takes code and reprints it from scratch taking line length into account.
**For example:**
`foo(arg1, arg2, arg3, arg4);`

It fits on a single line, so it will stay as it is. However, if we encounter this situation:

`foo(reallyLongArg(), omgSoManyParameters(), IShouldRefactorThis(), isThereSeriouslyAnotherOne());`

Our previous format for calling the function breaks because this is too long. 
Prettier is going to do the painstaking work of reprinting it like this for us:

`foo(`

  `reallyLongArg(),`

  `omgSoManyParameters(),`

  `IShouldRefactorThis(),`

  `isThereSeriouslyAnotherOne()`

`);`

## How to use it? 
* Install Prettier globally or locally within your project using a package manager such as npm or Yarn with the following commands:

`npm install --save-dev --save-exact prettier`

`yarn add --dev --exact prettier`

* Configure Prettier by creating a .prettierrc file in the root of your project or by adding Prettier configuration options to your package.json file. 
See the following command:

`echo {}> .prettierrc.json`

Add a .prettierignore to let your editor know which files not to touch, as well as to be able to run prettier. 

**For example:**

`# Ignore artifacts:`

`build`

`coverage`

* Run Prettier using the CLI or enable automatic formatting in your code editor. 
See the following commands:
`npx prettier --write .`

`yarn prettier --write .`

`--check` is like `--write`, but only checks that the files are already formatted, instead of overwriting them.

For more detailed instructions, including installation and configuration examples, please refer to Prettier's official documentation.

[Prettier's official documentation](https://prettier.io/docs/en/index.html)

Source that may be useful to you:

[How to format code with Prettier in Visual Studio Code](https://www.digitalocean.com/community/tutorials/how-to-format-code-with-prettier-in-visual-studio-code-es)