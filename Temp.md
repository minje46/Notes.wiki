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

<br></br><br></br><br></br>

### Deepen theories
***

## Regular Expression 
* Regular expression is in theoretical computer science and formal language theory, **a sequence of characters** that define a **search pattern.** <br>
Usually this pattern is then used by **string searching algorithms** for "find" or "find and replace" operations on strings or for input validation.
<br>(정규 표현식은 특정한 규칙을 가진 문자열의 집합을 표현하는 데 사용하는 형식 언어이다. <br>정규 표현식은 많은 텍스트 편집기와 프로그래밍 언어에서 문자열의 검색과 치환을 위해 지원하고 있다.) 

