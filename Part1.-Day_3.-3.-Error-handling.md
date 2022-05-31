There are no exceptions in the Rust language. Panic macro is for unrecoverable errors. Result type is core building block to return ok or err for recoverable errors. Its seems to be good language designers decision.
Libraries should focus on producing meaningful, structured error types/variants. Applications mainly consume errors.
As application developers we focus on consume errors.

# Panic
Application can raise unrecoverable error using panic macro. Application after panic will close with backtrace (in Java its named stacktrace). 
```rust
panic!("Panic message");
```
Application can not handle panic.

# core::result::Result
The Result<T, E> type is an enum that has two variants - Ok(T) for successful value or Err(E) for error value
```rust
enum Result<T, E> {
    Ok(T),
    Err(E),
}
```

## Return Result from function
Lets start to think about users and function than find it in db (or another store).

```rust
#[derive(Debug)]
pub struct User {
    id: u64,
    name: String
} 

impl User {
    pub fn id(&self) -> u64 {
        self.id
    }

    pub fn name(&self) -> String {
        self.name.clone()
    }
}
```
Suppose we have three cases
1. User exists and function returns it
2. User doesn't exists
3. Error occurred in searching procedure

First two cases describe as Option<User>.
For third case declare struct
```rust
pub struct FindUserError {
    pub message: String,
}
```

find_user signature will be 
```rust
pub fn find_user(uid: u64) -> Result<Option<User>, FindUserError> {
  ...
}
```

## Handle Result

# std::error::Error
