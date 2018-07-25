### Network notions
***
#  Byte & Bit
* Bit - The smallest data unit in computer for operation, transportation, storage and it has binary data only 1 and 0.  
<br>(컴퓨터에서 사용하는 가장 작은 데이터 단위, 하나의 비트는 2진수 1 또는 0으로 표현되어데이터를 처리, 저장, 전송 할 때 사용된다.)
* Byte - It is quantity of data and measurement unit for size of data, disk or other storages.
<br>(Byte는 네트워크를 통해 전송되는 데이터의 양을 표현하며, 데이터 파일의 크기, 디스크 또는 그 외 저장 매체의 공간 등을 표현하는 측정 단위로 1Byte = 8bit이다.)

2. LSB & MSB

4. If constructor uses dynamic allocation in class, it will be allocated in **heap memory.** Otherwise, other class members will be allocated in **stack memory.**
<br>It is going to increase the utility of memory space. But the important thing is **destructor** should be used after finishing usage of dynamic memory for **avoiding memory leaking.**
<br>(class내부의 생성자를 통해 동적할당을 받을 경우, class를 통해 생성되는 객체의 memory는 stack영역에 할당되는 반면, 
동적할당의 메모리공간은 heap 영역에 저장되어 메모리 공간을 효율적으로 활용할 수 있다.
그러나, 생성자 내부의 동적할당한 메모리 공간을 해제해주지 않으면 메모리 누수(유출)현상이 발생하게 되고 
이를 위해, 공간을 해제해주는 소멸자가 필요하게 된다.)

- Example 1)
```
class Person
{
   char *name;
   int age;

public:
   Person(char *name, int age);
   ~Person();
};

Person::Person(char *_name, int _age)
{
   strcpy(name, _name);
   age = _age;
}

Person::~Person()
{
   delete []name;
}

int main()
{
   Person("KWAK", 25);
   return 0;
}
```

<br></br><br></br><br></br>
