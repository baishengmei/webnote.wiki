#### [参考地址](https://blog.csdn.net/liang890806/article/details/46813039)
#### 1. rebase 到你要修改的那一条commit
```
    git rebase -i <commit_hashcode>
```

#### 2. 这个时候会出现一个文本编辑界面内容大概如下, 把你要改的commit 前面的pick替换成edit，然后输入wq退出
```

    pick <hashcode1>  <commit_message1>

    pick <hashcode2>  <commit_message2>

    pick <hashcode3>  <commit_message3>

    pick <hashcode4>  <commit_message4>
```

#### 3. 使用--amend 修改 author 
```
    git commit --amend --author=‘xxx <xxxx@xxx.xxx>’
```

#### 4. 输入git rebase --continue 结束修改