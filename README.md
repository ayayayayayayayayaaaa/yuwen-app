# 语文四下学习台（单文件零后端版）

面向使用人教版/统编版（六三制）**四年级下册**语文教材的小学生及家庭自用学习工具。打开 `index.html` 即可离线使用目录浏览、带语境语音听写、古诗文挖空背诵、错题艾宾浩斯复习与 A4 打印单；填入大模型 API Key 后可启用 AI 动态出题、错题存疑复核、变式再练、短文阅读拆得分点与习作片段升格脚手架。

> **教材版本说明**  
> 本应用内置目录、语文要素、古诗文、文言文与园地日积月累基于**现行统编版四年级下册**核对整理（含第 1～27 课、古诗三首、文言文二则及各语文园地日积月累；其中已按新版调整纳入 `24* 黄继光`）。  
> 如 2027 年春季发到孩子手中的实体新教材有局部篇目或词语微调，可直接在「设置 → 教材目录管理」中导出 JSON 修改并重新导入，无需改代码。

---

## 快速使用

1. **安卓 APK 原生版（推荐给中国大陆无 VPN 安卓平板，永久免费、免代理绕过 CORS）**
   - 详见 [APK打包指南.md](APK打包指南.md)：仓库已配好 Capacitor 7 + `CapacitorHttp` + GitHub Actions 云端自动打包，不需要本地安装 Android Studio。
2. **电脑 / 浏览器离线即用（无需网络 / 无需 Key）**
   - 直接用 Chrome / Edge / Safari 双击打开 `index.html`（平板可放到本地静态站点或添加到主屏幕）。
   - 立即可用：全册 8 单元目录、带语境提示的语音听写台、古诗文全文与点字挖空背诵、自定义词表、A4 打印单（听写纸 / 默写纸 / 错题单 / 练习卷）。
2. **启用 AI 动态出题**
   - 进入「设置」填写：
     - **Base URL**：默认 `https://open.bigmodel.cn/api/paas/v4`（可随时切换其他 OpenAI 兼容接口）
     - **模型名称**：默认 `glm-4.7-flash`（免费档更迭较快，已做成可配置输入框）
     - **API Key**：仅保存在你本机浏览器的 `localStorage`，**切勿将填了 Key 的文件或截图上传到公开仓库或网盘**
   - 点击 **「连通性与 CORS 实测」** 验证当前打开方式和设备是否允许直连。

---

## 关于纯前端直连的 CORS 跨域与零成本代理

如果「连通性测试」提示被浏览器 **CORS（跨域策略）** 拦截，常见有两种零成本解法：

### 方案 A：Cloudflare Workers 极简转发代理（推荐，平板多端免填 Key）
```js
export default {
  async fetch(request, env) {
    const corsHeaders = {
      "Access-Control-Allow-Origin": "*",
      "Access-Control-Allow-Methods": "POST, OPTIONS",
      "Access-Control-Allow-Headers": "Content-Type, Authorization",
    };
    if (request.method === "OPTIONS") {
      return new Response(null, { status: 204, headers: corsHeaders });
    }
    if (request.method !== "POST") {
      return new Response("Only POST allowed", { status: 405, headers: corsHeaders });
    }
    const auth = request.headers.get("Authorization") || `Bearer ${env.ZHIPU_API_KEY}`;
    const body = await request.text();
    const resp = await fetch("https://open.bigmodel.cn/api/paas/v4/chat/completions", {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
        "Authorization": auth,
      },
      body,
    });
    const text = await resp.text();
    return new Response(text, {
      status: resp.status,
      headers: {
        ...corsHeaders,
        "Content-Type": "application/json; charset=utf-8",
      },
    });
  },
};
```
部署后把应用设置里的 Base URL 改成你的 Worker 地址（注意代码会自动补 `/chat/completions`，因此如果 Worker 直接转发 `/chat/completions`，填入 Worker 根地址即可）。若已在 Worker 环境变量配置 `ZHIPU_API_KEY`，前端可随便填占位符或留空。

### 方案 B：家里电脑本地代理（仅局域网自用）
在电脑上用 Node.js 或 Python 起一个几十行的转发脚本，同 Wi-Fi 下的 iPad / 安卓平板直接访问局域网地址即可。应用「设置」页内也内置了这段代码的一键复制按钮。

---

## 数据安全与备份建议

- 所有错题、复习进度、自定义词表和设置均保存在当前浏览器的 `localStorage`（键名前缀 `yuwen4b_v1_`）。
- iPad Safari 等浏览器在久未访问或清理缓存时可能清空本地存储，建议看到顶部 **「备份提醒」** 时点击「导出完整备份 JSON」存到手机/电脑/云盘。
- 给孩子独立使用平板时，可在设置页开启 **「家长锁定」**（可选设置 4 位 PIN），防止误改 Key 或误删错题。

---

## 文件清单

- `index.html`：单文件完整应用（HTML + CSS + 内置四下数据 + JS，无任何外部依赖或构建步骤）。
- `README.md`：本说明文件。
