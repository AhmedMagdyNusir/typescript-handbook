# Decorators in TypeScript

**What are Decorators?**
Decorators are a special kind of declaration that can be attached to classes, methods, properties, or parameters. They provide a way to add metadata or modify behavior using a declarative syntax. Decorators are an experimental feature and must be enabled in your TypeScript configuration. They execute at class definition time, not when instances are created.

## Enabling Decorators

To use decorators, enable the `experimentalDecorators` option in your `tsconfig.json`:

```json
{
  "compilerOptions": {
    "experimentalDecorators": true
  }
}
```

## Class Decorators

A class decorator is applied to a class constructor. It receives the constructor function as its parameter and can modify the class or add properties to its prototype.

```typescript
function Controller(constructor: Function) {
  console.log(`Controller decorator applied to: ${constructor.name}`);
  // We can add properties and methods to the class prototype
  constructor.prototype.isController = true;
  constructor.prototype.endpoint = "/api/auth";
  constructor.prototype.login = () => console.log("Logging in...");
}
```

```typescript
@Controller
class Auth {}

const authInstance = new Auth();

// @ts-ignore
console.log(authInstance.isController); // true

// @ts-ignore
console.log(authInstance.endpoint); // '/api/auth'

// @ts-ignore
authInstance.login(); // 'Logging in...'
```

## Decorator Factories

A decorator factory is a function that returns a decorator. This allows you to pass parameters to customize the decorator's behavior.

```typescript
function Controller(endpoint: string) {
  return function (constructor: Function) {
    console.log(`Controller decorator applied to: ${constructor.name}`);
    constructor.prototype.endpoint = endpoint;
    constructor.prototype.getEndpoint = function () {
      return this.endpoint;
    };
  };
}
```

```typescript
@Controller("/api/auth")
class Auth {}

@Controller("/api/books")
class Books {}

const authInstance = new Auth();
const booksInstance = new Books();

// @ts-ignore
console.log(authInstance.getEndpoint()); // '/api/auth'

// @ts-ignore
console.log(booksInstance.getEndpoint()); // '/api/books'
```

## Decorator Composition

You can apply multiple decorators to a single target. They are evaluated in a bottom-up order, meaning the decorator closest to the target runs first.

```typescript
function First() {
  return function (constructor: Function) {
    console.log("First decorator executed");
  };
}

function Second() {
  return function (constructor: Function) {
    console.log("Second decorator executed");
  };
}
```

```typescript
@First()
@Second()
class Sample {}

// Output:
// Second decorator executed
// First decorator executed

// Decorators are applied in a bottom-up manner.
```

## Method Decorators

A method decorator is applied to a method. It receives three parameters: the class prototype, the method name, and the property descriptor. You can use the descriptor to modify the method's behavior.

```typescript
function Logger(
  classPrototype: Object,
  methodName: string,
  descriptor: PropertyDescriptor,
) {
  console.log({
    classPrototype, // i.e. { constructor: [class Sample], greet: [Function: greet] }
    methodName, // i.e. 'greet'
    descriptor, // i.e. { value: [Function: greet], writable: true, enumerable: false, configurable: true }
  });

  // We can modify the method behavior here
  const originalMethod = descriptor.value;
  descriptor.value = function () {
    console.log(`Method ${methodName} is called`);
    originalMethod.apply(this);
  };
}
```

```typescript
class Sample {
  @Logger
  greet() {
    console.log("Hello, World!");
  }
}

const sampleInstance = new Sample();
sampleInstance.greet();

// Output:
// Method greet is called
// Hello, World!
```

## Property Decorators

A property decorator is applied to a property. It receives the class prototype and the property name. Property decorators cannot modify property values or behavior directly; they are primarily used for metadata or side effects during class definition.

```typescript
function Logger(classPrototype: Object, propertyName: string) {
  console.log({ classPrototype, propertyName });
}
```

```typescript
class Sample {
  @Logger
  name: string;
  constructor(name: string) {
    this.name = name;
  }
}

// Output during class definition:
// { classPrototype: { constructor: [class Sample] }, propertyName: 'name' }

// Property decorators cannot modify property values or behavior directly.
// They are primarily used for metadata or side effects during class definition.
```

## Parameter Decorators

A parameter decorator is applied to a method parameter. It receives three parameters: the class prototype, the method name, and the index of the parameter in the method's parameter list.

```typescript
function Http(
  classPrototype: Object,
  methodName: string,
  parameterIndex: number,
) {
  console.log({ classPrototype, methodName, parameterIndex });

  switch (parameterIndex) {
    case 0:
      console.log("This is the request object");
      break;
    case 1:
      console.log("This is the response object");
      break;
  }
}
```

```typescript
class MyController {
  getData(@Http req: Object, res: Object) {
    console.log(req, res);
  }
}
```

**Note:** Parameter decorators are often used together with method decorators to access the metadata about which parameters were decorated.
