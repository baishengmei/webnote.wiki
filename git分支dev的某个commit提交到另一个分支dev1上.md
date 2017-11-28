##### [参考地址](http://blog.csdn.net/lengyuewusheng99/article/details/53261641)
##### 基本过程：
1. git log -3 --graph dev  查看dev分支下的commit；
2. git checkout dev1切换到dev1分支上；
3. git cherry-pick 2e1ada53819d46557b24ee7376dc61d37a06939d，该commit便被提交到了dev分支