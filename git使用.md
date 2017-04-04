我自己要用的先保存下

我第一次创建git库（以及使用）
```
git config --global user.name "u11"
git config --global user.email "13484603432@163.com"
git init
git add .
git commit -m "first commit"
git remote add origin git@github.com:u11/jvim.git
git push -u origin master
```
以后每次提交
```
git add .
git commit -m "需要提交的信息"
git push -u origin master
```