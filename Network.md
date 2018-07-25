### Network notions
***
##  1. Byte & Bit
* Bit - **The smallest data** unit in computer for operation, transportation, storage and it has binary data only 1 and 0.
<br>(컴퓨터에서 사용하는 가장 작은 데이터 단위, 하나의 비트는 2진수 1 또는 0으로 표현되어데이터를 처리, 저장, 전송 할 때 사용된다.)
* Byte - It is **quantity of data** and measurement unit for size of data, disk or other storages.
<br>(Byte는 네트워크를 통해 전송되는 데이터의 양을 표현하며, 데이터 파일의 크기, 디스크 또는 그 외 저장 매체의 공간 등을 표현하는 측정 단위로 1Byte = 8bit이다.)

##  2. LSB & MSB
* LSB(Least Significant Bit) - It is **the smallest value of bit** and it is located the least position of data. It is used for checksum, hash function and so on that is because if LSB will be change, the whole of data might be changed.
<br>(LSB는 가장 작은 값의 bit로 data의 가장 낮은 위치의 bit를 뜻한다. LSB의 값을 통해서 data가 홀,짝수를 구분할 수 있으며 LSB값이 변경되면 전체 data가 변경되기 때문에 checksum, hash 함수 등에 사용된다.)
> There is no difference between signed char type and unsigned char type.

* MSB(Most Significant Bit) - If data type is unsigned char type, MSB has **the highest position bit.** 
<br>If data type is signed char type, MSB has **sign data** such as '+' or '-'.
<br>(Data type이 unsigned char type일 경우, MSB는 가장 최상위 bit를 뜻한다. 
<br>Data type이 signed char type일 경우, MSB는 부호를 나타내고 이를 통해 양수, 음수를 구분할 수 있다.)
> MSB has different data value depends on data type.

<br> ** LSB & MSB are used as Serial communication to send and get bit of data orderly.**
<br></br><br></br><br></br>
