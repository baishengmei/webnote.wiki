### 将master分支合并到dev分支：
```
1. git checkout dev;
2. git rebase master;
3. 解决冲突;
4. 解决完冲突后执行git rebase —continue;若没有冲突，可忽略步骤3和4；
5. git push -f origin dev;
** 此时，分支已经rebase成功；**
```

### 将分支dev合并到分支master：
```
1. git checkout master;
2. git rebase dev;
会提示：First, rewinding head to replay your work on top of it…
Fast-forwarded master to dev.
3. git push origin master;
**此时已经将分支dev合并到master上**
**注意：这里如果有冲突，同理，解决冲突，并git rebase --continue解决**
```


#### 1. git rebase -i commit号（一般为自己commit的前一条）
#### 2. 把除了第一条之外的改为s，保存；
#### 3. 弹出新的框，修改commit，并提交