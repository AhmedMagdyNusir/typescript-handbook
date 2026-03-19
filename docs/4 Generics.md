# Generics in TypeScript

**What are Generics?**
Generics allow you to create **reusable**, **type-safe**, and **flexible** components. They let you write code that works with **multiple types** while still preserving strict type checking. Generics use type parameters like `<T>` as placeholders for actual types.

## Generic Functions

A generic function lets you pass a type as a parameter so the function works with different data types while keeping type safety.

### Example: Generic Identity Function

```typescript
function identity<T>(value: T): T {
  return value;
}

const n = identity<number>(123); // T = number
const s = identity("Hello"); // T = string (inferred)
```

## Generic Classes

Generic classes work the same way as generic functions. They allow the class to operate on different types while keeping type safety.

### Example: Generic Storage Class

```typescript
class Box<T> {
  private content: T;

  constructor(value: T) {
    this.content = value;
  }

  public getContent(): T {
    return this.content;
  }
}

const numberBox = new Box<number>(100);
const stringBox = new Box<string>("Hello");
```

## Generic Interfaces

Interfaces can also use generics to define flexible shapes.

```typescript
interface ApiResponse<T> {
  data: T;
  success: boolean;
}

const userResponse: ApiResponse<{ id: number; name: string }> = {
  data: { id: 1, name: "Ali" },
  success: true,
};
```

Here is another example that uses a generic interface with a custom type:

```typescript
interface Product<T> {
  item: T;
  price: number;
}

type Book = {
  title: string;
  author: string;
  pages: number;
};

const bookProduct: Product<Book> = {
  item: {
    title: "TypeScript Handbook",
    author: "John Doe",
    pages: 250,
  },
  price: 29.99,
};
```

## Generic Constraints

Sometimes you want a generic type to accept only specific types. You can restrict a generic type parameter using the `extends` keyword. Constraints ensure that the passed type matches certain rules, improving type safety and preventing invalid usage.

### Example: Restricting to Primitive Types

```typescript
function echo<T extends string | number>(value: T): T {
  return value;
}

echo("Hello"); // Works
echo(123); // Works
// echo(true); // Error: boolean is not allowed
```

### Example: Restricting to Types with Length

```typescript
function getLength<T extends { length: number }>(item: T): number {
  return item.length;
}

getLength("Ali"); // Works (string has length)
getLength([1, 2, 3]); // Works (array has length)
// getLength(123); // Error: number has no length property
```

### Example: Restricting to a Specific Interface

```typescript
interface Identifiable {
  id: number;
}

function printId<T extends Identifiable>(obj: T): void {
  console.log(obj.id);
}

printId({ id: 10, name: "Ali" }); // Works
// printId({ name: "Ali" }); // Error: missing id
```
