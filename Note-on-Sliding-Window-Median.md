## Error 
`PriorityQueue<Integer> maxHeap = new PriorityQueue<>(n, (x, y) -> y - x);` 
> has issue with one test case below
<img width="1280" alt="e" src="https://user-images.githubusercontent.com/44347786/69401708-615b1c00-0cbb-11ea-8c4e-b1a1497ae8ed.png">

`PriorityQueue<Integer> maxHeap = new PriorityQueue<>(n, Collections.reverseOrder());` 
> have passed

## Algo 
* 和Data Stream Median类似, 只是因为窗口移动需要删除已经不在窗口的元素
* 维护第K/2小和第K/2大
    - 最大堆+最小堆

## Sketch 
<img width="914" alt="cc" src="https://user-images.githubusercontent.com/44347786/69408577-e26edf00-0ccc-11ea-83d0-d17ace57b97f.png">
<img width="893" alt="dd" src="https://user-images.githubusercontent.com/44347786/69408576-e26edf00-0ccc-11ea-94ca-b5f443a4c224.png">

## Code
<img width="1280" alt="e" src="https://user-images.githubusercontent.com/44347786/69409340-52319980-0cce-11ea-807f-fd29dcf46934.png">
