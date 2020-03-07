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

## Errors

There are two types of errors:

- panic
- result errors

Panic:

```rust
panic!("Program encountered unrecoverable error");
```

Result:

```rust
use std::fs::File;
use std::io::ErrorKind;

fn main() {
    let f = File::open("hello.txt");

    // Typical use-case would be handling result with a match statement.

    let f = match f {
        Ok(file) => file,
        Err(error) => match error.kind() {
            ErrorKind::NotFound => match File::create("hello.txt") {
                Ok(fc) => fc,
                Err(e) => panic!("Problem creating the file: {:?}", e),
            },
            other_error => panic!("Problem opening the file: {:?}", other_error),
        },
    };
}

```

> Usually a more concise way of handling these errors would be to use closures instead of nested **match** expressions. **Result** enum provides useful built-in methods for working with it. A more experienced Rust programmer would have written this code this way:

```rust
use std::fs::File;
use std::io::ErrorKind;

fn main() {
    let f = File::open("hello.txt").unwrap_or_else(|error| {
        if error.kind() == ErrorKind::NotFound {
            File::create("hello.txt").unwrap_or_else(|error| {
                panic!("Problem creating the file: {:?}", error);
            })
        } else {
            panic!("Problem opening the file: {:?}", error);
        }
    });
}
```

**.expect() method**
You can use ```result.expect()``` to define panic message in case of ```Err```

```rust
let f = File::open("hello.txt").expect("Failed to open hello.txt");
```

**Result as a function return type**
It is good practice to return a value of Result type in functions which may fail (when we can predict possible errors).

```rust
fn read_username_from_file() -> Result<String, io::Error> {
  // func body
}
```

**Propagating errors shortcut**
Operator ```?``` is a shortcut to propagate Result values (errors or ok's) further. You can even chain methods together after ```?``` operator.

```rust
#![allow(unused_variables)]
fn main() {
use std::io;
use std::io::Read;
use std::fs::File;

fn read_username_from_file() -> Result<String, io::Error> {
    let mut s = String::new();

    File::open("hello.txt")?.read_to_string(&mut s)?;

    Ok(s)
}
}
```

------------------

## Generics
**Function example**

```rust
fn largest(list: &[i32]) -> i32 {
  let mut largest = list[0];
  
  for &item in list.iter() {
    if item > largest {
      largest = item;
    }
  }
  
  largest
}
```

> Function abolve can only be used with **i32** data types. Let's create a generic function which will find largest item in any array of any type.

```rust
fn largest<T>(list: &[T]) -> T {
  // code
}
```

**Using generics in structs**

```rust
struct Point<T, U> {
  x: T,
  y: U,
}

let integer_and_float = Point { x: 5, y: 4.0 };
```

**In method definitions**

```rust
impl<T> Point<T> {
  fn x(&self) -> &T {
    &self.x
  }
}
```

**Generic type parameters in a struct definition aren't always the same as those you use in that struct's method signatures.**

```rust
struct Point<T, U> {
  x: T,
  y: U,
}

impl<T, U> Point<T,U> {
  fn mixup<V, W>(self, other: Point<V, W>) -> Point<T, W> {
    Point {
      x: self.x,
      y: other.y,
    }
  }
}
```

## Traits
Trait - interface in other languages though with some differences.

Trait definitions are a way to group method signatures together to define a set of behaviors necessary to accomplish some purpose.

**Trait definition**

```rust
pub trait Summary {
  fn summarize(&self) -> String;
}
```

> Each type implementing this trait must provide its own custom behavior for the body of the method. The compiler will enforce that any type that has the Summary trait will have the method ```summzrize``` defined with this signature exactly.

**Implementing a trait**

```rust
impl Summary for NewsArticle {
  fn summarize(&self) -> String {
    format!("{}, by {} ({})", self.headline, self.author, self.location)
  }
}
```

**Default trait implementation when we do nto specify implementation explicitly on our own**

```rust
pub trait Summary {
  fn summarize(&self) -> String {
    String::from("(Read more...)")
  }
}
```

> To use default implementation instead of defining custom one - use empty impl block

```rust
impl Summary for NewsArticle {}
```

**Traits as parameters**

```rust
pub fn notify(item: impl Summary) {
  println!("Breaking news! {}", item.summarize());
}
```

Parameter ```item``` must implement trait ```Summary```

Example above is just syntax sugar and is recommended for most easy cases.

The equivalent example in its full form:

```rust
pub fn notify<T: Summary>(item: T) {
  println!("Breaking news! {}", item.summarize());
}
```

**Specifying multiple trait bounds with ```+``` syntax**

It is also possible to specify more than one trait bound.

```rust
pub fn notify(item: impl Summary + Display) {
  // code
}
pub fn notify<T: Summary + Display>(item: T) {
  // code
}
```

Both above examples are equivalent. 

Parameter ```item``` **must** implement both ```Display``` and ```Summary```.

**where clause**
To specify different traits relations in function parameters there is an alternate ```where``` syntax.

> Default
```rust
fn some_function<T: Display + Clone, U: Clone + Debug>(t: T, u: U) -> i32 {
  // code
}
```
> Where
```rust
fn some_function<T, U>(t: T, u: U) -> i32
  where T: Display + Clone,
        U: Clone + Debug
{
  // code
}
```

Note that both examples above are equivalent.

**Returning type that implements traits**

```rust
fn returns_summarizable() -> impl Summary {}
```

--------------------

## Lifetime annotation syntax

```rust
&i32        // a reference
&'a i32     // a reference with an explicit lifetime
&'a mut i32 // a mutable reference with an explicit lifetime
```

**In functions**

```rust
fn longest<'a>(x: &'a str, y: &'a str) -> &'a str {
  if x.len() > y.len() {
    x
  } else {
    y
  }
}
```

> The longest function definition specifying that all the references in the signature must have the same lifetime 'a


**References, traits and lifetimes altogether**

```rust

#![allow(unused_variables)]
fn main() {
use std::fmt::Display;

fn longest_with_an_announcement<'a, T>(x: &'a str, y: &'a str, ann: T) -> &'a str
    where T: Display
{
    println!("Announcement! {}", ann);
    if x.len() > y.len() {
        x
    } else {
        y
    }
}
}
```

------------------

## Testing

**Creating test functions**

```rust
#[cfg(test)]
mod tests {
    #[test]
    fn exploration() {
        assert_eq!(2 + 2, 4);
    }

    #[test]
    fn another() {
        panic!("Make this test fail");
    }
}
```

**Assertion with useful message for failure cases**

```rust
#[test]
fn greeting_contains_name() {
    let result = greeting("Carol");
    assert!(
        result.contains("Carol"),
        "Greeting did not contain name, value was `{}`", result
    );
}
```

**Negative tests**

```rust
#[test]
#[should_panic]
fn greater_than_100() {
      Guess::new(200);
}

// With descriptive failure (non-panic) message
#[should_panic(expected = "Guess value must be less than or equal to 100")]
fn greater_than_100() {
    Guess::new(200);
}
```

**Using Result<T, E> instead of panics**

```rust

#![allow(unused_variables)]
fn main() {
  #[cfg(test)]
  mod tests {
      #[test]
      fn it_works() -> Result<(), String> {
          if 2 + 2 == 4 {
              Ok(())
          } else {
              Err(String::from("two plus two does not equal four"))
          }
      }
  }
}
```

> To see ```println!``` statements inside tests run test execution with ```$ cargo test -- --nocapture```

> Run single test: ```$ cargo test test_function_name```

> The convention is to create a module named tests in each file to contain the test functions and to annotate the module with cfg(test).


## Vectors

**Create a vector**

```rust
let mut my_vector = Vec::new();
my_vector.push(1);
let my_vector_2 = vec![1, 2, 3, 4, 5];
```

**Iterating over a vector**

```rust
let v = vec![100, 32, 57];
for i in &v {
    println!("{}", i);
}

let mut v = vec![100, 32, 57];
for i in &mut v {
    *i += 50;
}

```

**Usage with enum**

```rust
enum SpreadsheetCell {
    Int(i32),
    Float(f64),
    Text(String),
}

let row = vec![
    SpreadsheetCell::Int(3),
    SpreadsheetCell::Text(String::from("blue")),
    SpreadsheetCell::Float(10.12),
];
```

----------------

## String

**Creating a String**

```rust
let mut s1 = String::new();
let data = "initial contents";
let s2 = data.to_string();
let s3 = "initial contents".to_string();
let s4 = String::from("initial contents");
```

**Modifying String**

```rust
let mut s = String::from("foo");
s.push_str("bar"); // append string
s.push('l'); // append character
```

**Concatenating Strings**
```rust
let s1 = String::from("tic");
let s2 = String::from("tac");
let s3 = String::from("toe");

let s = format!("{}-{}-{}", s1, s2, s3); // "tic-tac-toe"
```

**Accessing string by indexes**
```rust
let string = "Здравствуйте"; // each char 2 bytes
let first_char = string[0..2];

// Iterate through string ea character
for c in string.chars() {
    println!("{}", c);
}
```

------------------

## Hash Map
```HashMap<K, V>```

```rust
use std::collections::HashMap;

let mut scores = HashMap::new();

scores.insert(String::from("Blue"), 10);
scores.insert(String::from("Yellow"), 50);
```

- Initialize from vectors

```rust
use std::collections::HashMap;

let teams = vec![String::from("Blue"), String::from("Yellow")];
let initial_scrores = vec![10, 50];

let scores: HashMap<_, _> = teams.iter().zip(initial_scores.iter()).collect();

let blue_score = scores.get("Blue".to_string());
```

- Iterate

```rust
for (key, value) in &scores {
    println!("{}: {}", key, value);
}
```

