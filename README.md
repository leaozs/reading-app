# 读书 · 安卓 APK 自动打包教程（零基础版）

这个压缩包里已经放好了你定制好的 **「读书」** 阅读器全部界面和功能，包括：

- 苹果风格界面、主页纯净布局与右上角 **竖排三点菜单**
- **日间 / 护眼 / 羊皮纸 / 夜间** 四套主题
- **字号 / 字体 / 行距** 调节
- **纵向滚动 / 横向翻页**（无滑动动画）自由切换
- 阅读界面默认全屏无 UI，单击屏幕中心在底部呼出功能栏
- **语音朗读与 0.5×–2.0× 语速调节**
- **本地导入书籍**（支持 `.txt`、`.md`、`.html/.htm`、`.json`）
- **书源搜索与书源规则管理**

---

## 不用装软件，4 步在线生成 APK

因为你的电脑或手机可能没有安装安卓编译工具，最简单的办法是用 **GitHub 免费云端打包**：

1. **解压** 这个 `dushu-android-apk.zip` 压缩包。
2. 打开 [GitHub](https://github.com) 并注册/登录账号，点击右上角 **+ → New repository**，新建一个仓库（名字随便起，比如 `dushu-app`），其他保持默认，点创建。
3. 在新仓库里点 **uploading an existing file**，把解压出来的**所有文件和文件夹**（包含 `.github`、`www`、`package.json`、`capacitor.config.json`、`README.md`）一起拖进去上传，点底部的 **Commit changes**。
   > 注意：`.github` 是隐藏文件夹，如果浏览器拖拽时没拖进去，可以在 GitHub 里点 **Add file → Create new file**，路径填 `.github/workflows/build-apk.yml`，把文件内容复制粘贴进去保存。
4. 点仓库顶部的 **Actions** 标签页，等待几分钟（变成绿色对勾 ✅ 就代表打包成功）。点进去后在最下方 **Artifacts** 里点击 **`dushu-reader-apk`**，下载解压就能拿到 **`app-debug.apk`**，传到安卓手机上直接安装即可！

---

## 如何在电脑本地打包（可选）

如果你电脑上已经装了 Node.js 和 Android Studio，打开终端进入本目录依次运行：

```bash
npm install
npx cap add android
npx cap sync android
npx cap open android
```

然后在 Android Studio 里点击顶部菜单 **Build → Build Bundle(s) / APK(s) → Build APK(s)** 即可生成安装包。
