
第一步：建立git仓库
cd到本地项目根目录下，执行git命令
1、git init

第二步：将项目的所有文件添加到仓库
1、git add .  
（.可以换成特定的文件名）

第三步： 将add的文件commit到仓库
1、git commit -m "注释语句"

第四步：去github创建自己的Repository

第五步：将本地的仓库关联到GitHub
1、git remote add origin https://github.com/qiansediao/webProject/

第六步：上次github之前，要先pull一下
1、git pull origin master

第七步：上传代码到github远程仓库、
1、git push -u origin master

