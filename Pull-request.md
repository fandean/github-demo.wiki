Pull request 简称 pr

## PR示列一

见： [Test Pull request](https://github.com/fandean/github-demo/pull/1)

## PR示列二：对他人的项目发起PR
参考：[Git - 对项目做出贡献](https://git-scm.com/book/zh/v2/GitHub-%E5%AF%B9%E9%A1%B9%E7%9B%AE%E5%81%9A%E5%87%BA%E8%B4%A1%E7%8C%AE)

**workflow:**

- 派生（Fork）项目：
如果你想要参与某个项目，但是并没有推送权限，这时可以对这个项目进行“派生”。 派生的意思是指，GitHub 将在你的空间中创建一个完全属于你的项目副本，且你对其具有 **推送权限** 。

- 将派生出的副本克隆到本地: `git clone https://xxx`

- 从 master 分支中创建一个新分支(创建出名称有意义的分支)：`git checkout -b pr-patch-1`

- 提交一些修改来改进项目（如果源版本库有更新，则还需要）
  - 将源版本库添加为一个远端，并命名为“upstream”（上游）：`git remote add upstream https://xxx`
  - 从远端抓取最新的内容 ：`git fetch upstream`
  - 将主分支的内容合并到你的新分支中(当前位于新分支) ：`git merge upstream/master`
  - 修复产生的冲突，并提交: `git commit`
  - 再推送回同一个分支 ：`git push origin pr-patch-1`

- 检查改动并将改动提交到新分支中 : `git commit`

- 将这个新分支推送到 GitHub 上：`git push origin pr-patch-1`

- 创建一个合并请求

- 讨论，根据实际情况继续修改

- 项目的拥有者合并或关闭你的合并请求


