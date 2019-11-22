## Algo
* 类似单调栈，但是两端都有操作
* 基本思想: 如果A[i] <= A[j]，且i < j，那么A[i]就没有用了，即以后永远不会成为窗口最大值
* 窗口向右移动，左端元素移出队首(如果仍在队列中)，右端元素A[j]移进队尾，并删除所有<=A[j]的A[i]
* 时间复杂度O(N)

## Code
<img width="956" alt="1" src="https://user-images.githubusercontent.com/44347786/69392243-06b1c800-0c9b-11ea-83de-d61d55756dcb.png">

## Test Case
<img width="948" alt="2" src="https://user-images.githubusercontent.com/44347786/69392244-07e2f500-0c9b-11ea-81fe-541577bb3d43.png">
<img width="953" alt="3" src="https://user-images.githubusercontent.com/44347786/69392246-09142200-0c9b-11ea-9bb2-2c69514f43d9.png">
<img width="952" alt="4" src="https://user-images.githubusercontent.com/44347786/69392254-0b767c00-0c9b-11ea-84be-6dc5015d4d09.png">

## Others
<img width="952" alt="c" src="https://user-images.githubusercontent.com/44347786/69392302-3791fd00-0c9b-11ea-947d-2b460ead5036.png">

