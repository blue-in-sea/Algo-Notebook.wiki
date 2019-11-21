## Algo
* 首先，这样的P肯定存在
* 二分查找，对于mid位置，如果A[mid]<A[mid+1]，继续向右找；否则向左
* (left + 1) < right + post processing 
* or (left) <= right + (if ... else ... judging mid)


## Sketch 
> Proof by Contradiction, why P must exist
> * Assume A[0]<A[1], if A[1] is not the peek element, then A[1]<A[2], A[2]<A[3] ... A[n-1]<A[n]
> * which contraditcs A[n-2]>A[n-1]
<img width="885" alt="a" src="https://user-images.githubusercontent.com/44347786/69370154-01d12200-0c63-11ea-97df-4c4f73002e1d.png">

> for any given mid, if A[mid] > A[mid+1], then the result must in the left (including mid)
<img width="903" alt="b" src="https://user-images.githubusercontent.com/44347786/69370160-03024f00-0c63-11ea-9536-a5cbaf1e9645.png">

> for any given mid, if A[mid] < A[mid+1], then the result must in the right (including mid)
<img width="916" alt="c" src="https://user-images.githubusercontent.com/44347786/69370163-04337c00-0c63-11ea-8ee5-b5ac4a5d1274.png">