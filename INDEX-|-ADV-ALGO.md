## Chapter 1
### 两个指针-前向型指针 - Two Pointer Problem
* 1.2.2 同向双指针1: Minimum size subarray sum (L460)
* 1.2.3 同向双指针2: Longest Substring Without Repeating (L384)
* 1.2.4 同向双指针3: Minimum Window Substring (L32)
### (其他)快慢指针类
* Remove Nth Node From End of List (fast指针领先slow指针n位)
* Find the Middle of Linked List (fast指针走两步，slow指针走一步)

### 第K大问题 - Kth Largest Problem
* 1.4.1 Kth Smallest Numbers in Unsorted Array (L461) ✰
* 1.4.2 Kth Smallest Number In Sorted Matrix (L401) ✰
* 1.4.2 Kth Smallest Sum In Two Sorted Array 
### Other Possible Follow-ups
* 想法一: 给两个包含正整数的数组，求两两之积的第 K 小
* 想法二: 在BST上求从小到大第 K 个
* 想法三: 在一个最小堆里求从小到大第 K 个

## Chapter 3
### Heap and Stack 
> 堆 Heap 
> 1. Data Stream Median 
> 2. Sliding Window Median 
> 3. Trapping Rain Water II 

> 栈 Stack 
> 1. Min Stack 
> 2. Decode Strings 
> 3. Largest Rectangle in Histogram 
> 4. Maximum Rectangle 
> 5. Max Tree

### Heap 
* 3.2.2 堆的应用1 From Medium from Data Stream
* 3.2.3 堆的应用2 Sliding window medium
* 3.2.4 堆的应用3 Trapping Rain Water II ✰ ▻
### Stack 
* 3.3.1 栈的应用1: Minstack (L12) ✰
* 3.3.1 栈的应用2: Decode String (L575)
* 3.3.3 栈的应用3: Largest Rectangle in Histogram (L122) ✰
* 3.3.4 栈的应用4: Maximum Rectangle (L510) 
* 3.3.5 栈的应用5: Max Tree (L1106) ▻

### Summary 
> 堆 Heap 
> * 解决动态求最大/小值
> * 可以解决动态第K大/小问题
> * 双堆可以解决动态中位数

> 栈 Stack 
> * 实现非递归
> * 单调栈解(Monotonous Stack)决找一个值左/右第一个比它大/小的值

## Chapter 4
### Sweep Line
* 4.2.1 扫描线算法1: Number of airplanes in the sky (L391) ✰
* 4.2.2 扫描线算法 2 Building Outline (L131) ▻
### (其他)扫描线类
* Meeting Rooms II (L919, very similar to airplanes)
* Time Intersection
* Building Outline 算法动图模拟 [The skyline problem](https://briangordon.github.io/2014/08/the-skyline-problem.html)
### Binary Search on Result
> 1. 找到可行解范围
> 2. 猜答案
> 3. 检验条件
> 4. 调整搜索范围
* 4.3.1 二分法1 Find Peak element (L75)
* 4.3.3 二分法2 Sqrt(x)
> 原问题求 max or min 转化成判定问题 yes or no 对于当前区间
* 4.3.5 二分法3 Copy books (L437)
* 4.3.6 二分法4 Find the Duplicate Number (L633)
* 4.3.7 二分法5 Maximum Average Subarray II (L617) ✰ ▻
### Deque
* 4.4.0 双端队列例题 Sliding Window Maximum (L362) ✰ ▻
### 思路总结
> 1. 扫描线: 见到区间需要排序就可以考虑扫描线
> 2. 二分法: 按值二分，找到单调的 (排序性)
> 3. 双端队列: 维护一个候选可能的最大值集合
> 4. [Debug 的基本步骤](https://www.jiuzhang.com/qa/3815/) 



