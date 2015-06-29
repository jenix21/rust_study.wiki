http://blog.rust-lang.org/2015/04/10/Fearless-Concurrency.html

Rust 프로젝트는 두가지 골치아픈 문제에 접하게 됐다.
* 어떻게 안전한 시스템 프로그램을 만들도록 할 것인가?
* 어떻게 동시성을 어려움 없이 구현하도록 할 것인가?

처음에 이 문제들 사이에 공통부분이 없는것 처럼 보였다. 그러나 놀랍게도 해결책은 동일했다.
: **Rust를 안전하게 만드는 도구들이, 동시성과 정면으로 씨름하는데 도움을 준다.**

가끔 메모리 안정성 버그와 동시성 버그는 유효한 상황이 아닐때 데이터를 접근하는 코드로 좁혀진다.
이를 위한 Rust 의 무기는 _ownership_, 시스템 프로그래머가 따라야 하는 접근제어(access control)을 위한 규율,
Rust 컴파일러가 정적으로 체크한다.

메모리 안정성을 위해, garbage collector 나 segfault 없이 프로그래밍 할 수 있으며, Rust 가 실수를 잡아준다.
동시성을 위해, 여러 패러다임(message passing, shared state, lock-free, purely functional)을 선택할 수 있으며, Rust 는 공통적인 위험들을 피하도록 해준다.

여기 Rust 에서 동시성에 대한 맛보기 들이 있다.
* [channel](http://static.rust-lang.org/doc/master/std/sync/mpsc/index.html) 은 메세지와 함깨 ownership 을 전송한다. 쓰레드간 포인터를 통해 접근을 위한 경합의 우려 없이 하나의 쓰레드에서 다른 쓰레드로 포인터를 보낼 수 있다. **Rust 의 channels 는 쓰레드 고립(isolation)을 수행한다.**
* [lock](http://static.rust-lang.org/doc/master/std/sync/struct.Mutex.html) 은 어떤 데이더를 보호해야 하는지 알고, Rust 는 lock 이 잡혀있을 때만 데이터 접근을 보장한다. 상태는 갑작스럽게 공유되지 않는다. **Rust에서는 데이터에 Lock을 걸지, 코드에 걸지 않는다.**
* 모든 데이터 타입은 멀티 쓰레드간 안전하게 데이터를 보낼 수 있는지 접근될 수 있는지 알고 있으며, Rust 에서는 이런 방식으로 안전하게 사용하도록 한다. 데이터 경합은 없으며 lock-free 데이터 구조 조차 없다. **쓰레드 안정성은 단지 문서에만 있는게 아니라, 법으로써 존재한다.**
* 쓰레드간에 스택 프레임 조차 공유 할 수 있다. Rust 는 다른 쓰레드가 사용중이더라도 스텍 프래임이 활상화 상태가 되도록 정적으로 보장한다. **가장 대담한 형태의 공유 조치도 Rust 에서는 안정성을 보장 받는다.**

이 모든 장점은 Rust 의 ownership model 로 부터 온다. 사실상, locks, channels, lock-free data structures 와 같은 것들은 라이브러리에 정의되어 있으며, 코어 언어에 정의되어 있지 않다. 이것은 Rust 가 동시성에 대한 접근에 _제한을 두지 않는 다는 것을 의미한다(open ended)_: 새로운 라이브러리는 단지 Rust ownership feature 를 사용하는 API 를 추가함으로써, 새로운 패러다임을 사용하거나 새로운 버그를 잡을 수 있다.

이 글의 목적은 어떻게 이런 것들이 돌아가는지에 대한 몇가지 아이디어를 주기 위함이다.

### Background: ownership

> Rust의 ownership 과 borrowing system 에 대한 overview 로 시작할 것이다. 이미 알고 있다면 두 개의 섹션을 넘어가고, 동시성 섹션으로 가도 된다. 깊이있는 소개를 원한다면, [Yehuda Katz's post](http://blog.skylight.io/rust-means-never-having-to-close-a-socket/) 로는 부족할 수 있고, [the Rust book](http://doc.rust-lang.org/book/ownership.html) 에서 자세히 볼 수 있다.

Rust에서 모든 값은 "owning scope"를 갖고 있다. value passing 과 returning 은 새로은 스코프로 ownership 을 전달하는 것을 의미한다. ("moving" it) 값이 하나의 스코프 끝까지 소유된다면 그 시점에 자동으로 파괴된다.

예제를 보자. 벡터를 만들고 몇 개의 요소를 넣는다.
```
fn make_vec() {
   let mut vec = Vec::new(); // owned by make_vec's scope
   vec.push(0);
   vec.push(1);
   // scope ends, `vec` is destroyed
```
값을 생성하는 최초의 스코프가 그것을 소유한다. make_vec 의 body 가 vec 에 대한 owning scope 이다.
owner 는 push 를 호출해서 변경하는 것처럼 vec로 뭐든 할 수 있다. 스코프가 끝날때까지 vec를 소유하고 있으면, 자동으로 할당해제 된다.

vector 가 리턴되거나 전달될 때가 더 흥미롭다.
```
fn make_vec() -> Vec<i32> {
    let mut vec = Vec::new();
    vec.push(0);
    vec.push(1);
    vec // transfer ownership to the caller
}

fn print_vec(vec: Vec<i32>) {
    // the `vec` parameter is part of this scope, so it's owned by `print_vec`
    for i in vec.iter() {
        println!("{}", i)
    }
    // now, `vec` is deallocated
}

fn use_vec() {
    let vec = make_vec(); // take ownership of the vector
    print_vec(vec);       // pass ownership to `print_vec`
}
```
이제 막 make_vec 의 스코프가 끝났고, vec 는 리턴되면서 이동되며, destroy 되지 않는다.
use_vec 같은 caller 가 vector의 ownership 을 받는다.

반면 print_vec 함수는 파라미터로 vec 를 받는다 vector 의 ownership 은 caller 로 부터 전달된다.
print_vec 함수는 더 이상 ownership 을 전달하지 않기 때문에, 스코프가 끝나면 vector 는 destory 된다.

ownership 이 이동되면, 더 이상 값을 사용할 수 없다. 예를 들어, use_vec 을 수정해보자.
```
fn use_vec() {
    let vec = make_vec();  // take ownership of the vector
    print_vec(vec);        // pass ownership to `print_vec`

    for i in vec.iter() {  // continue using `vec`
        println!("{}", i * 2)
    }
}
```
컴파일러를 돌리면, 에러가 발생한다.
```
error: use of moved value: `vec`
for i in vec.iter() {
         ^~~
```
컴파일러는 ownership 이 이동되었으므로, vec 를 더이상 사용할 수 없다고 말한다. 
vector 는 이미 destroy 되었기 때문에, 이렇게 처리되는 것이 좋다.
재앙이 사라졌다.

### Background: borrowing
print_vec 가 전달 받은 vector 을 destory 하도록 의도하지 않았기 때문에 만족할 만한 상태는 아니다.
원하는 것은 print_vec 가 임시로 vector 에 접근하도록 하는 것이며, 그 후로도 vector 을 계속 사용하는 것이다.

여기서 borrowing 이 나타난다.
Rust 에서 값에 접근하고자 할때, 호출하는 함수가 접근 할 수 있도록 빌려줄 수 있다.
**Rust는 leases를 체크하고, borrowsed 된 상태로 계속 있도록 하지 않을 것이다.**

값을 빌려주기 위해, & 연산자를 사용해 레퍼런스를 만들면 된다.
```
fn print_vec(vec: &Vec<i32>) {
    // the `vec` parameter is borrowed for this scope
    for i in vec.iter() {
        println!("{}", i)
    }
    // now, the borrow ends
}
fn use_vec() {
    let vec = make_vec();  // take ownership of the vector
    print_vec(&vec);       // lend access to `print_vec`
    for i in vec.iter() {  // continue using `vec`
        println!("{}", i * 2)
    }
    // vec is destroyed here
}
```
print_vec 는 vector 에 대한 레퍼런스를 받고, use_vec 는 &vec 를 통해서 빌려준다.
borrow 는 임시이므로, use_vec 는 vector 에 대한 ownership 을 갖고 있다. print_vec 가 리턴된 이후에도 계속 사용할 수 있다. (lease 는 종료됨)

각 레퍼런스는 제한된 스코프에서 유효하며, 컴파일러가 자동으로 결정한다. 레퍼런스는 두가지 형태로 사용한다.
* Immutable references &T : 공유는 할 수 있지만 변경할 수 없다. 동시에 같은 값에 대하 여러개의 &T를 만들 수 있지만, 다른 레퍼런스들이 active 일 경우, 변경할 수 없다.
* Mutable references &mut T : 변경은 허용하지만 공유하지 않는다. 값에 대해 &mut T 레퍼런스가 있다면, 그 시점에 다른 active 레퍼런스가 있을 수 없지만 값은 변경경 될 수 있다.

Rust 는 컴파일 타임이 이 규칙을 체크한다; borrowing 은 런타임 오버헤드가 없다.

왜 두 종류의 레퍼런스가 있나? 다음 함수를 보자.
```
fn push_all(from: &Vec<i32>, to: &mut Vec<i32>) {
    for i in from.iter() {
        to.push(*i);
    }
}
```
이 함수는 하나의 vector 를 순회하면서 요소를 다른 vector 에 넣는다.
iterator는 vector에서 현재, 최종 위치에 대한 포이터를 유지하면서, 하나씩 앞으로 나아간다.

두개의 인자에 같은 vector 를 넣으면 어떻게 될까?
```
push_all(&vec, &mut vec)
```
이건 재앙이다! vecter 에 요소를 넣으면, 어떤 경우 resize 가 필요해져서 메모리를 할당하고 요소들을 복사한다.
iterator 는 이전 메모리 영역을 가르키고 있기 때문에, segfault 나 더 나쁜 케이스의 메모리 불안정성을 만들어낸다.

운좋게도, rust는 **mutable borrow 가 활성화 될 때, 객체에 대한 다른 borrow 를 활성화 하지 않는다.**
아래아 같은 메세지를 출력한다.
```
error: cannot borrow `vec` as mutable because it is also borrowed as immutable
push_all(&vec, &mut vec);
                    ^~~
```
재앙은 사라졌다.

### Message passing
Rust 에서 기초적인 ownership 에 대해 다뤘다. 동시성에서 어떤 의미를 갖는지 살펴보자.
여러 스타일로 동시성 프로그래밍을 할 수 있는데, 특히 간단한 방법은 메세지 패싱이다
(쓰레드나 액터가 서로에게 메세지를 전달하는 방식으로 통신한다.)
이 방식을 지지하는 사람은 공유를 위해 함께 묶여있고, 통신하는 방식을 강조한다.

> 메모리를 공유하는 방식으로 통신하지 말라; 대신, 통신함으로써 메모리를 공유하라.
> - Effective Go

**Rust ownership 은 쉽게 이 조언을 compile-checked rule 로 변환하도록 한다.** 
아래의 channel API 를 고려해보자. (Rust 표준 라이브러리에 있는 [channels](http://static.rust-lang.org/doc/master/std/sync/mpsc/index.html) 는 약간 다르다.)
```
fn send<T: Send>(chan: &Channel<T>, t: T);
fn recv<T: Send>(chan: &Channel<T>) -> T;
```
Channel 는 전송하는 데이터 타입에 대해 generic 하다.(API의 `<T: Send>`)
Send 파트는 T는 쓰레드간 전달하는데 안전하고 고려되어야 한다는 것을 의미한다; 이것에 대해서는 나중에 다시
언급할 것이다. 지금은 Vec<i32> 가 Send 라는 것을 알면 된다.

Rust에서 항상 그런건 처럼, T를 send 함수로 전달한다는 것은 ownership을 전달한다는 것을 의미한다.
이 사실은 엄청난 결과를 만든다; 이것은 다음과 같은 코드는 컴파일 에러를 낸다는 것을 의미한다.
```
// Suppose chan: Channel<Vec<i32>>
let mut vec = Vec::new();
// do some computation
send(&chan, vec);
print_vec(&vec);
```
여기서 쓰레드는 vector 을 생성하고, 그것을 다른 쓰레드로 보낸다음 계속 사용한다.
다른 쓰레드는 vector 을 받아서 수정할 수 있으며, 이 쓰레드는 계속 수행되면서 print_vec 를 호출한다.
이것은 race condition 혹은 use-after-free bug 를 만들어낸다.

대신, Rust 컴파일러는 print_vec 호출에 대해 에러 메세지를 낸다.
```
Error: use of moved value `vec`
```
재앙은 사라졌다.

### Locks
동시성을 다루는 또 다른 방법은 수동적인, 공유 상태를 통해 쓰레드간 통신을 하도록 하는 것이다.

공유상태 동시성은 부당한 비난을 받기도 한다. lock 얻는 것을 잊거나, 잘못된 시점에 잘못된 데이터를 수정하는 것이
쉬워서 많은 사람들이 이런 스타일을 모두 피한다.

Rust는 이렇게 처리한다:
1. 공유상태 동시성은 그럼에도 불구하고 기본적인 프로그래밍 스타일이다. 시스템 코드, 최대 성능, 다른 스타일의
동시성 구현을 위해 필요하다.
2. 진짜 문제는 뜻하지 않은 공유상태 이다.

locking 혹은 lock-free 테크닉을 사용하던, Rust는 공유상태 동시성을 직접 다를 수 있는 툴을 제공하는 것을 목적으로 한다.

Rust에서 쓰레드들은 ownership 때문에 자동으로 각자로 부터 '고립' 된다.
쓰레드는 데이터를 소유하거나 mutable borrow 를 얻었을 때만 write 할 수 있다.
두 방법 모두, **쓰레드는 한순간 데이터를 접근하는 유일한 대상이 되도록 보장한다.**
어떻게 동작하는지 보기 위해, lock 에 대해 살펴보자.

mutable borrow 는 다른 borrow 와 동시에 발생할 수 없다는 것을 기억하기 바란다.
lock은 실행 중에 동기화(synchronization) 같은 보장(상호배제)을 제공한다.
이것은 locking API가 Rust의 ownership system을 직접 hooking 하도록 한다.

여기 단순화된 버전이 있다. ([표준 라이버리](http://static.rust-lang.org/doc/master/std/sync/struct.Mutex.html)는 더 ergonomic 하다):
```
// create a new mutex
fn mutex<T: Send>(t: T) -> Mutex<T>;
// acquire the lock
fn lock<T: Send>(mutex: &Mutex<T>) -> MutexGuard<T>;
// access the data protected by the lock
fn access<T: Send>(guard: &mut MutexGuard<T>) -> &mut T;
```
이 locking API 는 몇몇 관점에서 일반적이니 않다.

첫째, Mutex 타입은 **lock에 의해 보호되는 데이터** 타입 T에 대해 generic 하다.
Mutex 를 만들면, 데이터에 대한 ownership 을 mutex 로 전달하고, 곧바로 데이터에 대한 접근 포기한다.
(Lock는 처음 만들어질 때, unlock 된다.)

나중에, 
