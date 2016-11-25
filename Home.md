### rust 문서 한글화
[rust-doc-korean](https://www.penflip.com/sarojaba/rust-doc-korean)

### Cargo

빌드 옵션
```
// toml 파일에 [[examples]] 정의중에 name 이 'msgsend' 빌드
cargo build --examples msgsend 
cargo build --no-bins
cargo build --only-libs
```

[cargo build script](http://doc.crates.io/build-script.html)

### Tools
자동 설치 스크립트 - [rustup](https://github.com/rust-lang/rustup)

러스트 REPL - [rusti](https://github.com/murarth/rusti)
* nightly 빌드로 계속 테스트 되고 있음.
* `rustup.sh --channel=nightly --date=2015-06-10` 날짜를 지정해서 nightly 로 업그레이드.
  * date 를 지정하지 않으면 몇일전 빌드를 받음.

### Quick

[Rust Book](http://doc.rust-lang.org/book/) - [슬라이드 정리](https://docs.google.com/presentation/d/1T9FKCCYu9GWHdxbhR77h2D9hW6CoW-Hc5KAPqHjV6FQ/edit#slide=id.g536794bd9_02)

[RustByExample](http://rustbyexample.com/)

### Read

[into_rust()](http://intorust.com/)

[Learn You a Rust for Great Good!](http://pro.theta.eu.org/2016/03/12/learn-you-a-rust-for-great-good.html)

[The Little Book of Rust Macros](https://danielkeep.github.io/tlborm/book/index.html) **

[Asynchronous IO in Rust](https://medium.com/@paulcolomiets/asynchronous-io-in-rust-36b623e7b965)

[Practical differences between Rust closures and functions](http://ricardomartins.cc/2015/10/12/practical_differences_between_rust_closures_and_functions/)

[Rust Intro](http://pnkfelix.github.io/cyot/tutorial/slides/whistler_rust_intro.html#/)^s **

[Rust: A Type System You Didn't Know You Wanted](http://pnkfelix.github.io/curry-on2015.html?utm_content=buffer36c14&utm_medium=social&utm_source=twitter.com&utm_campaign=buffer#/)^s **

[Peeking inside Trait Objects](http://huonw.github.io/blog/2015/01/peeking-inside-trait-objects/)

[24 days of Rust - itertools](https://zsiciarz.github.io/24daysofrust/book/day7.html)

[IJSON IN RUST: OBJECT BUILDER](http://softwaremaniacs.org/blog/2015/07/09/ijson-in-rust-builder/)

[A Pythonist getting Rusty these days... (Part 1)](http://wafflespeanut.github.io/blog/2015/07/05/a-pythonist-getting-rusty-these-days-dot/)

[Rust Tutorial](http://aml3.github.io/RustTutorial/) **

[Error Handling in Rust](http://blog.burntsushi.net/rust-error-handling/) **

[Error Handling in Rust](https://facility9.com/2016/03/error-handling-in-rust/)

[Class 9: Pointers in Rust](http://rust-class.org/class-9-pointers-in-rust.html) **

[Learn X in Y minutes](http://learnxinyminutes.com/docs/rust/) *

[Rust for Rubyists](http://www.rustforrubyists.com/book/index.html) *

[Iterator Blocks for Rust - Feature Survey](https://michaelwoerister.github.io/2013/08/10/iterator-blocks-features.html) *

[A Journey into Iterators](http://hoverbear.org/2015/05/02/a-journey-into-iterators/) *

[Rust Iterator Cheat Sheet](https://danielkeep.github.io/itercheat_baked.html) *

[Rust for Python Programmers](http://lucumr.pocoo.org/2015/5/27/rust-for-pythonistas/)

[Effectively Using Iterators In Rust](http://hermanradtke.com/2015/06/22/effectively-using-iterators-in-rust.html)

[jupyter multiple pythons](http://blog.nacyot.com/articles/2015-05-08-jupyter-multiple-pythons/)

#### FFI

[Establishing the Rust-Python FFI](http://wafflespeanut.github.io/blog/2015/07/08/a-pythonist-getting-rusty-these-days-dot-dot-dot-part-2/)

[Calling Rust from other languages](https://speakerdeck.com/zsiciarz/calling-rust-from-other-languages)^s

[Exploiting Ousterhout’s Dichotomy for fast longitude, latitude to BNG conversion, using Rust, threads, and Python FFI.](http://sensitivecities.com/rust-python-ffi-bng-EN.html)

### Servo

[Revamped Parallel Layout in Servo](http://pcwalton.github.io/)

[Parallel page rendering with Mozilla Servo](https://lwn.net/Articles/647969/)

### Lib

[rust zmq](https://github.com/erickt/rust-zmq)

### Tools

[kcov](https://users.rust-lang.org/t/tutorial-how-to-collect-test-coverages-for-rust-project/650)

### Code

[Embedded scripting in Rust](http://www.jonathanturner.org/2016/03/embedded-scripting-in-rust.html)

[jupyter-rs](https://github.com/pwoolcoc/jupyter-rs)