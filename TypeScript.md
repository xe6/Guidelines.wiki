# Typescript

### Static vs Dynamic Typing in JS

Pros of ***static*** typing
- Self-documented
- With extensions for IDE you are able to see how to use the function properly before even running it
- Less bugs in production due to the fact we catch issues related to typing early in dev environment

Cons of ***static*** typing
- Code is more complex
- You can write better tests against the static typing (good unit tests)
- Slower development process (extra dev step)

### Weak vs Strong typing

JavaScript is a dynamic language that is weakly typed
```javascript
var a = "somestring";
var lol = a + 7;
//lol => somestring7
```

___Weak typing implies implicit casting of the types. In the example above JS transpiler simply converts the 7 which is a number to a string since evaluated first argument of the operation is string and we cannot add number to a string. 7 becomes a character (string type) => "7" and JS concats two strings with each other.___

***Strongly*** typed languages will throw an error when such behavior is met.

### Alternatives to TypeScript
- Typescript
***Superset of JS***
***Has its own compiler***
***TS is based on the JS (it is not the separate unique language)***
- ReasonML
***Based on OCaml***
***Created by Facebook***
***Completely separate language from JS at all***
- Flow
***Static type checker***
***Uses babel as a compiler***
***Pre-built in create-react-app***
(Babel removes flow specific syntax in the code before deploying to prod)
- Elm
***See ReasonML***

### Installing TS
```bash
yarn global add typescript 
# OR
npm i -g typescript
```

###### Note: In case packages installed via ```yarn global``` cmd are not recognized, apply this solution to your shell:


You should add ```export PATH="$PATH:$(yarn global bin)"``` to your ```~/.bash_profile``` or whatever you use. It would solve the issue. 

### Auto-compiling TS & Project setup w/ TS implpementation
```bash
tsc --init
```
This will create ```.tsconfig.json``` file which is config file for TS.

To watch a file/set of files/folder, you may use ```tsc file.ts --watch```

### TypeScript Base Syntax
Typing:

```typescript
const sum = (a: number, b: number) => {
    return a + b;
}
```

### TypeScript Basic Types (w/o extending the original JS types)
```typescript
// Boolean
let bool: boolean = true;

// Number
let num: number = 666;

// String
let str: string = "Hello World!";
let temlatedStr: string = `Lol, this will also work even with number ${num}`;

// Array
let strArr: string[] = ["String", "AlsoString", "etc"];
// Array (alternate method)
let strArr2: Array<string> = ["This", "Is", "The", "Second", "Method", "Of", "Declaring", "Arrays"];

// Object
let obj: object = {
    key: "value"
};

// Null & Undefined
let meh: undefined = undefined;
let universe: null = null;
```

### TypeScript Extended Types (extending original JS)
```typescript
//============Extended Types (Not From Original JS)============//

// Tuple
let basket: [string, number];
basket = ["basketball", 5];

// Enum
enum Size {
    Small = 1,
    Medium = 2,
    Large = 3
}
let sizeName: string = Size[2];
console.log(sizeName); //Medium
let sizeNum: number = Size.Small;
console.log(sizeNum); //1

// Any - !!! BE CAREFUL !!!
let whatever: any = "any shit you can think of";
whatever = 5;
whatever = true;
whatever = Size.Small;
whatever = basket;

// Void
let sing = (): void => {
    console.log("lalala");
}

// Never
/* 
Never type is used to indicate the value that 
will never occur or return from a function. 

Example below neither has a return type nor a reachable point.
*/
let error = (): never => {
    throw new Error("Oops!");
}

// Interface
/* 
Interfaces are used as a custom types.
One can use either interface or type keyword.

Difference:
Interfaces create new name we can use anywhere.
Types do not create new name.

Interface keuword is more recommended over the type one.

Consider using Type for your React Component Props and State though.
*/
interface RobotArmy {
    count: number,
    type: string,
    magic: string
}

type RobotArmy2 = {
    count: number,
    type: string,
    magic: string
}

let fightRobotArmy = (robots: RobotArmy) => {
    console.log("FIGHT!");
} 

//--Exact same as above--//
let fightRobotArmy2 = (robots: {count: number, type: string, magic: string}) => {
    console.log("FIGHT!");
}

// Union
/*
Union operator in types allows us to define
several types which are acceptable for the
variable (it may be either first or second type).
*/
let confused: string | number;
confused = "Hello"; //works
confused = 5; //works
confused = true; //TSC will throw an error

```

### Type Assertion
***Type Assertion*** is re-defining TS compiler behavior.
Type Assertion is achieved via ```as``` keyword:

More on Type Assertion: [Type Assertion · TypeScript Deep Dive](https://basarat.gitbooks.io/typescript/docs/types/type-assertion.html)

```typescript
//==========================Type Assertion======================//
interface CatArmy {
    count: number,
    type: string,
    magic: string
}

//Dangerous!

let dog = {} as CatArmy;
dog.count;
```

Dog object ```dog = {}``` does not have a ```count``` prop, however, we are overriding the compiler behavior saying explicitly: Trust me, this is a CatArmy.

### Not obligatory props in the Interfaces
Defined as a ```?``` symbol after the property name which explicitly tells the compilet that this property may be or may not to be a part of an object.

```typescript
//Not obligatory interface props:
interface WealthyPerson {
    money: number,
    car: string,
    yacht?: string //May not have yacht
}
```

### Classes w/ TypeScript
Once can use access modificators of the class properties similar to ones in Java.

Access mod. defaults to ```public``` modificator by default. We can make it ```private```.

```typescript
// Class
class Animal {
    private sing: string = "lalalala";
    constructor(sound: string) {
        this.sing = sound;
    }

    greet(): string {
        return `Hello ${this.sing}`
    }
}

let lion = new Animal("RAAAWR");
console.log(lion.greet());
lion.sing; // Will result in TSC error since we are trying to access private property of a class
```

### Type Inferring

TSC is smart enough to understand types on its own and infer them for further usage within the same variable.

```typescript
let x = 4;
x = "hello"; // TSC will throw an error since x was assigned a number previously
```
