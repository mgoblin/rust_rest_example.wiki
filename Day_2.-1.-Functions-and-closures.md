# Functions
## Declaration

Functions are declared using keyword fn <function_name>(<function args>) -> <return type>
```rust
fn say_hello(name: &str) -> String {
    format!("Hello {}", name)
}
```
Each argument have name and explicit type.

Last expression without ; consider as a function result. But you can use return keyword with or without ;
```rust
fn say_hello(name: &str) -> String {
    return format!("Hello {}", name)
}
```

```rust
fn say_hello(name: &str) -> String {
    return format!("Hello {}", name);
}
```
## Inner functions

