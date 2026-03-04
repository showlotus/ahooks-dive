---
name: ahooks-doc-generator
description: Generate ahooks Hook documentation articles following the established narrative style: code-first, progressive explanation, visual aids, and modular structure. Use this skill whenever the user asks to create documentation for ahooks hooks, analyze ahooks source code, or generate documentation articles with a specific focus on React hooks implementation details. The skill should automatically detect the complexity level (simple/standard/complex) and apply the appropriate narrative template.
---

# Ahooks Documentation Generator

This skill generates ahooks Hook documentation articles following the established narrative style observed in the existing documentation.

## Core Principles

1. **Code-first approach** - Lead with source code explanation
2. **Progressive explanation** - Break down complex logic into numbered steps
3. **Visual aids** - Use code highlighting, focus markers, and tab groups
4. **Modular structure** - Separate concerns with clear sections

## Article Structure Template

### 1. Frontmatter
```yaml
---
title: [Hook Name]
description: [Brief description]
icon: [Optional icon for advanced hooks]
---
```

### 2. External Links Section
Always include:
- LinkButton to ahooks official documentation
- LinkButton to GitHub source code

### 3. Usage Section
- Brief one-line description of the hook's purpose
- ViewCode component referencing the demo file

### 4. Source Code Section
Full source code with syntax highlighting. For complex hooks:
- Use tab groups for related functions
- Add prettier-ignore directive
- Include focus highlights for key lines

### 5. Explanation Section
Based on complexity level:

#### Simple Hooks (useMount, useUnmount, useUnmountedRef)
1. Environment validation check
2. Core logic in one sentence
3. Callout for related dependencies if any

#### Standard Hooks (useLatest)
1. Problem-solution contrast structure
2. Step-by-step explanation with numbered code comments
3. Comparison between approaches

#### Complex Hooks (useReactive, useMemoizedFn, useCreation)
1. Callout for prerequisite hooks/utils
2. Helper function explanation first (if any)
3. Main function explanation with numbered steps
4. Summary paragraph

## Writing Patterns

### Numbered Comment Guide
Add numbered comments directly in code:
```ts
function observer<T>(initialVal: T, cb: () => void): T {
  // 1. Check cache first
  const existingProxy = proxyMap.get(initialVal);

  // 2. Return existing proxy if found
  if (existingProxy) { /* ... */ }
}
```

### Environment Check Standard Opening
For hooks with dev validation:
```md
先是环境判断，开发模式下传入参数的类型不为 `{type}` 时，输出错误日志。
```

### Problem-Solution Contrast Template
```md
为什么 `{现象}`？

这是一个典型的 React `{问题类型}`，由于 `{原因}`。

如果 `{常规解决方案}`，那么就能解决这个问题。
```

### Callout Reference Template
```md
<Callout>
  关于 `{hookName}`，可以查看对应文档：[{hookName}]({relativePath})
</Callout>
```

## Visual Elements

### Code Highlighting Styles
- **Focus highlighting**: Use `[!code focus:5]` for key lines
- **Tab groups**: Use `tab="filename.ts"` for related functions
- **Prettier ignore**: Add `{/* prettier-ignore */}` before code blocks

### Markdown Components
- ViewCode: For demo files
- LinkButton: For external links
- ThemeImage: For diagrams (when available)
- Callout: For notes and references

## Complexity Detection Guidelines

### Simple Hooks
- Single main function
- No complex dependencies
- Straightforward implementation
- Examples: useMount, useUnmount, useUnmountedRef

### Standard Hooks
- One main function with clear problem-solution
- May have one helper function
- Moderate complexity
- Examples: useLatest

### Complex Hooks
- Multiple related functions
- Advanced concepts (Proxy, memoization)
- Complex state management
- Examples: useReactive, useMemoizedFn, useCreation

## Output Format

Generate complete MDX files following the exact structure:
1. Frontmatter with title/description/icon
2. External links section
3. Usage section with demo reference
4. Source code section with proper highlighting
5. Explanation section with progressive breakdown

The output should be ready to save directly to the content/docs/ahooks/ directory.