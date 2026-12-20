# 工业设计动态作品集 Skill

> **EN** — An agent skill (for Codex / Claude Code / WorkBuddy) that turns a GLB model + HDR environment + design notes + renders into an interactive 3D portfolio web page, powered by a runnable Three.js template. Drag to rotate, long-press to explode, click parts for close-ups; five editorial styles, content-fidelity discipline, screenshot-based acceptance.

## 五种风格 / Five styles

| 风格 | 气质 | 适合 |
|---|---|---|
| 产品叙事 Product Story | 像产品发布页，故事线完整 | 毕业设计、产品提案 |
| 瑞士档案 Precision Index | 网格、编号、理性档案感 | 工程/结构类项目 |
| 编辑画册 Care Journal | 杂志排版，图文呼吸感 | 生活方式、家居产品 |
| 暗场展厅 Object in Light | 深色背景，展厅聚光 | 高端/概念产品 |
| 工作室索引 Selected Objects | 作品墙式索引，克制留白 | 多项目合集 |

内置可运行的 Three.js 模板。输入 GLB 模型 + HDR 环境光 + 设计说明 + 渲染图，生成可正式展示的动态作品集网页。

## 包内容

```
industrial-design-portfolio/
├── SKILL.md                        # 技能本体（交付确定、素材保真、排版纪律、验收）
├── agents/openai.yaml              # Codex 展示名与默认提示词
├── references/
│   ├── styles.md                   # 五种风格（产品叙事/瑞士档案/编辑画册/暗场展厅/工作室索引）
│   ├── interaction-contract.md     # GitHub 来源（锁提交）+ 指针/爆炸/特写交互契约
│   ├── publication-review.md       # 成品交付检查
│   └── threejs-stage.md            # 3D 舞台实现要点
└── templates/
    └── portfolio-template.html     # 可直接填充的模板（交互契约主要条款已实现）
```

## 安装

- **Muse（本机）**：已同步更新，无需操作。
- **OpenAI Codex**：把 `industrial-design-portfolio` 文件夹放进 `~/.codex/skills/`（或项目 `.codex/skills/`），重启后点名或描述需求触发。
- **Claude Code**：放进 `~/.claude/skills/`。
- **WorkBuddy 等**：在技能管理里导入该文件夹，格式一致无需改文件。

## 两个版本

- **CDN 版**（本包）：模板从 CDN 加载 Three.js，双击可开、需要联网。
- **离线版**（同名 `-offline` 包）：Three.js 已打包进 `templates/vendor/`，打开不用联网；但浏览器拦截本地模块加载，需在文件夹跑 `python3 -m http.server 8000` 后打开 `http://localhost:8000/portfolio-template.html`。二选一保留即可。

## 使用

给 Agent 四类素材：`model.glb`（保留部件层级）、`env.hdr`（可省略，模板有兜底环境）、设计说明、渲染图/草图。产出静态网页文件夹，验收按 references/publication-review.md 走完整条交互路径并看真实截图。

## License

[MIT](LICENSE)
