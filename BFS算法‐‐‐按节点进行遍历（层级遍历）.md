# 1. BFS介绍-----找最短路径BFS其余通常用DFS
```
BFS作用: 从起点start------>目标终点target的【最短距离】

BFS特点：找到的路径一定是最短的

BFS和DFS的共同点： 可以都用于图（多叉树）遍历

BFS和DFS的区别： BFS找的是【最短距离--遍历多叉树的是节点】      DFS找的是【满足条件决策多叉数--遍历的是多叉树的路径】

形象比喻： DFS是线（依赖递归栈进行记录走过路径）  BFS是面（depth++ 队列中所有节点向前迈一步，保证了到达终点的时候，走的步数最少）
```
# 2. BFS框架
```
int BFS(Node start, Node target) {
    queue<Node> q; 
    set<Node> visited;
    
    q.push(start); 
    visited.insert(start);                            # visited防止走回头路

    while (!q.empty()) {                              # 队列不为空 循环条件
        int sz = q.size();
        for (int i = 0; i < sz; i++) {                # 遍历选择列表
            Node cur = q.front();
            q.pop();
            if (cur == target)
                return step;
            for (Node x : cur.adj()) {                # cur.adj() 泛指 cur 相邻的节点 以二维数组举例cur.adj()指的就是cur的上、下、左、右的相邻节点
                if (visited.count(x) == 0) {
                    q.push(x);
                    visited.insert(x);
                }
            }
        }
    }
    // 如果走到这里，说明在图中没有找到目标节点
}
```
# 3. BFS解决[111. 二叉树的最小深度](https://leetcode.cn/problems/minimum-depth-of-binary-tree/)
```
-----------------------------------BFS框架------------------------------------------
int minDepth(TreeNode* root) {
    if (root == nullptr) return 0;
    queue<TreeNode*> q;
    q.push(root);    
    int depth = 1;
    
    while (!q.empty()) {        
        int sz = q.size();
        /*将当前队列中的所有节点向四周扩散*/
        for (int i = 0; i < sz; i++) {
            TreeNode* cur = q.front();
            q.pop();
            /*判断是否到达终点*/
            if (cur->left == nullptr && cur->right == nullptr) 
                return depth;
            /*将 cur 的相邻节点加入队列*/
            if (cur->left != nullptr)
                q.push(cur->left);
            if (cur->right != nullptr) 
                q.push(cur->right);
        }
        /* 这里增加步数 */
        depth++;
    }
    return depth;
}
-----------------------------------BFS框架------------------------------------------
----------------------------------二叉树遍历-----------------------------------------
int minDepth(TreeNode* root) {
    if (root == nullptr) {
        return 0;
    }
    // 1. 左右孩子均为null 即到达叶子节点 直接返回1====当前节点的深度即为1
    if (root->left == nullptr && root->right == nullptr) {
        return 1;                                         
    }
    // 2. 左右孩子其中一个为空 返回比较大的孩子的深度===当前节点的深度即为较大的孩子的深度 + 1
    int leftans = minDepth(root->left);
    int rightans = minDepth(root->right);
    if (root->right == nullptr || root->left == nullptr) {
        return leftans + rightans + 1;                            // 因为有一个节点为nullptr 其实要么leftans = 0 要么rightans = 0 
    }
    // 3. 左右孩子均不为空 返回最小深度 + 1
    return min(leftans, rightans) + 1;
}
----------------------------------二叉树遍历-----------------------------------------
```