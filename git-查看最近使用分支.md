<h1 id="bab92a55-193c-45d8-aa7a-8bb5020364cc" class="ct-heading" data-diff-id="ct-diff-id-1bf61c3d-c9fa-45c6-8f2c-2f3e2cfb79c8" data-pm-slice="0 0 []">问题描述</h1><p data-diff-id="ct-diff-id-40bbc3a6-73e3-4ea8-9a68-45d9298c3a89">在工作中会存在非常多的分支，每次查找近期使用分支都需要“火眼金睛”，既费时又费眼。</p><p data-diff-id="ct-diff-id-233a43a1-ceaf-4e30-a94b-0a5c9cef3adb">期望可以使用简短命令快速查看近期使用的分支</p><h1 id="d2874864-f130-48c1-aa84-0d833ed2900d" class="ct-heading" data-diff-id="ct-diff-id-7ee936ee-8fe7-447c-9c50-6cebb8dd61c2">思路</h1><div class="ct-code" spellcheck="false" data-language="" data-theme="xq-light" data-title="代码块" data-expand="true" data-diff-id="ct-diff-id-f766f011-251f-4e7c-b55d-65dc33bd4fc8" data-id="b5552bbf-70ac-4b0b-8cf5-1c6bc030e140"><pre><code>git for-each-ref --sort=-committerdate refs/heads/ --count=10 --format='%(HEAD)%(color:yellow)%(refname:short)'</code></pre></div>
配置描述 | 指令
-- | --
基础配置 | git for-each-ref --sort=-committerdate refs/heads/
最近x个分支 | --count=30（以30个为例）默认是全部
format | 默认：3d49a444db88a86f08af2d62169f2e92f9167f93 commit refs/heads/feature/TGXDJ-2020-66202682/B2cBatchManagementForM （举例）--format='%(refname:short)'%(HEAD)：将当前分支标记出来%(color:yellow)：标记颜色%(refname:short)：分支名字format%(contents:subject)：打印commit文案%(authorname)：打印代码提交者名字%(committerdate:relative)：打印代码提交日期

<h1 id="49aa3dc4-e652-456b-b955-a868e95d0ac2" class="ct-heading" data-diff-id="ct-diff-id-392e5bfc-08f5-4427-931e-7410106af944">解决方案</h1><h3 id="7aaf7dc4-c1fa-4afd-acf1-a8766d22aea0" class="ct-heading" data-diff-id="ct-diff-id-15930cc5-86e3-4d9c-9aad-5d1310801e16">【不推荐】方案一</h3><p data-diff-id="ct-diff-id-1cdd8293-8be0-4fbb-a9f2-a938f65abc5c">直接控制台执行命令：（修改--count=10，中的10表示打印最近的10个分支。不设置则默认打印全部）</p><div class="ct-code" spellcheck="false" data-language="" data-theme="xq-light" data-title="代码块" data-expand="true" data-diff-id="ct-diff-id-69e8377f-0add-4f3f-8436-921dccde70de" data-id="8b0f19ea-2bad-4789-800f-c96fed902144"><pre><code>git for-each-ref --sort=-committerdate refs/heads/ --count=10 --format='%(HEAD)%(color:yellow)%(refname:short)'</code></pre></div><h3 id="14b40de3-9453-473b-ad71-8b66a1f6787a" class="ct-heading" data-diff-id="ct-diff-id-dbb7aa8f-a7c1-4eb9-9c13-9bb174bd8a91">【推荐】方案二：.gitconfig</h3><ol data-diff-id="ct-diff-id-7069e7be-19df-4901-8d9f-44eb47a44eaa"><li data-list-item-diff-id="ct-list-item-diff-id-72ef5a41-620b-4385-b945-b3aae2f657bc"><p data-diff-id="ct-diff-id-cc2701d4-8e9a-448e-873f-e3304da8ba32"><span style="color: rgba(0, 0, 0, 0.87)">执行 cd ~/</span></p></li><li data-list-item-diff-id="ct-list-item-diff-id-d5efbddd-8c90-464d-a780-781f656689e4"><p data-diff-id="ct-diff-id-269e4c02-b814-4370-94cf-95a9b8c8d964"><span style="color: rgba(0, 0, 0, 0.87)">执行 ls -a。可查看当前文件目录下文件</span></p></li><li data-list-item-diff-id="ct-list-item-diff-id-faa16b35-c5c3-4a38-9865-0cb89b294d3f"><p data-diff-id="ct-diff-id-19ff2e60-9d61-46ea-94ec-dfd26ef204e4"><span style="color: rgba(0, 0, 0, 0.87)">执行vim .gitconfig</span></p><ol data-diff-id="ct-diff-id-54386bb4-5ca3-4309-9448-02e1e82555a0"><li data-list-item-diff-id="ct-list-item-diff-id-1275b497-c7a7-4fdb-af8e-c3df68fd6e2e"><p data-diff-id="ct-diff-id-ab75534b-d2f1-4feb-b0c5-0a7b18917003">添加 git ac，可同时执行git add ./ 和 git commit。</p><p data-diff-id="ct-diff-id-acd5b32b-9ba8-436f-af4f-61d411fff02d">使用案例：git ac -m'feat: update'</p><p data-diff-id="ct-diff-id-f2c87cc5-68ef-4564-ab7d-04bb6f1302c4">配置如下：</p><div class="ct-code" spellcheck="false" data-language="" data-theme="xq-light" data-title="代码块" data-expand="true" data-diff-id="ct-diff-id-197260bd-df95-4e5e-8c71-dfa68089575b" data-id="b7661f66-ded9-4056-a0b5-bbe7c3fbb7bf"><pre><code>[alias] 
co = checkout</code></pre></div></li><li data-list-item-diff-id="ct-list-item-diff-id-39bd7b20-4c2d-4e82-8511-c9e9e844c4a4"><p data-diff-id="ct-diff-id-868c57b7-0db4-4b8c-af50-ab5a79c2d290">添加 git recentb。可查看最近使用的branch分支有哪些</p><p data-diff-id="ct-diff-id-e76ecede-8a71-4e68-a476-a5adc255cab3">使用案例：git recentb 或者 git recentb 5（查看最近使用的5个分支。默认是20个）</p><p data-diff-id="ct-diff-id-d2468774-fda3-4050-9c0f-124952ab2d82">说明：默认包含两列，分别是 分支和最新commit message</p><p data-diff-id="ct-diff-id-269b7ad0-fff3-438d-b0fa-b9dade85f8d5">配置信息如下</p><div class="ct-code" spellcheck="false" data-language="" data-theme="xq-light" data-title="代码块" data-expand="true" data-diff-id="ct-diff-id-e4b857c3-3b2a-4d25-893c-f55b7127ce6b" data-id="714ee444-3960-4778-a57f-fb4567658394"><pre><code>[alias] 
# ATTENTION: All aliases prefixed with ! run in /bin/sh make sure you use sh syntax, not bash/zsh or whatever
 recentb = "!r() { count=$1; git for-each-ref --sort=-committerdate refs/heads --format='%(refname:short)|%(HEAD)%(color:yellow)%(refname:short)|%(color:blue)%(subject)|%(color:reset)' --color=always --count=${count:-20} | while read line; do branch=$(echo \"$line\" | awk 'BEGIN { FS = \"|\" }; { print $1 }' | tr -d '*'); colorline=$(echo \"$line\" | sed 's/^[^|]*|//'); echo \"$colorline\" | awk -F'|' -vOFS='|' '{$5=substr($5,1,70)}1' ; done | column -ts'|';}; r"</code></pre></div></li></ol></li></ol><h3 id="081144bd-a40b-4268-8566-868ba00bd17d" class="ct-heading" data-diff-id="ct-diff-id-792cc86c-7c90-4ef6-8fc2-e8f32845adba">【推荐】方案三：npm 插件 <a class="ct-link" href="https://www.npmjs.com/package/git-recent" data-auto_update="0">git-recent</a><a class="ct-link" href="https://www.npmjs.com/package/git-recent" data-auto_update="0"></a></h3><ol data-diff-id="ct-diff-id-e01f2eea-e63e-42eb-a2ee-bc14554b52c8"><li data-list-item-diff-id="ct-list-item-diff-id-5abc320f-6c82-4a33-935f-1356a39c5a17"><p data-diff-id="ct-diff-id-2758245b-1d7a-4d19-bd13-6ea3d0b93073">安装</p></li></ol><div class="ct-code" spellcheck="false" data-language="" data-theme="xq-light" data-title="代码块" data-expand="true" data-diff-id="ct-diff-id-f9414d26-b5f7-4728-ac58-765ca02a4ec2" data-id="d6f6f642-1dbd-4a1d-bbed-a10887d3b73a"><pre><code>全局安装
npm install --global git-recent

或者使用homebrew进行安装
brew install git-recent</code></pre></div><p data-diff-id="ct-diff-id-a98013e7-5b3e-4143-80f6-1d24faf30f3f">2. 使用方法详见：<a class="ct-link" href="https://github.com/paulirish/git-recent" data-auto_update="0">https://github.com/paulirish/git-recent</a></p><h3 id="bd1174b4-bd3a-42aa-a8c4-e1a15abd9d5c" class="ct-heading" data-diff-id="ct-diff-id-3854fb58-a816-46f8-bf5b-fb8995d63155">方案四：vscode插件</h3><p data-diff-id="ct-diff-id-6c38fec6-124c-4ff2-88ef-34db17a09c39">暂无</p><h1 id="60bffd69-58c6-4bba-aeb6-df7c839c6b83" class="ct-heading" data-diff-id="ct-diff-id-dbc62f99-2890-4b54-8283-03f31aa08df5">参考文档</h1><p data-diff-id="ct-diff-id-e81bcc87-5c5b-427c-a02d-62c322ae9e70"><a class="ct-link" href="https://cloud.tencent.com/developer/news/234287" data-auto_update="0">https://cloud.tencent.com/developer/news/234287</a></p><p data-diff-id="ct-diff-id-5e59481c-0b7a-4b17-a3c0-e2b73ee4d8e8"><a class="ct-link" href="https://stackoverflow.com/questions/5188320/how-can-i-get-a-list-of-git-branches-ordered-by-most-recent-commit" data-auto_update="0">https://stackoverflow.com/questions/5188320/how-can-i-get-a-list-of-git-branches-ordered-by-most-recent-commit</a></p><p data-diff-id="ct-diff-id-1ce81198-54f6-4dff-9bdf-30240db630bf"></p>问题描述

在工作中会存在非常多的分支，每次查找近期使用分支都需要“火眼金睛”，既费时又费眼。

期望可以使用简短命令快速查看近期使用的分支

思路

git for-each-ref --sort=-committerdate refs/heads/ --count=10 --format='%(HEAD)%(color:yellow)%(refname:short)'

配置描述

指令

基础配置

git for-each-ref --sort=-committerdate refs/heads/

最近x个分支

--count=30（以30个为例）

默认是全部

format

默认：3d49a444db88a86f08af2d62169f2e92f9167f93 commit refs/heads/feature/TGXDJ-2020-66202682/B2cBatchManagementForM （举例）

--format='%(refname:short)'

%(HEAD)：将当前分支标记出来

%(color:yellow)：标记颜色

%(refname:short)：分支名字format

%(contents:subject)：打印commit文案

%(authorname)：打印代码提交者名字

%(committerdate:relative)：打印代码提交日期

解决方案

【不推荐】方案一

直接控制台执行命令：（修改--count=10，中的10表示打印最近的10个分支。不设置则默认打印全部）

git for-each-ref --sort=-committerdate refs/heads/ --count=10 --format='%(HEAD)%(color:yellow)%(refname:short)'

【推荐】方案二：.gitconfig

执行 cd ~/

执行 ls -a。可查看当前文件目录下文件

执行vim .gitconfig

添加 git ac，可同时执行git add ./ 和 git commit。

使用案例：git ac -m'feat: update'

配置如下：

[alias] 
co = checkout

添加 git recentb。可查看最近使用的branch分支有哪些

使用案例：git recentb 或者 git recentb 5（查看最近使用的5个分支。默认是20个）

说明：默认包含两列，分别是 分支和最新commit message

配置信息如下

[alias] 
# ATTENTION: All aliases prefixed with ! run in /bin/sh make sure you use sh syntax, not bash/zsh or whatever
 recentb = "!r() { count=$1; git for-each-ref --sort=-committerdate refs/heads --format='%(refname:short)|%(HEAD)%(color:yellow)%(refname:short)|%(color:blue)%(subject)|%(color:reset)' --color=always --count=${count:-20} | while read line; do branch=$(echo \"$line\" | awk 'BEGIN { FS = \"|\" }; { print $1 }' | tr -d '*'); colorline=$(echo \"$line\" | sed 's/^[^|]*|//'); echo \"$colorline\" | awk -F'|' -vOFS='|' '{$5=substr($5,1,70)}1' ; done | column -ts'|';}; r"

【推荐】方案三：npm 插件 [git-recent](https://www.npmjs.com/package/git-recent)

安装

全局安装
npm install --global git-recent

或者使用homebrew进行安装
brew install git-recent

2. 使用方法详见：https://github.com/paulirish/git-recent

方案四：vscode插件

暂无

参考文档

https://cloud.tencent.com/developer/news/234287

https://stackoverflow.com/questions/5188320/how-can-i-get-a-list-of-git-branches-ordered-by-most-recent-commit