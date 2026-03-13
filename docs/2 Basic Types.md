# Basic Types in TypeScript

TypeScript provides several built-in types to help you define the shape of your data. Here are some of the most commonly used basic types:

```typescript
let age: number = 5;
let color: string = "Blue";
let isDone: boolean = false;
let array: number[] = [1, 2, 3];
let tuple: [string, number] = ["Hello", 10]; // Fixed number of elements
let union: number | string = "Hello"; // Can be either number or string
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

console.log(`My size is: ${mySize}`); // My size is: Medium
```

## Functions in TypeScript

Functions in TypeScript can have typed parameters and return types, which helps catch errors during development. Here are some examples of how to define functions with types:

```typescript
// A function that returns a number
function add(a: number, b: number): number {
  return a + b;
}

// A function that doesn't return any value
function greet(name: string): void {
  console.log(`Hello, ${name}!`);
}
```

## Objects in TypeScript

In TypeScript, you can define the shape of an object using interfaces or type aliases. This allows you to specify the types of properties that an object should have. Here is an example:

```typescript
type User = {
  name: string;
  email: string;
  age?: number; // Optional property
};

const alice: User = {
  name: "Alice",
  email: "alice@example.com",
  age: 25,
};

const bob: User = {
  name: "Bob",
  email: "bob@example.com",
};
```

## Intersection Types in TypeScript

Intersection types in TypeScript allow you to combine multiple types into one. This means that an object of an intersection type must satisfy all the combined types. Intersection types are created using the `&` operator. Here is an example:

```typescript
type Details = {
  title: string;
  description: string;
};

type Author = {
  author: string;
  country: string;
};

type Book = Details & Author; // Intersection Type

const myBook: Book = {
  title: "The TypeScript Handbook",
  description: "A comprehensive guide to TypeScript.",
  author: "John Doe",
  country: "USA",
};
```

## Literal Types in TypeScript

Literal types in TypeScript allow you to specify exact values that a variable can hold. This is useful for defining a variable that can only take on a limited set of values. Here is an example:

```typescript
type Language = "Arabic" | "English" | "Spanish"; // Literal Types

const myLanguage: Language = "English"; // Valid
const anotherLanguage: Language = "French"; // Error: Type '"French"' is not assignable to type 'Language'.
```

## `unknown` Type in TypeScript

The `unknown` type in TypeScript is a type-safe counterpart to the `any` type. It represents any value, but unlike `any`, you cannot perform operations on an `unknown` type without first performing some type of checking or assertion. This makes `unknown` a safer choice when you want to accept any value but still want to enforce type safety. Here is an example:

```typescript
function checkTypes1(input: any): void {
  input.toUpperCase(); // This will cause a runtime error if input is not a string
  input.toFixed(); // This will cause a runtime error if input is not a number
}

function checkTypes2(input: unknown): void {
  input.toUpperCase(); // Error: Object is of type 'unknown'.
  input.toFixed(); // Error: Object is of type 'unknown'.
}

function checkTypes3(input: unknown): void {
  switch (typeof input) {
    case "string":
      input.toUpperCase(); // Safe to call string methods
      break;
    case "number":
      input.toFixed(); // Safe to call number methods
      break;
  }
}
```

## `never` Type in TypeScript

The `never` type in TypeScript represents values that never occur. It is used to indicate that a function does not return a value or that a variable can never have a value. Common scenarios where `never` is used include functions that always throw an error or functions that have infinite loops. Here are some examples:

```typescript
function throwError(message: string): never {
  throw new Error(message);
}

function infiniteLoop(): never {
  while (true) {
    // Infinite loop
  }
}
```
