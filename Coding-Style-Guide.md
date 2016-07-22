* 파라미터 타입
  * 문자열은 string literal (&str)을 사용한다.
    * String 타입을 넘길 경우, [Deref Coercion](https://doc.rust-lang.org/book/deref-coercions.html) ([Deref trait](https://doc.rust-lang.org/std/ops/trait.Deref.html)) 으로 &str 로 변환된다.




---
* Deref coersion 은 Deref 와 관련된 language feature