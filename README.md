# 每日绿色打卡

[![每日绿色打卡](https://github.com/MiuWaiban/AutoGreen/actions/workflows/ci.yml/badge.svg)](https://github.com/MiuWaiban/AutoGreen/actions)

这是 MiuWaiban 的每日绿色打卡仓库：用 GitHub Actions 定时提交，让贡献图每天都有一格绿色，不用手动点。

## 怎么跑的

定时任务每天固定跑 10 次，间隔约 2.4 小时，北京时间为 08:07、10:37、13:07、15:37、18:07、20:37、23:07、01:37、04:07、06:37。每次做一个空提交并推送，提交信息带当天日期，例如「每日一格 · 保持常绿 2026-12-16」。

每天次数固定，贡献图的颜色深浅最均匀；分钟特意错开整刻钟，避开 GitHub 定时高峰、减少漏跑。GitHub 定时偶尔仍会延迟或漏跑，另有每日兜底检查会把当天次数补齐到 10 次。

提交身份用账号的 noreply 邮箱，和账号绑定、计入贡献图，同时不暴露真实邮箱。

## 贡献图贪吃蛇

一条小蛇每天在贡献图上爬着吃格子，动画每天凌晨自动更新（深色/浅色主题各一份）：

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/snake-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/snake.svg">
  <img alt="贡献图贪吃蛇" src="assets/snake.svg">
</picture>

动画由开源 Action [Platane/snk](https://github.com/Platane/snk) 生成；贡献图刚起步时格子少，蛇吃得少，攒几个月就热闹了。

## 手动触发

在仓库的 Actions 页面选「每日绿色打卡」工作流，点 Run workflow 就能立刻打一次卡，不用等定时。

## 注意

- 仓库保持公开，提交才会直接显示在贡献图上。
- 定时任务只在默认分支 `main` 上运行。
- GitHub 对长期没动静的公开仓库会停用定时任务；这里每天都有提交，不会停。

## 许可

MIT License，见 [LICENSE](./LICENSE)。定时空提交保持贡献图常绿的思路在开源社区流传已久，本仓库的工作流与文案为自写。
