## Algo
* 首先，我们发现，对于一个长度s，如果可以切出t段；而对于另一个长度S>s,可以切出T段，则一定有t>=T
* 所以如果长度s切出的段数不够k，答案肯定比s小è二分答案！
* 同理，如果长度s切出的段数>=k，答案肯定>=s
* 时间复杂度：O(n * log(max(L)) )

## Sketch 
### Problem Analysis 
<img width="897" alt="1" src="https://user-images.githubusercontent.com/44347786/69288649-c9c4d300-0bbf-11ea-8bc1-76ba235e9c9f.png">

<img width="923" alt="2" src="https://user-images.githubusercontent.com/44347786/69288650-c9c4d300-0bbf-11ea-8d1c-eecee5359acc.png">

<img width="919" alt="3" src="https://user-images.githubusercontent.com/44347786/69288651-ca5d6980-0bbf-11ea-82a4-6e8f719ea1f6.png">

### Convert to a Binary Search Problem 


## Code
> Binary Search on Result

<img width="953" alt="c1" src="https://user-images.githubusercontent.com/44347786/69288491-6044c480-0bbf-11ea-8b41-78f595c6fdcf.png">


> Count the current woods, leverage it to judge the next BS intervals 

<img width="956" alt="c2" src="https://user-images.githubusercontent.com/44347786/69288490-6044c480-0bbf-11ea-930d-70e4ad5f7ffe.png">
