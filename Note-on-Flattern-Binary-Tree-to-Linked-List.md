## Key
* Recommend "Divide and Conquer"
* 尽可能的不用全局变量会让 program 少出 bug (全局变量仅限于常量传递)
* Traversal 的方式修改了程序内部 lastNode 的值
* 反观 Divide and Conquer 是利用了 return value 的部分, 拿到左右分别 lastNode 的值, 
* 并没有修改 or access program 的内部

## Algo
### Method 1: Traversal 
<img width="755" alt="tc" src="https://user-images.githubusercontent.com/44347786/69836060-d7a3d500-120b-11ea-8463-484100204a27.png">

### Method 2: Divide and Conquer 
<img width="785" alt="mini subtree" src="https://user-images.githubusercontent.com/44347786/69834587-eafd7300-1200-11ea-834f-c82bcc341ea7.png">

### Note: Divide and Conquer 
> * Q. Why divide into two parts, instead of three, four, five ...
> * A. log2(N) vs log10 (N)
<img width="811" alt="dc" src="https://user-images.githubusercontent.com/44347786/69836279-46356280-120d-11ea-8083-8e0447ca76ba.png">
