# Ahooks Documentation Generator

这是一个用于生成 ahooks Hook 文档的技能，遵循项目中已建立的叙事风格。

## 技能特点

### 核心原则
1. **代码优先** - 以源码解释为主导
2. **渐进式解释** - 将复杂逻辑拆分为编号步骤
3. **视觉辅助** - 使用代码高亮、焦点标记和标签组
4. **模块化结构** - 清晰的章节分离

### 支持的 Hook 类型

#### 简单型 Hook（useMount, useUnmount, useUnmountedRef）
- 单一主函数
- 无复杂依赖
- 简单实现
- 模板：环境判断 → 核心逻辑 → 依赖说明

#### 标准型 Hook（useLatest）
- 明确的问题-解决方案结构
- 可能有辅助函数
- 中等复杂度
- 模板：问题对比 → 编号步骤 → 方案对比

#### 复杂型 Hook（useReactive, useMemoizedFn, useCreation）
- 多个相关函数
- 高级概念（Proxy, memoization）
- 复杂状态管理
- 模板：依赖 Callout → 辅助函数 → 主函数编号 → 总结

## 使用方法

### 基本用法
```
请为 [hook名称] 创建文档文章，遵循已建立的叙事风格
```

### 复杂 Hook 处理
```
请为 useReactive 创建文档。这是一个复杂 Hook，使用 Proxy 且需要辅助函数解释。
请使用标签组展示 observer 和 useReactive 函数。
```

## 生成示例

### 简单 Hook - useMount
```md
---
title: useMount
description: 用于组件挂载时执行的 Hook
---

<LinkButton url="..." text="ahooks 文档" />
<LinkButton url="..." text="源码" />

## 用法
组件挂载时执行。

<ViewCode src="./use-mount/use-mount.tsx" />

## 源码
{/* prettier-ignore */}
```ts title="useMount.ts"
// ...源码
```

## 解读
先是环境判断，开发模式下传入参数的类型不为 `Function` 时，输出错误日志。

然后，主要逻辑就是上面高亮的 `15-17` 行，用 `useEffect` 包了一层，然后再将入参函数的执行结果返回。
```

### 复杂 Hook - useReactive
使用标签组展示多个相关函数，并添加编号注释引导。

## 技能输出

生成的文档可以直接保存到 `content/docs/ahooks/` 目录，包含：
1. 完整的 MDX 文件结构
2. 正确的 frontmatter
3. 外部链接
4. 用法示例
5. 源码及高亮
6. 渐进式解释

## 注意事项

1. 行号引用需要与实际代码对齐
2. 简单 Hook 可以适当增加原理说明
3. 复杂 Hook 的辅助函数应先于主函数解释
4. 使用统一的视觉元素样式