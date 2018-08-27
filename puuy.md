### Python notions_4
***

## 1. Iterator 
* It is possible **to deal with each data** such as **collection** what is list, set, dictionary or **seqence** what is string. <br>**Iterable objet** is called which **is dealed with every each data** in for loop. 
<br>(List, set, dictionary와 같은 collection 또는 string과 같은 문자 sequence 등은 for을 통해 data를 한개씩 처리할 수 있는데, <br>이렇게 하나 하나 처리할 수 있는 collection, sequence들을 iterabe 객체라고 부른다.)

Ex 1)
```
# List Iterable
for num in [1,2,3]:
   print(num)

# String Iterable
for char in "Hello Python":
   pirnt(char)
```
* Inner method iter() is used as ```iter(iterable object)``` so it **returns iterator of iterable object.** <br>**Iterator is real executable thing of Iterable object** and iterator **gets element using next method.** <br>If there is no more next element, it raises StopIteration Exception.
<br>(내장 함수 iter()는 ```iter(iterable object)```처럼 사용되어, Iterable 객체의 iterator를 return한다. <br>Iterable 객체에서 실제 Iteration을 실행하는 것은 iterator로서, iterator는 next 메서드를 통해 다음 element를 가져온다. <br>더 이상 next element가 없으면 StopIteration Exception을 발생시킨다.)
> In python2, ```iterator object.next()``` <br>In python3, ```iterator object.__next__()```

* If **class makes iterable itself**, ```__iter__()``` method **must be implemented.** <br>```__iter__()``` method **returns** iterator which is able to be **class itself** or other **new customed thing.** <br>Additionally, ```__next__()```  method also **must be implemented.** That's because **iterable oject uses ```__iter__()``` method** for **getting iterator** that it calls next() method.
<br>(Class를 iterable로 이용하기 위해서는 해당 class의 iterator를 return하는 ```__iter__()``` 메서드를 작성해야 한다.<br>```__iter__()``` 메서드가 return하는 iterator는 해당 class 객체가 될 수도 있고, 새롭게 작성된 iterator class의 객체가 될 수도 있다. <br>또한, Iterator가 되는 class는 ```__next__()``` 메서드를 구현해야 한다.<br>실제 for 루프에 iterable 객체를 사용하면, 해당 iterable의 ```__iter__()``` 메서드를 호출하여 iterator를 가져와 그 iterator의 next() 메서드를 호출하여 루프가 돌게 되기 때문이다.)

Ex 2)
```
class example_collection:
   def __init__(self):
       self.size = 5
       self.data = list(range(self.size))
   
   def __iter__(self):
       self.index = 0
       return self

   def __next__(self):
       if self.index >= self.size:
           raise StopIteration

       n = self.data[self.index]
       self.index += 1
       return n

   col = example_collection()
   for x in col:
       print(x)
```


## 2. Generator & Yield
* In Python, the meaning of *(asterisk) is getting **parameter as tuple** data type.
<br>(Python에서 *는 method에 입력되는 변수 개수를 알 수 없을 때 사용하며, *args 형태로 매개변수를 설정한다. 즉, *의 의미는 tuple

<br></br><br></br><br></br>

