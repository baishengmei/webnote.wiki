#### pyenv
#### [参考地址](https://github.com/pyenv/pyenv#homebrew-on-mac-os-x)

**<font color=#DC143C>背景：mac上默认已安装2.7版本，现在想安装管理多版本python，比如3.6.5，并切换到3.6.5版本</font>**

## 操作过程介绍

#### 1. You can also install pyenv using the Homebrew package manager for Mac OS X
```
brew update
$ brew install pyenv
```

#### 2. Add pyenv init to your shell to enable shims and autocompletion. Please make sure eval "$(pyenv init -)" is placed toward the end of the shell configuration file since it manipulates PATH during the initialization.
```
echo -e 'if command -v pyenv 1>/dev/null 2>&1; then\n  eval "$(pyenv init -)"\nfi' >> ~/.bash_profile
```

#### 3. Restart your shell so the path changes take effect. You can now begin using pyenv.
```
exec "$SHELL"
```

#### 4. Install Python versions into $(pyenv root)/versions. For example, to download and install Python 2.7.8, run:
```
pyenv install 3.6.5
```
>
> **执行到这的时候，报错了**
> ZipImportError: can't decompress data; zlib not available
>

### 接下来解决办法是什么样的呢？
#### 1. brew install zlib
#### 2. 重新执行pyenv install 3.6.5，仍然报相同的错误
#### 3. 接下来，执行了命令brew install readline xz，但是感觉好像这条指令是多余的
#### 4. 关键命令来啦~~~
```
CFLAGS="-I$(xcrun --show-sdk-path)/usr/include" pyenv install -v 3.4.2
```
#### 5. 测试一下：shell中输入pyenv versions，发现好像并没有切换过来呢
#### 6. 继续……
```
修改shell configuration的配置

需要在.bash_profile的最下面加入：
if which pyenv > /dev/null; then eval "$(pyenv init -)"; fi
```
#### 7. 然后查询一下：pyenv versions
#### 8. 切换命令： pyenv global 3.6.5
#### 9. 最后呢，python --version查看当前python版本

### [比较好的问题总结文章](http://www.codeweblog.com/%E8%AE%B0%E5%BD%95mac%E4%B8%8B%E5%AE%89%E8%A3%85pyenv%E6%97%B6%E6%89%80%E9%81%87%E5%88%B0%E7%9A%84%E9%97%AE%E9%A2%98/)

