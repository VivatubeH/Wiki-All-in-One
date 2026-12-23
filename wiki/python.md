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

## 파이썬의 기본 자료형 
- 문자열(string) : 메일 제목, 메시지 내용 등  
  - `"안녕하세요"`, `"Hello World"`
- 숫자(number) : 물건의 가격, 학생의 성적 등
  - `52`, `273`, `103.32`
- 불(boolean) : 친구의 로그인 상태
  - `True`, `False`

## 파이썬에서 자료형 확인 함수
- `type()` : 자료의 형식을 확인한다.

```python
print(type("안녕하세요"))
<class 'str'>

print(type(273))
<class 'int'>
```

![alt text](image-14.png)

- 참: `.py` 파일로 실행 시에는 `print()`가 있어야 화면에 찍힘

## 파이썬의 문자열
- 큰 따옴표로 감싸거나, 작은 따옴표로 감싸면 **문자열**

```python
print("안녕하세요") # 큰 따옴표로 감싼 문자열
print('안녕하세요') # 작은 따옴표로 감싼 문자열

print(""안녕하세요"라고 말했습니다.") # 오류(error)
# 파이썬에서는 자료(문자열)와 자료(문자열)을 단순 나열할 수 없다. (Syntax Error)
print('"안녕하세요"라고 말했습니다.') # 정상 실행
print("'배가 고픕니다'라고 생각했습니다") # 정상 실행
```

- 파이썬에서 문자열 내부에 큰따옴표 넣기 : 작은따옴표로 감싼다.
- 파이썬에서 문자열 내부에 작은따옴표 넣기 : 큰따옴표로 감싼다.

## 파이썬의 이스케이프 문자(escape character)
- 역슬래시 기호(`\`)와 함께 조합해서 사용하는 특수한 문자
- `\"` : 큰따옴표를 의미
- `\'` : 작은따옴표를 의미
- `\n` : 줄바꿈을 의미
- `\t` : 탭을 의미
- `\\` : 역슬래시(`\`)를 의미

```python
print("\"안녕하세요\" 라고 말했습니다.")
print('\'배가 고픕니다\'라고 생각했습니다.')

print("안녕하세요\n안녕하세요")
print("안녕하세요\t안녕하세요")
```

```python
print("이름\t나이\t지역")
print("윤인성\t25\t강서구")
print("윤아린\t24\t강서구")
print("구름\t3\t강서구")

print("\\ \\ \\ \\")
```

- 이스케이프 문자(`\t`)로 탭 사용
- 역슬래시(`\`) 자체 출력을 위해 `\\`를 사용

## 파이썬의 여러 줄 문자열
- 큰 따옴표 또는 작은 따옴표를 세 번 반복한 기호 사용
- 내부에서 `Enter`를 누른 곳마다 줄바꿈이 일어남

```python
print("""
동해물과 백두산이 마르고 닳도록
하느님이 보우하사 우리나라 만세
무궁화 삼천리 화려강산 대한사람
대한으로 길이 보전하세
""")
```

![alt text](image-15.png)

## 여러 줄 문자열 사용 시, 의도치 않은 줄바꿈 방지
- 줄 뒤에 `\` 기호를 사용하면 '코드를 쉽게 보려고 줄바꿈한 것이고, 실질적인 줄바꿈이 아님'을 뜻함. 

```python
print('''\
동해물과 백두산이 마르고 닳도록
하느님이 보우하사 우리나라 만세
무궁화 삼천리 화려강산 대한사람
대한으로 길이 보전하세\
''')
```

![alt text](image-16.png)

## 파이썬의 문자열 연결 연산자 `+`
- `+` 연산자로 문자열 연결 연산을 적용할 수 있다.
- 두 문자열을 연결하여 새로운 문자열을 만들어낸다.
  - `"문자열" + "문자열"`

```python
print("안녕" + "하세요")
print("안녕하세요" + "!")

print("안녕하세요" + 1) # 오류 TypeError : can only concatenate str(not "int") to str
print("안녕하세요" + "1") # 정상 동작 
```

## 파이썬의 문자열 반복 연산자 `*`
- 문자열을 숫자와 `*` 연산자로 연결 시 문자열을 반복할 수 있다.
  - 순서는 `문자열*숫자`, `숫자*문자열` 둘 다 상관없음

```python
print("안녕하세요" * 3)
print(3 * "안녕하세요")
```

## 파이썬의 문자 선택 연산자 `[]`
- 문자열 내부의 문자 하나를 선택할 수 있다.
- 대괄호(`[]`)안에 선택할 문자의 위치를 지정한다. 
  - 이 숫자를 인덱스(index)라고 한다.
- 숫자를 0부터 세는 제로 인덱스(zero index), 숫자를 1부터 세는 원 인덱스(one index)로 구분할 수 있다.
  - 파이썬에서는 `제로 인덱스` 유형을 사용한다. (**0부터 센다.**)
  - 음수를 입력 시 뒤에서부터 선택이 가능하다. (이 때는, **-1부터 센다.**)

```python
print("문자 선택 연산자에 대해 알아볼까요?")
print("안녕하세요"[0])
print("안녕하세요"[1])
print("안녕하세요"[2])
print("안녕하세요"[3])
print("안녕하세요"[4])
```

![alt text](image-17.png)

```python
print("문자를 뒤에서부터 선택해 볼까요?")
print("안녕하세요"[-1])
print("안녕하세요"[-2])
print("안녕하세요"[-3])
print("안녕하세요"[-4])
print("안녕하세요"[-5])
```

![alt text](image-18.png)

## 문자열 범위 선택자(슬라이싱) `[:]`
- 문자열의 특정 범위를 선택할 때 사용하는 연산자
- 범위를 지정할 수 있고, 범위는 대괄호 안 위치를 콜론(:)으로 구분해서 지정한다.
  - 범위 지정시에도 마지막 숫자를 포함하거나, 포함하지 않거나 두 가지가 있음.
  - 파이썬은 `마지막 숫자를 포함하지 않음`으로 적용한다.
- 대괄호 안에 넣는 숫자 둘 중 하나를 생략해서 사용도 가능하다.
  - 뒤의 값 생략 : **가장 최대 위치(마지막 글자)까지**
  - 앞의 값 생략 : **가장 앞쪽의 위치(첫 번째 글자)까지**

```python
print("안녕하세요"[0:2]) # 안녕
print("안녕하세요"[1:3]) # 녕하
print("안녕하세요"[2:4]) # 하세
```

```python
print("안녕하세요"[1:]) #녕하세요
print("안녕하세요"[:3]) #안녕하
```

## IndexError(index out of range) 예외
- IndexError 예외 : 리스트/문자열의 수를 넘는 요소/글자 선택 시 발생하는 예외

![alt text](image-19.png)

## 문자열의 길이 구하기 `len()` 
- `len()` : 문자열의 길이를 구할 때 사용하는 함수
  - 괄호 내부에 문자열 넣을 시, 문자열의 문자 개수(문자열 길이)를 셈

```python
print(len("안녕하세요")) #5
```

- 참고: 함수가 위처럼 여러 번 중첩되어 있으면 괄호 안쪽부터 먼저 실행

## 파이썬의 숫자 2종류
- 정수 : integer (소수점이 없는 수)
- 부동 소수점 : 소수점의 위치를 바꾸어도 같은 숫자, 즉 실수를 의미하는 또 다른 용어(float)
  
```python
print(type(0)) # <class 'int'>
print(type(0.0)) # <class 'float'>
```

- 같은 크기여도 소수점이 있냐 없냐에 따라, int / float 자료형이 갈린다.

## 파이썬 기본 사칙 연산자

```python
print("5 + 7 = ", 5 + 7) # 덧셈 '+'
print("5 - 7 = ", 5 - 7) # 뺄셈 '-'
print("5 * 7 = ", 5 * 7) # 곱셈 '*'
print("5 / 7 = ", 5 / 7) # 나눗셈 '/'
print("3 // 2 = ", 3 // 2) # 몫 연산 '//'
print("5 % 2 = ", 5 % 2) # 나머지 연산 '%'
print("2 ** 4 = ", 2 ** 4) # 제곱 연산 '**'
```

- 파이썬에서 `/`는 기본적으로 float 나눗셈, `//`는 정수 몫연산임에 주의하자.

## 파이썬의 연산자 우선순위

```python
print(2 + 2 - 2 * 2 / 2 * 2) # 0.0
print(2 - 2 + 2 / 2 * 2 + 2) # 4.0
```

- `곱셈`, `나눗셈`이 `덧셈`, `뺄셈`보다 우선한다.
- 같은 우선순위일 때는 왼쪽에서 오른쪽 순으로 계산한다.

```python
print((5 + 3) * 2)
print(5 + (3 * 2))
```

- 먼저 연산하고 싶으면 괄호로 감싸주면 된다. 
- 단, 연산자 우선순위의 명확성을 위해서라도 확실한 경우에도 괄호로 감싸주는 것이 좋음.

## TypeError 예외
- 연산이 지원되지 않는 자료형끼리 연산할 때 발생하는 예외 (예: str + int. int + float는 가능)
- 변수를 사용할 시 내부 자료형에 유의해야 한다.

```python
string = "문자열"
number = 273
string + number # 서로 다른 타입 연산시 예외 발생
```

![alt text](image-38.png)

## 문자열 연산자의 우선순위
- 숫자 연산과 마찬가지로 *가 +보다 우선하고, 괄호로 우선순위를 높일 수 있음.

```python
print("안녕" + "하세요" * 3)
print(("안녕" + "하세요") * 3)
print("안녕" + ("하세요" * 3))
```

![alt text](image-39.png)

## 파이썬의 변수
- 변수 : 값을 저장할 때 사용하는 식별자, 기본적으로 모든 자료형을 저장 가능하다.
- 다른 프로그래밍 언어와는 다르게, **변수에 자료형을 미리 지정하지 않는다.**

![alt text](image-40.png)

```python
변수 = 값
```
- 변수 선언 : 변수를 생성하는 것.
- 변수에 값 할당 : 변수에 값을 넣는 것.
- 변수를 참조하다 : 변수에 있는 값을 쓰는 것. 즉, 참조를 사용이라고 받아들이면 직관적

```python
pi = 3.14159265 # 변수 선언 및 값 할당

# 변수 참조 후 계산
print(pi - 2) 
print(pi * 2) 
print(pi % 2)
print(pi * pi)

# 이 때도, 다른 타입과 연산 시 TypeError 발생
print(pi + "안녕하세요") 
```

```python
# 변수 선언과 할당
pi = 3.14159265
r = 10

# 변수 참조
print("원주율 =", pi) # print는 인자 사이에 default로 공백 추가함에 주의
print("반지름 =", r)
print("원의 둘레 =", 2 * pi * r) # 원의 둘레
print("원의 넓이 =", pi * r * r) # 원의 넓이
```

## 파이썬의 복합 대입 연산자
- 복합 대입 연산자 : 기본 연산자와 `=` 연산자를 함께 조합해서 만든 연산자 (기본 연산자의 결과를 대입)

```python
number = 100

number += 10 # 10을 더한 후 대입
print(number) # 110

number -= 10 # 10을 뺀 후 대입
print(number) # 100

number *= 2 # 2를 곱한 후 대입
print(number) # 200

number /= 2 # 2로 나눈 후 대입
print(number) # 100.0

number %= 2 # 2로 나머지 연산 후 대입
print(number) # 0.0 ( 짝수 )

number = 2
number **= 5 # 5제곱 후 대입
print(number) # 32
```

- `+=`, `-=`, `*=`, `/=`, `%=`, `**=` 핵심은 연산 후 대입

```python
string = "안녕하세요"
string += "!" # 문자열 결합 연산 후 대입
print(string) # 안녕하세요!
string += "!" 
print(string) # 안녕하세요!!

word = "좋아요"
word *= 3 # 문자열 * 3 연산 후 대입
print(word) # 좋아요좋아요좋아요
```

- 문자열도 마찬가지로 `+`, `*` 기존 연산에 복합대입 적용이 가능하다.

## 파이썬 명령 프롬프트에서 사용자로부터 입력받기 : input()
- `input()` : 명령 프롬프트에서 사용자로부터 데이터를 입력받을 때 사용하는 함수
  - `input(프롬프트 문자열)` : 프롬프트 문자열 - 사용자에게 보여줄 요구 안내 내용

```python
string = input("인사말을 입력하세요> ") 
print(string) # 리턴값(함수의 결과로 나오는 값) : 입력받은 문자열
```
![alt text](image-41.png)
- 참고 : 프로그램이 실행 도중 위처럼 잠시 멈추는 것을 블록(block)이라고 함. (입력 대기중)

```python
number = input("숫자를 입력하세요> ")
print(number)
print(type(number)) # input()은 사용자가 무엇을 입력하든 결과는 문자열로 고정
```

- `input()` 함수는 사용자가 무엇을 입력하든 결과는 항상 문자열 자료형

![alt text](image-42.png)

## 문자열을 숫자로 변환
- 캐스트(cast) : 자료형을 변환하는 것
- 정수로 바꿀 때는 `int()`, 실수로 바꿀 때는 `float()`를 쓴다.

```python
string_a = input("입력A> ")
int_a = int(string_a)

string_b = input("입력B> ")
int_b = int(string_b)

print("문자열 자료:", string_a + string_b) # string 타입끼리 문자열 결합
print("숫자 자료:", int_a + int_b) # int로 변환 이후라 숫자 연산
```

```python
output_a = int("52")
output_b = float("52.273")

print(type(output_a), output_a) # int형
print(type(output_b), output_b) # float형

# output_c = int("52.0") # ValueError, 소수점이 있으면 정수로 파싱 불가
output_d = float("52") # 그러나, 정수 문자열도 실수로 파싱 가능하기 52.0으로 변환이 됨.
```

- 소수점이 있으면 정수로 변환이 불가능함에 유의해야 한다.

```python
input_a = float(input("첫 번째 숫자> "))
input_b = float(input("두 번째 숫자> "))

print("덧셈 결과:", input_a + input_b)
print("뺄셈 결과:", input_a - input_b)
print("곱셈 결과:", input_a * input_b)
print("나눗셈 결과:", input_a / input_b)
```

- float() 함수를 사용해서 연산 결과는 기본적으로 소수점을 포함한 형태가 된다.

## ValueError 예외
- ValueError 예외 : `변환할 수 없는 것`을 변환하려고 할 때 발생하는 예외
  - 1. 숫자가 아닌 것을 숫자로 변환하려고 할 때
  - 2. 소수점이 있는 숫자 형식 문자열을 int() 함수로 변환하려 할 때

```python
# 숫자가 아닌 것을 숫자로 변환하려고 할 때
int("안녕하세요")
float("안녕하세요")
```

![alt text](image-43.png)

```python
int("52.273") # 소수점이 있는 숫자 형식 문자열을 int()로 변환하려 할 때
```

![alt text](image-44.png)

## 다른 자료형을 문자열로 바꾸기 : `str(다른자료형)`
- `str(다른자료형)` : 다른 자료형이 str, 즉 문자열로 변환된다.

```python
output_a = str(52)
output_b = str(52.273)
output_c = str(True)
output_d = str(False)

print(type(output_a), output_a)
print(type(output_b), output_b)
print(type(output_c), output_c)
print(type(output_d), output_d)
```

![alt text](image-45.png)

## format() : 모든 타입을 문자열로 변환해서 끼워넣는 함수
- `format()` : 중괄호의 개수만큼 숫자를 문자열로 만듬

```python
string_a = "{}".format(10) # 1개의 숫자를 문자열로 변환
print(string_a, type(string_a)) # 10 <class 'str'>

string_b = "{}{}".format(10, 20) # 2개의 숫자를 문자열로 변환
print(string_b, type(string_b)) # 단, 결과는 합쳐진 문자열 1개가 

string_c = "{}{}{}{}{}".format(101, 202, 101.11, 202.123, 333.1312) # 5개의 숫자를 문자열로 변환
print(string_c, type(string_c)) # 단, 결과는 합쳐진 문자열 1개
```

```python
# format() 함수로 숫자를 문자열로 변환
format_a = "{}만 원".format(5000)
format_b = "파이썬 열공하여 첫 연봉 {}만원 만들기".format(5000)
format_c = "{} {} {}".format(3000, 4000, 5000)
format_d = "{} {} {}".format(1, "문자열", True)

# 출력하기
print(format_a)
print(format_b)
print(format_c)
print(format_d)
```

```python
string_a = "{}{}".format(1, 2, 3, 4, 5) # 매개변수가 {}보다 많으면 그냥 버려짐. 오류 x
print(string_a)

string_b = "{}{}{}".format(1, 2) # {}가 매개변수보다 많으면 IndexError 예외가 발생함
```
![alt text](image-46.png)

## format으로 출력 형식 지정 - 정수

```python
# 정수
output_a = "{:d}".format(52)

# 특정 칸에 출력하기
output_b = "{:5d}".format(52) # 5칸
output_c = "{:10d}".format(52) # 10칸

# 빈칸을 0으로 채우기
output_d = "{:05d}".format(52) # 양수
output_e = "{:05d}".format(-52) # 음수
print("# 기본")
print(output_a)
print("# 특정 칸에 출력하기")
print(output_b)
print(output_c)
print("# 빈 칸을 0으로 채우기")
print(output_d)
print(output_e)
```

- `{:d}` : 출력 타입을 정수로 지정, 정수만 매개변수로 올 수 있음
- `{:5d}, {:10d}` : 뒤에서부터 칸 수 지정. 
- `{:05d}, {:-05d}` : 뒤에서부터 칸 수 지정 + 앞은 0으로 채움
![alt text](image-47.png)

```python
# 기호와 함께 출력
output_f = "{:+d}".format(52) # 양수 
output_g = "{:+d}".format(-52) # 음수 ( +를 붙이면 부호를 항상 명시한다. )
output_h = "{: d}".format(52) # 양수 : 기호 부분 공백
output_i = "{: d}".format(-52) # 음수 : -를 유지

print("# 기호와 함께 출력하기")
print(output_f) # +52
print(output_g) # -52
print(output_h) #  52
print(output_i) # -52
```

- `{:+d}` : 부호를 항상 명시
- `{: d}` : 줄 맞춤용 특수 포맷

```python
# 조합하기
output_h = "{:+5d}".format(52) # 5칸 오른쪽 정렬 + 부호 표시
output_i = "{:+5d}".format(-52) # 5칸 오른쪽 정렬 + 부호 표시
output_j = "{:=+5d}".format(52) # = 활용 기호 공백 조합, 부호는 맨 앞 고정, 빈 칸은 공백
output_k = "{:=+5d}".format(-52) # = 활용 기호 공백 조합, 부호는 맨 앞 고정, 빈 칸은 공백
output_l = "{:+05d}".format(52) # 부호는 맨 앞 고정, 빈 칸은 0으로 채움
output_m = "{:+05d}".format(-52) # 부호는 맨 앞 고정, 빜 칸은 0으로 채움

print("# 조합하기")
print(output_h)
print(output_i)
print(output_j)
print(output_k)
print(output_l)
print(output_m)
```

![alt text](image-48.png)

## format으로 출력 형식 지정 - 부동 소수점

```python
output_a = "{:f}".format(52.273)
output_b = "{:15f}".format(52.273) # 15칸 만들기
output_c = "{:+15f}".format(52.273) # 15칸에 부호 추가
output_d = "{:+015f}".format(52.273) # 15칸에 부호 추가하고 0으로 채우기

print(output_a)
print(output_b)
print(output_c)
print(output_d)
```

- 출력 형태 지정

![alt text](image-49.png)

```python
output_a = "{:15.3f}".format(52.273) # 소수점 아래 셋째자리로 반올림 
output_b = "{:15.2f}".format(52.273) # 소수점 아래 둘째자리로 반올림
output_c = "{:15.1f}".format(52.273) # 소수점 아래 첫째자리로 반올림

print(output_a)
print(output_b)
print(output_c)
```

- 소수 몇 번째 자리까지 표시할 지 지정 ( 부동 소수점 )
  - 기본적으로 내부에서 자동 반올림

```python
output_a = 52.0
output_b = "{:g}".format(output_a) # {:g} - 의미없는 0을 소수점 제거 후 출력
print(output_a)
print(output_b)
```

- `{:g}` : 소수점 중 의미없는 0을 제거 후 출력

## 대소문자 바꾸기 - upper(), lower()
- upper() : 문자열의 알파벳을 대문자로
- lower() : 문자열의 알파벳을 소문자로
  - 단, **원본 변경이 아님**, 비파괴적 함수

```python
a = "Hello Python Programming...!"
b = "1234abdEFG32" # 숫자가 포함된 문자열 

print(a.upper()) # 대문자로 출력
print(a.lower()) # 소문자로 출력

# 숫자가 포함된 문자열
print(b.upper()) # 알파벳만 변환
print(b.lower()) # 알파벳만 변환

# 원본 확인
print(a) # 비파괴적 함수라 원본은 유지됨
print(b) # 비파괴적 함수라 원본은 유지됨
```

- 숫자가 포함되어 있어도 정상작동한다. (알파벳만 변환)
- 비파괴적 함수로 원본은 유지된다.

## 문자열 공백 제거하기 : strip()
- 기본적으로 띄어쓰기, 탭, 줄바꿈등도 포함해서 제거함
- `strip()` : 문자열 양옆의 공백을 제거한다.
- `lstrip()` : 문자열 왼쪽의 공백을 제거한다.
- `rstrip()` : 문자열 오른쪽의 공백을 제거한다.

```python
input_a = """
    안녕하세요
문자열의 함수를 알아봅니다
"""

print(input_a) # 앞에 의도하지 않은 공백이 포함됨
print(input_a.strip()) # 앞뒤 whitespace 모두 제거(띄어쓰기, 줄바꿈, 탭 등)
```

![alt text](image-50.png)

## 문자열의 구성 파악하기 : isOO()
- `isalnum()` : 알파벳 또는 숫자로만 이루어져 있는지 확인
- `isalpha()` : 알파벳으로만 이루어져 있는지 확인
- `isidentifier()` : 식별자로 사용가능한지 확인
- `isdecimal()` : 정수형태인지 확인
- `isdigit()` : 숫자로 인식될 수 있는지 확인
- `isspace()` : 공백으로만 구성되어 있는지 확인
- `islower()` : 소문자로만 구성되어 있는지 확인
- `isupper()` : 대문자로만 구성되어 있는지 확인

```python
string_a = "sdjfklsdkfj121213"
print(string_a.isalnum()) # 알파벳과 숫자로만 구성 True
print("232adasf-".isalnum()) # False

string_b = "sdjflkskdjasFSDFaDAS"
print(string_b.isalpha()) # 알파벳으로만 구성되어 있음 True
print("adasd23".isalpha()) # False

string_c = "simon_D" 
print(string_c.isidentifier()) # 식별자로 사용 가능한 True
print("3simon".isidentifier()) # 숫자로 시작 False
print("simon-D".isidentifier()) # 하이픈 사용 불가 False

string_d = "109"
print(string_d.isdecimal()) # 정수 형태이니 True
print("109.12".isdecimal()) # 정수 형태가 아님 False

string_e = "102.32"
print(string_e.isdigit()) # 함정: 글자 하나하나가 숫자여야 True, 따라서 False
print("102.3d".isdigit()) # 숫자로만 이루어지지 않음 False 

string_f = "\n \t"
print(string_f.isspace()) # 공백(화이트 스페이스 포함)으로만 이루어짐 True
print(" d ".isspace()) # 공백이 아닌 문자 포함이니 False

string_g = "adjksjkfe" 
print(string_g.islower()) # 소문자로만 구성되어 있으니 True
print("sdfjksdD".islower()) # 소문자가 아닌 문자가 포함되어 있으니 False

string_h = "SDFDF" 
print(string_h.isupper()) # 대문자로만 구성되어 있으니 True
print("sDFE".isupper()) # 대문자가 아닌 문자가 포함되어 있으니 False
```

- 외우기보단 이런 게 있다는 것 인지하기

## 문자열에서 특정 문자열 등장 위치 찾기 : find(), rfind()
- find() : 왼쪽부터 찾아서 처음 등장하는 위치를 찾는다.
- rfind() : 오른쪽부터 찾아서 처음 등장하는 위치를 찾는다.

```python
output_a = "안녕안녕하세요".find("안녕") 
print(output_a) # 0 -> 출력은 해당 문자열의 시작 인덱스 기준

output_b = "안녕안녕하세요".rfind("안녕") 
print(output_b) # 2 -> 2번째에 등장하는 안녕을 셈. 뒤에서부서 센 결과
```

## 문자열 내부에 어떤 문자열이 있는지 확인 : `in 연산자`
- `타겟 in 원본` : 원본에 타겟 문자열이 있는가

```python
print("안녕" in "안녕하세요") # 있으니 True
print("잘자" in "안녕하세요") # 없으니 False
```

## 문자열을 특정 문자열로 자르기 : split()
- `문자열.split("특정문자열")` : 특정 문자열을 기준으로 잘라서 리스트를 반환한다.

```python
a = "10 20 30 40 50 60".split(" ") # 공백 기준으로 문자열 자르기
print(a) # 잘린 결과는 리스트
```

## f-문자열 : format() 함수의 편의성 기능 ( 파이썬 3.6 버전 도입 )
- `f'문자열{표현식}문자열'` : 문자열 앞에 `f`를 붙여서 만든다.
  - 문자열 내부에 표현식을 `{}`를 통해 삽입할 수 있다.

```python
print("3 + 4 = {}".format(3 + 4)) # format() 함수 사용
print(f"3 + 4 = {3 + 4}") # f-string 사용

# 여러 줄 문자열에도 f-string을 적용할 수 있다.
print(f"""
1 + 2 = {1 + 2}
3 + 4 = {3 + 4}
""")
```

![](image-51.png)

