아래는 Rust의 대여(Borrowing) 규칙을 목차와 예제 코드로 정리한 내용입니다.

---

# Rust 대여(Borrowing) 규칙

## 1. 불변 레퍼런스는 여러 개 가질 수 있다

```rust
let s = String::from("hello");

let r1 = &s;
let r2 = &s;
let r3 = &s;

println!("{}, {}, {}", r1, r2, r3); // 모두 사용 가능
```
- 여러 개의 불변 참조는 동시에 허용된다.

---

## 2. 가변 레퍼런스는 단 하나만 가질 수 있다

```rust
let mut s = String::from("hello");

let r1 = &mut s;
// let r2 = &mut s; // 에러! 두 번째 가변 참조는 허용되지 않음

r1.push_str(", world!");
println!("{}", r1);
```
- 한 시점에 하나의 가변 참조만 허용된다.
- 여러 가변 참조를 동시에 만들면 컴파일 에러가 발생한다.

---

이렇게 대여 규칙을 기억하면 Rust의 안전한 메모리 관리 원리를 이해하는 데 도움이 됩니다.