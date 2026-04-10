# 洗发水配色预览工具

在线预览洗发水瓶的配色方案，支持手机和电脑。

## 功能

- 点击切换 **11 张带 LOGO 贴图**，实时预览贴在瓶身正面的效果
- 支持 **14 张材质贴图**，可与独立 LOGO 叠加使用
- 「纯 LOGO」模式：隐藏贴图，仅显示 LOGO 矢量
- 颜色选择器：分别调整 **瓶身**、**泵头**、**LOGO** 颜色
- LOGO 支持 **线稿 / 实心** 两种样式
- LOGO 大小和垂直位置可拖动调节
- 支持手机和电脑浏览

## 当前贴图结构

- 带 LOGO 贴图：`labels/1.png` ~ `labels/11.png`
- 材质贴图：`labels/texture1.png`、`labels/texture2.png`、`labels/texture3.jpg` ~ `labels/texture14.jpg`

## 添加新贴图

### 1）添加带 LOGO 贴图

把新的 PNG 文件放进 `labels/` 文件夹，按数字命名，例如：

```text
12.png
13.png
```

然后在 `index.html` 末尾 `<script>` 中修改这一段：

```js
for (let i = 1; i <= 11; i++) {
```

把 `11` 改成最新数量即可。

### 2）添加材质贴图

把材质 PNG 放进 `labels/` 文件夹，例如：

```text
texture3.png
texture4.png
```

然后在 `index.html` 末尾找到：

```js
const TEXTURES = [
  { src: 'labels/texture1.png', name: '材质 1' },
  { src: 'labels/texture2.png', name: '材质 2' },
];
```

继续往里面追加即可，例如：

```js
const TEXTURES = [
  { src: 'labels/texture1.png', name: '材质 1' },
  { src: 'labels/texture2.png', name: '材质 2' },
  { src: 'labels/texture3.png', name: '材质 3' },
];
```

## 文件结构

```text
index.html      主页面（单文件，无依赖）
bottle.svg      瓶体矢量图
labels/         贴图目录
  1.png
  2.png
  ...
  11.png
  texture1.png
  texture2.png
```

## 部署

该项目为纯静态页面，推送到 GitHub 后可直接通过 GitHub Pages 访问。
