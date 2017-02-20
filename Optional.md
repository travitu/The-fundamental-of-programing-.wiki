# Optional

## Swift
Swiftでnilを許容する代表的な型は`Optional\<Wrapped\>`型。
### Usage
```Swift
let a: Optional<Int>
let b: Int
a = nil   // OK
b = nil   // compile error
```