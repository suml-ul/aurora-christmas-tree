# 代码圣诞树 21.0 · 在线版

**在线访问：<https://suml-ul.github.io/aurora-christmas-tree/>**  
仓库：<https://github.com/suml-ul/aurora-christmas-tree>

单文件粒子圣诞树：2 秒代码刷屏 → 星轨螺旋成树 → 从左下方的地面盘“从右侧甩入”重聚 → 极光星空 + 竖向流动祝福雨；支持摄像头手势（张开散开、中央随机祝福，握拳聚回）。

## 为什么有两个文件

- `index.html`（约 212 KB，gzip 约 56 KB）：页面与全部交互；先加载，粒子/礼物可立刻使用。
- `music.mp3`（128 kbps，约 527 KB）：背景音乐，独立加载；**不用等音乐下完**即可点礼物开始动画。
- 21.0 把原先内嵌在 HTML 里的 1.8 MB base64 音频移出，解决了“页面出来了但脚本还没执行、没有粒子、礼物点不开”的问题。
- `offline.html`（约 915 KB）：内置 128 kbps 音乐的离线单文件，可单独下载保存双击打开。
- `使用说明书.md`：电脑/手机、快捷键、摄像头、常见问题。

## 发布到 GitHub Pages

1. 新建 Public 仓库（仓库名用 `你的用户名.github.io` 可作个人主页；普通仓库名也可以，网址会带仓库名）。
2. 把 `index.html`、`music.mp3`、`offline.html`、`使用说明书.md`、`README.md` 上传到仓库根目录。
3. **Settings → Pages → Source: Deploy from a branch → main → / (root) → Save**。
4. 等 1–2 分钟，打开 Pages 顶部显示的 HTTPS 网址。

手机摄像头手势需 HTTPS + 联网加载 MediaPipe；建议用 Safari / Chrome 打开。微信/QQ 内置浏览器可能限制摄像头，请改用系统浏览器。

## 其他免费托管

如果 GitHub Pages 在国内仍偏慢，腾讯云 **EdgeOne Pages** 免费版提供国内节点（`*.edgeone.app`，免费账号长期有效，需登录腾讯云；匿名 Drop 仅 1 小时）。Cloudflare Pages 免费无限带宽但 `pages.dev` 在国内不稳定；Netlify 免费 100GB/月；Gitee Pages 免费版新部署已暂停。
