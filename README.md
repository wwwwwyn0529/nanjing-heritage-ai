# 智绘金陵 · 匠心新传

指尖金陵·信承匠心小分队三下乡暑期社会实践数字化成果展示项目。项目基于 Vite + Vue 3，从零独立创建，包含南京剪纸、南京绒花、实践总结与团队实践照片墙等静态展示内容。

## 本地运行

```bash
npm install
npm run dev
```

终端会显示本地访问地址，通常为 `http://localhost:5173`。

## 生产构建

```bash
npm run build
npm run preview
```

构建产物位于 `dist` 文件夹。Vite 已配置相对资源路径，可将 `dist` 内文件直接发布到常见静态托管平台。

## 替换图片

打开 `src/App.vue`，找到 `paperImages` 与 `flowerImages` 数组，把其中的空 `url` 替换为可公开访问的图片链接。首页背景图的替换位置也已在模板注释中标注。
