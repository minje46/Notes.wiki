### Python notions
***
## 1. Pip 
* Pip is **control system of package library** written by python. You also can check the package lists of python using pip list command.
<br>(Pip이란, Python으로 작성된 package library를 관리해주는 시스템이다. Pip list를 통하여 컴퓨터에 설치된 python package의 목록을 확인할 수 있다.) 

## 2. Virtualenv
* Virturalenv **provieds the develpoing environment for each python project** for avoiding collision of same library with different versions.
<br>(Virtualenv는 컴퓨터 내에서 독립된 python 개발환경을 만들도록 제공해주는 역할을 한다. 예를 들어 A project에서는 Canmatrix library 1.0version을 사용해야 하고 B project에서는 2.0 version의 Canmatrix library를 사용할 경우 충돌이 발생할 수 있기 때문에 각각의 폴더에 project를 진행할 수 있도록 환경을 제공해주는 것이다.) 

## 3. File type
* There are **.py** which is text file of python source code / **.pyc** which is compiled bytecode file / **.pyo** which is optimized compiled bytecode in Python.
<br>(Python의 file type으로 python source가 들어있는 text file의 .py / compiled bytecode file의 .pyc (.py file이 다른 곳에서 import될 경우 생성된다.) / optimized compiled bytecode file의 .pyo (flag를 주어 실행할 경우 생성된다.) 등이 있다.)

<br></br><br></br><br></br>

### Python notions
***
## 1. Access modifiers (접근 지정자)
* There is no access modifiers in python though, **__ is treated as private**, **_ is treated as protected** for developers universally. 
<br>(Python에는 접근지정자가 원래 존재하지 않지만, __ 은 private으로, _ 은 protected로 개발자들끼리 통상적으로 사용한다. ) 

* **@property** is used to solve the class encapsulation problem in python because there is no access modifier and it **makes method as field** to use instead of get, set method which plays role of access to objects. 
<br>(@property는 접근지정자가 없기 때문에 클래스의 캡슐화가 힘들다는 문제점을 해결하기 위해 사용하며, get, set 함수를 개별적으로 만들어주는 것보다 편한 방법으로 사용자가 method를 field처럼 사용하게 만들어준다. )

ex 1)
```
@property
def color(self):
   return self._color

@color.setter
def color(self, value):
   self._color = value
```

* When **@property** is used, it is possible **to access field of object.**
<br>(@property를 사용하면, ```.color = "red"``` 를 통해 객체의 속성 값에 접근하듯이 protected 변수에 접근할 수 있지만, 실제로는 method 호출을 통해 객체의 속성에 접근하는 것으로 캡슐화의 문제를 해결해준다.)

## 2. Module
* Module **stores global variables and methods** on python for saving all of data on text file.
<br>(Module은 Python에서 작성된 프로그램을 보존하기 위해 text file로 저장하는 방법으로 전역변수, 함수 등을 저장하고 있는 file이라 볼 수 있다.)

ex1) First.py
```
name = "kwak"

def introduce():
   print(name);
```

* When importing this way ```import module```, it should be used ```module.method``` like ```import First``` and ```First.introduce()```. 

* When importing this way ```from module import *``` or ```from module import method```, it is possible to use every thing except _method(It is treated as private on Python even though there is no private concept in.) without using module name. like ```from First import *``` and ```introduce()```.

## 3. Package
* Package is **structing directory with modules.**
<br>(Package는 module을 directory형식으로 구조화 한 것을 말하며, 각 directory 내부에는 ```_init_.py``` 파일이 반드시 존재해야 한다.)

* When importing ```import package```, all modules of packages are imported though, all modules of low level's packages are not imported so it should be imported directly when it is needed like ```package.module```.



<br></br><br></br><br></br>

### Basic programing theories.
***
## 1.Static & Dynamic Languages
* Static language **decides type** such as int and char **during compile** and if type is uncorrect, it will be compile error.
While it is compiling data type is decided, the speed is **fast** and data type error is found easily. 
<br>(정적 언어는 int, char와 같은 자료형을 compile시에 결정하는 것을 말하며, 자료형이 정확하지 않으면 compile error가 발생한다.
Compile 할 때, 자료형 정보를 결정하기 때문에 속도가 빠르고 자료형 에러를 쉽게 발견할 수 있다.)

* Dynamic language **decides data type during run time** so it is possible to decide data type till run time. 
Although interpreter language is easy to learn, it also happens lots of error so it should be considered exceptions of error before.
<br>(동적 언어는 int, char와 같은 자료형을 compile이 아닌 실행 시에 결정하는 것을 말하며, 실행 까지 자료형에 대한 결정을 미룰 수 있기 때문에 선택의 여지가 존재한다.
Interpreter 언어는 배우기는 쉽지만, 에러 발생의 경우가 많이 존재하여 예외 처리에 신경을 많이 써야 한다.)

## 2. Machine & Assembly & High level Languages.
* Machine language is computer language consists of 0and 1 when **CPU deals with instructions.**
<br>(기계어는 컴퓨터의 CPU가 명령을 처리할 때 사용하는 언어로 0과1로 이루어져 있다.)

* Assembly language is easier language to understand **by changing machine language to meaningful words.**
<br>(어셈블리어는 기계어에서 숫자를 의미 있는 단어로 바꾸어 사람들이 이해하기 쉽게 만든 언어이다.)

* High level of lanugage is **able to return the result of people's instruction** such as Java, Python.
<br>(고급언어는 사람들이 이해하기 편하도록 만들어져 사람의 명령어를 결과로 리턴할 수 있는 Java, Python과 같은 언어를 말한다.)

## 3. Assebler & Compiler & Interpreter
* Assembler is translating program **from assebly language to machine language.**
<br>(어셈블러는 어셈블리어를 기계어로 번역하는 프로그램을 말한다.)

* Compiler is translating program **from high level of language to machine language.**
<br>(Compiler는 C언어와 같은 고급언어로 작성된 명령어를 기계어로 번역하는 프로그램을 말한다.)
**Additionally, C, C++ has each compiler depends on CPU or OS which has different machine language individually though, Compiler of Java translates to not machine language but byte code so it will be worked on JVM. That is why Java doesn't need each compiler with slow speed.**
<br>(추가적으로, C와 C++의 compiler는 CPU나 OS의 종류에 따라 각자 가지고 있는 기계어가 다르기에 별도의 compiler가 필요한 반면, Java의 경우compiler가 기계어가 아닌 byte code로 변환을 시키고 byte code를 JVM(Java Virtual Machine)에서 실행이 되는 차이가 존재한다. 이 때문에 Java는 별도의 compiler는 필요로 하지 않지만 속도가 느리다는 특징이 있다.) 

* Interpreter **can translate instructions** of high level language **directly** without through compiler.
<br>(Interpreter는 programming language의 source code를 compile과정(모든것을 기계어로 미리 변환하는 것) 없이 바로 한줄 한줄 실행하는 program 또는 환경을 말하며, 고급언어를 즉시 실행시킬 수 있다는 장점이 있다.)

<br></br><br></br><br></br>
