# 同步上游更新

项目开发均在 dev 分支上进行，原 master 分支定期与 TA 的[上游仓库](https://github.com/ZhangJiaQiao/2020-DBMS-project)进行同步，并合并更改至 dev 分支中。

同步上游的方法如下：

1. 在本地仓库添加 TA 上游仓库的远端（只需要操作一次就可以，如果没有重新 clone 的话之后就不需要再执行这一步）
```bash
# 这里这个 ta 是 remote 的名字，可以随便指定
git remote add ta https://github.com/ZhangJiaQiao/2020-DBMS-project
```
2. 拉取 TA 仓库的 master 分支并合并到我们的 master 分支：
```bash
git pull ta master
```
3. 将合并后的 master 分支推送到远端仓库：
```bash
git push origin master
```
4. 根据情况将 master 分支的更改合并到 dev 分支。可以使用 GitHub 的 Pull Requests 来实现。