# OpenCode Web — 拆分项目（HTML / CSS / JS 分片）

本文件夹由单文件构建 `opencode-web-v18-mobile.html` 拆分而来，便于 AI / 人工编辑。

## 文件结构

```
opencode-web/
├── index.html        # 文档外壳：head(meta/字体) + styles.css 引用 + 运行时合并 loader
├── styles.css        # 真实文档级 CSS（编译后的 Tailwind v4 + 移动端优化）
├── app.part1.js … app.part8.js   # React bundle 按语句边界切成的小片（每片 ~150KB）
└── README.md
```

## JS 为什么拆成多片、怎么运行

原始 `app.js` 是 **Vite 的 minified 构建产物（不是源码）**，内部函数/变量互相引用成整体，
不能像源码那样按功能拆成多个 ES module（跨文件引用会断、白屏）。

因此采用**物理分片 + 运行时合并**：
1. 用 acorn 解析 bundle，按**语句边界**切成 8 个小文件（每片 ~150KB，末尾对齐语句）。
2. `index.html` 内置一个 `<script type="module">` loader：按顺序 `fetch` 所有 `app.partN.js`，
   拼接成完整 bundle，再通过 `Blob` + 动态 `import()` 作为单个 module 执行。
3. 拼接结果与原 bundle **逐字节一致**（已验证），所以拆分后功能不变。

> 唯一改动：原 bundle 中仅有的 1 处 `import.meta.url`（React.lazy 加载内联 chunk 的 referrer，
> 其依赖为 `void 0`，运行时不会被用于真实 fetch）被安全替换为等价的 `location.href`，
> 以去掉 ES module 专属语法，使合并后的代码可作为普通 module 执行。

## 如何运行（重要）

loader 用 `fetch` 读取本地分片文件，浏览器在 `file://` 下会以 CORS 拒绝本地 fetch，
**必须通过本地 http server 运行**：

```bash
cd opencode-web
python3 -m http.server 8080
# 浏览器打开 http://localhost:8080
```

## 如何编辑

- **视觉 / 样式** → 编辑 `styles.css`（纯 CSS，最易改）。
- **结构 / 元数据 / 字体** → 编辑 `index.html`。
- **JS（bundle）** → 每片约 150KB，AI 可逐个文件读取、定位、修改；保存后刷新页面，
  loader 会自动重新合并执行。
- **合并回单文件**：`cat app.part*.js > app.js` 即可得到完整 bundle（与原一致，仅 import.meta 替换）。

## 限制

bundle 是 minified 的，**UI 文案 / 功能逻辑仍烘焙在乱码变量名中**。分片让文件“变小可编辑”，
但内容级改动仍建议回到原始 React/TSX 源码；从构建产物里只能做字符串级替换。
