## Key 
* 因为若找到的位置为t，那么只有当S[t]最小时，S[j] - S[t]才能取得最大值，才能得到当前最大的子序列平均值。

## Algo
> Find index (i, j) such that the eqn below works, T is the minimum len of the subArr
<img width="872" alt="1" src="https://user-images.githubusercontent.com/44347786/69388009-322db600-0c8d-11ea-9125-6084b32e4bbc.png">

> A[i] convert to B[i] = A[i] - T
<img width="891" alt="2" src="https://user-images.githubusercontent.com/44347786/69388011-335ee300-0c8d-11ea-8ba4-32d67f5ef6ab.png">

> Binary Search on B[i] 
<img width="817" alt="8" src="https://user-images.githubusercontent.com/44347786/69388032-3f4aa500-0c8d-11ea-8301-5549568e079e.png">

> To maximize subArr[i, j], we need find a prefix sum from [0, i] such that its value is minimized 
<img width="1052" alt="3" src="https://user-images.githubusercontent.com/44347786/69388013-35c13d00-0c8d-11ea-97e8-fe82ac7ec97c.png">

## Code
> Binary Search, determine search range and search accuracy
<img width="957" alt="7" src="https://user-images.githubusercontent.com/44347786/69388027-3bb71e00-0c8d-11ea-9717-67e72d162a50.png">

> find minLeft sum
<img width="955" alt="5" src="https://user-images.githubusercontent.com/44347786/69388015-36f26a00-0c8d-11ea-919a-4857d463085b.png">

> check if this (i, j) valid
<img width="957" alt="6" src="https://user-images.githubusercontent.com/44347786/69388018-39ed5a80-0c8d-11ea-918f-57bd77758d97.png">
