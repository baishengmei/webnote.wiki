#### 恢复的过程很简单：
###### 1. 通过git log -g命令来找到需要恢复的信息对应的commitid或者git reflog查看，可以通过提交的时间和日期来辨别,找到执行reset --hard之前的那个commit对应的commitid；
###### 2. 通过git branch recover_branch commitid 来建立一个新的分支 
###### 这样，就把到commitid为止的代码、各种提交记录等信息都恢复到了recover_branch分支上了。