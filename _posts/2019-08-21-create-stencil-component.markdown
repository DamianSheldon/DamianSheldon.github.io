---
layout: post
title: "创建 Stencil 组件"
date: 2019-08-21 16:24:06 +0800
last_modified_at: 2026-12-29 20:00:00 +0800
comments: true
published: true
categories: [Web]
keywords: Stencil, Web Component, Ionic, Angular, Git 私有仓库, 组件分发, npm install git
description: "详解如何在不搭建私有 npm registry 的情况下，创建 Stencil Web Component 组件、打包构建提交产物，并通过私有 Git 仓库与 tag 直接在 Ionic / Angular 项目中安装与更新。"
---

虽然 Ionic 内置了大量组件，但业务里经常需要沉淀自己的通用 UI 组件。常规做法是将组件发布到 npm registry；如果公司项目代码不想公开、又不想专门维护一套私有 npm registry（如 Verdaccio），**直接通过私有 Git 仓库安装**是一个轻量可行的方案。由于这个场景比较小众，官方文档没有专门展开，本文完整记录从创建、打包、发布到安装和更新的实战流程。

> 核心结论：用 Git 直接分发 Stencil 组件的关键只有两件事——**提交编译后的 `dist/` 产物到分支/标签**，以及**消费端使用带 tag 或 commit hash 的 `git+ssh://` 依赖地址**。

主要步骤包括：

1. 创建组件工程
2. 构建并发布到 Git 仓库
3. 在 Ionic / Angular 项目中安装
4. 版本更新与常见问题

<!-- more -->

## 1. 创建

确保本地已安装 Node.js（LTS 版本），使用 Stencil 官方脚手架初始化组件库：

```bash
npm init stencil component my-ui-components
cd my-ui-components
npm install
```

生成的目录结构里，比较关键的文件包括：

- `stencil.config.ts`：定义组件命名空间和输出目标（`dist`、`www` 等）。
- `src/components/`：存放自定义 Web Component 源码（TSX + CSS）。
- `package.json`：定义包入口、类型声明和导出文件清单。

编写一个简单的组件 `src/components/hello-banner/hello-banner.tsx`：

```tsx
import { Component, Prop, h } from '@stencil/core';

@Component({
  tag: 'hello-banner',
  styleUrl: 'hello-banner.css',
  shadow: true,
})
export class HelloBanner {
  @Prop() message: string = 'Hello from Stencil';

  render() {
    return <div class="banner">{this.message}</div>;
  }
}
```

在 `stencil.config.ts` 中确认已配置 `dist` 输出目标（默认模板通常自带）：

```ts
import { Config } from '@stencil/core';

export const config: Config = {
  namespace: 'my-ui-components',
  outputTargets: [
    {
      type: 'dist',
      esmLoaderPath: '../loader',
    },
    {
      type: 'docs-readme',
    },
  ],
};
```

本地启动开发预览，确认组件渲染与属性传递正常：

```bash
npm start
```

## 2. 发布

直接从 Git 仓库安装时，默认不会走 npm registry 的打包流程。最稳妥、安装最快的方案是：**构建后把 `dist/` 和 `loader/` 产物一并提交到 Git 仓库（并打 tag）**，而不是依赖消费端临时安装 devDependencies 编译。

### 调整 `.gitignore` 与 `package.json`

1. 检查 `.gitignore`，确保**不要忽略** `dist/` 和 `loader/`（如果只保留源码干净，也可以专门维护一个 `release` 分支提交构建产物）。
2. 检查 `package.json` 中的导出字段与 `files` 白名单：

```json
{
  "name": "my-ui-components",
  "version": "1.0.0",
  "main": "dist/index.cjs.js",
  "module": "dist/index.js",
  "es2015": "dist/esm/index.mjs",
  "types": "dist/types/index.d.ts",
  "collection": "dist/collection/collection-manifest.json",
  "collection:main": "dist/collection/index.js",
  "unpkg": "dist/my-ui-components/my-ui-components.js",
  "files": [
    "dist/",
    "loader/"
  ],
  "scripts": {
    "build": "stencil build"
  }
}
```

> 备选方案：如果不想把构建产物提交进仓库，也可以配置 `prepare` 脚本触发构建，但那样需要把 `@stencil/core` 放在 `dependencies` 中，消费端每次 `npm install` 都会变慢，而且容易因 Node 版本差异构建失败。**提交产物 + Git tag** 通常是更可控的做法。

### 执行构建并打标签推送

```bash
npm run build
git add .
git commit -m "chore: build and release v1.0.0"
git tag v1.0.0
git push origin master --tags
```

## 3. 安装

在目标 Ionic / Angular（或其他前端）项目中，直接通过 Git SSH 地址安装指定版本标签：

```bash
npm install git+ssh://git@git.company.com/team/my-ui-components.git#v1.0.0 --save
```

如果是 HTTPS 私有仓库（需要本机已配置 Git Credential 或 CI Token）：

```bash
npm install git+https://git.company.com/team/my-ui-components.git#v1.0.0 --save
```

安装完成后，`package.json` 中会记录类似依赖：

```json
"dependencies": {
  "my-ui-components": "git+ssh://git@git.company.com/team/my-ui-components.git#v1.0.0"
}
```

### 在 Ionic / Angular 中注册并使用

1. 在 `src/main.ts`（或根启动文件中）注册自定义元素：

```ts
import { defineCustomElements } from 'my-ui-components/loader';

defineCustomElements(window);
```

2. 在需要使用该组件的 NgModule 中引入 `CUSTOM_ELEMENTS_SCHEMA`（否则 Angular 模板编译器会报未知元素错误）：

```ts
import { NgModule, CUSTOM_ELEMENTS_SCHEMA } from '@angular/core';

@NgModule({
  // ...
  schemas: [CUSTOM_ELEMENTS_SCHEMA],
})
export class HomePageModule {}
```

3. 在模板里直接使用：

```html
<hello-banner message="欢迎使用自定义 Stencil 组件"></hello-banner>
```

## 4. 更新

组件库迭代时，推荐严格通过 **版本号 + Git tag** 管理，避免依赖浮动分支导致不同开发机装到不同代码：

1. 在组件仓库修改代码，更新 `package.json` 的 `version`（例如 `1.0.1`），重新构建并打新 tag：

```bash
npm run build
git add .
git commit -m "feat: update hello-banner styles (v1.0.1)"
git tag v1.0.1
git push origin master --tags
```

2. 在消费项目中升级到新标签：

```bash
npm install git+ssh://git@git.company.com/team/my-ui-components.git#v1.0.1 --save
```

### 常见问题（FAQ）

**1. 为什么直接 `npm update` 没有拉到 Git 分支最新提交？**
因为 npm 会把 Git 依赖锁死在 `package-lock.json` 里记录的 **commit SHA**。最可靠的方式是**升级 tag** 并重新执行 `npm install <repo>#<new-tag>`。

**2. CI/CD 构建机报错 `Host key verification failed` 或无权限拉取？**
确保构建机配置了对应仓库的 SSH Deploy Key 并把 Git 主机加入 `known_hosts`，或者改为带只读 Token 的 HTTPS URL。

**3. 什么时候应该迁移到私有 npm registry？**
当组件库超过 2～3 个、被多个团队同时复用、或者需要清晰的 SemVer 依赖解析和版本回滚时，建议搭建 Verdaccio、GitLab Package Registry 或 GitHub Packages。
