[English](README.md) | [中文](README.zh-CN.md)

# Vue 最佳实践技能

> 面向 AI Agent 和开发者的 Vue 3 与 Nuxt 性能优化指南。

本技能提供了 Vue 3 和 Nuxt 应用的全面最佳实践，遵循与 [Vercel 的 React 最佳实践技能](https://github.com/vercel-labs/agent-skills/tree/react-best-practices/skills/react-best-practices) 相同的格式。

## 概览

包含 **8 个类别** 中的 **40+条规则**，按影响优先级排序，以指导自动重构和代码生成。

| 优先级 | 类别            | 影响 |
| ------ | --------------- | ---- |
| 1      | 消除瀑布流      | 关键 |
| 2      | 包体积优化      | 关键 |
| 3      | 服务端性能      | 高   |
| 4      | 响应式优化      | 中高 |
| 5      | 重渲染优化      | 中   |
| 6      | 渲染性能        | 中   |
| 7      | JavaScript 性能 | 中低 |
| 8      | 高级模式        | 低   |

## 安装

本技能不需要单独的安装命令。你可以通过提示词指示大模型自行安装：

```text
请读取以下文档来安装 Vue 3 最佳实践技能：https://github.com/FrontToEnd/agent-skills/blob/main/skills/vue-best-practices/SKILL.md
```

## 适用场景

在以下情况下参考这些指南：

- 编写新的 Vue 3 组件或 Nuxt 页面
- 实现数据获取（客户端或服务端）
- 审查代码性能问题
- 重构现有的 Vue/Nuxt 代码
- 优化包体积或加载时间

## 快速开始

1. 阅读主要技能文件：[`skills/vue-best-practices/SKILL.md`](skills/vue-best-practices/SKILL.md)
2. 获取详细模式：[`references/vue-performance-guidelines.md`](skills/vue-best-practices/references/vue-performance-guidelines.md)
3. 搜索特定模式：
   ```bash
   grep -l "suspense" skills/vue-best-practices/references/rules/
   grep -l "shallowRef" skills/vue-best-practices/references/rules/
   ```

## 结构

```
skills/vue-best-practices/
├── SKILL.md                              # 主要入口点
└── references/
    ├── vue-performance-guidelines.md     # 完整指南 (40+ 条规则)
    └── rules/                            # 单独的规则文件
        ├── async-*.md                    # 消除瀑布流
        ├── bundle-*.md                   # 包体积优化
        ├── server-*.md                   # SSR 模式
        ├── reactivity-*.md               # Vue 响应式
        ├── rerender-*.md                 # 重渲染优化
        ├── rendering-*.md                # DOM 渲染
        ├── js-*.md                       # JavaScript 性能
        └── advanced-*.md                 # 高级模式
```

## 来源

所有内容均基于 Vue 3 官方文档：

- [Vue 3 性能指南](https://vuejs.org/guide/best-practices/performance.html)
- [Vue 3 风格指南](https://vuejs.org/style-guide/)
- [Vue 3 SSR 指南](https://vuejs.org/guide/scaling-up/ssr.html)
- [Vue 3 响应式基础](https://vuejs.org/guide/essentials/reactivity-fundamentals.html)
- [Vue 3 组合式函数](https://vuejs.org/guide/reusability/composables.html)
- [Nuxt 3 文档](https://nuxt.com/)
- [Pinia 文档](https://pinia.vuejs.org/)

## 贡献

欢迎贡献！请确保所有模式均源自官方文档。

## 许可证

MIT 许可证 - 详见 [LICENSE](LICENSE)。
