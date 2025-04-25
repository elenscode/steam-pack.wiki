아래는 주석과 코드를 기반으로 Rust 수명(Lifetime) 개념을 튜토리얼 형식으로 목차별로 정리한 예시입니다.

---

# Rust 수명(Lifetime) 튜토리얼

## 목차
1. 수명 애노테이션 기본 문법
2. 수명 생략 규칙
3. 수명 예제
   - 3-1. 명시적 수명 애노테이션
   - 3-2. 수명 생략 규칙: 하나의 입력 수명
   - 3-3. 메서드에서 &self의 수명
   - 3-4. 여러 수명 매개변수
   - 3-5. 구조체와 수명 애노테이션
   - 3-6. 'static 수명

---

## 1. 수명 애노테이션 기본 문법

```rust
// 'a는 수명 매개변수
fn example<'a>(param: &'a str) -> &'a str {
    param
}
```
- `'a`는 참조의 유효 기간을 명시적으로 지정합니다.

---

## 2. 수명 생략 규칙 (Lifetime Elision Rules)

Rust 컴파일러는 다음 3가지 규칙에 따라 수명을 자동으로 추론합니다.

---

## 3. 수명 예제

### 3-1. 명시적 수명 애노테이션

```rust
fn longest<'a>(x: &'a str, y: &'a str) -> &'a str {
    if x.len() > y.len() {
        x
    } else {
        y
    }
}
```
- 두 입력 참조와 반환값이 모두 같은 수명을 가짐을 명시.

---

### 3-2. 수명 생략 규칙: 하나의 입력 수명

```rust
fn first_word(s: &str) -> &str {
    let bytes = s.as_bytes();

    for (i, &item) in bytes.iter().enumerate() {
        if item == b' ' {
            return &s[0..i];
        }
    }

    &s[..]
}
```
- 입력이 하나일 때는 수명 애노테이션 생략 가능.

---

### 3-3. 메서드에서 &self의 수명

```rust
struct ImportantExcerpt<'a> {
    part: &'a str,
}

impl<'a> ImportantExcerpt<'a> {
    fn get_part(&self) -> &str {
        self.part
    }
}

fn main() {
    let novel = String::from("Call me Ishmael. Some years ago...");
    let first_sentence = novel.split('.').next().expect("문장을 찾을 수 없습니다.");
    let excerpt = ImportantExcerpt { part: first_sentence };
    println!("중요 발췌: {}", excerpt.get_part());
}
```
- 메서드에서 `&self`의 수명이 반환값에 자동 적용됨.

---

### 3-4. 여러 수명 매개변수

```rust
fn longest_with_announcement<'a, 'b>(
    x: &'a str, 
    y: &'a str, 
    announcement: &'b str
) -> &'a str {
    println!("주목! {}", announcement);
    if x.len() > y.len() { x } else { y }
}

fn main() {
    let s1 = String::from("긴 문자열");
    let s2 = String::from("짧은");
    let ann = String::from("가장 긴 문자열을 찾습니다!");
    
    let result = longest_with_announcement(&s1, &s2, &ann);
    println!("결과: {}", result);
}
```
- 여러 입력의 수명이 다를 때 명시적으로 구분.

---

### 3-5. 구조체와 수명 애노테이션

```rust
#[derive(Debug)]
struct Pair<'a> {
    x: &'a str,
    y: &'a str,
}

impl<'a> Pair<'a> {
    fn new(x: &'a str, y: &'a str) -> Pair<'a> {
        Pair { x, y }
    }
    
    fn longest(&self) -> &'a str {
        if self.x.len() > self.y.len() { self.x } else { self.y }
    }
}

fn main() {
    let s1 = String::from("긴 문자열입니다");
    let s2 = String::from("짧은");
    
    let pair = Pair::new(&s1, &s2);
    println!("페어: {:?}", pair);
    println!("가장 긴 문자열: {}", pair.longest());
}
```
- 구조체가 참조를 가질 때는 반드시 수명 명시 필요.

---

### 3-6. 'static 수명

```rust
fn return_static_str() -> &'static str {
    "이 문자열은 바이너리에 직접 포함되며 항상 유효합니다"
}

fn main() {
    let static_str = return_static_str();
    println!("정적 문자열: {}", static_str);
}
```
- `'static` 수명은 프로그램 전체에서 유효한 참조(주로 문자열 리터럴).

---

이렇게 각 예제와 주석을 목차별로 정리하면, Rust의 수명 개념을 체계적으로 복습하고 참고하기 좋습니다.

라이선스 유형이 1개인 유사한 코드가 있습니다.