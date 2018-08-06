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
* 
<br>(Python에서 *는 method에 입력되는 변수 개수를 알 수 없을 때 사용하며, *args 형태로 매개변수를 설정한다. 즉, *의 의미는 tuple형태로 매개변수를 받겠다고 지정한다는 의미이다.) 

