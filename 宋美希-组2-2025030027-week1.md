# Week1 实验报告
## 1. 实验任务
在Ubuntu系统搭建C++开发环境，编写Hello World程序，学习Git版本控制，将代码推送至GitHub远程仓库提交作业。
## 2. 实现过程
1. 打开Ubuntu终端，使用`git init`初始化本地仓库；
2. 使用VSCode编写hello.cpp源码；
3. `git add hello.cpp` 把文件加入暂存区；
4. 配置用户名邮箱，执行`git commit`提交本地版本；
5. `git branch -M main` 修改分支名为main；
6. `git remote add origin` 绑定GitHub远程仓库；
7. `git push -u origin main` 上传代码

![查看源代码](../imgs/img1.jpeg)
![编译运行Hello World](../imgs/img2.jpeg)
![git commit提交](../imgs/img3.jpeg)
![GitHub仓库页面](../imgs/img4.jpeg)

![alt text](<_cgi-bin_mmwebwx-bin_webwxgetmsgimg &MsgID=8889328752238556410&skey=@crypt_ec3c60a6_9b28045add83923b46207d92f0760181&mmweb_appid=wx_webfilehelper.jpeg>)

## 3. 遇到的问题与解决方法
1. 一开始输错命令：把`git remote add origin`写成`git remove add origin`，远程仓库绑定失败；纠正命令后成功绑定origin。
2. 第一次推送时直接使用GitHub登录密码，提示密码认证不支持；改用提前生成的Personal access token（PAT令牌）作为密码，推送成功。
## 4. 总结与心得
本次实验掌握Linux终端基础命令、C++编译运行流程，理解Git本地仓库和GitHub远程仓库的关系，学会使用PAT令牌完成远程代码推送。

仓库链接：https://github.com/songmeixi123/week1s
