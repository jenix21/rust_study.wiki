
# Intro
```rust
fn main() {
    let mut x = vec!["Hello", "world"];
}
```
x 라는 variable binding 생성, 값은 Vec<T>, vector 이며 표준 라이브러리의 매크로를 사용함.
vec 이며 ! 로 호출한다.

```rust
fn main() {
    let mut x = vec!["Hello", "world"];
    let y = &x[0]; // 레퍼런스, borrowing
}
```

```rust
fn main() {
    let mut x = vec!["Hello", "world"];
    let y = &x[0];
    x.push("foo"); // 오류, borrowing 한 상태에서는 수정 불가.
}
```
우회방법 1
```rust
fn main() {
    let mut x = vec!["Hello", "world"];
    let y = x[0].clone(); // 복사하기
    x.push("foo");
}
```
우회방법 2
```rust
fn main() {
    let mut x = vec!["Hello", "world"];
    {
        let y = &x[0];
    }
    x.push("foo");
}
```

# Testing
cargo 로 프로젝트를 생성하면 기본적으로, 테스트 코드가 포함된다.

`cargo test` 명령어로 테스트가 실행되고, 이 명령어는 테스트 성공 실패에 따라 0이나 그외에 값을 리턴한다.
```rurst
#[test]
#[should_panic] // panic! 이 발생해야 하는 경우.
fn it_works_assert() {
    // assert 매크로는 false 일 경우 panic!을 호출한다.
    assert!(false);
}

#[test]
// 특정 panic! 호출만 체크하기 위해, 문자열로 비교할 수도 있다.
#[should_panic(expected = "assertion failed")]
fn it_works_eq() {
    assert_eq!("hello", "world");
}

pub fn add_two(a: i32) -> i32 {
    a + 2
}

#[test]
fn it_works_test() {
    assert_eq!(4, add_two(2));
}
```

### cfg 속성
cfg 속성을 사용해서, tests 모듈을 선언한다.
* 테스트들을 하나로 묶음
* 크레이트와 구분해서 분리할 수 있도록 함
* 테스트 할때만 테스트 코드를 컴파일 함
* 단위 테스트 용도
```rust
pub fn add_two(a: i32) -> i32 {
    a + 2
}

#[cfg(test)]
mod tests {
    // 상위 스코프의 함수를 가져오기 위해 `use super::`를 사용함.
    // `use super::*;` 이렇게 해도됨.
    use super::add_two;

    #[test]
    fn it_works() {
        assert_eq!(4, add_two(2));
    }
}
```

### `tests` 디렉토리
통합 테스트 용도

tests 디렉토리를 만들고 tests/lib.rs 파일을 생성한다.
```rust
// tests 디렉토리는 다른 crate 이므로, 테스트할 라이브러리를 불러온다.
extern crate adder;

#[test]
fn it_works() {
    assert_eq!(4, adder::add_two(2));
}
```
라이브러리 안에서 별도의 테스트 모듈을 만들필요는 없음. -> 테스트 라이브러리 사용.

### 문서 테스트
문서에서 자동으로 실행되는 예제 지원.
* `//!` 모듈 레벨 문서, `///` 함수 레벨 문서
* 주석안에서 마크다운 지원
  * 역따옴표 3개는 코드를 의미
* `# Examples` 아래에 예제코드를 붙이는 것이 관습.
```rust
//! The `adder` crate provides functions that add numbers to other numbers.
//!
//! # Examples
//!
//! ```
//! assert_eq!(4, adder::add_two(2));
//! ```

/// This function adds two to its argument.
///
/// # Examples
///
/// ```
/// use adder::add_two;
///
/// assert_eq!(4, add_two(2));
/// ```
pub fn add_two(a: i32) -> i32 {
    a + 2
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn it_works() {
        assert_eq!(4, add_two(2));
    }
}
```

# Iterators
```rust
for x in 0..10 {
    println!("{}", x);
}
```
'0..10' 는 Range 라고 하고, 이것은 이터레이터(iterator) 이다.

이터레이터
- 반복적으로 .next() 를 호출할 수 있다.
- 일련의 요소들을 준다.

```rust
let mut range = 0..10; // range 생성
loop { // looping
    match range.next() { // 다음 요소를 가져와 패턴매칭
        Some(x) => {
            println!("{}", x);
        },
        None => { break }
    }
```
* range(iterator)는 mutable 로 선언. (mut 가 아니면 에러남)
* range.next() -> Option<i32> 리턴.
* Iterator trait 를 구현하면 이터레이터를 만들 수 있음.

```rust
let nums = vec![1, 2, 3];
for num in &nums { // 벡터 순회 화기
    println!("{}", num);
}
```
num 의 타입은 값이 아니라 &i32 이다.
println 이 dereferencing 해주며, *num 으로 직접 deref 해도 동작한다.

데이터에 대한 레퍼런스를 주는 이유
- 명시적으로 &nums 를 사용했기 때문,
- 값을 복사해 주려면 owner 여야 함.

1) iterator - 일련을 값을 준다.
2) iterator adapter - 이터레이터에 대해 동작하며, 다른 출력의 sequence 를 생성하는 이터레이터를 만든다.
3) consumer - 이터레이터에 대해 동작하며, 최종 값의 집합을 만든다.

### Consumer
이터레이터 소비자! - collect(), find(), fold()
```rust
// iterator.collect()
let one_to_one_hundred = (1..101).collect::<Vec<i32>>();
let one_to_one_hundred = (1..101).collect::<Vec<_>>();
```
- `::<>` - 타입 힌트를 주는 syntax
- `_` - type placeholder

> "Collect into a Vec<T>, please, but infer what the T is for me." _ is sometimes called a "type placeholder"

```rust
// iterator.find() - Option 리턴
let greater_than_forty_two = (0..100)
                             .find(|x| *x > 42);
match greater_than_forty_two {
    Some(_) => println!("We got some numbers!"),
    None => println!("No numbers found :("),
}
```
- closure 를 인자로 받음.
- 이터레이터가 주는 요소를 레퍼런스로 참조.
- 찾고자 하는 요소이면 true 리턴.

```rust
// iterator.fold()
let sum = (1..4).fold(0, |sum, x| sum + x);
```
`fold(base, |accumulator, element| ...)`
- base 는 accumulator 의 초기값.
- closure 는 두개의 인자를 받는다.

Consumers are important due to one additional property of iterators we haven't talked about yet: laziness. Let's talk some more about iterators, and you'll see why consumers matter.

### Iterators
* 이터레이터는 사용하기 전까지 값을 미리 만들지않음. (lazy)
* 기초적인 두 가지 이터레이터
  * range
  * vector.iter()
* 무한 이터레이터와 같은 고급 이터레이터도 있음.

### Iterator adapters 
새로운 이터레이터를 만든다! - map, take, filter
```rust
(1..100).map(|x| x + 1); // 사용하지 않기 때문에 컴파일하면 warning 발생
```
```rust
for i in (1..).step_by(5).take(5) {
    println!("{}", i);
}
```
```rust
// filter 는 값을 consume 하지 않기 때문에, closure 에 레퍼런스가 전달된다.
for i in (1..100).filter(|&x| x % 2 == 0) {
    println!("{}", i);
}
```
```rust
//chaining call 도 가능.
(1..1000)
    .filter(|&x| x % 2 == 0)
    .filter(|&x| x % 3 == 0)
    .take(5)
    .collect::<Vec<i32>>();
```

# Concurrency
concurrency features 는 언어가 아닌 표준 라이브러리에서 제공함.

러스트가 concurrency 를 다루는 방법이 싫다면, 구현하던가 [mio](https://github.com/carllerche/mio) 같은걸 쓰면됨.

strong, static type system 을 통해 concurrent code 를 reason 하기 위해, 두 개의 trait 를 제공한다.

### Send
타입 T가 Send를 구현하면, 컴파일러에게 이 타입의 인스턴스는 ownership 을 다른 쓰레드로 안전하게 전달할 수 있다고 알려준다.

예1) 두 쓰레드가 채널로 연결되어 있고, 다른 쓰레드로 데이터를 전달할 때, 데이터는 Send를 구현하고 있어야 한다.

예2) FFI(Foreign Function Interface)로 wrapping 한 native code 가 있을 때, Sned 를 구현하지 않으면 compiler 가 다른 쓰레로 전달하지 않는다는 것을 보장함.

### Sync
타입 T가 Send를 구현하면, 컴파일러에게 이 타입의 인스턴스는 여러 쓰레드에 의해 사용될 때, memory unsafety를 만들 가능성이 없음을 알려준다.

예) 일반적으로 변경 불가능한 데이터를 atomic reference count로 사용하는 것은 threadsafe 하다. 러스트에서는 Arc<T> 와 같은 타입을 제공하고 Sync 를 구현함으로써, safe 하도록 한다.

=> 타입 시스템을 사용해서, concurrency 상황에서, 코드의 속성을 보장하도록 하는 방식임.  

### Threads
closure 를 받고, 쓰레드에 대한 핸들을 리턴함.
```rust
use std::thread;
fn main() {
    let handle = thread::spawn(|| {
        "Hello from a thread!"
    });
    // 핸들을 사용해서, thread wait.
    println!("{}", handle.join().unwrap());
}
```
많은 언어들은 쓰레드를 제공하지만 안전하지 않고, shared mutable state 에서 발생하는 오류를 막기위한 많은 방법들이 있음.

러스트는 역시 타입시스템을 사용해서 데이터 레이스를 컴파일 타임에 막음.

### Safe Shared Mutable State

러스트의 타입 시스템으로 "safe shared mutable state" 가 가능함.

> Shared mutable state 는 악의 근원, 대부분의 프로그래밍 언어는 이 문제를 mutable part 에서 다루지만, 러스트는 shared part 를 풀면서 이 문제를 다룬다.

ownership system 는 포인터를 잘못 사용하는 것을 막아, 데이터 레이스를 없애는데 도움을 준다.

```rust
use std::thread;
fn main() {
    let mut data = vec![1u32, 2, 3];
    for i in 0..3 {
        thread::spawn(move || {
            data[i] += 1;
        });
    }
    thread::sleep_ms(50);
}
// 아예 컴파일이 안됨.
// 8:17 error: capture of moved value: `data`
//        data[i] += 1;
//        ^~~~
```
data 에 대한 ownership 을 여러 쓰레드가 갖을 수 없음.

Arc<T> type 을 사용해서 해결. (atomic reference counted pointer) - 쓰레드간 공유해도 안전함.
* Arc<T> 의 content 는 Sync 여야 함.

값만 변경하면 되므로, 한순간에 한쪽에서만 수정하도록 Mutex<T> type 을 사용함.

```rust
use std::thread;
use std::sync::Mutex;
fn main() {
    let mut data = Mutex::new(vec![1u32, 2, 3]);
    for i in 0..3 {
        // fn lock(&self) -> LockResult<MutexGuard<T>>
        // MutexGuard<T> 는 Sync 를 구현하지 않고 있어서, data 는 다른 쓰레드로 넘어갈 수 없다.
        let data = data.lock().unwrap();
        thread::spawn(move || {
            data[i] += 1;
        });
    }
    thread::sleep_ms(50);
}
// <anon>:9:9: 9:22 error: the trait `core::marker::Send` is not implemented for the type `std::sync::mutex::MutexGuard<'_, collections::vec::Vec<u32>>` [E0277]
```

Arc<T> 를 사용해서 고친다.
```rust
use std::sync::{Arc, Mutex};
use std::thread;
fn main() {
    // Mutex 는 Sync 를 구현한듯.
    let data = Arc::new(Mutex::new(vec![1u32, 2, 3]));
    for i in 0..3 {
        // Arc.clone() - internal count 증가.
        let data = data.clone();
        thread::spawn(move || {
            // Mutex 를 Arc로 싸서 넘기고, 쓰레드에서 lock을 얻는다.
            let mut data = data.lock().unwrap();
            data[i] += 1;
        });
    }
    thread::sleep_ms(50);
}
```
좋은 방법은 아님, 쓰레드가 끝날 때 까지 기다려야 함.

A more precise alternative to the timer would be to use one of the mechanisms provided by the Rust standard library for synchronizing threads with each other. Let's talk about one of them: channels.

### Channels
기다리는 것 보다, 동기화를 위해 채널을 사용하는 예제.

```rust
use std::sync::{Arc, Mutex};
use std::thread;
use std::sync::mpsc;
fn main() {
    let data = Arc::new(Mutex::new(0u32));
    // 채널 생성
    let (tx, rx) = mpsc::channel();
    for _ in 0..10 {
        // data, tx 모두 clone 한다.
        let (data, tx) = (data.clone(), tx.clone());
        thread::spawn(move || {
            let mut data = data.lock().unwrap();
            *data += 1;
            // 채널로 보낸다
            tx.send(());
        });
    }
    // 10번 보냈으니, 10번 받는다.
    for _ in 0..10 {
        rx.recv();
    }
}
```
`Send` 를 구현한 데이터는 어떤 것이든 채널로 보낼 수 있다.
```rust
use std::thread;
use std::sync::mpsc;
fn main() {
    let (tx, rx) = mpsc::channel();
    for _ in 0..10 {
        let tx = tx.clone();
        thread::spawn(move || {
            let answer = 42u32;
            tx.send(answer);
        });
    }
   rx.recv().ok().expect("Could not receive answer");
}
```

u32 는 Send 이기 때문에, 보낼 수 있음.

### Panics
`panic!`은 현재 실행 중인 thread 를 crash 한다.
```rust
use std::thread;
let result = thread::spawn(move || {
    panic!("oops!");
}).join();
assert!(result.is_err());
```
`Thread`는 `Result`를 리턴하고, result 로 쓰레드가 panic 인지 체크할 수 있다.

# Error Handling

두 가지 종류의 에러가 발생할 수 있음 - failure, panics

### Failure vs. Panic

failure - 어떤 방식으로 회복될 수 있는 에러
`"hello5world".parse();`

panic - 회복될 수 없는 에러
`assert!(x == 5);`

`unreachable!()` macro

```rust
enum Event {
    NewRelease,
}
fn probability(_: &Event) -> f64 {
    // real implementation would be more complex, of course
    0.95
}
fn descriptive_probability(event: Event) -> &'static str {
    match probability(&event) {
        1.00 => "certain",
        0.00 => "impossible",
        0.00 ... 0.25 => "very unlikely",
        0.25 ... 0.50 => "unlikely",
        0.50 ... 0.75 => "likely",
        0.75 ... 1.00 => "very likely",
    }
}
fn main() {
    std::io::println(descriptive_probability(NewRelease));
}
// error: non-exhaustive patterns: `_` not covered [E0004]
```
`_` 에 매칭되면 안되는 경우, 패턴매칭의 마지막에 `unreachable!()` 추가
```rust
match probability(&event) {
    1.00 => "certain",
    0.00 => "impossible",
    0.00 ... 0.25 => "very unlikely",
    0.25 ... 0.50 => "unlikely",
    0.50 ... 0.75 => "likely",
    0.75 ... 1.00 => "very likely",
    _ => unreachable!()
}
```
Result 와 다른 종류의 에러 -> 러스트에서 panic 이라고 함.

### Handling errors with Option and Result

Option<T> 타입 - 함수가 실패할 수 도 있다는 것을 알리기 위해 사용. (하스켈의 Maybe)

예) 문자열에서 패턴을 찾는 find 함수는 Option 을 리턴한다.
```rust
let s = "foo";
assert_eq!(s.find('f'), Some(0));
assert_eq!(s.find('z'), None);
```

Result<T, E> 타입 - 실패 원인을 알아야 할 때 사용. (하스켈의 Either)

```rust
enum Result<T, E> {
   Ok(T),
   Err(E)
}
```
Result 는 러스트에 정의되어 있는 타입.

Ok(T) variant represents a success, and the Err(E) variant represents a failure.

Option 보다는 Result 를 사용할 것을 권장.

```rust
#[derive(Debug)]
enum Version { Version1, Version2 }

#[derive(Debug)]
enum ParseError { InvalidHeaderLength, InvalidVersion }

fn parse_version(header: &[u8]) -> Result<Version, ParseError> {
    if header.len() < 1 {
        return Err(ParseError::InvalidHeaderLength);
    }
    match header[0] {
        1 => Ok(Version::Version1),
        2 => Ok(Version::Version2),
        _ => Err(ParseError::InvalidVersion)
    }
}
let version = parse_version(&[1, 2, 3, 4]);
match version {
    Ok(v) => {
        println!("working with version: {:?}", v);
    }
    Err(e) => {
        println!("error parsing header: {:?}", e);
    }
}
```

### Non-recoverable errors with panic!
예상치 못한 & 회복 불가능할 경우 `panic!` 사용. (쓰는 경우가 거의 드믐)

### Upgrading failures to panics
특정한 상황일 경우만 fail 이 panic 이 되도록 하고 싶은 경우.

```rust
// Result<usize> 리턴, 체크해서 에러를 처리해야 함.
io::stdin().read_line(&mut buffer) 
// 에러처리 안하고, 그냥 panic 으로 빠짐.
// Result 가 Err 일 경우, unwrap() 은 panic! 호출.
io::stdin().read_line(&mut buffer).unwrap();
```
unwrap() 보다 더 멋진 방법!
```rust
let mut buffer = String::new();
let input = io::stdin().read_line(&mut buffer)
                       .ok() // Result 를 Option 으로 변경.
                       .expect("Failed to read line"); // unwrap() 과 같은 일을함.
// unwrap() : Result 에 대해 panic! 호출
// expect(msg) : Option 에 대해 panic! 호출, msg 를 던질 수 있기 때문에 더 좋음.
```

### Using try!
Result 타입을 리턴하는 함수에서 다른 함수를 여러번 호출 할 경우, 에러 처리가 지저분해짐.

`try!` 매크로는 상위 callstack 으로 에러를 전달하는 boilerplate 을 숨김.

```rust
use std::fs::File;
use std::io;
use std::io::prelude::*;

struct Info {
    name: String,
    age: i32,
    rating: i32,
}

fn write_info(info: &Info) -> io::Result<()> {
    let mut file = File::create("my_best_friends.txt").unwrap();

    if let Err(e) = writeln!(&mut file, "name: {}", info.name) {
        return Err(e)
    }
    if let Err(e) = writeln!(&mut file, "age: {}", info.age) {
        return Err(e)
    }
    if let Err(e) = writeln!(&mut file, "rating: {}", info.rating) {
        return Err(e)
    }

    return Ok(());
}
```

```rust
use std::fs::File;
use std::io;
use std::io::prelude::*;

struct Info {
    name: String,
    age: i32,
    rating: i32,
}

fn write_info(info: &Info) -> io::Result<()> {
    let mut file = try!(File::create("my_best_friends.txt"));

    // 결과가 Err 이 아니면, unwrapped success (Ok) value 리턴.
    // Result 타입을 리턴하는 함수가 아니면 사용하지 못함.
    // try! 는 에러 상황에서 무엇을 리턴할지 판단하기 위해 From<Error> 사용.
    try!(writeln!(&mut file, "name: {}", info.name));
    try!(writeln!(&mut file, "age: {}", info.age));
    try!(writeln!(&mut file, "rating: {}", info.rating));

    return Ok(());
}
```

# Foreign Function Interface
### Introduction
이 가이드에서는 외부코드 바인딩 작성을 위해 [snappy](https://github.com/google/snappy) comp/decomp 라이브러리를 사용함.

현재 러스트는 직접 c++ 라이브러리를 호출할 수 없음. (snappy 는 c 인터페이스가 있음)

외부 함수를 호출하는 간단한 예제는 snappy 가 있으면 컴파일 된다.
```rust
extern crate libc;
use libc::size_t;

// link attribute 는 symbol resolution 을 위해 linker 가 snappy 를 링킹하도록 한다.
#[link(name = "snappy")] 
extern {
    // 외부 라이브러리의 함수 signature, in this case with the platform's C ABI
    fn snappy_max_compressed_length(source_length: size_t) -> size_t;
}

fn main() {
    // 외부 함수 호출은 unsafe 블럭으로 감싼다. 컴파일러에게 안전하다고 알리기? 위해.
    let x = unsafe { snappy_max_compressed_length(100) };
    println!("max compressed length of a 100 byte buffer: {}", x);
}
```
* extern 블럭 : 외부 함수의 signautre 를 기술한다.
  * 러스트 컴파일러가 argument 체크를 못하기 때문에, 제대로 기술해야함.
  * 포인터를 넘기는 방식의 C 인터페이스는 좋지 않음.
* unsafe 블럭 : 호출하는 부분을 감싼다.

```rust
extern crate libc;
use libc::{c_int, size_t};

#[link(name = "snappy")]
extern {
    // 더 추가해 보기
    fn snappy_compress(input: *const u8,
                       input_length: size_t,
                       compressed: *mut u8,
                       compressed_length: *mut size_t) -> c_int;
    fn snappy_uncompress(compressed: *const u8,
                         compressed_length: size_t,
                         uncompressed: *mut u8,
                         uncompressed_length: *mut size_t) -> c_int;
    fn snappy_max_compressed_length(source_length: size_t) -> size_t;
    fn snappy_uncompressed_length(compressed: *const u8,
                                  compressed_length: size_t,
                                  result: *mut size_t) -> c_int;
    fn snappy_validate_compressed_buffer(compressed: *const u8,
                                         compressed_length: size_t) -> c_int;
}
```

### Creating a safe interface
메모리 안정성과 vector 와 같은 고수준 개념을 사용하기 위해 raw C API를 wrapping 할 필요가 있음.

라이브러리는 안전하고 고수준의 인터페이스만 노출하고, 안전하지 않은 인터페이스는 숨길 수 있다.

버퍼를 받는 함수 래핑
* 러스트 벡터를 메모리 포인터로 다루기 위해 slice::raw 모듈 사용.
* 러스트 벡터는 연속된 메모리 보장
* length 는 요소의 수
* capacity 는 요소를 위해 할당된 전체 메모리
* length 는 capacity 보다 작거나 같다.

```rust
pub fn validate_compressed_buffer(src: &[u8]) -> bool {
    unsafe {
        snappy_validate_compressed_buffer(src.as_ptr(), src.len() as size_t) == 0
    }
}
```

# Ownership

러스트 오너쉽 시스템을 나타내는 세 개 중의 하나에 대한 가이드임.

### Meta

오너쉽 시스템에 들어가기 앞서 두 가지 알아둘 사항.

러스트는 안정성과 속도에 중점
* zero-cost abstractions 을 통해 가능하도록 함. (추상화 비용을 줄임)
* 오너쉽 시스템이 가장 기본적이고 주요한 zero-cost abstraction 의 예

가이드에서의 모든 분석은 컴파일 타임에 발생한다! (이 기능을 사용하는데 런타임 비용은 없음) 그러나 러닝 커브는 있음.

오너쉽 시스템이 생각과 다르게 돌아가는 분들이 있을 수 있으므로, 초반에 borrow checker 와 좀 싸우지만 익숙해지면 줄어듦.

### Ownership
러스트에서 변수 바인딩은 바인딩된 객체에 대한 ‘have ownership’ 이라는 속성을 갖는다.

스코프에 들어오면 생성, 나가면 clean up 함.

### Move semantics
러스트는 리소스에 대해 하나의 바인딩만 존재한다는 것을 보장한다.
```rust
let v = vec![1, 2, 3];
let v2 = v;
println!("v[0] is: {}", v[0]); // 오류
```

오너쉽을 받는 함수를 정의하고, 인자를 넘기는 경우도 마찬가지 이다.
```rust
fn take(v: Vec<i32>) {
    // what happens here isn’t important.
}
let v = vec![1, 2, 3];
take(v);
println!("v[0] is: {}", v[0]); // 오류; 오너쉽이 take 로 넘어갔고, take 가 끝나면서 소멸된다.
```

### The details

binding 을 move 한 이후, 사용할 수 없다는 것은 미묘하지만 중요함.
```rust
// 벡터 객체는 스택에 할당되고, 데이터는 힙에 할당됨. 
let v = vec![1, 2, 3];
// v2 로 이동하면서, 힙의 벡터 컨텐트를 두개의 포인터가 가르킴, v2 포인터 카피 -> Rust’s safety guarantees 위반.
// 이동 후 v 는 사용하지 못하도록 함, 스택의 actual copy 를 삭제하는 방식.
let v2 = v;
```

### Copy types
오너쉽이 이동하면 이전 바인딩은 더이상 사용할 수 없으나, trait 을 사용해서 이 행위를 변경할 수 있다.

trait - 타입에 추가적인 행동을 더할 수 있는 annotation 이라고 생각하면됨.

```rust
let v = 1; // i32 는 Copy trait 을 구현함.
let v2 = v; // 값이 복사됨. v 는 포인터가 아니기 때문에, 그냥 전체 복사함.
println!("v is: {}", v);
```

### More than ownership
ownership 을 다시 돌려주는 방식은 복잡함 -> borrowing 사용하면 됨.
```rust
fn foo(v1: Vec<i32>, v2: Vec<i32>) -> (Vec<i32>, Vec<i32>, i32) {
    // do stuff with v1 and v2

    // hand back ownership, and the result of our function
    (v1, v2, 42)
}
let v1 = vec![1, 2, 3];
let v2 = vec![1, 2, 3];
let (v1, v2, answer) = foo(v1, v2);
```

# References and Borrowing
### Borrowing
`&T` 타입을 *레퍼런스*라고 함.
```rust
fn foo(v1: &Vec<i32>, v2: &Vec<i32>) -> i32 {
    // do stuff with v1 and v2
    // return the answer
    42
}
let v1 = vec![1, 2, 3];
let v2 = vec![1, 2, 3];
let answer = foo(&v1, &v2);
```

### &mut references
`&mut T` 두 번째 종류의 레퍼런스.

### The Rules
1. borrow 는 owner 보다 더 작은 스코프에서만 유지되어야 한다. (owner가 destory 되는 시점에서는 사용하지 못함)
2. 두 종류의 borrow 만 허용되고, 동시에 사용할 수 없다.
  * `&T` : 하나의 리소스에 대한 여러개의 레퍼런스
  * `&mut T` : 단 하나의 mutable 레퍼런스

data race 의 정의와 약간 비슷하다..
> There is a ‘data race’ when two or more pointers access the same memory location at the same time, where at least one of them is writing, and the operations are not synchronized.

특정시간에 하나의 mutable 레퍼런스만 허용함으로써, 컴파일 타임에 data race 를 막을 수 있다.

#### Thinking in scopes
borrowing 이 생성되면, 그것이 유효한 `scope`가 정해진다.

이 스코프안에서는 다른 레퍼런스를 만들 수 없다. 그래서 아래 예제에서 println 에서 borrow 가 발생하면 오류가 난다.
```rust
let mut x = 5;
let y = &mut x;
*y += 1; // y 사용하는 부분들을 { }으로 묶으면 된다. (명시적으로 스코프를 정해줌)
println!("{}", x); // 오류!
```
오류 케이스
1) immutable 레퍼런스에서 변경하려고 할 때.
```rust
let mut v = vec![1, 2, 3];
for i in &v { // immutable
    println!("{}", i);
    v.push(34);
}
```
2) 스코프를 벗어나는 변수에 대한 레퍼런스를 만들 때.
```rust
let y: &i32;
{ 
    let x = 5;
    y = &x;
}
println!("{}", y);
```
3) 레퍼런스를 먼저 생성할 때.
```rust
let y: &i32; // x 선언과 순서를 바꾸면 오류안남.
let x = 5;
y = &x;
println!("{}", y);
```

# [Lifetimes](http://doc.rust-lang.org/stable/book/lifetimes.html)

내가 소유하고 있는 리소스에 대한 레퍼런스를 빌려주고 해제 -> 빌려간 사람이 사용 -> dangling pointer!!

lifetime 개념 -> 레퍼런스가 유효한 스코프를 기술한다.

레퍼런스를 인자로 받을 때, 레퍼런스의 lifetime 에 대해 implicit, explicit 할 수 있다.
```rust
// implicit
fn foo(x: &i32) {
}
// explicit
fn bar<'a>(x: &'a i32) {
}
```

`'a` 는 `lifetime a` 라고 함.

모든 레퍼런스는 연관된 lifetime 이 있으나, 보통은 생략함.

```rust
// lifetime 선언
// bar 는 'a 라는 하나의 lifetime 을 갖음.
fn bar<'a>(...)
// 레퍼런스 파라미터가 두 개인 경우
fn bar<'a, 'b>(...)

// 파라미터 리스트에서 사용
...(x: &'a i32)
// mutable 사용시.
...(x: &'a mut i32)
```

struct 에서도 사용함.
```rust
struct Foo<'a> { // lifetime 선언
    x: &'a i32,  // 사용
}

fn main() {
    let y = &5; // this is the same as `let _y = 5; let y = &_y;`
    let f = Foo { x: y };
    println!("{}", f.x);
}
```
왜 필요할까? 
* struct 레퍼런스 lifetime > i32 레퍼런스 lifetime
* struct 에 선언된 lifetime 이 파리미터에 적용되면, struct 의 lifetime 이 파라미터의 lifetime 을 따른다는 의미.

파라미터 레퍼런스가 invalid 하면 struct 레퍼런스도 invalid!?

### Thinking in scopes
```rust
fn main() {
    let y = &5;     // -+ y goes into scope
                    //  |
    // stuff        //  |
                    //  |
}                   // -+ y goes out of scope
```
Foo 가 있는 경우.
```rust
struct Foo<'a> {
    x: &'a i32,
}
// f 는 y 스코프 안에 있기 때문에, 잘 동작한다.
fn main() {
    let y = &5;           // -+ y goes into scope
    let f = Foo { x: y }; // -+ f goes into scope
    // stuff              //  |
                          //  |
}                         // -+ f and y go out of scope     
```

```rust
struct Foo<'a> {
    x: &'a i32,
}
// y, f 의 스코프가 x 보다 짧다.
fn main() {
    let x;                    // -+ x goes into scope
                              //  |
    {                         //  |
        let y = &5;           // ---+ y goes into scope
        let f = Foo { x: y }; // ---+ f goes into scope
        x = &f.x;             //  | | error here
    }                         // ---+ f and y go out of scope
                              //  |
    println!("{}", x);        //  |
}                             // -+ x goes out of scope
```
Named lifetime 은 스코프에 이름을 주는 것이다.



***
[RustBook](http://doc.rust-lang.org/stable/book/references-and-borrowing.html)