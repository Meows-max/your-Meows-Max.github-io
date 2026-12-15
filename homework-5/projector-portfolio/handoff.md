# 交接说明（Handoff）

## 一、项目现状

网站主体已完成，可在本地直接运行；项目文档已补齐（本批 7 份）。视频已压缩至 23 MiB 以符合平台限制。尚缺部署上线与若干可选补充项。

已交付文件：

```
projector-portfolio/
├─ index.html          网站本体
├─ viewer.html         网页作品包装页
├─ works\              三个网页作品本地快照
├─ media\              mp4 与两张截图
├─ three.module.min.js 备用依赖（未引用）
├─ three.core.min.js   备用依赖（未引用）
├─ readme.md
├─ Brief.md
├─ plan.md
├─ design.md
├─ Skills.md
├─ agent.md
└─ handoff.md
```

## 二、如何接手

1. 用本机 Chrome / Edge 双击 `index.html` 打开。不要单独移动该文件，需与 `viewer.html`、`works\`、`media\` 保持同级。
2. 详细操作见 `readme.md`；技术结构见 `plan.md`；视觉规范见 `design.md`。
3. 添加或修改作品：右上角「放置新胶卷」面板，支持新增、编辑、删除、恢复默认。

## 三、待完成事项

按优先级排列：

| 优先级 | 事项 | 说明 |
| --- | --- | --- |
| 高 | 部署上线 | 将整个 `projector-portfolio` 目录部署到自己的 GitHub / Cloudflare 账号，确认链接可访问。步骤见下节 |
| ✅ 已完成 | 视频大小 | 原 109.7 MB 已压到 23.04 MiB（H.264/AAC，1080p，64 秒不变），符合 Cloudflare 25 MiB 与 GitHub 100 MB 限制；原高清版留底于临时目录 |
| ✅ 已确认 | 个人信息 | 用户确认手机号与邮箱全部保留公开 |
| 中 | 独立 `info.md` 与照片 | 作业数据清单要求；简历内容已在网站中，如需独立文件需另补 |
| 中 | 第四个外部作品链接 | 现有 3 个网页链接 + 2 个本地素材；若按「4 个链接」口径核查需再补 1 条 |
| 低 | PRD 单独成文 | 当前产品需求并入 `Brief.md`，如课程要求独立文件可拆分 |
| 低 | model 工具项 | deepseek v4.1 flash 未在本次开发中使用，如需体现需补充说明或实际调用 |

## 四、部署步骤（自建 GitHub / Cloudflare 账号）

静态站点，无后端、无构建步骤。

### 方案 A：GitHub Pages

1. 在 GitHub 新建一个仓库，例如 `portfolio`，设为 Public。
2. 把 `projector-portfolio` 文件夹里的**全部内容**上传到仓库根目录（拖拽上传即可，注意是文件夹里面的内容，不是文件夹本身）。
3. 仓库 Settings → Pages → Source 选 `main` / `root`，保存。
4. 等待一分钟后访问 `https://你的用户名.github.io/portfolio/`。

### 方案 B：Cloudflare Pages（推荐，对应课程域名）

1. 把上面的文件夹内容推送到一个 GitHub 仓库。
2. 登录 Cloudflare → Workers & Pages → Create → Pages → Connect to Git，选中该仓库。
3. 构建设置全部留空（纯静态 HTML，无需构建命令），部署。
4. 得到 `项目名.pages.dev` 链接；若要绑定到课程地址 `nwu-newmedia-2026.pages.dev`，需该域名所在 Cloudflare 账号的权限，在项目的 Custom domains 里添加。

### 上传前必查

- 相对路径（`works/`、`media/`）必须整体上传，不能只传 `index.html`；Linux 服务器大小写敏感，文件名保持全小写。
- 当前目录 30.51 MiB，最大单文件为视频 23.04 MiB，两个平台均在上限内。
- 本地 localStorage 中的修改不会带过去；上线前确认 `index.html` 的 `DEFAULT_WORKS` 数组为最终版本（五卷路径已填好）。
- 上线后用浏览器实测五个作品的放映与公告板三张便签，确认 iframe 与素材路径在 https 环境下正常。

## 五、关键实现备忘

- 作品数据在 `index.html` 的 `DEFAULT_WORKS` 与 `STORE_KEY`（`projector-portfolio-works-v2`）。
- 机位定义在 `STATIONS`，播放层贴合银幕的逻辑在 `syncStageRect()`。
- 转场优化采用延迟挂载：镜头推进时只显示占位，机位停稳后再创建媒体元素，token 机制防止中途退出残留。
- 三个网页作品的本地快照注入了强制显现修复脚本，用于绕开 iframe 内 IntersectionObserver 不触发的问题。
