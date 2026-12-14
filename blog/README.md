# 博客构建

建议使用受支持的 Node.js 22 或 24（最低要求 22.13.0），以及支持 lockfile v3 的现代 npm。

```sh
npm ci
npm audit
npm run clean
npm run build
npm start
```

静态站点生成至 `public/`，不会自动部署。

## Landscape 主题样式

`themes/landscape/source/css/style.css` 是根据现有 Landscape 配置预编译并提交的样式。原 Stylus 入口保留为 `_style.styl`，其他 Stylus 源文件仍保留供参考，但日常博客构建不再运行 Stylus，也不再安装其有安全告警的依赖链。

调整主题布局（尤其是 sidebar 配置）或样式时，请同步更新 `style.css`。不要直接重新引入存在漏洞的 Stylus 依赖。
