## Algo 
* 将每架飞机的起降时间作为区间左右端点，建立两个事件
* 对所有事件排序，相同时间的事件降落排在起飞前面
* 扫描线，定义计数器C=0
* case 1 遇到起飞事件，C+=1
* case 2 遇到降落事件，C-=1
* C的最大值即为答案
> FollowUp：如果同时起降，认为先起飞，怎么修改算法

## Sketch 
> Interval analysis
<img width="897" alt="3" src="https://user-images.githubusercontent.com/44347786/69218220-de5c8900-0b35-11ea-9fc9-04b8f2e703d5.png">

> Events
<img width="892" alt="4" src="https://user-images.githubusercontent.com/44347786/69218316-14017200-0b36-11ea-8748-e10b01f34932.png">

> 端点
<img width="894" alt="5" src="https://user-images.githubusercontent.com/44347786/69218317-149a0880-0b36-11ea-8fc3-7b46dbaf489b.png">

> Optimized Complexity 
<img width="896" alt="6" src="https://user-images.githubusercontent.com/44347786/69218318-149a0880-0b36-11ea-9598-fc26ce3e7999.png">

> Priority Queue on Edge Conditions
<img width="899" alt="7" src="https://user-images.githubusercontent.com/44347786/69218319-149a0880-0b36-11ea-851b-a6871312321c.png">

## Code
<img width="957" alt="1" src="https://user-images.githubusercontent.com/44347786/69218218-de5c8900-0b35-11ea-9f4d-b839f03b67ae.png">

<img width="951" alt="2" src="https://user-images.githubusercontent.com/44347786/69218219-de5c8900-0b35-11ea-9620-decea2515a47.png">