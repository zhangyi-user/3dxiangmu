# 3D可视化项目

## 项目简介

这是一个基于现代Web技术的3D可视化项目，旨在提供高性能、交互式的3D场景展示和体验。

## 技术栈

- **3D引擎**: Three.js / Babylon.js
- **前端框架**: Vue 3 / React
- **构建工具**: Vite
- **语言**: TypeScript
- **物理引擎**: Cannon.js / Ammo.js
- **模型加载**: GLTF/GLBT格式支持

## 功能特性

- 🎨 实时3D渲染与着色
- 📦 3D模型导入与展示
- 🔄 模型旋转、缩放、平移交互
- 💡 多种光照效果与阴影
- 🎭 材质与纹理自定义
- 🌐 360度全景漫游
- ⚡ 物理模拟与碰撞检测
- 📱 响应式设计，支持移动端

## 项目结构

```
3dxiangmu/
├── public/              # 静态资源
│   ├── models/          # 3D模型文件
│   ├── textures/        # 纹理贴图
│   └── environments/    # 环境贴图
├── src/
│   ├── components/      # 3D组件
│   ├── scenes/          # 场景配置
│   ├── materials/       # 材质定义
│   ├── lights/          # 光源配置
│   ├── utils/           # 工具函数
│   └── App.vue          # 主入口组件
├── index.html
├── package.json
└── vite.config.ts
```

## 快速开始

### 安装依赖

```bash
npm install
```

### 开发模式

```bash
npm run dev
```

### 生产构建

```bash
npm run build
```

## 性能优化

- 使用Draco压缩3D模型
- 实现模型LOD（细节层次）
- 按需加载资源
- GPU实例化渲染
- 合理的裁剪策略

## 浏览器支持

- Chrome >= 90
- Firefox >= 88
- Safari >= 14
- Edge >= 90

## 许可证

MIT License
