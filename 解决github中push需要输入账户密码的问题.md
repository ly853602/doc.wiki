# 方案一
`在你的用户目录下新建一个文本文件.git-credentials
Windows
：C:/Users/username
Mac OS X
： /Users/username
Linux
： /home/username
注意：鼠标右键新建文件重复命名
是成功不了的，需要借助Sublime
等IDE
工具来创建文件。
.git-credentials
在文件中输入以下内容：
https:{username}:{password}@github.com
{username}
和{password}
是你的github
的账号
和密码
修改git
配置执行命令：
git config --global credential.helper store
上述命令会在.gitconfig
文件(.gitconfig
与.git-credentials
在同目录下)末尾添加如下配置
`