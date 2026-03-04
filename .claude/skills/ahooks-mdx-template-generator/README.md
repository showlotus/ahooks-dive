# Ahooks MDX Template Generator

这个技能用于生成 ahooks hook 的 MDX 文档模板，基于项目中 `useLatest` 和 `useMemoizedFn` 的章节结构。

## 技能特点

### 核心特性
1. **结构化模板** - 完全复制现有文档的结构模式
2. **标准化格式** - 统一的章节组织和代码高亮方式
3. **内容占位符** - 预填充常用的内容模板
4. **视觉元素支持** - 包含 ViewCode、Callout、ThemeImage 等组件

### 章节结构
```mdx
---
title: HookName
description: 简短描述
---

<LinkButton url="..." text="ahooks 文档" />
<LinkButton url="..." text="源码" />

## 用法

[基本用法或 ViewCode 引用]

## 源码

{/* prettier-ignore */}
```ts title="[hook-name].ts"
[源码代码]
```

## 解读

[逐步解析内容]
```

## 使用方法

### 基本用法
```
请为 use[HookName] 创建文档模板
```

### 指定复杂度
```
请为 use[HookName] 创建标准型模板
请为 use[HookName] 创建复杂型模板
```

## 支持的 Hook 类型

### 简单型 Hook
- 特点：单函数、无复杂依赖
- 示例：useMount, useUnmount
- 模板：环境判断 → 核心逻辑

### 标准型 Hook
- 特点：问题-解决方案结构
- 示例：useLatest
- 模板：问题对比 → 编号步骤 → 方案对比

### 复杂型 Hook
- 特点：多函数、高级概念
- 示例：useMemoizedFn, useReactive
- 模板：环境判断 → 辅助函数 → 主函数 → 总结

## 输出内容

生成的模板包含：
1. 完整的 MDX 结构
2. 正确的 frontmatter
3. 外部链接模板
4. 用法示例位置
5. 源码代码块占位符
6. 解读章节模板
7. 视觉元素占位符

## 注意事项

1. 生成的模板需要手动填充具体内容
2. URL 路径需要根据实际 hook 名称转换
3. 代码高亮使用 `[!code highlight]` 标记
4. Tab 分组使用 `tab="filename.ts"` 语法
5. 图片路径使用相对路径格式
