### Network notions
***
#  Bit
1. Making user's own data type with data and function is **class.** And Making object based on class means **instance.** 
<br>(Data와 function을 사용자 정의 자료형으로 정의하는 것을 Class化 라고 하며, Class를 이용한 객체 생성을 객체化, Instance化라고 한다.) 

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
