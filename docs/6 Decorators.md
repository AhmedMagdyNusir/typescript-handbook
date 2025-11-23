tsconfig.json

```json
"experimentalDecorators": true,
```

Class decorator

```ts
// A simple class decorator named 'Controller'. Its parameter should be of type 'Function'.
function Controller(constructor: Function) {
  // Decorator logic can be added here
  console.log(`Controller decorator applied to: ${constructor.name}`);
  // We can add properties and methods to the class prototype
  constructor.prototype.isController = true;
  constructor.prototype.endpoint = "/api/auth";
  constructor.prototype.login = () => console.log("Logging in...");
}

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

Decorator factory that accepts parameters

```ts
function Controller(endpoint: string) {
  return function (constructor: Function) {
    console.log(`Controller decorator applied to: ${constructor.name}`);
    constructor.prototype.endpoint = endpoint;
    constructor.prototype.getEndpoint = function () {
      return this.endpoint;
    };
  };
}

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

Decorator Composition

```ts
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

@First()
@Second()
class Sample {}

// Output:
// Second decorator executed
// First decorator executed

// Decorators are applied in a bottom-up manner.
```

Method Decorator

```ts
// First parameter should be of type 'Object' (the prototype of the class)
// Second parameter should be of type 'string' (the name of the method)
// Third parameter should be of type 'PropertyDescriptor' (the property descriptor of the method)
function Logger(
  classPrototype: Object,
  methodName: string,
  descriptor: PropertyDescriptor
) {
  console.log({
    classPrototype, // { constructor: [class Sample], greet: [Function: greet] }
    methodName, // 'greet'
    descriptor, // { value: [Function: greet], writable: true, enumerable: false, configurable: true }
  });

  // We can modify the method behavior here
  const originalMethod = descriptor.value;
  descriptor.value = function () {
    console.log(`Method ${methodName} is called`);
    originalMethod.apply(this);
  };
}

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

Property Decorator

```ts
// First parameter should be of type 'Object' (the prototype of the class)

function Logger(classPrototype: Object, propertyName: string) {
  console.log({ classPrototype, propertyName });
}

class Sample {
  @Logger
  name: string;
  constructor(name: string) {
    this.name = name;
  }
}

// Output during class definition:
// {
//   classPrototype: { constructor: [class Sample] },
//   propertyName: 'name'
// }

// Property decorators cannot modify property values or behavior directly.
// They are primarily used for metadata or side effects during class definition.
```

Parameter Decorator

```ts
// First parameter should be of type 'Object' (the prototype of the class)
// Second parameter should be of type 'string' (the name of the method)
// Third parameter should be of type 'number' (the index of the parameter in the method's parameter list)
function Http(
  classPrototype: Object,
  methodName: string,
  parameterIndex: number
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

class MyController {
  getData(@Http req: Object, res: Object) {
    console.log(req, res);
  }
}
```
