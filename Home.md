### C++ notions
***
#  1. reference
- reference defines nickname of existed value's name.
<br>(Reference는 변수의 별명을 정의해주는 개념으로, 레퍼런스와 변수는 생성되는 방법에 있어서만 차이를 보일 뿐, 일단 만들어지고 나면 완전히 같은 것으로 볼 수 있다.)

- Example 1)
```
int main(void)
{
   int val = 1;

   int *pVal = &val;   // val 변수의 주소값을 얻기 위해 & 연산자 사용.
   int &rVal = val;   // Reference 선언을 하기 위해 & 연산자 사용.
}
```
<br></br><br></br><br></br>
Instance화 = 객체화 = Class를 이용한 객체 생성.
header file (.h)에 class 를 정의.
cpp file(.cpp)에 header file 에서 정의한 class의 method 외부정의.
main.cpp file 에서 필요한 class의 header file을 참조(선언)하여 필요에 맞게 사용.
class와 struct의 유일한 차이점은 default로 멤버의 변수를 class는 private, struct는 public으로 갖는다.
class내부의 생성자를 통해 동적할당을 받을 경우, class를 통해 생성되는 객체의 memory는 stack영역에 할당되는 반면, 
동적할당의 메모리공간은 heap 영역에 저장되어 메모리 공간을 효율적으로 활용할 수 있다.
그러나, 생성자 내부의 동적할당한 메모리 공간을 해제해주지 않으면 메모리 누수(유출)현상이 발생하게 되고 
이를 위해, 공간을 해제해주는 소멸자가 필요하게 된다.