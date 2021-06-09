概念说明：
一般来说，大家没有对本项目git仓库jynew的直接读写权限，所以大家提交自己的修改，需要先把本项目fork到自己的git仓库，后续大家的修改都是提交到自己git仓库的项目上，然后再创建pull request 让本项目git仓库拉取你的的修改。如果你提交的修改没有问题并通过审核，你的修改才会合并到本项目git仓库中。至于如何fork, pull, commit, push以及创建pull request请参考下面步骤

第零步，安装以下两个软件，：

git: 这个麻烦大家自行百度，并安装好

source tree: 这个工具界面比较友好。建议对git不太熟悉的小伙伴都是用这个工具配合git管理本地代码，下面的说明都是基于这个工具进行的。下载地址：https://www.sourcetreeapp.com/

1	第一步，**Fork项目**

在本项目Github页面，点击右上角Fork按钮

![image](https://user-images.githubusercontent.com/22126740/121299802-890ae700-c928-11eb-9556-2740e53cc7bb.png)

Fork之后，可以在你的git仓库看到这个项目，地址: https://github.com/{你的账号}/jynew

![image](https://user-images.githubusercontent.com/22126740/121299896-a3dd5b80-c928-11eb-9376-86e15d89946d.png)

2	第二步，**pull代码到本地**

打开SourceTree, 点击仓库，选择Clone。

源路径/URL填入本项目git仓库地址(这里使用git协议，专门用于拉取代码)：**git://github.com/jynew/jynew **

目标路径填入本地用于同步代码的路径

![image](https://user-images.githubusercontent.com/22126740/121299907-a8097900-c928-11eb-9c1e-d41e9c81b192.png)

其他选项默认即可，然后点击克隆，等待拉取代码完成

![image](https://user-images.githubusercontent.com/22126740/121299957-b9528580-c928-11eb-89ee-02d941f02318.png)
 
2.1	代码同步完后，点击sourceTree仓库菜单->仓库设置
 
在仓库设置页面，点击添加：

![image](https://user-images.githubusercontent.com/22126740/121300024-d9824480-c928-11eb-886e-ee8dd062f751.png)

![image](https://user-images.githubusercontent.com/22126740/121300038-ddae6200-c928-11eb-8c09-27f1678c24d5.png)

添加远端仓库页面，勾选默认远端，URL/路径输入你的git仓库地址（这里使用https）：**https://github.com/{你的git账号}/jynew**

![image](https://user-images.githubusercontent.com/22126740/121300436-6a592000-c929-11eb-8243-c31328d03bf9.png)

然后点击确定即可完成远端仓库的配置，这个远端仓库是用于push修改的。

2.2	配置ssh

点击sourceTree右上角的命令行模式，打开git窗口
 
![image](https://user-images.githubusercontent.com/22126740/121300210-1e0de000-c929-11eb-95a6-cb579e0a5bf6.png)

在弹出的终端输入ssh-keygen -t rsa并回车。输入保存的文件名（自定义）。然后一直回车即可。
 
![image](https://user-images.githubusercontent.com/22126740/121300251-29f9a200-c929-11eb-8419-df8fb32b99fb.png)

在你本地项目路径下可以找你的公钥文件, 如上图的是d:/jynew/test.pub

用文件编辑器可以打开文件，查看内容应该如下，开头是ssh-rsa：

![image](https://user-images.githubusercontent.com/22126740/121300574-9b395500-c929-11eb-9e1c-d9e8da25e3cc.png)

把上述文本内容拷贝，粘贴到你的git仓库设置里。具体操作如下：

打开你git仓库主页，点击右上角图标，选择Settings
 
![image](https://user-images.githubusercontent.com/22126740/121300346-4e557e80-c929-11eb-9986-c3c344f96650.png)

在setting页面，依次点击左侧SSH and GPG key->New SSH Key
 
![image](https://user-images.githubusercontent.com/22126740/121300612-a7bdad80-c929-11eb-8552-c5e5e13527bb.png)

Title自定义，key里面粘贴刚刚复制的.pub的内容
 
![image](https://user-images.githubusercontent.com/22126740/121300637-b1471580-c929-11eb-8250-591186876b4c.png)

回到sourceTree，点击工具->选项

![image](https://user-images.githubusercontent.com/22126740/121300680-bd32d780-c929-11eb-8f11-eff6397d393f.png) 

在选项页面，SSH密钥选择刚刚生成.pub密钥文件。确定即可
 
![image](https://user-images.githubusercontent.com/22126740/121300698-c328b880-c929-11eb-9cf9-a6217c27947d.png)

3	第三步，参考 使项目跑起来。本地进行修改

4	第四步，**commit本地修改**

在sourceTree的文件状态页面可以看到你本地修改过的文件，如果点选的文件是文档，那么可以在右侧查看到本地修改的部分，如下图，红色部分是原版本的内容，绿色则是你添加的内容。
 
![image](https://user-images.githubusercontent.com/22126740/121300722-cb80f380-c929-11eb-85a8-85001673ba26.png)

找到你确认修改的文件，点击该文件右侧的+号，使之添加到暂存文件。一般只需要提交手动修改的文件，一些自动生成的文件不需要提交。比如，修改了0_BigMap.unity大地图场景的配置，则只需要提交.unity文件，与之配套生成的NavMesh.asset一般不需要提交。
 
![image](https://user-images.githubusercontent.com/22126740/121300773-db003c80-c929-11eb-86d2-ee363638901d.png)

把需要修改的文件都添加到暂存后，添加修改说明，然后点击提交即可把修改提交到本地。建议每做一个修改（改了一个bug，完成一个功能，改好一个模型等）提交一次。
 
![image](https://user-images.githubusercontent.com/22126740/121300791-e0f61d80-c929-11eb-81a3-aac73deb0345.png)

5	第五步，**再次pull远端代码保持本地同步**

当本地提交验证过没问题之后，就可以把修改push到远端代码库。可以等多个提交一起验证过之后再统一push。在sourceTree的History页面可以看到项目的工作流。
 
![image](https://user-images.githubusercontent.com/22126740/121300845-f0756680-c929-11eb-95c3-56709a68706d.png)

在push之前，需要再pull一次代码保证本地代码最新以及手动处理可能出现的冲突

点击上面设置的本项目的远端仓库（git协议那个），选择拉取代码：

![image](https://user-images.githubusercontent.com/22126740/121300877-fa976500-c929-11eb-83e6-11a4a76aebd0.png)
 
如果没有冲突，远端代码就可以顺利合并到本地

![image](https://user-images.githubusercontent.com/22126740/121300907-02570980-c92a-11eb-8817-6aea0749f85f.png)

合并之后可以看到两条工作合并成一条

![image](https://user-images.githubusercontent.com/22126740/121300930-0c790800-c92a-11eb-9375-91f8402fce2b.png)
 
5.1	处理冲突（待添加）

6	**Push代码并创建pull request**

在成功拉取远端代码到本地之后，在sourceTree的菜单仓库->创建拉取请求 push代码并创建pull request
 
![image](https://user-images.githubusercontent.com/22126740/121300958-14d14300-c92a-11eb-8484-0fe8482f16bc.png)

远程分支选择你git仓库对应的分支。然后点击在网上创建拉取请求
 
![image](https://user-images.githubusercontent.com/22126740/121300964-1864ca00-c92a-11eb-94ee-0f43ef40c028.png)

网络正常的情况下，你的代码就可以顺利push到你的远端git仓库。出现此界面即可点击右下角关闭。然后会弹出创建拉取请求的页面
 
![image](https://user-images.githubusercontent.com/22126740/121300970-1ac72400-c92a-11eb-9c47-6dc5fa68c89a.png)

在创建pull request页面，填写对应的说明，点击右下角的create pull request
 
![image](https://user-images.githubusercontent.com/22126740/121301014-29add680-c92a-11eb-93d1-1e93e8818425.png)

6.1	如果网页没有正常出现，也可以在你自己git仓库页面创建pull request

在你的git仓库里，点击New pull request即可。
 
![image](https://user-images.githubusercontent.com/22126740/121301018-2c103080-c92a-11eb-920b-e97f80c8591b.png)

顺利创建pull request之后，需要等管理员审核修改没问题，你的pull request才会被接受，并且你的修改正式合进去本项目。如果修改有冲突或者其他异常，一般pull request会被拒绝。
 
![image](https://user-images.githubusercontent.com/22126740/121301028-2fa3b780-c92a-11eb-8eeb-7ebfe630ca2a.png)


附：SourceTree&Git部分名词解释

克隆(clone)：从远程仓库URL加载创建一个与远程仓库一样的本地仓库

提交(commit)：将暂存文件上传到本地仓库（我们在Finder中对本地仓库做修改后一般都得先提交一次，再推送）

检出(checkout)：切换不同分支

添加（add）：添加文件到缓存区

移除（remove）：移除文件至缓存区

暂存(git stash)：保存工作现场

重置(reset)：回到最近添加(add)/提交(commit)状态

合并(merge)：将多个同名文件合并为一个文件，该文件包含多个同名文件的所有内容，相同内容抵消

抓取(fetch)：从远程仓库获取信息并同步至本地仓库

拉取(pull)：从远程仓库获取信息并同步至本地仓库，并且自动执行合并（merge）操作，即 pull=fetch+merge

推送(push)：将本地仓库同步至远程仓库，一般推送（push）前先拉取（pull）一次，确保一致

分支(branch)：创建/修改/删除分枝

标签(tag):给项目增添标签

工作流(Git Flow):团队工作时，每个人创建属于自己的分枝（branch），确定无误后提交到master分枝

终端(terminal):可以输入git命令行