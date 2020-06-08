### 如果你是第一次

1. 你需要准备以下工具

   * 注册 GitHub 账号

   * Git   [百度网盘链接](https://pan.baidu.com/s/1syhWtmTL-vBz4NeMMWuPsw)  密码:pm3p

     - 安装完毕 Git 后，在终端使用以下两条命令进行全局配置：

     - ```bash
       git config --global user.name "你的用户名"
       git config --global user.email "你的邮箱"
       
       # 此用户名和邮箱是 git 提交代码时用来显示你身份和联系方式
       # 并不一定要求是注册 github 的用户名和邮箱
       ```

2. Fork本仓库（点击右上角的 fork 按钮，~~顺便也可以按下Star~~）

   > 这会在你的 GitHub 仓库下创建一个一摸一样的远程仓库（与源仓库独立）
   >
   > 建立概念：源仓库 ～ 远程仓库 ～  本地仓库

3. 在控制台执行下列命令：

   ```bash
   # 将你的远程仓库克隆到本地
   git clone https://github.com/你的用户名/WJZgit.git --depth=1 
   cd WJZgit
   # 添加源仓库为上游
   git remote add upstream https://github.com/ArkhamWJZ/WJZgit.git 
   ```



### 开发前准备

**在每次准备开发之前** ==请务必不要忘记更新本地仓库==：

```bash
# 从上游仓库取回更新，并存储在一个本地分支 upstream/master 
git fetch upstream
# 合并更新
git merge upstream/master
```

这样就完成了本地仓库与源仓库的同步，并且不会丢掉本地修改的内容。



### 提交合并请求

如果本次的开发任务暂时完毕，请及时将你完成的工作 push 到你的 fork 的仓库：

```bash
# 添加当前文件夹里的全部文件到提交暂存区中
git add .
# 确认一下你添加到暂存区的本次修改都有哪些
git status   
# 为保持提交的线形历史记录，请务必务必认真添加commit的描述
git commit -m "请认真在此填写，详细描述你本轮的工作"
# push到你的远程仓库，随后可以发起一个PR将更新合并(Merge)到源仓库
git push origin HEAD
```

本次项目默认使用 master 分支合并，所以你可能暂时用不到 ``git checkout`` ,``git branch`` 等命令，也不需要了解分支的概念。

接着，前往 Github 上你的远程仓库。你应该会看到一个黄色的框框，点击其中的 Compare & pull request 按钮。填写说明，点击 Create pull request 按钮，这样就发起合并请求了，（或者通过 New pull request 按钮，由你的远程仓库 Master 分支向源仓库 Master 分支发起一次PR）。稍后管理员会进行审核，如果没问题，就会合并进源仓库。