## Key
* Binary Search 基于一个判定区间
* 此题思想: 把求 max / min 转换成了判定性问题 => 把求最值的过程转换成判定的过程
* 时间复杂度: O(nlogL) 每一次计算的过程 (cntWoords(L, mid)) * 二分的步数 log(max L)

## Algo
* 首先，我们发现，对于一个长度s，如果可以切出t段；而对于另一个长度S>s,可以切出T段，则一定有t>=T
* 所以如果长度s切出的段数不够k，答案(肯定比)s小 => 二分答案！[   x   ] s [     ]  r = mid - 1;
* 同理，如果长度s切出的段数>=k，答案(肯定>=)s             [       ] s [   x  ]  or  [       ] x [     ] 求满足条件最右的x
* 时间复杂度：O(n * log(max(L)) )

## Sketch 
### Problem Analysis 
<img width="897" alt="1" src="https://user-images.githubusercontent.com/44347786/69288649-c9c4d300-0bbf-11ea-8bc1-76ba235e9c9f.png">

<img width="923" alt="2" src="https://user-images.githubusercontent.com/44347786/69288650-c9c4d300-0bbf-11ea-8d1c-eecee5359acc.png">

<img width="919" alt="3" src="https://user-images.githubusercontent.com/44347786/69288651-ca5d6980-0bbf-11ea-82a4-6e8f719ea1f6.png">

### Convert to a Binary Search Problem 
<img width="922" alt="1" src="https://user-images.githubusercontent.com/44347786/69291762-cfbfb180-0bc9-11ea-9b06-d6cad88bda11.png">

> Key: find the rightmost "curLen" such that sum(eachLen / curLen) 总木头数 >= k
<img width="904" alt="3" src="https://user-images.githubusercontent.com/44347786/69291764-d1897500-0bc9-11ea-8d14-437e12635906.png">

<img width="891" alt="2" src="https://user-images.githubusercontent.com/44347786/69291763-d0584800-0bc9-11ea-90a7-0f6780d15020.png">

<img width="892" alt="4" src="https://user-images.githubusercontent.com/44347786/69291776-d77f5600-0bc9-11ea-9065-fe49decd791e.png">

> 二分精确度
<img width="912" alt="5" src="https://user-images.githubusercontent.com/44347786/69291778-d9491980-0bc9-11ea-8fa6-59a0d928bdb9.png">

> 二分范围 (initial values for l and r)
<img width="914" alt="6" src="https://user-images.githubusercontent.com/44347786/69291781-da7a4680-0bc9-11ea-9e6e-78ad4aee02ea.png">



## Code
> Binary Search on Result

<img width="953" alt="c1" src="https://user-images.githubusercontent.com/44347786/69288491-6044c480-0bbf-11ea-8b41-78f595c6fdcf.png">


> Count the current woods, leverage it to judge the next BS intervals 

<img width="956" alt="c2" src="https://user-images.githubusercontent.com/44347786/69288490-6044c480-0bbf-11ea-930d-70e4ad5f7ffe.png">
