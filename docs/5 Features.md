# Other TypeScript Features

**What are Utility Types and Type Operators?**
TypeScript provides powerful tools for working with and transforming types. The `keyof` operator lets you extract keys from types, index signatures let you define flexible object shapes, mapped types let you transform existing types, and built-in utility types offer common type transformations out of the box.

## `keyof` Operator

The `keyof` operator extracts the keys of a type or interface as a union of string literal types. It allows you to write type-safe code when working with object properties dynamically.

### Basic Usage

```typescript
interface User {
  id: number;
  name: string;
  age: number;
}

type UserKeys = keyof User; // "id" | "name" | "age"
```

`UserKeys` becomes a union of all property names of `User`.

### Using `keyof` with Objects

You can use `keyof` together with `typeof` to extract keys from an object literal:

```typescript
const book = {
  title: "A",
  author: "B",
  pages: 200,
};

type BookKeys = keyof typeof book; // "title" | "author" | "pages"
```

This ensures only valid keys can be used when accessing properties:

```typescript
function getValue(key: BookKeys) {
  return book[key];
}

getValue("title"); // Works
getValue("pages"); // Works
// getValue("price"); // Error
```

## Index Signatures

An index signature allows you to define types for objects when you do not know the exact property names, but you do know the shape of the values.

```typescript
interface StringMap {
  [key: string]: string;
}

const userSettings: StringMap = {
  theme: "dark",
  language: "en",
  country: "EG",
};
```

### How It Works

- `[key: string]` means the object can have any number of string keys.
- The value of each key must be a string.

Index signatures are useful for dictionaries, dynamic objects, or when working with flexible APIs.

## Mapped Types

Mapped types transform existing types by iterating over their keys, usually using `keyof` and index signatures together.

### Example: Making All Properties Optional

```typescript
type PartialMapping<T> = {
  [Key in keyof T]?: T[Key];
};
```

Usage:

```typescript
interface User {
  id: number;
  name: string;
  age: number;
}

const partialUser: PartialMapping<User> = {
  name: "Ali",
};
```

### Example: Making All Properties Readonly

```typescript
type ReadonlyMapping<T> = {
  readonly [Key in keyof T]: T[Key];
};
```

### Example: Mapping to New Types

```typescript
type BooleanMapping<T> = {
  [Key in keyof T]: boolean;
};
```

## Built-in Utility Types

TypeScript provides several built-in utility types that help transform and work with existing types more efficiently. They are commonly used in real-world applications and rely heavily on generics, `keyof`, and mapped types.

### `Partial<T>`

Makes all properties optional.

```typescript
interface User {
  id: number;
  name: string;
  age: number;
}

type PartialUser = Partial<User>;

/*
{
  id?: number;
  name?: string;
  age?: number;
}
*/
```

### `Required<T>`

Makes all optional properties required.

```typescript
interface Settings {
  theme?: string;
  lang?: string;
}

type FullSettings = Required<Settings>;
```

### `Readonly<T>`

Makes all properties read-only.

```typescript
type ReadonlyUser = Readonly<User>;
```

### `Pick<T, K>`

Creates a new type by picking selected properties from another type.

```typescript
type UserBasicInfo = Pick<User, "id" | "name">;

/*
{
  id: number;
  name: string;
}
*/
```

### `Omit<T, K>`

Creates a new type by removing specific properties from another type.

```typescript
type UserWithoutAge = Omit<User, "age">;

/*
{
  id: number;
  name: string;
}
*/
```

### `Exclude<T, U>`

Removes from `T` any type that is assignable to `U`.

```typescript
type Status = "success" | "error" | "loading";

type NonErrorStatus = Exclude<Status, "error">;
// "success" | "loading"
```

### `Extract<T, U>`

Keeps only the types from `T` that are assignable to `U`.

```typescript
type OnlyError = Extract<Status, "error">;
// "error"
```

For the full list of utility types, see the official TypeScript documentation:

[https://www.typescriptlang.org/docs/handbook/utility-types.html](https://www.typescriptlang.org/docs/handbook/utility-types.html)
