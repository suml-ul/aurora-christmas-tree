# 代码圣诞树 22.0 · 在线版

**在线访问：<https://suml-ul.github.io/aurora-christmas-tree/>**  
仓库：<https://github.com/suml-ul/aurora-christmas-tree>

单文件粒子圣诞树：2 秒代码刷屏 → 星轨螺旋成树 → 从左下方的地面盘“从右侧甩入”重聚 → 极光星空 + 竖向流动祝福雨；支持摄像头手势（张开散开、中央随机祝福，握拳聚回）。

## 文件

- `index.html`（约 212 KB，gzip 约 56 KB）：页面与全部交互；先加载，粒子/礼物可立刻使用。
- `music.mp3`（128 kbps，约 1.3 MB，83 秒循环）：背景音乐；独立后台加载，**不用等音乐下完**即可点礼物开始动画。
  - 22.0 内置 BGM：**《铃儿响叮当（英文）》— 向阳掌灯**；控制栏「换音乐」仍可换本地音频。
- `offline.html`（约 1.9 MB）：内置音乐的单文件离线版，可单独下载双击打开。
- `使用说明书.md`：电脑/手机、快捷键、摄像头、常见问题。

## 为什么音频要单独放

旧版把 2MB 音频内嵌在 HTML 里、脚本排在音频之后，慢网时主界面先出现但脚本没下载，导致没粒子、礼物点不开。21.0 起把音频外置、页面缩到 212KB；22.0 保留该结构并换成新 BGM。

## 发布到 GitHub Pages

1. 新建 Public 仓库（仓库名用 `你的用户名.github.io` 可作个人主页；普通仓库名也可以，网址会带仓库名）。
2. 把 `index.html`、`music.mp3`、`offline.html`、`使用说明书.md`、`README.md` 上传到仓库根目录。
3. **Settings → Pages → Source: Deploy from a branch → main → / (root) → Save**。
4. 等 1–2 分钟，打开 Pages 顶部显示的 HTTPS 网址。

手机摄像头手势需 HTTPS + 联网加载 MediaPipe；建议用 Safari / Chrome 打开。微信/QQ 内置浏览器可能限制摄像头，请改用系统浏览器。
