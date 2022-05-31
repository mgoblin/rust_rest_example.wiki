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
```rust
pub fn find_user(uid: u64) -> Result<Option<User>, FindUserException> {
    if uid < 10 {
        Err(FindUserException {message: format!("Find user error. User id {}", uid)})
    } else if uid >= 10 && uid < 20 {
        let uname = format!("user name {}", uid);
        let user = User {id: uid, name: uname};
        Ok(Some(user))
    } else {
        Ok(None)
    }
}
```

## Handle Result

# std::error::Error
