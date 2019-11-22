## Data Str.
### Heap Support
> * O(1) min/max lookup
> * O(nlogn) insert
> * O(nlogn) remove
<img width="377" alt="e" src="https://user-images.githubusercontent.com/44347786/69399576-45a04780-0cb4-11ea-8f53-ab0f20823617.png">

## Algo
* sort each time whenever new element coming  in O(n^2 * logn)
* quick select, or insertion sort: O(n^2)
* K个数的中位数，需要知道第K/2小和第K/2大
    - max heap + min heap 
    - 动态维护中位数一般都是用双堆解决
    - (动态维护第K大数) quick select if we don't have new data keep coming 