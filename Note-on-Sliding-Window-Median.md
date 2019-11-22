## Error 
`PriorityQueue<Integer> maxHeap = new PriorityQueue<>(n, (x, y) -> y - x);` 
> has issue with one test case below
<img width="1280" alt="e" src="https://user-images.githubusercontent.com/44347786/69401708-615b1c00-0cbb-11ea-8c4e-b1a1497ae8ed.png">
` PriorityQueue<Integer> maxHeap = new PriorityQueue<>(n, Collections.reverseOrder());` 
> have passed

## Algo 
* 和Data Stream Median类似, 只是因为窗口移动需要删除已经不在窗口的元素
* 维护第K/2小和第K/2大
    - 最大堆+最小堆

## Sketch 
<img width="883" alt="1" src="https://user-images.githubusercontent.com/44347786/69401818-aed78900-0cbb-11ea-87a6-08c52195008e.png">
<img width="883" alt="2" src="https://user-images.githubusercontent.com/44347786/69401819-aed78900-0cbb-11ea-81ee-0f5a6e23950e.png">
