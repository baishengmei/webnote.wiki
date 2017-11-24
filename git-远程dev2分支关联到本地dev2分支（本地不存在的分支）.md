##### 1. 执行指令为：
`git checkout -b 本地分支名 origin/远程分支名`

##### 2. 如果执行后报错：
```
fatal: Cannot update paths and switch to branch 'dev2' at the same time.
Did you intend to checkout 'origin/dev2' which can not be resolved as commit?
```

##### 那么执行：git fetch，之后执行git checkout -b 本地分支名 origin/远程分支名 即可。
