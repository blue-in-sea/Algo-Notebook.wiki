## Error 
`PriorityQueue<Integer> maxHeap = new PriorityQueue<>(n, (x, y) -> y - x);` 
has issue with one test case below
<img width="1280" alt="e" src="https://user-images.githubusercontent.com/44347786/69401708-615b1c00-0cbb-11ea-8c4e-b1a1497ae8ed.png">

` PriorityQueue<Integer> maxHeap = new PriorityQueue<>(n, Collections.reverseOrder());` 
have passed