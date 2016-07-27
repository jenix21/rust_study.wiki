* 파라미터 타입
  * 문자열은 string literal (&str)을 사용한다.
    * String 참조로 넘길 경우, [Deref Coercion](https://doc.rust-lang.org/book/deref-coercions.html) ([Deref trait](https://doc.rust-lang.org/std/ops/trait.Deref.html)) 으로 &str 로 변환된다.
    * 참조 카운트, 자동 참조 카운트 타입의 String 도 동일하게 coercion 됨.
      * [std::rc::Rc::new("hello".to_string())](https://doc.rust-lang.org/std/rc/struct.Rc.html), [std::sync::Arc::new("hello".to_string())](https://doc.rust-lang.org/std/sync/struct.Arc.html)




---
* Deref coersion 은 Deref 와 관련된 language feature