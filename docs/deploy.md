# 部署说明：CMF 智能设计工作台

## 目标

让一台干净机器（或任何静态托管平台）从零到能访问系统，全程无需安装依赖。

## 线上地址（已发布并验证）

**https://cmf-smart-design.app.workbuddy.host/?sharecode=SI2PD3Y73E**

> 该地址由平台发布，独立于 GitHub，可直接用于作业「在线发布地址」交付项。

## 本地运行（任何人、任何机器）

```bash
# 方式一：直接打开
双击 docs/prototype/index.html 即可，零依赖、离线可用。

# 方式二：本地服务器（推荐，行为与线上一致）
cd docs/prototype
python -m http.server 8080
# 浏览器访问 http://localhost:8080
```

- 前置条件：任意现代浏览器（Chrome / Edge / Firefox / Safari）。
- 无 Node、无 Python 依赖（Python 仅用于起本地服务器，非必需）。

## 线上发布（三选一）

### 方案 A：GitHub Pages（推荐）

1. P0 创建公开仓库 `cmf-smart-design`，把本目录全部文件 push 到 `main`。
2. 仓库 Settings → Pages → Source 选 `main` / `/(root)`，保存。
3. 等待 1–2 分钟，访问 `https://<用户名>.github.io/cmf-smart-design/`（根目录 `index.html` 会自动跳转到系统原型）。
   - 若跳转失败，可直接访问 `https://<用户名>.github.io/cmf-smart-design/docs/prototype/`。
4. 验证：页面加载、点击「启动多智能体协同设计」、四个 Agent 依次执行、可导出文件。

### 方案 B：拖拽静态托管（Netlify / Vercel Drop）

1. 把 `docs/prototype` 文件夹压缩为 zip。
2. 拖入托管平台，得到分配 URL。
3. 同上验证步骤。

### 方案 C：国内可访问托管（如平台可用）

1. 上传 `docs/prototype/index.html` 单文件。
2. 得到 URL 后验证。

## 部署验收清单

- [ ] 线上 URL 在干净浏览器（无缓存）可打开
- [ ] 五个角色参数均可交互，不兼容工艺被置灰
- [ ] 点击启动后四个 Agent 依次点亮，日志逐条生成
- [ ] 至少两个方案通过校核，一个违规方案被正确否决（可切换材料复现）
- [ ] 采纳方案后预览与规格表更新
- [ ] 三类导出文件能下载且内容正确
- [ ] 手机浏览器可正常显示（响应式）

## 常见问题

- **页面空白**：确认浏览器支持 ES6 与模板字符串（现代浏览器均支持）。
- **导出无反应**：检查浏览器是否拦截下载，允许本站下载即可。
- **GitHub Pages 404**：确认路径含 `docs/prototype/`，或把 index.html 复制到仓库根。

## 数据与安全

系统所有计算在浏览器本地完成，不发起任何网络请求，不上传用户输入；导出采用 Blob 本地下载。API Key 无（本项目不调用外部 API）。
