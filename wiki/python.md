# Python

## 파이썬의 특징
- 대부분의 OS에서 동일한 방식으로 사용할 수 있다.
- 그러나, 느리다... 

## 파이썬 사용 시 필요한 도구
- 텍스트 에디터 : 파이썬 코드를 입력할 수 있는 도구
- 파이썬 인터프리터 : 파이썬 코드를 실행할 수 있는 도구

## 파이썬의 인터랙티브 셸이란
![alt text](image-7.png)

- 명령 프롬프트에 코드를 입력해서 실시간 대화처럼 실행할 수 있는 셸

## 파이썬 기본 용어들

![alt text](image-10.png)

- 문장(statement) : 실행 가능한 코드의 최소 단위

- 프로그램(program) : 문장들이 모인 것
```python
print("Python Programming") # statement
10 + 20 # statement
```

- 표현식(expression) : 어떤 특정 값을 만들어내는 간단한 코드
```python
273
10 + 20 + 30 * 10
"Python Programming"
```

- 키워드(keyword) : 특별한 의미가 부여된 단어, 미리 사용하겠다고 걸려있는 예약어 ( 사용 불가 ), 파이썬은 case-sensitive 함
  
![alt text](image-11.png)

- 파이썬에서 키워드 체크하는 법
```python
import keyword
print(keyword.kwlist)
```

- 식별자(identifier) : 프로그래밍 언어에서 이름을 붙일 때 사용하는 단어, 알파벳으로 **의미 있는 단어**를 사용하는 것이 관례
  - 키워드 사용 불가
  - 특수 문자는 `_` 언더바만 허용
  - 숫자로 시작 불가
  - 공백 포함 불가
  - 스네이크 케이스(snake_case) : 단어 사이에 언더바(`_`)를 써서 식별자를 만드는 것 - `item_list`, `login_status` 
  - 카멜 케이스(CamelCase) : 단어들의 첫 글자를 대문자로 만들어 식별자를 만드는 것( 파이썬은 특이하게 첫 글자를 소문자로 적는 캐멀 케이스는 사용하지 않음 ) - `ItemList`, `LoginStatus`

![alt text](image-12.png)
- 참고: 파이썬의 식별자 구분법

- 주석(comment) : 프로그램의 진행에는 영향을 주지 않는 코드, 프로그램을 설명하기 위해서 사용한다. 
  - 사용 시: `#`을 주석 처리하고자 하는 부분의 앞에 붙인다.
```python
print("Hello! Python Programming...") # 문자열을 출력합니다.
```

- 연산자 : 값과 값 사이에 무언가 기능을 적용할 때 사용하는 것 ( 스스로 값이 될 수는 없음 ) `+`, `-` 등...

```python
1 + 1
10 - 10
```

- 리터럴(literal) : 숫자든 문자든 **특정한 값 그자체**를 의미함
```python
1
10
"Hello"
```

## 파이썬의 기본 출력 함수 print()
- `print(출력1, 출력2, ...)` : 괄호 안에 출력하고 싶은 것들을 나열함.

```python
print(52) # 하나만 출력 가능

print(52, 273, "Hello") # 여러 개 출력 시 default로 사이 공백 추가
>>> 52 273 Hello

print("안녕하세요", "저의", "이름은", "윤인성입니다!")
>>> 안녕하세요 저의 이름은 윤인성입니다!

print() # 아무것도 입력 안하고 print 사용 시 줄바꿈만

```python
# 하나만 출력합니다.
print("# 하나만 출력합니다.")
print("Hello Python Programming...!")
print()

# 여러 개를 출력합니다.
print("# 여러 개를 출력합니다.")
print(10, 20, 30, 40, 50)
print("안녕하세요","저의","이름은","윤인성입니다!")
print()

# 아무것도 입력하지 않으면 단순하게 줄바꿈합니다.
print("# 아무것도 출력하지 않습니다.")
print("--- 확인 전용선 ---")
print()
print()
print("--- 확인 전용선 ---")
```

![alt text](image-13.png)

