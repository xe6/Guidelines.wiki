# Rust lang features passthrough

## Structs

**Destructuring**

Works the same way as in JS. Syntax is ```..```
```rust
struct User {
    username: String,
    email: String,
    sign_in_count: u64,
    active: bool,
}

let user1 = User {
    email: String::from("someone@xample.com"),
    username: String::from("someusername123"),
    active: true,
    sign_in_count: 1,
};

let user2 = User {
    email: String::from("another@example.com"),
    username: String::from("someanotherusername228"),
    ..user1 // active: true, sign_in_count: 1. Destructing user1 props here.
}


```

------------

**Tuple structs**
```rust
struct Color(i32, i32, i32);
struct Point(i32, i32, i32);

let black = Color(0, 0, 0);
let origin = Point(0, 0, 0);
```

-------------

**Unit-Like structs**

Empty tuple structs. Can be used as a trait-marker.
```rust
struct Collectable();
```

> Structs may have reference types (&) but in this case lifetime parameter must be specified.

------------

**Print struct**
To print structs - use ```#[derive(Debug)]``` and debug trait in println! macro.

```rust
#[derive(Debug)]
struct Rectangle {
    width: u32,
    height: u32,
}

fn main() {
    let rect1 = Rectangle { width: 30, height: 50 };
    println!("rect1 is {:?}", rect1);
}
```

---------------

**Struct methods**
```rust
struct Point {
    x: f64,
    y: f64,
}

impl Point {
    fn distance(&self, other: &Point) -> f64 {
        let x_squared = f64::powi(other.x - self.x, 2);
        let y_squared = f64::powi(other.y - self.y, 2);
        
        f64::sqrt(x_squared + y_squared)
    }
}
let p1 = Point { x: 0.0, y: 0.0 };
let p2 = Point { x: 5.0, y: 6.5 };
println!("Distance between p1 and p2 is {}", p1.distance(&p2));
```

> First argument in struct methods is always self. Depending on its type compiler behaves differently. Always declare proper self type.

Types of self

* Reading (&self)
* Mutating (&mut self)
* Consuming (self)

----------

**Static struct methods**

Simply don't specify the ```self``` argument. You can call static methods via ```::``` operator.

```rust
impl Rectangle {
    fn static_method() {
        println!("I am static method!");
    }
}

Rectangle::static_method();
```

> It is possible to use multiple impl blocks for the same struct

-------------

## Enums

**Defining an enum**

```rust
enum IpAddrKind {
    V4,
    V6,
}

let four = IpAddrKind::V4;
let six = IpAddrKind::V6;
```

**Use enum in struct**

```rust
struct IpAddr {
    kind: IpAddrKind,
    address: String,
}

let home = IpAddr {
    kind: IpAddrKind::V4,
    address: String::from("127.0.0.1"),
};
```

**Use complex enums**

- You can associate some values to enum items.

```rust
enum IpAddr {
    V4(String),
    V6(String),
}

let home = IpAddr::V4(String::from("127.0.0.1"));
```

- Enums can have different associative items for each item

```rust
enum IpAddr {
    V4(u8, u8, u8, u8),
    V6(String),
}

let home = IpAddr::V4(127, 0, 0, 1);
let loopback = IpAddr::V6(String::from("::1"));
```

- Example of complex enum

```rust
enum Message {
    Quit,
    Move { x: i32, y: i32 },
    Write(String),
    ChangeColor(i32, i32, i32),
}
```

---------------

**Option enum**

Option enum is a "value exists or it does not exist" representation. Null concept alternative.

```rust
enum Option<T> {
    Some(T),
    None,
}
```

> Option enum stuff is included in predule

```rust
let some_number = Some(5);
let absent_number: Option<i32> = None;
```

Everywhere where the type of variable isn't ```Option<T>``` it is safe to assume that the variable **cannot** be null.

--------------

**Use ```match``` control flow with enums**

```rust
enum Coin {
    Penny,
    Nickel,
    Dime,
    Quarter,
}

fn value_in_cents(coin: Coin) -> u8 {
    match coin {
        Coin::Penny => 1,
        Coin::Nickel => 5,
        Coin::Dime => 10,
        Coin::Quarter => 25,
    }
}
```

------------

**if let construct**

Instead of using ```match``` when we need to handle only one specific scenario - use ```if let``` construct.

```rust
let some_u8_value = Some(0u8);
if let Some(3) = some_u8_value {
    println!("three");
}
```

> Note that if let does not check all options exhastively. It works only if left side matches right side and ignores (does nothing) in any other cases.

> You can add an else block (_ analogue).

------------



