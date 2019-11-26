## Reference 
### BFS Algo
* [aaronice.gitbooks.io](https://aaronice.gitbooks.io/lintcode/union_find/graph_valid_tree.html)
* [zhuhan0.blogspot.com](https://zhuhan0.blogspot.com/2017/07/leetcode-261-graph-valid-tree.html)

## Analysis 
According to the definition of Tree on [Wikipedia](https://en.wikipedia.org/wiki/Tree_%28graph_theory%29):
> “a tree is an undirected graph in which any two vertices are connected by exactly one path. In other words, any connected graph without simple cycles is a tree.”

### BFS
在于每次遍历邻接表时，对于node的neighbor，放入BFS的queue中之后，就把node本身从neighbor的邻接表中移除。


或者，只在neighbor没有被遍历过时才放入queue中：


