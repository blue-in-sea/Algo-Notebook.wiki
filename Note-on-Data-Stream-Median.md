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

## Code
<img width="958" alt="a" src="https://user-images.githubusercontent.com/44347786/69399930-95cbd980-0cb5-11ea-975c-8f2f31a4c8d1.png">
<img width="956" alt="b" src="https://user-images.githubusercontent.com/44347786/69399931-95cbd980-0cb5-11ea-86f0-2f811e8682b2.png">

## Sketch
> Naive Sorting + Quick Select
<img width="883" alt="2" src="https://user-images.githubusercontent.com/44347786/69401819-aed78900-0cbb-11ea-81ee-0f5a6e23950e.png"> 

> Insertion Sort
<img width="898" alt="1" src="https://user-images.githubusercontent.com/44347786/69399924-93697f80-0cb5-11ea-8a6b-883032c5f5a6.png">

> Two Heaps
<img width="909" alt="2" src="https://user-images.githubusercontent.com/44347786/69399925-93697f80-0cb5-11ea-8ef5-33a7f9bc3668.png">
<img width="892" alt="3" src="https://user-images.githubusercontent.com/44347786/69399927-95334300-0cb5-11ea-92d4-cf2c106e0cf3.png">
<img width="903" alt="4" src="https://user-images.githubusercontent.com/44347786/69399928-95334300-0cb5-11ea-93e4-dcd87897a07c.png">
<img width="897" alt="6" src="https://user-images.githubusercontent.com/44347786/69399929-95cbd980-0cb5-11ea-87e1-b111ecaed4c5.png">