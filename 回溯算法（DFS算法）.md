# 1. 回溯算法和DFS的算法
```
回溯算法和DFS算法的本质： 就是遍历一颗决策树，树上的每个叶子节点存放一个合法答案，遍历决策树的过程，再把叶子节点上的答案collect一起，就是合法答案

回溯算法和DFS算法解决问题： 排列组合问题 （全排列、N皇后等问题）

回溯算法： 遍历的是树枝（路径）

DFS算法：  遍历的是节点
```
# 2. 回溯算法和DFS算法考虑的问题
```
1. 路径： 也就是已经做出哪些选择？

2. 选择列表： 当前可以做出哪些选择？

3. 结束条件： 什么时候到达决策树的底层，再也没办法做选择了？
```
![决策树](https://labuladong.github.io/algo/images/backtracking/3.jpg)

# 3. 回溯算法的模板
```
if (条件满足无法再选择)  {
    保存退出
}
for 选择 in 【选择列表】：
    backtrack(路径, 【选择列表】)              // 在backtrack内部     # 做选择，将该选择从选择列表中移除，路径.add(选择)
                                              // 在backtrack内部     # 撤销选择，路径.remove(选择)，将该选择再加入【选择列表】

backtrack 函数可以类比成一个指针，在这棵树上游走，同时正确维护每个节点的属性，每当走到树的底层叶子节点，其叶子节点就是一个全排列
```
# 4. DFS算法的模板
```
BFS: 层层遍历，当节点较多，或层次较深，那么消耗内存过多，可以求解最短路【层层遍历，可以求出最优解】

DFS: 一条路走下去，每一层只消耗一个节点内存，消耗内存较小，但是却只能找到存在的路径，无法确认是否最短路径； 【可以求出可行解，但不一定是最优解】

bool DFS(Node n, ind d) {
    if (d == 4) { //满足具体条件，即可返回
        return true;
    }
    for (Node nextnode in nownode) { //选择一个与当前节点相邻的节点
        if (visit[nextnode] == false) {
            visit[nextnode] = true;       // 做选择 ------------在DFS外部
            if (DFS(nextnode, d + 1)) {
                return true; //找到解了，递归告诉上层，你找到了
            }
            visit[nextnode] = false;     // 撤销选择-----------在DFS外部
        }
        //到达这里的话，说明本次的路径不符合条件，重新选条路，继续搜索
    }
    return false; //搜索无解
}
```
# 5. 全排列
```
vector<vector<int>> res;
vector<vector<int>> permute(vector<int>& nums)
{
    vector<int> track;                           // 记录路径（决策树所选择的路径）
    vector<bool> used(nums.size(), false);       // 记录当前的节点是否已经被选择
    backtrack(nums, track, used);
}

void backtrack(vector<int>& nums, vector<int>& track, vector<bool>& used)   // track到最后追踪的是一条完整的路径  used是记录路径的选择
{
    if (track.size() == nums.size()) {
         res.push_back(track);
         return;
    }
    for (int i = 0; i < nums.size(); i++) {
         // 排除不合法选择, 如果该节点已经被选择【已经在track中】
         if (used[i]) {
             continue;    
         }
         // 做选择
         track.push_back(nums[i]);
         used[i] = true;
         // 进入下一层决策树
         backtrack(nums, track, used);
         // 撤销选择
         track.pop_back(nums[i]);
         used[i] = false;
    }
}
vector<vector<int>> result(vector<int>& nums)
{
    return permute(nums);
}
```
# 6. N皇后问题
![N皇后](https://labuladong.github.io/algo/images/backtracking/queens.jpg)
```
[
    [".Q..","...Q","Q...","..Q."],                   // 对应左边的图片  对应一个棋盘
    ["..Q.","Q...","...Q",".Q.."]                    // 对应右边的图片  对应另一个棋盘
]

皇后可以攻击同一行、同一列、左上左下右上右下四个方向的任意单位
vector<vector<string> res;
vector<vector<string> solveNQueues(int n)            // 输入的n表示 n * n的棋盘格
{  
     // board表示一个棋盘 '.'表示空 'Q'表示皇后 初始化棋盘为空
     vector<string> board(n, string(n, '.'));
     backtrack(board, 0);
     return res;
}

// 路径：     board中 < row的那些都已经成功放置了皇后
// 选择列表： 第row行的所有列都是放置都是放置皇后的选择
// 结束条件： row超过board的最后一行
void backtrack(vector<string>& board, int row)         // 一个board对应其中一种解法
{
    // 触发结束条件
    if (row == board.size()) {
        res.push_back(board);
        return;
    }
    int n = board[row].size();                        // 在棋盘的某一行上做选择 是否放置Q 
    for (int col = 0; col < n; col++) {
        // 排除不合法选择
        if (!isValid(board, row, col)) {
            continue;   
        }
        // 做选择
        board[row][col] = 'Q';
        // 进入下一层决策树
        backtrack(board, row + 1);
        board[row][col] = '.';
    }
}

// isValid函数实现 是否可以在 board[row][col]放置皇后的问题
bool isValid(vector<string>& board, int row, int col)
{
    int n = board.size();
    // 检查列是否有皇后冲突
    for (int i = 0; i <= row; i++) {
        if (board[i][col] == 'Q') {
            return false;
        }
    }

    // 检查右上方是否有皇后互相冲突
    for (int i = row - 1, j = col + 1; i >= 0 && j < n; i--, j++) {
        if (board[i][col] == 'Q') {
            return false;
        }
    }

   //  检查左上方是否有皇后互相冲突
   for (int i = row - 1, j = col - 1; i >= 0 && j >= 0; i--, j--) {
        if (board[i][col] == 'Q') {
            return false;
        }
   }
   return true;
}
```
# 6. 数独问题
```
如果只需要一个合法的答案而非全部，如何解决？               用一个外部的变量去记录即可
bool found = false;
// 函数找到一个答案后就返回 true
bool backtrack(vector<string>& board, int row) {
    if (found) {
        // 已经找到一个答案了，不用再找了
        return;
    }

    // 触发结束条件
    if (row == board.size()) {
        res.push_back(board);
        // 找到了第一个答案
        found = true;
        return;
    }

    ...
}

```