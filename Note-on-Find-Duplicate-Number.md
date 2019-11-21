## Problem 
* 给定一个长度为n+1的数组，其中均为1到n之间的整数
* 保证只有一个数字重复了多次
* 找到这个数字
* 辅助空间只能O(1)

## Algo 
* 假设答案是S
* 数组一定是（假设排好序）：[1,3,...,S…S,S+1,...,n]
* 那么其中<=S的数大于S
* 而且对于所有T>=S, <=T的个数大于T
* 而对于所有T<S, <=T的个数小于等于T
* 二分法, O(nlog2n)

## Key
* Duplicate 的位置决定了位移从哪儿开始出现

## Sketch 
> Duplicate 本身和右边的情况
<img width="848" alt="1" src="https://user-images.githubusercontent.com/44347786/69385708-d6abfa00-0c85-11ea-9ddb-ade0f94bf2ae.png">

> Duplicate 左边的情况
<img width="819" alt="2" src="https://user-images.githubusercontent.com/44347786/69385713-dd3a7180-0c85-11ea-82ca-6472fcd680ef.png">

> Duplicate 的位置决定了位移从哪儿开始出现
<img width="820" alt="3" src="https://user-images.githubusercontent.com/44347786/69385714-dd3a7180-0c85-11ea-8ee4-a4718bc7cb60.png">