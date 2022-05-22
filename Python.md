# 使用pipreqs收集项目依赖

- 说明  
使用 pipreqs 可以自动检索到当前项目下的所有组件及其版本，并生成 requirements.txt 文件，极大方便了项目迁移和部署的包管理。

- 安装  
`pip install pipreqs`  

- 运行  
`pipreqs /home/project/location --encoding=utf-8`  
一般不加 --encoding=utf8 会出现编码问题
