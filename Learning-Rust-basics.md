**Disclaimer: All of the following are my biased personal opinion.**

Next sections contains my thoughts and notes about Rust language and std library design.

# Learning resources
[Official Rust language docs](https://doc.rust-lang.org/book/title-page.html)

[The gentle introduction to Rust](https://stevedonovan.github.io/rust-gentle-intro/readme.html)

# Basic primitive types
Signed and unsigned integers in Rust is a good idea. Thanx to Rust language designers.

Floating point values has some pitfalls with precision.
`assert!(0.1 + 0.2 == 0.3)`returns false. If printing addition result `println!("{}", 0.1 + 0.2);` the reason becomes clear: 0.30000000000000004

This is not surprise for Java developers familiar with float data type.
 

# Immutability and references
Mutable/Immutable variables are good parts of the language. No problems with this concept if you have experience with Scala.

References are more complex. The simple part is deref 

`let x = 42;`  
`let r = &x;`

`println!("{}", r);`

42 

More complex part is a mutable reference and funtions call. You can modify values via mutable references inside function and this changes are visible outside function. This side effects make function not pure. But you can explicitly declare mutable reference.

`fn main() {`

`  let mut x = 42;`

`  let r = &mut x;`
  
`  func1(r);`

`  println!("{}", r);`

`}`

`fn func1(a:&mut u32) {`

    `*a = *a + 1;`

    `println!("a = {}", a);`

`}`

And finally equality... 

`#[derive(PartialEq)]`

`struct X {`

    `y: u32,`

`}`

`fn main() {`

  `let x1 = X {y: 1};`

  `let x2 = X {y: 1};`

  `let r1 = &x1;`

  `let r2 = &x2;`
  
  `println!("{}", x1 == x2);`

  `println!("{}", r1 == r2);`
`}`

Its seems no concept of eq by value and eq by ref. Both x1 and x2 are equals and r1 and r2 are equals too.

# Strings and slicing
String literals, String type and &str. Its annoying and seems overcomplicated. 

# Error handling
There are no exceptions in the Rust language. 
Panic macro is for unrecoverable errors. Result type is core building block to return ok or error for recoverable errors. Its seems to be good language designers decision.

# Summary
Rust core gives the impression of a well-designed programming language with few pain points: 
* no tail recursion
* strings are not so simple
* floats precision.

Areas for exploration are
* macro 
* attributes [#] (or may be annotations in java terminology) 
* derive and Eq, PartialEq and so on

let's keep diving.