There are no exceptions in the Rust language. Panic macro is for unrecoverable errors. Result type is core building block to return ok or err for recoverable errors. Its seems to be good language designers decision.
Libraries should focus on producing meaningful, structured error types/variants. Applications mainly consume errors.
As application developers we focus on consume errors.

# Panic
Application can raise unrecoverable error using panic macro.
```rust
panic!("Panic message");
```

# core::result::Result

## Return Result from function

## Handle Result

# std::error::Error
