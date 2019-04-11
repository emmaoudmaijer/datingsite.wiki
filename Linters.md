# Linting

## What is linting: 

* Linting is the process of running a program that will analyse code for potential errors.
* Linting is the process of checking the source code for Programmatic as well as Stylistic errors. This is most helpful in identifying some common and uncommon mistakes that are made during coding.
* A Lint or a Linter is a program that supports linting (verifying code quality). They are available for most languages like JavaScript, CSS, HTML, Python, etc. (stackoverflow).

## Extensions:

* Beautify: Beautify JavaScript, HTML and CSS.
* ESLint: A pluggable and configurable linter tool for identifying and reporting on patterns in JavaScript.
* Markdownlint: Markdown linting and style checking for Visual Studio Code.
* Debugger for Chrome: Debug your JavaScript code in the Chrome browser, or any other target that supports the Chrome Debugger protocol.
* Vscode-icons: Icons for Visual Studio Code.
IntelliSense for CSS class names in HTML: CSS class name completion for the HTML class attribute based on the definitions found in your workspace.
* JavaScript (ES6) code snippets: Code snippets for JavaScript in ES6 syntax.
* NPM:This extention supports running npm scripts defined in the package.json file and validating the installed modules against the dependencies defined in the package.json.
* Atom one light: Light color theme.
* Dark mode: Dark color theme.

## Difference between stylistic errors and syntax errors:

Stylistic errors are small errors, for example if you're forgetting a ;. You're program keeps working if you make this kind of mistake.

Syntax errors are bigger errors. For example, if you write **va** while it must be **var**. If you have this type of error you're program stops running.

## My linter:
I chose Eslint for my own project. I was already a little bit familiar with this and there were good reviews about it.

Linting tools like ESLint allow developers to discover problems with their JavaScript code without executing it.
The primary reason ESLint was created was to allow developers to create their own linting rules. ESLint is designed to have all rules completely pluggable. You can easy install Eslint via npm packages.

### What is good about Eslint:

* Rule API is used both by bundled and custom rules.
* Additional rules and formatters can be specified at runtime.
* Rules and formatters don't have to be bundled to be used

* Every rule can be turned off or on.
* Every rule can be set to a warning or error individually

* ESLint does not promote any particular coding style
* Any bundled rules are generalizable

## My rules

```
"eslintConfig": {
  "env": {
    "browser": true,
    "commonjs": true,
    "es6": true,
    "node": true
  },
  "extends": "eslint:recommended",
  "parserOptions": {
    "ecmaVersion": 2018
  },
  "rules": {
    "indent": [
      "error",
      "tab"
    ],
    "linebreak-style": [
      "error",
      "unix"
    ],
    "quotes": [
      "error",
      "single"
    ],
    "no-var": "error"
  }
 }
}
```