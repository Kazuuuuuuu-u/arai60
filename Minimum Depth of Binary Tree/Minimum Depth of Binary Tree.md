最初に思いついたロジック
人間的に考えたら、今いるところから、いけるところをまず探す。それを記録しておく。一個ずつ取り出してその場所に行く。行ける場所がある時点で、まだ深さがあるから深さを一つプラス
終了条件は右のノードも左のノードもないときに終了
ループと再帰の方法があるけど、スタックオーバーフローが怖いのでループ
時間計算量　N
メモリ計算量は　N
step1
```python
class Solution {
public:
    int minDepth(TreeNode* root) {
        //確かisNoneを使ったほうがよかった記憶。
        //ほかに方法あったっけ
        if root is None:
            return 0
        reachble_node=Queue(root)
        depth=1

        //None,Noneというノードはノード数に限りがあるので必ず終了するはず
        while(not reachble_node.isEmpty()):
            node=reachble_node.pop()
            right=node.right
            left=node.left
            //ここのＩｆ分岐は何がわかりやすいだろう
            //条件を全網羅しているから２個目まで読めば大体伝わる気がするけど
            if left is None and right is None:
                return depth
            if left is None and right is not None:
                reachble_node.add(node.left)
            if left is not None and right is None:
                reachble_node.add(node.left)
            if left is not None and right is not None:
                reachble_node.add(node.left)
                reachble_node.add(node.right)
            depth+=1            
    }
};
```
動かない。depth += 1 がノードを1個取り出すたびに動くので、修正が必要
選択肢としては深さをキューに一緒に入れるか層ごとにまとめて処理する。
今回、層ごとにまとめて処理する必要性がないのでキューに一緒に入れる。
```python
class Solution {
public:
    int minDepth(TreeNode* root) {
        //確かisNoneを使ったほうがよかった記憶。
        //ほかに方法あったっけ
        if root is None:
            return 0
        reachble_node=Queue(root)
        depth=1
while not reachble_node.empty():
    node,depth=reachble_node.get()
    right=node.right
    left=node.left
    if left is None and right is None:
        return depth
    if left is None and right is not None:
        reachble_node.put((node.right,depth+1))
    if left is not None and right is None:
        reachble_node.put((node.left,depth+1))
    if left is not None and right is not None:
        reachble_node.put((node.right,depth+1))
        reachble_node.put((node.left,depth+1))
```

step2
つきそうなコメントとしては、まずホワイルを何で使ってるのかと。普通に再帰関数でもいいんじゃないかっていうコメントはつきそう。で、if文に関しても、こういう列挙的な if文はなんでなんていうものはつきそう

```python3
# Definition for a binary tree node.
# class TreeNode:
#     def __init__(self, val=0, left=None, right=None):
#         self.val = val
#         self.left = left
#         self.right = right
from collections import deque

class Solution:
    def minDepth(self, root: TreeNode | None) -> int:

        if root is None:
            return 0
        reachable_nodes=deque()
        reachable_nodes.append((root,1))

        #スタックオーバーフローを避けるため、ループで実施
        while reachable_nodes:
            node,depth=reachable_nodes.popleft()
            if node.right is None and node.left is None:
                return depth
            if node.right is not None:
                reachable_nodes.append((node.right,depth+1))
            if node.left is not None:
                reachable_nodes.append((node.left,depth+1))
```
step 3
1:27、1:53、1:35)
