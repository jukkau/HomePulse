---
os_project_id: d9da94c9-587b-4afd-8f9a-c9e1a9d12e4f
---

# HomePulse · Obsidian 插件

- [GitHub 仓库](https://github.com/jukkau/HomePulse)
- 知识库首页 `10_Projects/Project_2607_HomePulse/Project_2607_HomePulse.md`
- 从 [中文说明](README_ZH.md) 和 [插件清单](manifest.json) 进入。源码在 `src/`，样式见 `styles.css`，构建配置见 `esbuild.config.mjs`。变更依据见知识库项目目录下的 `项目治理/HomePulse_变更记录.md`。
- 使用 `npm run check` 检查类型，`npm run smoke` 运行冒烟测试，`npm run quality` 做综合检查。构建命令为 `npm run build`，产物为 `main.js`。
- 保护本地 `data.json` 和用户配置。兼顾现有配置及第三方插件兼容性，主题、交互和插件联动仍需在 Obsidian 实机验证。
