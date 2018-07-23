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