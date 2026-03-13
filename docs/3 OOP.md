# OOP in TypeScript

Object-Oriented Programming (OOP) organizes code around objects that combine data and behavior. TypeScript supports OOP through classes, which define properties and methods. The following example shows a simple class with typed properties, a constructor, and methods:

```typescript
class Account {
  // We define properties with their types
  public readonly id: number;
  public name: string;
  private balance: number;

  // Constructor to initialize the properties
  constructor(id: number, name: string, balance: number) {
    this.id = id;
    this.name = name;
    this.balance = balance;
  }

  public deposit(amount: number): void {
    this.balance += amount;
  }

  public getBalance(): number {
    return this.balance;
  }
}

const aliAccount = new Account(1, "Ali", 0);

aliAccount.deposit(1000);

console.log(aliAccount.name); // Output: Ali

console.log(aliAccount.balance); // Error: Property 'balance' is private and only accessible within class 'Account'.

console.log(aliAccount.getBalance()); // Output: 1000

console.log(aliAccount instanceof Account); // Output: true
```

## Encapsulation

Encapsulation is the practice of **restricting direct access to an object's internal data** and exposing controlled access through methods. This allows you to add validation or other logic if needed. The `balance` property and the `getBalance` method in the previous class are an example. In TypeScript, this is done using access modifiers.

### Access Modifiers

- `public`: Properties are accessible from anywhere. This is the default modifier.
- `private`: Properties are accessible only within the class they are defined.
- `protected`: Properties are accessible within the class and its subclasses.

The `readonly` modifier makes a property immutable after its initial assignment. It can only be assigned a value during declaration or within the constructor of the class.

### Parameter Properties Syntax

You can define and initialize properties directly in the constructor using parameter properties:

```typescript
class Account {
  constructor(
    public readonly id: number,
    public name: string,
    private balance: number,
  ) {}

  public deposit(amount: number): void {
    this.balance += amount;
  }

  public getBalance(): number {
    return this.balance;
  }
}
```

For optional properties, define them as class properties first and then initialize them in the constructor:

```typescript
class Account {
  public classification?: string;

  constructor(
    public readonly id: number,
    public name: string,
    private balance: number,
    classification?: string,
  ) {
    if (classification) this.classification = classification;
  }
}
```

### Static Members

Static members are accessed on the class itself, not on an instance.

```typescript
class Account {
  private static accountCount: number = 0;

  constructor(
    public readonly id: number,
    public name: string,
    private balance: number,
  ) {
    Account.accountCount++;
  }

  public static getAccountCount(): number {
    return Account.accountCount;
  }
}

const account1 = new Account(1, "Ali", 1000);
const account2 = new Account(2, "Sara", 2000);
const account3 = new Account(3, "John", 3000);

console.log(Account.getAccountCount()); // Output: 3
```

## Inheritance

Inheritance lets you create a class as a specialized version of another class (the base class). Use the `extends` keyword to inherit from a base class.

```typescript
class Employee {
  constructor(
    public name: string,
    public age: number,
  ) {}

  public work(): void {
    console.log(`${this.name} is working.`);
  }
}

// We can inherit from Employee class using `extends` keyword

class Manager extends Employee {
  constructor(
    name: string,
    age: number,
    public permissions: string,
  ) {
    super(name, age); // `super()` calls the parent constructor
    this.permissions = permissions;
  }

  public plan(): void {
    console.log(`${this.name} is planning.`);
  }
}

const manager = new Manager("Ali", 38, "A");
```

### Constructor Parameters in Child Classes

In the constructor of the child class (e.g. `Manager`):

- Parameters that belong to the parent (such as `name` and `age`) are normal parameters.
- New properties (such as `permissions`) must be declared with an access modifier (`public`, `private`, or `protected`).

### Inherited Constructor

If you do not define a constructor in the child class, it inherits the parent's constructor and the same parameters.

```typescript
class Manager extends Employee {
  public plan(): void {
    console.log(`${this.name} is planning.`);
  }
}

const manager = new Manager("Ali", 38);
```

## Polymorphism

Polymorphism is the ability to treat objects of different types in a similar way. In practice, a child class can override a parent method so that the same method name behaves differently depending on the type.

```typescript
class Animal {
  constructor(public name: string) {}

  public makeSound() {
    console.log("Generic Animal Sound");
  }
}

class Dog extends Animal {
  // Overriding the parent method
  public override makeSound() {
    console.log("Woof Woof");
  }
}

const myAnimal = new Animal("myAnimal");
const myDog = new Dog("myDog");

myAnimal.makeSound(); // Generic Animal Sound
myDog.makeSound(); // Woof Woof
```

## Abstraction

Abstraction means **hiding unnecessary implementation details and exposing only the essential interface**. It focuses on _what_ an object does, not _how_ it does it. You can apply it using classes, interfaces, methods, or modules—it is a general programming concept.

### Abstract Classes and Methods

```typescript
abstract class Payment {
  abstract pay(): void;
}

// In abstract classes,
// - we can have constructor normally
// - we can have implemented methods normally
// - we can have unimplemented methods (abstract methods)

// const payment = new Payment(); // We cannot create an instance of an abstract class

// Abstract methods can be defined only in abstract classes
// Abstract methods do not have a body/implementation in the abstract class
// Abstract methods must be overrided and implemented in the child classes

class PaymentWithUSD extends Payment {
  public override pay() {
    console.log("Paying with USD..");
  }
}

class PaymentWithEuro extends Payment {
  public override pay() {
    console.log("Paying with Euro..");
  }
}
```

### Abstraction vs. `abstract` Classes

- **Abstraction (concept):** A high-level idea used to simplify complexity by exposing only what is needed.
- **`abstract` classes/methods (feature):** A specific OOP tool in TypeScript that _forces_ subclasses to implement certain behaviors.

The `abstract` keyword **helps apply the concept of abstraction**, but it is **not the concept itself**. Abstraction exists in any programming paradigm, while `abstract` classes are one mechanism provided by OOP languages.

### Interfaces

Interfaces in TypeScript define the **shape or structure** of an object. They describe **what properties and methods a class or object should have**—without providing any implementation. Interfaces are purely **type-level constructs**; they disappear at runtime and exist only for type checking.

#### Basic Interface Example

```typescript
interface Vehicle {
  brand: string;
  move(): void;
}

class Car implements Vehicle {
  constructor(public brand: string) {}
  public move(): void {
    console.log(`${this.brand} is moving.`);
  }
}

const car = new Car("Toyota");
car.move();
```

#### Multiple Interfaces Example

A class can implement **multiple** interfaces (unlike class inheritance, which allows only one parent).

```typescript
interface Drivable {
  drive(): void;
}

interface Flyable {
  fly(): void;
}

class FlyingCar implements Drivable, Flyable {
  drive() {
    console.log("Driving...");
  }

  fly() {
    console.log("Flying...");
  }
}
```

#### Interfaces Extending Other Interfaces

Interfaces can extend other interfaces, so you can build more complex shapes from smaller ones.

```typescript
interface Person {
  name: string;
}

interface Employee extends Person {
  salary: number;
}

class Manager implements Employee {
  constructor(
    public name: string,
    public salary: number,
  ) {}
}
```

**Important:** Interfaces can extend other interfaces. Classes cannot extend interfaces; they **implement** them.

### Interfaces vs. Abstract Classes

Interfaces and abstract classes are similar in some ways but serve different purposes.

#### 1. Nature

- **Interface** → Only a **contract/shape**. No implementation. Exists only at compile time.
- **Abstract class** → A real class with actual code and abstract methods.

#### 2. Implementation

- A class can **implement multiple interfaces**.
- A class can **extend only one abstract class**.

#### 3. Members

- Interfaces can define properties and method signatures. They cannot contain constructors, method bodies, or access modifiers (except `readonly`).
- Abstract classes can define constructors, implemented methods, abstract methods, access modifiers (`private`, `protected`, `public`), and fields with initial values.
