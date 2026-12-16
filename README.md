# 《百日雨》从堤顶余量到县政全图

《百日雨》网页试玩的机制解说静态站：从堤顶余量、降雨洪峰、粮仓病坊、五方邻县、朝誉，到连锁表、剧情入账与差务价目。

- 线上阅读：<https://winter-secret.github.io/bairiyu-mechanics/>
- 史料志 · 证据链：<https://winter-secret.github.io/bairiyu-evidence/>
- 网页试玩：<https://winter-secret.github.io/bairiyu/>

页面特性：

- 单文件 `index.html`，无外部脚本依赖，内联样式与交互。
- 左侧固定目录 + 滚动高亮、顶部快速导航与全文搜索（⌘K）。
- 九张表格（连锁表可关键词筛选，共 50 条）、按原文 Mermaid 重绘的自包含 SVG 流程图（节点悬停/聚焦高亮、可放大）。
- 63 处依据链接直指 GitHub 源码（`game/src/*.rs` 带行号）；未上线的本地核对文档以虚线下划线标注。
- 桌面与手机自适应。

## 更新方式

`build.py` 与 `template.html` 位于本地 `outputs/百日雨_机制解说站/`。修改 `百日雨_从堤顶余量到县政全图.md` 后，在该目录运行：

```sh
python3 build.py
```

即可重新生成 `index.html`，再替换仓库中的同名文件。
