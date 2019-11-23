## Monotonous Stack 
* 单调栈专门解决找一个值左/右第一个比它大/小的值
* linear time complexity O(n)

## Algo 
* For each x, its parent must be min{左边第一个比它大的值L，右边第一个比它大的值R}
    - ..., L, <X, ..., <X, X, <X, ... , <X, R, ...
    - case 1: 如果L<R，[L, R]里一定R先做root。然后[L, R)里L先做root，然后就是X
    - case 2: 如果L>R，[L, R]里一定L先做root。然后(L, R]里R先做root，然后就是X

## Sketch
> case 1
<img width="907" alt="1" src="https://user-images.githubusercontent.com/44347786/69474713-dac14000-0d89-11ea-86ff-08c04049d61e.png">

> case 2
<img width="921" alt="2" src="https://user-images.githubusercontent.com/44347786/69474714-dac14000-0d89-11ea-8df3-19c8cb0be74f.png">

> here, we maintain a strictly decreasing monolithic-stack (from bot to top)
<img width="904" alt="3" src="https://user-images.githubusercontent.com/44347786/69474715-dac14000-0d89-11ea-9702-73105c2b09be.png">

