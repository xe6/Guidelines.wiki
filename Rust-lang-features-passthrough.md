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
