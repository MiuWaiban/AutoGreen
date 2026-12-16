# 每日绿色打卡

[![每日绿色打卡](https://github.com/MiuWaiban/AutoGreen/actions/workflows/ci.yml/badge.svg)](https://github.com/MiuWaiban/AutoGreen/actions)

这是 MiuWaiban 的每日绿色打卡仓库：用 GitHub Actions 定时提交，让贡献图每天都有一格绿色，不用手动点。

## 怎么跑的

定时任务每 15 分钟跑一次（分钟错开整刻钟，落在 07、22、37、52 分，避开 GitHub 定时高峰），每次做一个空提交并推送，提交信息带当天日期，例如「每日一格 · 保持常绿 2026-12-16」。

GitHub 的定时任务在高峰期仍可能延迟或漏跑，实际提交次数会比 15 分钟一次少一些，但足够保证每天都有提交落地、格子不断。

提交身份用账号的 noreply 邮箱，和账号绑定、计入贡献图，同时不暴露真实邮箱。

## 手动触发

在仓库的 Actions 页面选「每日绿色打卡」工作流，点 Run workflow 就能立刻打一次卡，不用等定时。

## 注意

- 仓库保持公开，提交才会直接显示在贡献图上。
- 定时任务只在默认分支 `main` 上运行。
- GitHub 对长期没动静的公开仓库会停用定时任务；这里每天都有提交，不会停。

## 许可

MIT License，见 [LICENSE](./LICENSE)。定时空提交保持贡献图常绿的思路在开源社区流传已久，本仓库的工作流与文案为自写。
