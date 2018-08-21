### Python notions_3
***

## 1. Asterisk
* In Python, the meaning of *(asterisk) is getting **parameter as tuple** data type.
<br>(Python에서 *는 method에 입력되는 변수 개수를 알 수 없을 때 사용하며, *args 형태로 매개변수를 설정한다. 즉, *의 의미는 tuple형태로 매개변수를 받겠다고 지정한다는 의미이다.) 
<br><br>Ex1)
```
def add(*args):
    total=0
    for i in args:
        total+=i
    return total

print(add(1, 2, 3, 4))
```

* In Python, the meaning of **(double asterisk) is getting **parameter as dictionary** data type.
<br>(Python에서 **는 *와 유사하지만, 매개변수에 입력되는 데이터 형식을 dictionary로 받겠다고 지정한다는 의미이다.) 
<br><br>Ex2)
```
def print_args(**klist):
    print(klist)

print_args(p1="1", p2="2", p3="3")
```

## 2. Try / Except / Finally / Raise
* **try-except is used for handling with error** in program. <br> At first, program is compiling in try block and if there is any error, it will be changed to except block to deal with error in try block. 
<br>(Program에서 error가 발생했을 때, error를 처리하기 위해 try-except문을 사용할 수 있다. 
<br>try 블럭을 실행하다가 error가 발생하면 except 블럭이 실행되는 구조를 가진다.) 

* Additionally, **finally block is working at last** whether try block is working or except block is working.
<br>(추가적으로 finally 블럭을 이용할 수 있는데, finally 블럭은 try 블럭이 정상적으로 실행되어도, error가 발생하여 except 블럭이 실행되어도 상관없이 항상 마지막에 실행되는 구조를 가진다.)

* When developer uses **raise block**, it is possible to **make his own error** though it is hard to read if it is used too much.
<br>(raise block을 이용하여 개발자가 정의한 error를 발생시킬 수 있지만, 많이 사용하면 코드를 분석하기 어려워질 수 있다.)

<br></br><br></br><br></br>

### Deepen theories
***

## Regular Expression 
* Regular expression is in theoretical computer science and formal language theory, **a sequence of characters** that define a **search pattern.** <br>
Usually this pattern is then used by **string searching algorithms** for "find" or "find and replace" operations on strings or for input validation.
<br>(정규 표현식은 특정한 규칙을 가진 문자열의 집합을 표현하는 데 사용하는 형식 언어이다. <br>정규 표현식은 많은 텍스트 편집기와 프로그래밍 언어에서 문자열의 검색과 치환을 위해 지원하고 있다.) 

* Regular expression is often used to mean **the specific, standard textual syntax** for representing patterns for matching text.
<br>(정규 표현식은 텍스트가 준수해야 하는 "패턴"을 표현하기 위해 특정한 표준의 텍스트 신택스를 의미하기 위해 사용된다.)

* There are meta characters that it is used as **specific way without original meaning** of characters in regular expressions.
<br>(정규 표현식에서 메타 문자가 사용되며, 메타 문자란 원래 그 문자가 가진 뜻이 아닌 특별한 용도로 사용되는 문자를 말한다.)
<br><br>
Ex1)
```a.``` 은 ```a```와 일치하는 리터럴 문자이며, ```.```은 모든 문자와 일치시키는 메타 문자로서  ```'a', 'ax', 'a0'```와 일치시킬 수 있다. <br><br> Ex2)
```.```은 매우 포괄적인 패턴으로, ```[a-z]```을 사용하여 ```a~z```덜 포괄적인 패턴을 사용할 수 도 있다. <br><br>Ex3)
```0.013517 1  175   Rx   d 8 30 04 64 14 1D 00 00 00```의 여러 format을 가지고 있는 input을 <br> ```(r" +([0-9.]+) +(\w+) +(\w+) +(\w+) +d (\d+)((?: [0-9a-fA-F]{2})*)")```의 정규 표현식을 이용하여 원하는 type으로 split을 할 수 있게 된다.
>  https://regex101.com 을 통해 정규 표현식을 연습해볼 수 있다.

## Error & Exception 
* While program is working, it will be **worked uncorrectly or finished anomalistically. ** It is **program error** whihc consists **error** and **exception.**
<br>(프로그램이 실행 중 어떤 원인에 의해서 오작동을 하거나 비정상적으로 종료되는 경우를 프로그램 오류라고 하며, 프로그램 오류에는 error(에러)와 exception(예외) 두 가지로 구분할 수 있다.) 

* **Error occurred** if there is **grammar error** during compile, **reference null point** during runtime. These kind of things are able to **cause serious memory or process problem** so it will **be finished anomalistically.**
<br>(에러는 컴파일 시 문법적인 오류, 런타임 시 널포인트 참조와 같은 메모리 또는 프로세스에 심각한 문제를 야기 시켜 프로세스를 종료 실킬 수 있는 오류를 말한다.)

* **Exception occurred** if there is **problem during arithmetic**, **unexpected intteruption** during computer working. These kind of things are able to cause problem in program too but, **it is handled by developer using defensive code.**  
<br>(예외는 연산 도중 넘침, 끼어들기 등 컴퓨터 시스템의 동작 도중 예기치 않았던 이상 상태가 발생하여 수행중인 프로그램이 영향을 받은 오류를 말한다. 하지만, 예외는 개발자가 적절히 코드를 작성해주면 비정상적인 종료를 막을 수 있다.)
