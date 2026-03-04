---
name: ahooks-mdx-template-generator
description: Generate MDX template for ahooks hooks documentation based on useLatest and useMemoizedFn chapter structure. Use this skill when the user asks to create a template for an ahooks hook, generate documentation structure, or needs a template that follows the established project pattern with frontmatter, links, usage, source code, and explanation sections.
---

# Ahooks MDX Template Generator

This skill generates MDX documentation templates for ahooks hooks, following the exact chapter structure observed in `useLatest.mdx` and `useMemoizedFn.mdx`.

## Template Structure

The generated template follows this exact structure:

```mdx
---
title: [HookName]
description: [Brief description in Chinese]
---

<LinkButton url="https://ahooks.js.org/zh-CN/hooks/[hook-name]#[hook-name]" text="ahooks 文档" />

<LinkButton
  url="https://github.com/alibaba/hooks/blob/master/packages/hooks/src/[HookName]/index.ts"
  text="源码"
/>

## 用法

[Optional: Brief description or ViewCode reference]

## 源码

{/* prettier-ignore */}
```ts title="[hook-name].ts"
[Source code placeholder]
```

## 解读

[Explanation content with optional code blocks]
```

## Chapter Breakdown

### 1. Frontmatter (YAML)
```yaml
---
title: HookName
description: 简短描述
---
```

### 2. Navigation Links
Two LinkButton components:
- First: Links to ahooks official documentation
- Second: Links to GitHub source code

### 3. Usage Section
Optional:
- Brief one-line description
- ViewCode component reference: `<ViewCode src="./[hook-name]/demo.tsx" />{' '}`
- Additional explanation with code examples (like useLatest's closure problem explanation)

### 4. Source Code Section
Always contains:
- `{/* prettier-ignore */}` directive
- Code block with `title="[hook-name].ts"`

### 5. Explanation Section
Progressive breakdown patterns:
- Environment check pattern (for hooks with dev validation)
- Pattern descriptions (useRef, useEffect, useMemo, etc.)
- Tab groups for multiple code comparisons
- Callout components for references
- ThemeImage components for diagrams

## Pattern Library

### Environment Check Opening
```md
先是环境判断，开发模式下传入参数的类型不为 `{type}` 时，输出错误日志。
```

### useRef Pattern
```md
使用 `useRef` 定义了一个 `{variable}` 对象，将入参赋值给 `{variable}` 对象，然后返回这个 `{variable}` 对象。
```

### Callout Pattern
```mdx
<Callout>
  关于 `{topic}`，可以查看对应 issue：[#{number}]({url})。
</Callout>
```

### Tab Group Pattern
```tsx
{/* prettier-ignore */}
```ts tab="[hook-name].ts"
[Source code with [!code highlight]]
```

```tsx tab="demo.tsx"
[Demo code]
```
```

### ThemeImage Pattern
```mdx
<ThemeImage
  light="./[hook-name]/[hook-name].excalidraw.svg"
  dark="./[hook-name]/[hook-name].dark.svg"
  alt="[description]"
/>
```

## Code Highlighting Directives

- `[!code highlight]` - Highlight a single line
- `[!code focus:5]` - Highlight 5 consecutive lines
- `tab="filename.ts"` - Create tab for multi-file view
- `{/* prettier-ignore */}` - Disable prettier formatting for code block

## URL Naming Conversions

| Hook Name | URL Path | Title |
|-----------|----------|-------|
| useLatest | use-latest | useLatest |
| useMemoizedFn | use-memoized-fn | useMemoizedFn |
| useControllableValue | use-controllable-value | useControllableValue |

## Input Format

User can invoke this skill with:
```
请为 use[HookName] 生成文档模板
```

Or specify complexity:
```
请为 use[HookName] 生成标准型文档模板
请为 use[HookName] 生成复杂型文档模板
```

## Complexity Levels

### Simple (useMount, useUnmount)
- Environment check → Core logic

### Standard (useLatest)
- Problem-solution contrast → Step-by-step → Optional demo comparison

### Complex (useMemoizedFn)
- Environment check → Helper functions → Main function → Summary

## Output

Generate a complete MDX template file that can be saved directly to:
```
content/docs/ahooks/[category]/[hook-name].mdx
```
