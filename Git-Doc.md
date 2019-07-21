# 基础配置命令
git init 初始化本地仓库
git config -l 查看配置信息

# 添加SSH关联授权
ssh-keygen 生成公钥和私钥
tree ~/.ssh 查看公钥目录
cat ~/.ssh/id_rsa.pub 查看公钥并复制
然后在github上添加公钥

使用ssh的好处
免密码推送，git push 不需要密码验证
提高传输速度

# 文件操作
git add/git add . (添加所有文件到暂存区)
git status 
git commit -m ""
gi  commit -a -m ""跳过暂存提交
git commit --amend -m 与上次提交合并，类似于撤销上次提交
git commit -am xxxxx  添加和提交一次操作
git diff 查看暂存前后的修改 add前后
git diff --cached 查看提交前后的修改 commit前后
git rm 删除文件，使用这个命令删除后可以使用git reset head加上git checkout -- filename恢复删除
rm filename 删除文件，使用这个命令后可以使用git checkout -- filename恢复删除
git mv 重命名

# 日志操作
git log --pretty=oneline 查看提交历史 -p 显示版本内容 -2显示最近的两个版本
git log -n 显示n个提交记录
git log --graph 图示法显示提交
git log --author
git reset -- 文件名/git reset -- 取消所有添加到暂存区（取消add操作）

# 撤回操作
git checkout -- filename 撤销未提交到暂存区的修改
git reset head filename 撤销提交到暂存区，但是没有提交到工作区的修改
git reset --hard head^ 撤销提交到工作区的修改

# 当使用--hard 回撤之后，怎么找回之前的版本
git reflog找到对应的版本号
然后再使用git reset --hard 版本号再次回退即可找回

# 远程仓库操作
git remote -v查看远程仓库
git remote add alias url 添加远程分支
git remote rename old new 重命名远程分支
git remote show remote-name 查看指定远程仓库 推荐使用 git ls-remote remote_name
git remote remove remote-name 移除远程仓库
git fetch 仓库名称(默认origin)拉取远程仓库的信息
git rebase origin/master 拉取远程分支
git pull origin master 拉取远程仓库分支
git push 主机名 本地分支名：远程分支名   如果本地分支名为空表示删除远程分支名 git push 主机名:远程分支名
git push -u origin/dev 推送远程分支并建立与远程分支之间的联系
git push 主机名 --delete 远程分支名    这是删除远程分支的另一个方法
git branch -d 分支名 删除本地分支名
git branch -m 原分支名 新分支名 修改本地分支名称，若修改当前分支，原分支名可省略 git branch -m 新分支名

git merge --abort
git reset --hard 3b4d5876d176840fb00d120de024519bb329c6c5 撤回到指定版本，该版本之后的版本号将消失
git reset --hard head^
git merge branceh_name 合并当前分支和branche_name分支

git branch 查看分支
git branch -v 查看分支和各分支的最后一次提交
git branch --merged 查看合并到当前分支的分支
git branch --no-merged 查看未合并到当前分支的分支
git branch new_branch_name 创建分支
git checkout -b branch_name 创建分支并切换
git branch -d branch_name 删除分支
git branch -vv 查看分支对应的远程分支
git branch -u origin/分支名   切换跟踪的远程分支
git branch -avv （超级实用-推荐）
git branch -u origin/dev 本地分支跟踪远程分支

发生冲突的解决方式
1.手动编辑冲突文件后保存，再次提交，默认解决冲突
2.使用git mergetool 启动冲突合并工具

将远程分支checkout到本地
1.首先需要将远程分支信息拉下来 git fetch 仓库名
2.git checkout -b 分支名 仓库名/分支名


情景一
错误内容push到了远程
解决方案：git reset --soft HEAD^/HEAD~1 回退一个版本
		 git branch -avv 查看分支状态，发现本地分支落后远程分支一个版本
		 修改提交
		 git push -f 覆盖远程版本

情景二
查看本地仓库版本变化
解决方案
git reflog 查看本地提交记录
git reset --hard HEAD@{1}（版本号）切换本地仓库版本

情景三
主仓库和分支仓库之间的交互
分支仓库合并到主仓库：提交合并请求
分支仓库同步主仓库信息
git remote add up url
git fetch up
git rebase up/master

情景四
自动关闭Issue
git commit -m "xxxx fix #1"







git 标签的作用
标注版本号
git tag v1.0 -m "发布项目正式版本1.0" 本地创建标签
git tag  查看所有标签
git show 标签名 标签详情
git tag -d 标签名 删除标签
git push origin 标签名 推送标签到远程
git push origin --tags推送本地所有标签到远程
git push origin :refs/tags/[标签名] 删除远程标签









