## Key
* fix i, find right-most j such that subarray[i, j] contains no duplicates 
* i 往右的时候, j 一定不会往右

## Algo
* 同向双指针，需要记录两个指针中每个字符出现的次数（均<=1)
* 只要右指针下一个字符出现次数=0，就可以向右移动

## Sketch
<img width="758" alt="Screen Shot 2019-11-18 at 10 33 36 PM" src="https://user-images.githubusercontent.com/44347786/69117625-ea711980-0a55-11ea-84df-5d26bfca98b6.png">

<img width="752" alt="Screen Shot 2019-11-18 at 10 32 24 PM" src="https://user-images.githubusercontent.com/44347786/69117631-ec3add00-0a55-11ea-8bcc-88241dd2dfd0.png">