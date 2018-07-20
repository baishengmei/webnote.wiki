## 方案一： 安装n
> 
> #### npm install -g n
> #### n --help自行查看
> #### 介绍常用的命令：
> * n 回车后，通过上下滚动，选择指定版本，并回车；
> * n ls打印出可用的node版本
> * n latest安装最新版本的node
> 
> #### 注意：需要自己手动安装node多个版本，放到指定目录下，并可以在控制台使用n管理node版本
> 

## 方案二： 安装nvm（推荐）
> 
> #### 安装nvm： `brew install nvm `
> #### 使nvm生效： `source $(brew --prefix nvm)/nvm.sh `
> #### 查看可用node版本：`nvm ls-remote`
> #### 安装某node版本：`nvm install 8.11.3`
> #### 切换node版本： `nvm use 8.11.3`
> #### [参考地址](https://blog.csdn.net/zly9923218/article/details/53420065)