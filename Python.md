# 使用pipreqs收集项目依赖

- 说明  
使用 pipreqs 可以自动检索到当前项目下的所有组件及其版本，并生成 requirements.txt 文件，极大方便了项目迁移和部署的包管理。

- 安装  
`pip install pipreqs`  

- 运行  
`pipreqs /home/project/location --encoding=utf-8`  
一般不加 --encoding=utf8 会出现编码问题

# 使用pipenv管理虚拟环境
引用'https://zhuanlan.zhihu.com/p/349919589'

- 说明
可以利用pipenv来实现同时管理项目中的python虚拟环境和相关包依赖。

- 安装
`pip install pipenv`

- 使用方法
切换路径到需要建立虚拟环境的项目目录下，输入命令`pipenv install`开始安装虚拟环境，然后输入命令`pipenv shell`则可进入虚拟环境
