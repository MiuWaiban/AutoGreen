# AutoGreen

[![ci](https://github.com/MiuWaiban/AutoGreen/actions/workflows/ci/badge.svg)](https://github.com/MiuWaiban/AutoGreen/actions)

自动保持 GitHub 提交记录常绿。

> a commit a day keeps your girlfriend away.

## 原理

使用 GitHub Actions 的定时任务，每天自动执行一次空提交（`git commit --allow-empty`），提交计入账号的贡献图，让格子保持绿色。

提交身份用账号的 noreply 邮箱 `369695185+MiuWaiban@users.noreply.github.com`，与账号绑定、计入贡献，且不暴露真实邮箱。

## 定时

GitHub cron 按 UTC 计算，本仓库每天跑 4 次，换算北京时间：

| UTC | 北京时间 |
| --- | --- |
| 02:17 | 10:17 |
| 06:43 | 14:43 |
| 10:29 | 18:29 |
| 13:53 | 21:53 |

一天多次是为了冗余：GitHub 定时任务偶尔会延迟或丢弃某一次，多跑几次保证当天至少有一次提交落地。也可以在 Actions 页面手动触发（workflow_dispatch）。

## 说明

- 仓库保持公开，提交才会默认显示在贡献图上。
- 定时任务只在默认分支 `main` 上运行。
- GitHub 对长期无活动的公开仓库会停用定时任务；本仓库每天都有提交，不会触发停用。

## License

基于 [justjavac/auto-green](https://github.com/justjavac/auto-green)（MIT License），见 [LICENSE](./LICENSE)。
