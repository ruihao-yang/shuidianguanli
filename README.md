# shuidianguanli

团队协作仓库（公开仓库，任何人均可查看和克隆）。

- 仓库地址：https://github.com/ruihao-yang/shuidianguanli
- 默认分支：`master`

## 成员加入

由仓库所有者进入 GitHub 仓库 **Settings → Collaborators → Add people** 邀请成员账号，成员接受邀请后即可推送代码。

## 协作规范

1. `master` 为稳定分支，保持可运行。
2. 每位成员从最新 `master` 拉出自己的功能分支，例如：`feature/姓名-功能`。
3. 提交前检查变更内容，不要提交 `.idea/`、`target/`、日志、缓存或未公开的账号密码。
4. 完成后推送到自己的分支，并发起 Pull Request 合并到 `master`。
5. 禁止使用强推（`git push --force`），不要覆盖或删除他人文件。

## 首次拉取

```bash
git clone https://github.com/ruihao-yang/shuidianguanli.git
cd shuidianguanli
```

## 日常提交

```bash
git pull origin master
git add -A
git commit -m "说明本次修改"
git push origin master
```