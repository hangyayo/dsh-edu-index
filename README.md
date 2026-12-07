# 教学科研精选索引（DSH 插件市场）

一个面向高校教学与科研的 **DSH 插件索引**（市场 format 1）。它不自己发明插件，而是从三个社区索引里挑出对口的条目并重新发布，安装来源沿用源索引声明的 npm 版本或固定 commit。

当前收录 **30 个**：

| 分类 | 数量 | 代表插件 |
|---|---|---|
| 文献检索与管理 | 17 | 三木文献检索、Mimir、ai4scholar、Zotero 系列、论文伴读 |
| 论文写作与审阅 | 2 | Researchzy 论文写作、论文流水线 |
| 教学与备课 | 6 | 课件放映厅、StudyHub、课程工坊、教育工具包 |
| 学习与复习 | 5 | StudyMate、BloomTutor、刷题场、LookAtStudy |

## 怎么用

1. 把本目录发布到 GitHub Pages（`index.json` 放仓库根目录即可）。
2. 在 DSH 里：**插件 → 发现 → 添加索引源**，填：

   ```
   https://hangyayo.github.io/dsh-edu-index/index.json
   ```

3. 之后「发现」页的索引下拉菜单里选这个源，就能按四类浏览、搜索、安装。

> 注意：不要用 `raw.githubusercontent.com` 或 `cdn.jsdelivr.net` 的地址，本机连不上这两个域名；Pages 域名可用。

## 数据从哪来

`build.mjs` 读取 [sources.json](sources.json) 里的三个社区索引：

- `https://dsh-market-pro.com/index.json`（2831 条）
- `https://dshmarket.com/index.json`（7739 条）
- `https://polang233.github.io/dsh-plugin-index/index.json`（1615 条）

按 [selections.json](selections.json) 里人工维护的名单取条目，同名的取第一个出现的来源。所以**收录什么由你决定，不随社区索引变化自动扩张**。

## 手动更新

```bash
npm install                 # 首次：安装官方校验器
npm run build               # 按 selections.json 重新生成 index.json
npm run validate            # 用官方 parseMarketIndex 校验格式
```

增删条目：直接编辑 `selections.json` 里的名字（名字必须与某个源索引里的 `name` 完全一致）。构建报告在 `build-report.json` 里，会列出没找到的名字。

## 每周自动搜罗

本机有一个定时任务：每周一 09:00 检查三个源里新出现的教学/科研插件，给出建议、更新 `selections.json` 并重新生成、校验，然后把简报发到会话里。

**注意**：任务只能更新本地文件；要让 DSH 里看到新版本，需要你把更新后的 `index.json` 重新上传到 GitHub（网页上传即可）。如果以后配置了自动发布（例如提供 GitHub token），可以让任务直接推送。

## 已知限制

- **第三方内容**：标题、描述、版本都来自源索引与仓库本身，本索引不做功能背书。
- 条目只验证了格式与安装 spec，**没有做安装回归测试**。
- 部分插件需要额外依赖：SerpAPI key（Google Scholar 类）、Python（部分学术技能包）、本机 Edge/浏览器（知网、学习通类）。
- 未收录「一键完成作业/自动刷课」类插件，这类有学术诚信与账号风险。
- 条目不带图标，市场显示默认图案。
