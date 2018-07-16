### C++ notions
<u></u>
1. reference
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

- Example 2)
```
int main(void)
{
   int val = 1;
   int &ref = val;
   
   val++;
   std::cout << val << ref << std::endl;

   ref++;
   std::cout << val << ref << std::endl;
}
```
- Results are ```2, 2``` and ```3, 3```.
- After reference is created, reference and variable can be handled totally samely.
- Originally, It is only possible to make a name of variable in C language.
<br> Otherwise, It is possible to make couple of names including nicknames of variable in C++ language. 
<br>(기존에는 변수라는 것은 메모리 공간에 할당된 이름을 의미한다고 이해했고, C언어에서는 하나의 메모리 공간에 하나의 이름을 부여할 수 있었다.)</br>
<br>(그러나, C++ 에서는 reference(단순히 메모리의 주소값을 저장하는것이 아닌)라는 개념을 도입하면서, 하나의 메모리 공간에 여러개의 이름을 부여할 수 있도록 했다. )</br>

- Difference between variable and reference is making progress.
<br>Variable makes name of new memory space though, refrence makes nickname of existed memory space.


<br></br><br></br><br></br>
