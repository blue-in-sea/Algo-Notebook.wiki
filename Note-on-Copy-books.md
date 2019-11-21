## Algo
* 题目要求K个抄写员抄完最少需要的时间
* 反过来想，如果我们限定时间不超过T，最少需要的抄写员
* 这个问题比较好做，贪心法
*   - 从第一本书开始，第一个人一直抄到时间即将超过T
*   - 第二个人, ...
* 如果需要的(抄写员 > K) => [说明答案一定 > T, 反之答案一定 < T]   二分答案!!

## Overall 
<img width="933" alt="x" src="https://user-images.githubusercontent.com/44347786/69385249-56d16000-0c84-11ea-9231-e6a493cd0884.png">

## Sketch 
> 贪心算法的思路, 无论开始怎么分, 2最后可以吐出来给抄3本书的人完成
<img width="909" alt="2" src="https://user-images.githubusercontent.com/44347786/69382210-33a2b280-0c7c-11ea-877d-e8db50fbde50.png">

> 当时间单调递增, 需要的抄书员等于或者递减
<img width="899" alt="3" src="https://user-images.githubusercontent.com/44347786/69382215-34d3df80-0c7c-11ea-9d63-9c56dd4ff96f.png">

> 或者当时间单调递减, 需要的抄书员等于或者增加
> * 找一个临界点 k 使得抄书员最少
> * 时间的序列我们是看不见的
> * 但是我们可以根据贪心算法用现有人数算出时间
> * 时间是我们二分的 result
<img width="911" alt="4" src="https://user-images.githubusercontent.com/44347786/69382216-34d3df80-0c7c-11ea-9a90-02c2395c222e.png">

## 算法时间复杂度
> 确定上界和下界
<img width="897" alt="3" src="https://user-images.githubusercontent.com/44347786/69382985-08b95e00-0c7e-11ea-8f8f-0f938619c745.png">

> 确定判定所需要的时间
<img width="900" alt="5" src="https://user-images.githubusercontent.com/44347786/69382957-ee7f8000-0c7d-11ea-8a8d-504716e2b1a1.png">

## 贪心算法的思路和大致证明
<img width="895" alt="6" src="https://user-images.githubusercontent.com/44347786/69382958-ef181680-0c7d-11ea-89c6-5e314740cf57.png">
