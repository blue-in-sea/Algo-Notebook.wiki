## Key
* Fix 左指针(l): find right-most 右指针(r) such that string[l, r] 集齐所有需要的字母
* 证明: 左指针(l) 往右的时候, 右指针(r) 一定不会往右

## Algo
* 同向双指针，记录每个字符ch在两个指针中间出现的次数freq[ch]
* 如果ch在B中出现w次，一旦freq[ch]增加到w，记录这个字符被完成了
* 同理，如果ch要从区间中移走，freq[ch]减少到w-1，记录这个字符没被完成
* 完成的字符数=B中不同的字符数当前区间包含组成B的所有字符

## Sketch
>  思路
<img width="687" alt="a" src="https://user-images.githubusercontent.com/44347786/69121166-42f9e400-0a61-11ea-9b00-500ae6b41270.png">

> 证明
<img width="1208" alt="b" src="https://user-images.githubusercontent.com/44347786/69121170-442b1100-0a61-11ea-9278-ca175f31f4c2.png">

> 实现细节
<img width="1220" alt="c" src="https://user-images.githubusercontent.com/44347786/69121173-45f4d480-0a61-11ea-8c32-a687f92a6df8.png">

## Code
> intialization
<img width="957" alt="1" src="https://user-images.githubusercontent.com/44347786/69121302-9b30e600-0a61-11ea-8395-8da5b21294b2.png">

> for and while conditions
<img width="952" alt="2" src="https://user-images.githubusercontent.com/44347786/69121304-9bc97c80-0a61-11ea-98af-97c04f925e78.png">

> processing return 
<img width="958" alt="3" src="https://user-images.githubusercontent.com/44347786/69121303-9b30e600-0a61-11ea-9d37-a95206436c60.png">

