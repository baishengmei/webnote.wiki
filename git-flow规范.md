#### 一. 分支开发过程中，随时rebase最新的master；

#### 二. 分支开发完，压缩commit（当前分支为dev分支）
`1. git rebase -i origin/master；`
`2. 点击键盘i键；`
`3. 第一个commit保持默认pick，如果该条commit不能说明该开发的功能，那么再找一条commit，保持默认pick，其他均设置为s`
`3. 然后按esc`
`4. 输入:wq回车；`
`5. 如果仍未推出，则输入:qa!回车`
`6. git push -f origin dev`

#### 三. 切换到master分支
`执行 git rebase dev 即可。`
