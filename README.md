# 2026 空天杯运动会网站第 5 版

第一场球类竞技于 11 月 14 日结束。第二场篮球赛与趣味运动会于 12 月 12 日（星期六）12:30–18:00 在西苑体育馆举行。

## 本地预览和发布

直接用浏览器打开本目录的 `index.html`。在 GitHub Pages 上使用时，将本目录内的文件和子目录直接放到现有发布源目录，保留相对路径及 `.nojekyll`。网站为静态页面，打开即可使用。

| 文件 | 用途 |
| --- | --- |
| `index.html` | 日程、第二场签到、规则入口、赛事公示、公告 |
| `rules-fun-sports.html` | 第二场分组、八项竞赛细则和战队积分，可在浏览器中打印 |
| `rules-badminton.html` / `rules-pingpong.html` | 第一场规则回顾，提供当时的 Word 原件 |
| `assets/images/第二场活动签到.png` | 第二场签到图片，供首页显示、放大和保存 |
| `js/config.js` | 公开赛事配置和公示项目筛选名称 |
| `data/publications.js` | 竞赛组审核后的对阵和比赛结果 |

如需更新赛期或签到图片，同步核对配置、首页日程、公告、签到弹窗和规则页面。

## 公示维护

在 `data/publications.js` 的 `window.KT_PUBLICATIONS` 填入经竞赛组审核的记录。数组为空时，分别显示「对阵待公布」和「比赛结果待公布」。

| 字段 | 填写内容 |
| --- | --- |
| `updatedAt` | 一次发布的更新时间文字 |
| `matches` | `project` 项目、`round` 轮次、`sideA` 与 `sideB` 对阵双方、`scheduledAt` 时间、`venue` 场地、`status` 状态、`scoreA` 与 `scoreB` 比分、`winner` 胜者 |
| `results` | `project` 项目、`rank` 名次、`name` 姓名或组合、`team` 所属队伍、`score` 成绩、`points` 积分、`note` 备注 |

项目名称可参考 `js/config.js`，例如「半场篮球对抗赛」。还未产生的比分可留空，实际为 0 的比分填写 0。页面按录入顺序展示正式结果，战队排名和积分由竞赛组复核后录入。
