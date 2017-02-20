# Optional

## Java
Java 8 で`Optional`クラスが導入された。  
詳細  
https://docs.oracle.com/javase/jp/8/docs/api/java/util/Optional.html

## Swift
Swiftはコンパイル時など実行前の段階で、すべての変数や定数の方の情報を決定するっプログラミング言語である。このため、実行時には予期せぬ型による不正な動作が起こらないため安全性が保証されている。このような言語を静的型付き言語と言う。  
Swiftでnilを許容する代表的な型は`Optional<Wrapped>`型。
### Usage
```Swift
let a: Optional<Int>
let b: Int
a = nil   // OK
b = nil   // compile error
```