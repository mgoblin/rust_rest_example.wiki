Generics allows to abstract over types.

# Function generics
Lets start from functions. Try to generalize function that have to arguments the same type and return tuple. 

Generic type T declared after function name. Both arguments have type T. The function knows nothing about the type T, implementing a generalized algorithm   
```rust
pub fn tuple<T>(a: T, b: T) -> (T, T) {
    (a, b)
}
```


# Struct generics
```rust
struct Point<T> {
  x: T,
  y: T,
}
```