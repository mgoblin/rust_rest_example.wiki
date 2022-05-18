# Cargo
Cargo is Rust’s build system and package manager.
This is convenient tool for create and build rust applications.

I highly recommend reading [Hello Cargo](https://doc.rust-lang.org/book/ch01-03-hello-cargo.html)

## Files structure of Cargo project
```
src <- root of source files
  ..
  main.rs <- program entry point
target <- build process artifacts. auto generated.
  ..
  debug <- debug build folder (cargo build)
  release <- release build folder (cargo build --release)
Cargo.toml <- describe package, dependencies and so on.
Cargo.lock <- auto generated file. This ensures that all crates are using the same version of all dependencies.
```

## Manage dependencies

## Cargo workspaces
Some times you need split up code on multiple parts. 