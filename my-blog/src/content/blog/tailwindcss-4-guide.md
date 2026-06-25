---
title: Tailwind CSS 4.0 完全指南
description: 深入了解 Tailwind CSS 4.0 的新特性和使用方法
publishDate: 2026-06-15
tags:
  - Tailwind CSS
  - CSS
  - 前端样式
draft: false
---

## 什么是 Tailwind CSS 4.0？

Tailwind CSS 4.0 是一个全新的版本，带来了基于 CSS @theme 的配置方式和性能优化。

## 主要变化

### 配置方式改变

不再使用 tailwind.config.js，而是直接在 CSS 中使用 @theme 变量：

```css
@theme {
  --color-primary: #3b82f6;
}
```

### 性能提升

4.0 版本编译速度更快，生成的文件更小。

## 迁移建议

建议新项目直接使用 4.0，旧项目可以逐步迁移。
