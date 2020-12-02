安装脚手架：
* npm install -g create-react-app

命令行创建项目：
* cd filefolder
* create-react-app projectname
* cd project
* npm run start / npm start /yarn start

安装react devtools：
* npm install
* npm run build:extension:chrome
* Chrome扩展程序加载react-devtools\shells\chrome\build\unpacked

安装yarn:
* npm install -g yarn
* yarn -v

安装axios：
* project folder > yarn add axios

安装ant design：
* project folder > npm install antd --save / yarn add antd

安装redux：
* project folder > npm install --save redux / yarn add redux

安装redux devtools：
* 应用商店下载

安装redux-thunk：
* project folder > npm install redux-thunk / yarn add redux-thunk

安装redux-saga：
* project folder > npm install --save redux-saga / yarn add redux-saga

安装react redux：
* project folder > npm install --save react-redux / yarn add react-redux

安装react router：
* project folder > npm install --save react-router / yarn add react-router


搭建react环境的可以参考如下步骤安装：
* http://monkey.united-imaging.com/cheng.hu/DED/blob/master/docs/%E5%BC%80%E5%8F%91%E7%8E%AF%E5%A2%83.md


## react16常用生命周期：
* 挂载
1. constructor
2. getDerivedStateFromProps
3. render
4. componentDidMount
* 更新
1. getDerivedStateFromProps * 
2. shouldComponentUpdate
3. render *
4. getSnapshotBeforeUpdate
5. componentDidUpdate
* 卸载
1. componentWillUnmount


## 创建antd pro项目：
* yarn create umi my-antd-pro
* cd my-antd-pro
* yarn / npm install 安装依赖
* yarn start / npm start 


安装umi：
* $ yarn global add umi
* $ umi -v
* 2.0.0

安装dva：
* $ npm install dva-cli -g
* $ dva -v
* dva-cli version 0.9.1

dva = React-Router + Redux + Redux-saga


 * git pull              获取最新
*  git status            查看做了哪些修改 
*  git add .             将所有修改文件添加至暂存区
*  git commit -m "备注"  把暂存区的所有内容提交到当前分支
*  git push              将当前分支推到远程分支
*  git log               查看提交记录
*  
*  git branch  本地分支
*  git branch -a  所有分支
*  git remote -v 查看origin url，git地址
*  git branch -vv 
*  git push -u origin master  # 将本地主分支推到远程(如无远程主分支则创建，用于初始化远程仓库)
*  git push origin master  # 将本地主分支推到远程主分支
 

## git常用命令：
 
* $ git clone <git registry> # 拉取远程代码
* $ git checkout -b <branchName> # 创建并切换本地分支
* $ git push origin <branchName> #创建远程分支并将本地分支提交

* $ git add . #提交当前路径下所有的修改文件到暂存区
* $ git commit -m “bak branch” # 提交本地bak分支仓库
* $ git pull origin <branchName> #获取远程分支最新代码
* $ git merge bak # 把bak分支的更改和当前分支合并

* $ git branch -v #查看当前所有本地分支
* $ git branch -a #查看远程所有分支
* $ git status #查看仓库状态;
* $ git diff XX #查看XX文件修改了那些内容;
* $ git log #查看历史记录;

* $ git cherry-pick <git hashcode至少六位> #合并某个提交的版本
* $ git reflog #查看历史记录(含回退纪录)；
* $ git reset –hard HEAD^ #回退到上一个版本;
* $ git reset –hard HEAD~ #回退到上一个版本;
* $ git reset –hard HEAD~100 #回退到100个版本;
* $ git reset -hard <git hashcode至少六位> #回退到这个hash code的版本
* $ git reset HARD filename # 强制将某个提交文件移除暂存区
* $ git checkout – XX #把XX文件在工作区的修改全部撤销；
* $ git rm XX #删除XX文件跟踪；
* $ git checkout --track origin/<barnchName> #获取远程分支代码到本地并创建关联 使用git push \ git pull 直接操作远程分支。
* $ git push --set-upstream origin <barnchName> #提交本地到远程并创建关联

* git checkout <branchName>  #切换分支
* git push origin :bak  删除远程bak分支，危险命令
* git push --delete origin M2 删除远程分支

* $ git checkout master  #切换到master分支
* $ git branch -D bak # 用branch -D 删除目标分支
* $ git branch # #查看删除后的本地分支

* git reset HEAD^  #执行完commit后，撤销commit，撤销git add
* git checkout --track origin/dev 或 git checkout -b <branch> origin/<branch>  #创建本地branch分支并跟踪远程branch分支

### yarn config get registry
### yarn config set registry http://10.6.110.103:34873
### npm set registry http://10.6.110.103:34873

## 约定式提交规范：
* feat 表示新增了一个功能
* fix 表示修复了一个 bug
* docs 表示只修改了文档
* style 表示修改格式、书写错误、空格等不影响代码逻辑的操作
* refactor 表示修改的代码不是新增功能也不是修改 bug，比如代码重构
* perf 表示修改了提升性能的代码
* test 表示修改了测试代码
* build 表示修改了编译配置文件
* chore 构建过程或辅助工具的变动
* revert 回滚操作
* sync 同步分支时的PR


### sonarqube服务配置

sonar-scanner.bat -D"sonar.projectKey=solar-equipment-front" -D"sonar.sources=./src" -D"sonar.javascript.lcov.reportPaths=coverage/lcov.info" -D"sonar.host.url=http://10.6.110.99:9000" -D"sonar.login=c3995230114476b13c90043c4de041330b3eacea"

### 审核
- [ ]代码与PR描述一致
- [ ]符合代码规范
- [ ]编写UT代码
- [ ]添加必要注释


D:\nginx>nginx -s reload


