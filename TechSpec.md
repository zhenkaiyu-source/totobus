# 龙猫集团网站技术规格文档

## 组件清单

### shadcn/ui 组件
- `button` - 按钮组件
- `sheet` - 移动端侧边栏导航
- `separator` - 分隔线

### 自定义组件

| 组件名 | 用途 | 位置 |
|--------|------|------|
| `Navigation` | 顶部导航栏 | `src/components/Navigation.tsx` |
| `Hero` | 首页全屏英雄区域 | `src/sections/Hero.tsx` |
| `Brands` | 品牌展示区域 | `src/sections/Brands.tsx` |
| `Stats` | 统计数据区域 | `src/sections/Stats.tsx` |
| `Footer` | 页脚 | `src/sections/Footer.tsx` |
| `AnimatedCounter` | 数字计数动画 | `src/components/AnimatedCounter.tsx` |
| `FadeInView` | 滚动淡入动画包装器 | `src/components/FadeInView.tsx` |
| `BrandCard` | 品牌卡片组件 | `src/components/BrandCard.tsx` |

## 动画实现表

| 动画 | 库 | 实现方式 | 复杂度 |
|------|-----|----------|--------|
| 页面加载序列 | Framer Motion | `AnimatePresence` + `motion.div` 序列 | 中 |
| 导航栏背景变化 | React + CSS | 滚动监听 + 条件类名 | 低 |
| 链接下划线动画 | CSS | `::after` 伪元素 + `transform: scaleX` | 低 |
| 滚动淡入显示 | Framer Motion | `whileInView` + `viewport` | 中 |
| 数字计数动画 | Framer Motion | `useMotionValue` + `useTransform` + `animate` | 中 |
| 图片悬停放大 | CSS | `transform: scale` + `transition` | 低 |
| 按钮悬停效果 | CSS | `transition` + `transform` | 低 |
| 移动端菜单 | Framer Motion | `AnimatePresence` + `motion.div` | 中 |

## 项目文件结构

```
/mnt/okcomputer/output/app/
├── public/
│   └── images/
│       ├── hero-bg.jpg
│       ├── brand-1.jpg
│       ├── brand-2.jpg
│       ├── brand-3.jpg
│       ├── brand-4.jpg
│       ├── brand-5.jpg
│       ├── brand-6.jpg
│       └── brand-7.jpg
├── src/
│   ├── components/
│   │   ├── Navigation.tsx
│   │   ├── FadeInView.tsx
│   │   ├── AnimatedCounter.tsx
│   │   └── BrandCard.tsx
│   ├── sections/
│   │   ├── Hero.tsx
│   │   ├── Brands.tsx
│   │   ├── Stats.tsx
│   │   └── Footer.tsx
│   ├── hooks/
│   │   └── useScrollPosition.ts
│   ├── App.tsx
│   ├── main.tsx
│   └── index.css
├── components/ui/    # shadcn/ui 组件
├── index.html
├── tailwind.config.js
└── package.json
```

## 依赖列表

### 核心依赖
- `react` ^18.2.0
- `react-dom` ^18.2.0
- `framer-motion` ^11.0.0
- `lucide-react` ^0.300.0

### 开发依赖
- `typescript` ^5.3.0
- `vite` ^5.0.0
- `tailwindcss` ^3.4.0
- `@types/react` ^18.2.0
- `@types/react-dom` ^18.2.0

## 字体配置

```css
/* Google Fonts */
@import url('https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@300;400;500;600&family=Inter:wght@300;400;500;600&display=swap');
```

## 颜色配置 (Tailwind)

```javascript
// tailwind.config.js
colors: {
  primary: '#1a1a1a',
  secondary: '#4a4a4a',
  accent: '#c9a962',
  'bg-secondary': '#faf9f7',
  'text-secondary': '#6b6b6b',
  'text-muted': '#9a9a9a',
  'border-light': '#e5e5e5',
}
```

## 响应式断点

- `sm`: 640px
- `md`: 768px
- `lg`: 1024px
- `xl`: 1280px
- `2xl`: 1400px
