### Python notions
***
## 1. Pip 
Pip is **control system of package library** written by python. You also can check the package lists of python using pip list command.
<br>(Pip이란, Python으로 작성된 package library를 관리해주는 시스템이다. Pip list를 통하여 컴퓨터에 설치된 python package의 목록을 확인할 수 있다.) 

## 2. Virtualenv
Virturalenv **provieds the develpoing environment for each python project** for avoiding collision of same library with different versions.
<br>(Virtualenv는 컴퓨터 내에서 독립된 python 개발환경을 만들도록 제공해주는 역할을 한다. 예를 들어 A project에서는 Canmatrix library 1.0version을 사용해야 하고 B project에서는 2.0 version의 Canmatrix library를 사용할 경우 충돌이 발생할 수 있기 때문에 각각의 폴더에 project를 진행할 수 있도록 환경을 제공해주는 것이다.) 

## 3. File type
There are **.py** which is text file of python source code / **.pyc** which is compiled bytecode file / **.pyo** which is optimized compiled bytecode in Python.
<br>(Python의 file type으로 python source가 들어있는 text file의 .py / compiled bytecode file의 .pyc (.py file이 다른 곳에서 import될 경우 생성된다.) / optimized compiled bytecode file의 .pyo (flag를 주어 실행할 경우 생성된다.) 등이 있다.)


<br></br><br></br><br></br>
### Basic programing theories.
## 1. Dynamic & Static Languages
* Dynamic language is doing high language during runtime when compiler is working.
<br>(동적 프로그래밍 언어는 다른 언어에서 컴파일 과정 중 수행하는 특정 일들을 실행 도중에 수행하는 고급 언어를 의미한다. Code를 추가하거나 type system 변경등이 예시가 될 수 있다.

* Machine language is computer language consists of 0and 1 when **CPU deals with instructions.**
<br>(정적 언어)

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
