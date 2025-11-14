# TypeScript Handbook

## Introduction

**What is TypeScript?**
TypeScript is a strongly typed, superset of JavaScript that adds static typing and additional language features. It compiles down to plain JavaScript, which means it works anywhere JavaScript works—browsers, Node.js, and more. Its main goal is to make development more predictable and easier to maintain.

**How TypeScript Works?**
TypeScript introduces a type system on top of JavaScript’s syntax. Developers write `.ts` files where they can define types for variables, functions, and objects. The TypeScript compiler `tsc` then checks for type errors during development and outputs standard JavaScript, ensuring the final code runs normally.

**Why Use TypeScript?**
Using TypeScript helps catch errors early before the code runs, reducing bugs and improving reliability. It also enhances developer productivity by enabling better autocomplete, code navigation, and refactoring tools. For larger projects or teams, TypeScript provides structure and consistency, making the codebase easier to scale and maintain.

## Installation

To install TypeScript, you need to have Node.js and npm (Node Package Manager) installed on your machine. Once you have them set up, you can install TypeScript globally using the following command:

```bash
npm install -g typescript
```

This command installs the TypeScript compiler `tsc` globally, allowing you to use it from any directory on your system. You can verify the installation by checking the TypeScript version:

```bash
tsc --version
```

### Getting Started

Follow these steps to create and run your first TypeScript program:

**1. Create a TypeScript file and write code**

Create a new file called `index.ts` and add the following code:

```typescript
let message: string = "Hello!";
console.log(message);
```

**2. Compile to JavaScript**

Use the TypeScript compiler to convert your `.ts` file into JavaScript:

```bash
tsc index.ts
```

This generates an `index.js` file in the same directory containing the compiled JavaScript code.

**3. Run the program**

Execute the compiled JavaScript file using Node.js:

```bash
node index.js
```

You should see the output: `Hello!`

## Configuration

TypeScript projects can be configured using a `tsconfig.json` file. Run the following command in your project directory:

```bash
tsc --init
```

This creates a `tsconfig.json` file with default settings. This file specifies the root files and compiler options required to compile the project. Take a look at the generated `tsconfig.json` file as an example.

Run this command to compile the entire project based on the configuration:

```bash
tsc
```

## Basic Types in TypeScript

TypeScript provides several built-in types to help you define the shape of your data. Here are some of the most commonly used basic types:

```typescript
let age: number = 5;
let color: string = "blue";
let isDone: boolean = false;
let array: number[] = [1, 2, 3];
let tuple: [string, number] = ["hello", 10];
let notSure: any = 10; // It can be changed to any other type
```

## Arrays in TypeScript

In TypeScript, arrays can be defined in two primary ways: using the array type notation (`type[]`) or using the generic array type (`Array<type>`). Here are some examples:

```typescript
let arrayOfNumbers: number[] = [1, 2, 3, 4, 5];

let arrayOfStrings: string[] = ["apple", "banana", "cherry"];

let arrayOfNumbersOrStrings: (number | string)[] = [1, "two", 3, "four"];

let arrayOfNumberOrArrayOfStrings: number[] | string[] = [1, 2, 3]; // NOT BOTH

let arrayOfAny: any[] = [1, "two", true, { key: "value" }];
```

## Tuples in TypeScript

Tuples in TypeScript are a special type of array that allows you to define **an array with a fixed number of elements**, where each element can have a different type. Tuples are useful when you want to represent a collection of values with known types and order. Here is an example:

```typescript
// Defining a tuple with two elements: a string and a number
let tupleExample: [string, number] = ["Hello", 42];
```

## Enums in TypeScript

Enums in TypeScript are a way to define a set of **named constants**. They can be used to represent a collection of related values in a more readable and maintainable way. TypeScript supports both numeric and string enums. Here is an example:

```typescript
enum Size {
  S = "Small",
  M = "Medium",
  L = "Large",
}

const mySize: Size = Size.M;

console.log(`My size is: ${mySize}`);
```
