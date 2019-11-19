## Algo
* 同向双指针 l & r 定义左右边界
* 每次删除左指针(while-loop)左边的数字, 只要当前sum小于s       
* 右指针(for-loop)继续向右移动                           
* 时间复杂度 O(N) 右指针最多走了N步, 右指针最多走了N步, 时间 2 * N -> O(N)
* 空间复杂度 O(1)

## Sketch
<img width="977" alt="Screen Shot 2019-11-18 at 9 44 30 PM" src="https://user-images.githubusercontent.com/44347786/69115186-569b4f80-0a4d-11ea-8259-fb096d49ce96.png">
