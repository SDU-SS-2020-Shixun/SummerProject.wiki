## git快速clone教程

因为great wall的存在，我们在使用git clone时的速度会大打折扣，XK/s的事情经常发生，简直让人崩溃。下面介绍一个工作流程，来优化你的下载速度。

## 前期准备

* 你需要一个[码云](https://gitee.com/)账号
* github账号
* 安装git

## 第一步在码云上导入git仓库

点击「新建仓库」, 然后拉到最下方，点击「导入已有仓库」

![9](./images/9.png)

将你想要clone的git仓库的URL粘贴进去

![9](./images/10.png)

使用码云提供的URL进行clone

> git clone https://gitee.com/ArkhamWJZ/SummerProject.git

![9](./images/11.png)

对比一下速度，至少快了十几倍！用户体验瞬间提升

![9](./images/12.png)

## 小贴士

当然此时你clone下来的本地仓库的origin源在码云上，如果需要修改到GitHub应该怎么办？相信下面几条指令可以帮到你🧐

>  git remote remove origin   # 删除原来的git源
>
> git remote add origin 新的源地址 # 添加GitHub上你的目标仓库的URL