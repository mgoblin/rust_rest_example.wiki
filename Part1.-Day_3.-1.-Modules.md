 # Modules

## Why?
As the application's source code grows, developers need a way to divide it into logical blocks. Java (and Scala) has package and import keywords for splitting code. In Java packages hierarchy tied to files and folders. 

Rust similar to Scala. One file can contains declarations of multiple structs, functions and etc. And its logical modules not ties with files so strong as in Java.

## Module declaration
Rust has keyword mod for module declaration.

```rust
mod pets {
}
```

Modules can be nested.

```rust {
mod pets {
  mod animals {
  }

  mod fish {
  }
}
```

# Module elements visibility

# Using module elements. Keyword use.