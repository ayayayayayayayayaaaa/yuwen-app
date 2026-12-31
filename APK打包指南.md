# 安卓 APK 云端自动打包指南（零 Android Studio · 永久免费）

本项目已配置 **Capacitor 7 + `CapacitorHttp`（原生 HTTP 层）+ GitHub Actions 云端打包**：
* **不需要**在电脑安装 Android Studio 或 Gradle
* **不需要**阿里云/腾讯云代理或 VPN
* **彻底绕过 CORS**：在 APK 内，`fetch` 请求自动由安卓原生网络层直接发送给智谱 `open.bigmodel.cn`（永久免费档 `glm-4.7-flash`）

---

## 5 步编出可安装的 `.apk`

### 第 1 步：在 GitHub 新建一个私有仓库（Private）
1. 打开 [https://github.com/new](https://github.com/new)（没有账号免费注册一个）。
2. 仓库名随便填（例如 `yuwen-4b-app`），可见性选 **Private（私有）**，点击 **Create repository**。
   > GitHub 私有仓库同样提供免费 Actions 构建额度（每月 2000 分钟，编一次 APK 只要约 2～4 分钟）。

### 第 2 步：上传本目录文件（无需安装 git）
把 `C:\Users\Administrator\.gemini\antigravity\scratch\yuwen-4b` 目录下的这些文件传到仓库根目录：
* `index.html`
* `package.json`
* `capacitor.config.json`
* `.gitignore`
* `README.md`、`APK打包指南.md`（可选）

**特别注意 `.github/workflows/build-apk.yml`**：
网页直接拖拽上传有时会漏掉以 `.` 开头的隐藏文件夹 `.github`。最稳的做法是在 GitHub 仓库页点击 **Add file → Create new file**：
1. 文件名输入框直接输入：`.github/workflows/build-apk.yml`（GitHub 会自动帮你建好文件夹）
2. 把本地 `.github/workflows/build-apk.yml` 的全部内容复制粘贴进去
3. 点击 **Commit changes**

### 第 3 步：等 GitHub 云端自动编出 APK
1. 点仓库顶部 **Actions** 标签页。
2. 你会看到一条正在运行的 **`Build Android APK`** 任务（也可以点进左侧 **Build Android APK** 后点 **Run workflow** 手动触发）。
3. 等待约 **2～4 分钟**，变成绿色对勾 **✓** 即打包成功。

### 第 4 步：下载并安装到安卓平板/手机
1. 点开刚才绿色对勾的运行记录，拉到页面最底部 **Artifacts** 区域。
2. 点击 **`yuwen-4b-android-apk`** 下载压缩包（`.zip`），解压得到 **`yuwen-4b-debug.apk`**。
3. 通过微信 / QQ / 数据线把 `.apk` 发给中国的朋友（**注意**：若微信给文件加了 `.1` 后缀，在手机文件管理器里重命名改回 `.apk`）。
4. 在安卓设备上点击安装（首次安装需允许“安装来自未知来源的应用”）。

### 第 5 步：首次打开 App 配置（家长做一次）
1. 打开桌面上的 **「语文四下学习台」**，进入右上角 **「设置」**。
   * 顶部会自动显示绿色提示：**「已运行在安卓 App 原生模式：请求将走原生 HTTP 层直连智谱，已自动绕过浏览器 CORS」**。
2. 保持默认的 `Base URL`（`https://open.bigmodel.cn/api/paas/v4`）与模型（`glm-4.7-flash`）。
3. 填入智谱 **API Key**（建议**不要**把 Key 写死进代码或仓库，更安全；或者给朋友单独建一个不充钱的 Key）。
4. **不要勾选**「代理模式」→ 点 **「保存设置」** → 点 **「第 0 步：连通性与 CORS 实测」**。
5. 测通后点击 **「🔊 试听语音」** 检查安卓系统中文语音是否正常，最后点 **「家长锁定」** 设个 4 位 PIN，交付给孩子！

---

## 常见问题与小贴士

1. **为什么打包出的是 `debug.apk`？可以直接长期用吗？**  
   家庭自用完全可以！不需要上架应用商店，也不需要花钱买签名证书。唯一注意：如果以后想覆盖升级，请继续用 GitHub Actions 编出的版本（不要混装不同签名源的包，否则要先卸载旧版——卸载前记得先点「复制备份 JSON 文本」存好错题！）。
2. **在 APK 里点「打印 A4」没反应怎么办？**  
   部分精简版安卓 WebView 不支持网页 `window.print()`。日常在 APK 里刷题/听写/背古诗/管错题；需要打印 A4 纸质单时，在电脑浏览器直接打开同一份 `index.html` 打印即可。
3. **在 APK 里点「导出完整备份 JSON」没下载文件？**  
   用旁边新增的 **「📋 复制备份 JSON 文本」** → 粘到微信收藏或备忘录；换设备时点 **「📥 粘贴恢复备份」** 即可合并恢复。
4. **如果某台安卓平板听写没声音怎么办？**  
   去系统设置 → 语言与输入法 → **文字转语音（TTS）输出**，确认安装了中文引擎；或者后续再给 `package.json` 加上 `@capacitor-community/text-to-speech@^7` 直接走原生 TTS 引擎。
5. **未来 2027 春季新教材微调 / 加五六年级怎么办？**  
   只要修改仓库里的 `index.html` 并提交，GitHub Actions 会自动重新编出新版 APK（或者更省事：直接在 App「设置 → 教材目录 JSON 管理」里导入新目录 JSON，连 APK 都不用重装！）。
