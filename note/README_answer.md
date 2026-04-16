## 1.
1.先创建一个文件目录（自己创建，或者用mkdir ***(make directory)） -->  cd 该目录
2.再get init初始化为一个Git仓库
![操作显示](imgs2/q1.png)

## 2.
1.添加README.md的时候可以自己创建，也可以echo > README.md (甚至可以写入内容，一步到位：echo "巴拉巴拉" > README.md)
![操作显示](imgs2/q2.png)
![操作显示](<imgs2/q2 (2).png>)

2.git add到暂存区：
![操作显示](<imgs2/q2 (3).png>)

3.git commit提交（第一次）：
(我忘记截屏了)
法一： git commit -->  写提交message（按i:插入（insert）--> 写message --> 按ESC --> 输入:wq(write)(quit)就退出了）
法二： (直接commit和message一步到位)：__git commit -m "initial commit: add README.md to Git repository"__

4.我又改了点东西二次提交了，用git log 查看提交信息：
![操作显示](<imgs2/q2 (4).png>)

## 3.
1.git status查看状态：
![alt text](imgs2/q3.png)
__说明没有未被跟踪或者被修改的文件__

2.修改README信息和新增一个HelloWorld.java文件，并再次用git status查看状态：
![alt text](<imgs2/q3 (2).png>)
#
    说明： 1.已跟踪的文件被修改后还没有进入暂存区
          2.新加的文件（HelloWorld.java）没有被跟踪
        ==> 都需要被 git add 进暂存区(即标记为下次要commit的内容)

## 4.
1.再次用 git add 把修改的和未被跟踪的两个文件加入暂存区：
法一： 分别用 git add README.md 和 git add HelloWorld.java
法二： 直接用 __git add .__ 将该目录下所有的更改（包括修改和新增）加入暂存区（ .表示当前目录）
![alt text](imgs2/q4.png)

2.提交 git commit -m "Third commit: add new file(HelloWorld.java) and modified(修改的)(README.md)"
![alt text](<imgs2/q4 (2).png>)

3.查看历史提交：
![alt text](<imgs2/q4 (3).png>)

### 4+.
这里说一下撤销提交的几种程度：（移动指针HEAD）
（因为我老是忘记截屏）
#   
    --soft: 只是没有提交记录了（但add进暂存区的还在）
    --mixed(默认)：这次add的也没有了（即需要重新把更改的东西add进暂存区）
    --hard: 上次的更改也没有了（完全回到上一次提交的状态）
    ==> 我这里是没截图终端的指令，需要重新完成 git add (HelloWorld.java和README)的工作
    ==> 所以我选择用  git reset --mixed HEAD~1 （reset表示重置）(HEAD~1表示回到父提交)
![git reset的几种程度](<imgs2/git reset.png>)

## 5.
1.(1)在README.md中添加对HelloWorld.java文件的简单说明：
    ![alt text](imgs2/q5.png)
  (2)add并commit：
    ![alt text](<imgs2/q5 (2).png>)

2.(1)在HelloWorld.java文件中修改代码，使其打印两次：
    __sed是能在Git Bush里面用__
    (这里sed是Stream Editor的意思，用于编辑（找、删、替换文本）（这里是替换，操作符号为 s/（原文本）/（替换文本））
        s 是substitute(替换)的意思;
        -i 是 in-place的意思，就是直接修改文本)
    ![alt text](<imgs2/q5 (3).png>)
  (2)add并commit：
  ![alt text](<imgs2/q5 (4).png>)

3.git log 看一下历史提交：
![alt text](<imgs2/q5 (5).png>)

## 6.
1.git branch查看当前分支名字（当前在哪个分支上）：
![alt text](imgs2/q6.png)

2.git branch newbranch 新建一个分支，并再次查看（当前HEAD还是在master）：
![alt text](<imgs2/q6 (2).png>)

3.git checkout newbranch 切换到新分支， 并再次查看（当前HEAD挪到newbranch上了）：
![alt text](<imgs2/q6 (3).png>)

4.在新分支上修改HelloWorld.java文件使其打印三次然后提交:
![alt text](<imgs2/q6 (4).png>)
查看状态：


5.（1） git checkout master切换回原来的分支：
    ![alt text](<imgs2/q6 (5).png>)

  （2）在README.md添加几行修改并提交：
    ![alt text](<imgs2/q6 (6).png>)
  查看状态：
    ![alt text](<imgs2/q6 (7).png>)
  再看一下分支状态：
  （现在应该是在最后一个master上，而前一个节点有newbranch）
![alt text](<imgs2/q6 (8).png>)

6.使用git merge newbranch命令合并newbranch分支到当前分支：
（注*）：合并分支也会产生一次新的提交（合并提交：如图：）（如果不是快进合并的话）
![alt text](<imgs2/q6 (10).png>)
![alt text](<imgs2/q6 (9).png>)

查看状态：
![alt text](<imgs2/q6 (11).png>)


## 7.
1.新建一个分支（git branch conflict_branch），修改README.md文件中的某一行提交
(分支的名字可以随便起，但不能重)
修改 README.md ：![alt text](<imgs2/q7 (5).png>)
![alt text](imgs2/q7.png)
![alt text](<imgs2/q7 (2).png>)

2.切换回原来的分支，修改README.md文件中的同一行(不一样的内容)提交
(切回master后是没有没有conflict_branch的修改的，这里还是上一次提交（即该master节点）的样子)
修改 README.md ：![alt text](<imgs2/q7 (6).png>)
![alt text](<imgs2/q7 (3).png>)
![alt text](<imgs2/q7 (4).png>)

3.这时将新分支合并到当前分支，发生了什么？
（会发生冲突 Automatic merge failed）：
![alt text](<imgs2/q7 (7).png>)

查看冲突文件（cat README.md）:
终端： ![alt text](<imgs2/q7 (8).png>)
README.md文件： ![alt text](<imgs2/q7 (9).png>)

4.<<<<<<<, =======, 和>>>>>>>符号都代表什么？
（1）
<<<<<<< HEAD 到 ======= 之间是当前分支（master）的修改。
（2）
======= 到 >>>>>>> conflict-branch 之间是要合并的分支（conflict-branch）的修改。
（3）
需要 __手动__ 编辑文件，决定保留哪一部分; (__直接在当前工作目录中改README.md（因为Git将冲突标记写在这里）__)
    或组合两者，然后删除冲突标记。

（我选择把冲突标记删了之后，重新编辑 README.md 为想要的内容）
![alt text](<imgs2/q7 (10).png>)

5.
（1）重新git add README.md （告诉Git我已解决冲突）（标记冲突已解决）：
（2）再git merge --continue : （或者git commit -m "Merge branch 'conflict_branch and resolve conflict'"）
![alt text](<imgs2/q7 (11).png>)
![alt text](<imgs2/q7 (12).png>)

## 8.
可视化(graph)合并历史:
(1)git log --graph:
![alt text](imgs2/q8.png)

(2)其实 git log --graph --oneline 更好：
![alt text](<imgs2/q8 (2).png>)


## 9.
连接远程Github仓库并推送：
1.在本地连接远程Github仓库：
用 __git remote add origin https://github.com/SusanSong8848/my-git-project.git__ :
(1) (https://github.com/SusanSong8848/my-git-project.git 是我的远程仓库在Github上的"地址"（URL）)(uniform resource location);
(2) __git remote add__ 的意思就是将本地仓库与远程仓库相连;
(3) __origin__ 是远程仓库的常用别名（也可以自己改成其他别名）;
(4) 这里 __origin <URL（地址）>__ 的意思就是给<URL。>取了一个别名叫 origin，方便后面直接用origin代替一大串地址；

2.推送：
用 __git push -u origin master__ : 将本地的master分支到远程的master分支;
(1) __git push__ : 将本地提交上传到远程;
(2) __origin master__ : 上游（远程）的分支;
(3) __-u__ : 设置追踪：在这里即为将本地master和上游远程master建立追踪关系（后面只用写成 __git push/pull__ 就行了）;
![alt text](imgs2/q9.png)
![alt text](<imgs2/q9 (2).png>)
![alt text](<imgs2/q9 (3).png>)
![alt text](<imgs2/q9 (4).png>)
![alt text](<imgs2/q9 (5).png>)
(这里的 __origin/master__ 是远程跟踪分支，
__e2eeda0 (HEAD -> master, origin/master) Eleventh commit : Merge...__ 这句话提醒我当前本地分支（HEAD -> master）和远程分支（origin/master）指向的是同一个提交（__即显示本地和远程的状态，有没有同步/更新：超前（有需要push的），落后（有需要pull的）...），__)

## 10. 
1.在另一个目录运行git clone命令从远程下载刚刚推送的仓库(模拟另一名用户)，进行一些修改并提交，最后推送到远程仓库:
(1)clone并更改：
![alt text](imgs2/q10.png)
![alt text](<imgs2/q10 (2).png>)

![alt text](<imgs2/q10 (3).png>)
![alt text](<imgs2/q10 (4).png>)
(这里新克隆文件有Git的所以历史提交记录是正常的（clone默认复制所有提交）)
__(origin/master 是本地仓库的远程跟踪分支__（本地与远程上一次通信时远程master指向的提交）（保存在本地仓库）);
__(origin/HEAD 是远程仓库的当前指针)__;（如果别人往里面push/pull东西了会移动？）

(2)推送到远程仓库：
(不再需要git remote add <文件名><URL名> 和 git push -u origin master 了)
（直接 __git push__）
![alt text](<imgs2/q10 (5).png>)
![alt text](<imgs2/q10 (6).png>) __远程跟踪分支指针master 和 远程仓库的HEAD指针都发生位置变化__


2.这时切换回原来的目录，运行git fetch和git merge（或直接运行git pull）获取远程仓库的最新更改并合并到本地仓库分支中
#
    git fetch origin      # 获取远程更新但不合并
    git merge origin/master  # 合并远程分支到本地
    或直接 git pull（相当于 fetch + merge）
![alt text](<imgs2/q10 (7).png>)


## 11.
1. Fork别人的仓库（将别人的仓库复制到自己的账户底下）：
   __这样就不会修改后远程push到自己的forked-repo.git，就不会影响到别人的仓库了__
![alt text](imgs2/q11.png)
2. clone自己的fork仓库，并进行修改和提交， 最后push到远程仓库（我的fork仓库forked-repo.git？） ：
(1) clone自己的fork仓库，并进行修改和提交 :
![alt text](<imgs2/q11 (2).png>)

(2)push到远程仓库：
![alt text](<imgs2/q11 (3).png>)

3. 在 GitHub 上，进入自己 fork 的仓库，点击 "Compare & pull request"（或 "New pull request"），填写说明并创建 Pull Request
(1) 我去崔楠那里申请（pull request）：
![alt text](<imgs2/q11 (4).png>)
![alt text](<imgs2/q11 (5).png>)

(2) 崔楠向我申请，我同意她的pull request：
![alt text](<imgs2/q11 (6).png>)
![alt text](<imgs2/q11 (7).png>)
![alt text](<imgs2/q11 (8).png>)

4.最后回到我本地的hw1，去把远端的更新pull过来：
![alt text](<imgs2/q11 (9).png>)
