# 贡献指南

[English](CONTRIBUTING.md) | 中文

这份文档故意写得短。

## 动手写代码之前

- **Bug 或功能请求** —— 用模板开一个 issue。
- **安全问题** —— 绝不要开公开 issue，见 [SECURITY.md](SECURITY.md)。
- **一次大改动** —— 先开 issue，把形状对齐了再花一个周末。

## 你的贡献按什么许可

你的贡献按你所贡献仓库的许可接受。提交 PR 即表示你同意按该条款授权这份贡献，
这就是该许可自身的入库条款（适用时即 Apache-2.0 §5）。**我们不要求签 CLA。**

## 签署

每个 commit 必须带 Developer Certificate of Origin 签署：

```sh
git commit -s
```

它会用你配置的 `user.name` / `user.email` 追加一行 `Signed-off-by: Your Name <you@example.com>`，
表示这份改动是你写的、或你有权提交 —— 见 <https://developercertificate.org>。忘了的话，
最后一个 commit 用 `git commit --amend -s` 补，一条分支用 `git rebase --signoff HEAD~n` 批量补。

## Pull request

- 一个 PR 只做一件事，让 diff 能读下去。
- 说清改了什么、为什么；关联它关掉的 issue。
- 仓库有测试就补或改测试，并说明你跑了什么。
- 不要带上凭据、令牌、个人信息或内网主机名。
- 跟着现有风格写，不要在同一个 PR 里顺手重排无关代码。
- 用户可见的改动，在同一个 PR 里把文档一起更新。

## 评审

我们按时间允许尽量看。一个 PR 安静下来不等于被拒 —— 催一下。

## 商标与名称

代码许可不授予名称与标识的使用权。给 fork 或产品起名之前，先看 [TRADEMARK.md](TRADEMARK.md)。
