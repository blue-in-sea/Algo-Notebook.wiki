## Algo
* Sqrt(x) I: Last number that number^2 <= x
* Sqrt(x) II: 一直二分直到 Last number that |number^2 - x| <= 1e-10

## Key
<img width="912" alt="Screen Shot 2019-11-21 at 1 08 36 PM" src="https://user-images.githubusercontent.com/44347786/69382057-d73f9300-0c7b-11ea-8384-a40977352aaa.png">

## Sketch
> 求极值问题 => 对区间判定问题
<img width="919" alt="a" src="https://user-images.githubusercontent.com/44347786/69374952-d6ebcb80-0c6c-11ea-8da1-0b8e3f8d27c1.png">

> 二分上界和下界 => log(Search Range)
<img width="911" alt="b" src="https://user-images.githubusercontent.com/44347786/69374956-d81cf880-0c6c-11ea-8e33-836adadcf9c4.png">
> 二分精确度
<img width="907" alt="c" src="https://user-images.githubusercontent.com/44347786/69374957-d94e2580-0c6c-11ea-80d1-aa75486acc9f.png">

> 二分最小的range, 达到以后就可以停止了
<img width="921" alt="d" src="https://user-images.githubusercontent.com/44347786/69374992-e8cd6e80-0c6c-11ea-8533-84c0805d8f2c.png">

> 如果让精确到小数点后 t 位数, 我的二分复杂度 * tlog2(10) = 3.32...
<img width="917" alt="e" src="https://user-images.githubusercontent.com/44347786/69374995-e9fe9b80-0c6c-11ea-9b58-87f57e038ec6.png">