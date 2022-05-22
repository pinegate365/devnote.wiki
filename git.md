# 解决git中文乱码问题

进入家目录，修改.gitconfig文件  
> [gui]  
> encoding = utf-8  
> [i18n]  
> commitencoding = utf-8  
> [svn]  
> pathnameencoding = utf-8  

# git子模块submodule的使用

- clone 一个带submodule的项目  
`git clone <project> --recurse-submodules`  
or in two steps:  
`git clone <project>`  
`cd <project dir> && git submodule update --init --recursive`

- 添加已有仓库成为submodule  
`git submodule add https://github.com/foo/foo.git`

# git diff只显示被修改的文件(不包含删除或增加)
`git diff --diff-filter=M`
