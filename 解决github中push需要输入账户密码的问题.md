# 方案一
1. 在你的用户目录下新建一个文本文件.git-credentials
Windows
：C:/Users/username
Mac OS X
： /Users/username
Linux
： /home/username
注意：鼠标右键新建文件重复命名是成功不了的，需要借助Sublime等IDE工具来创建文件。
2. .git-credentials
在文件中输入以下内容：https:{username}:{password}@github.com
{username}和{password}是你的github的账号和密码修改git
3. 配置执行命令：
git config --global credential.helper store
上述命令会在.gitconfig文件(.gitconfig与.git-credentials在同目录下)末尾添加如下配置。
经过上述三步配置之后, 你push代码到github时, 便无需再输入用户名密码了

# 方案二
1. 在命令行输入命令:git config --global credential.helper store
这一步会在用户目录下的.gitconfig文件最后添加：[credential] helper = store
2. push 代码push你的代码 (git push), 这时会让你输入用户名和密码, 这一步输入的用户名密码会被记住, 下次再push代码时就不用输入用户名密码!这一步会在用户目录下生成文件.git-credential记录用户名密码的信息。

# 方案三
1. 原因是使用了https方式 push在termail里边 输入  Git remote -v 可以看到形如一下的返回结果
origin https://github.com/yuquan0821/demo.git (fetch)
origin https://github.com/yuquan0821/demo.git (push)
下面把它换成ssh方式的。

2. 执行如下命令
* git remote rm origin
* git remote add origin git@github.com:yuquan0821/demo.git
* git push origin


