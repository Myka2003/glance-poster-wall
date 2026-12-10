# glance-poster-wall

Glance 海报墙组件（Letterboxd 式封面网格）—— 影视 / 音乐 / 游戏 / 读书**同一套模板复制多份**，
只改 `medium`、`title` 与看板链接，模板与 CSS 零改动。

不绑定业务域：任何「有封面 + 中英名 + 年份 + 创作者 + 平台 + 评分 + 短评」的条目
（喂帧列 `t/o/y/cr/pf/s/cm/u/cov`）都能套这一套渲染成多列海报墙。
与 `glance-rating-card` 是同一契约的两种版式：条目卡（纵向列表）↔ 海报墙（网格）。

## 来源与协议

- 版式源自 Lifelog 文娱页四卡的已上线版本（2026-12-10 由条目列表改海报墙模板后）。
- 遵循 `lifelog-db-schema` 的 `docs/2026-12-09-glance-ui-design-standard.md`：
  字号只用 `size-h*`、颜色只用语义变量、标题 `h6`（墙面密度档）/ 短评 `h6`。
- 许可证：MIT。

## 文件

| 文件 | 说明 |
|---|---|
| `poster-wall.yml` | 已上线版完整示例（影视墙，Grafana 数据源） |
| `poster-wall-template.txt` | 参数化模板片段（`TITLE / DASH_URL / MEDIUM / STATS / RECENT / UNIT` 占位） |
| `poster-wall.css` | `.lifelog-poster-*` 样式（并入 `theme.custom-css-file`） |
| `sql/example-wall.sql` | 中性列序示例（业务查询放数据仓库） |

## 数据契约

```text
POST {Grafana}/api/ds/query
→ results.<STATS>.frames[0].data.values = [total[], avg[]]
→ results.<RECENT>.frames[0].data.values = [titles[], originals[], years[], creators[], platforms[], ratings[], comments[], urls[], covers[]]
  covers: 封面公开 URL（由你的查询提供，如 LEFT JOIN 派生视图）；无图为空串 → 模板走占位灰块
```

封面真源在数据底座 `core.asset`（Neon Object Storage `public_read` 桶），
本组件只读你查询提供的帧，不存图、不写任何东西。业务域查询请放各自数据仓库（如 Lifelog: `db/queries/rating-card-recent.sql`）。

## 快速接入

1. 复制 `poster-wall-template.txt`，把 `TITLE/DASH_URL/MEDIUM/STATS/RECENT/UNIT`
   换成你的值（`STATS/RECENT` 必须与 `refId` 和模板里的 `results.*` 路径一致）。
2. 需要 Bearer Token 时把 `Authorization` 头换成你的 `${YOUR_TOKEN}`。
3. 把 `poster-wall.css` 内容并入 Glance 的 `theme.custom-css-file`。
4. 粘进 `glance.yml` 的对应页面 `columns[].widgets`，或放进 `type: group` 的子 widget 做标签页。
5. 多卡同页时每卡 `refId` 必须唯一（本站用 `filmStats/musicStats/...` 前缀区分）。

## 设计原则（与 lifelog 四层结构对齐）

- **同一套模板复制多份**：四媒介只差 SQL 的 `medium` 过滤与标题，版式/CSS 零改动。
- **行高恒定**：评价行 `min-height` 占位，有无值都不塌陷；短评空时 `&nbsp;` 占位。
- **简洁优先**：格下只留一行（短评 + 星星），不渲染标题/原名/年份副行（对照 Letterboxd 墙面：海报下仅评分行）；需要标题时去条目卡（rating-card）。封面细白边 + 柔影按海报宽缩放（见 CSS 注释）。
- **星按分点亮**：5 颗固定，`ge` 逐颗判断（亮=`color-positive`，暗=`text-subdue`）；
  模板函数以 Glance `widget-custom-api.go` FuncMap 为准（无 `slice/le`）。
- **派生只读**：数值来自你查询提供的派生结果，组件本身不查原始层、不写东西。
- **客户端分页（上下页）**：服务端一次取满（部署 SQL `LIMIT 72`），模板发一方式 radio 页码（单组 `pw-*`，每卡 `pwId`/`pwName` 唯一），CSS 用 `:has()` + `nth-child` 按容器断点切片（桌面 24 条/页、手机 6 条/页）；上一页/下一页为相邻页 label，首页无上一页、末页无下一页。
- **尺寸三档**：`>1100px` 容器 8 列海报约 150px（圆角 5px）；`651~1100px` 约 118px（圆角 4px）；`≤650px` 2 列（圆角 5px）。字号全档 `h6`（头部 `h2`），圆角随海报宽缩放。
- **标准高度**：每页固定 3 行，墙体 `min-height` 按三行高兜底（桌面 calc / 手机 calc），末页不足不塌陷、切页不跳高。
