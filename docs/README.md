# 音乐库 · 网页播放器

一个单文件的网页播放器：歌单直接从 GitHub 仓库实时读取，部署在 GitHub Pages 上，电脑和手机都能听。

- **在线地址**：<https://xyj-music.github.io/music/>
- **现在有多少歌**：`music` 仓库 384 首 + `xiaozhu` 仓库 99 首，合并去重后 **480 首**
- **支持格式**：MP3 / FLAC / M4A / AAC / OGG / OPUS / WAV
- **不需要后端**：只有 `docs/index.html` 一个文件（外加 `.nojekyll`），加歌只要往仓库传音频，播放器会自动扫到

---

## 一、部署（已经做完了 ✅）

- 播放器文件放在仓库的 **`docs/index.html`**（另有 `docs/.nojekyll`）
- Pages 设置：`Settings` → `Pages` → Source = **Deploy from a branch** → Branch `main` / 目录 **`/docs`**
- 访问 <https://xyj-music.github.io/music/>

> 为什么不直接放仓库根目录？根目录里是 3.4GB 音频，GitHub Pages 的发布上限是 1GB，放根目录会构建失败（`Page build failed.`）。只发布 `docs/` 这一层就不会扫到音频。

以后要重新部署，按 3 步来：

1. 把新的 `index.html` 传到 `docs/` 目录（覆盖旧的）
2. 确认 Pages 的目录是 `/docs`
3. 等 1~2 分钟，刷新 <https://xyj-music.github.io/music/>

---

## 二、使用

- **搜索**：顶栏搜索框，按 **歌名或仓库名** 实时过滤（按 `/` 快速聚焦）
- **仓库**：点顶栏 **仓库** 按钮（或按 `G`），可以搜索你账号下的 GitHub 仓库，勾选后把多个仓库的歌合并进播放器
- **播放**：点任意一首都行；`播放全部` 从第一首开始
- **循环**：关 / 列表循环 / 单曲循环（点 🔁 切换）
- **随机**：点交叉箭头
- **记住进度**：音量、上次听的歌、播放位置、选了哪些仓库都会存在浏览器本地
- **系统媒体键**：支持键盘媒体键、Windows 音量弹窗里的歌名显示
- **深链**：`https://xyj-music.github.io/music/#play=C418%20-%20Sweden.mp3` 直接播某首

### 选择 / 搜索仓库

1. 点顶栏 **仓库**（或按 `G`）
2. 面板里会列出 `xyj-music` 账号下的仓库，可输入关键字过滤
3. 点一行 = 勾选 / 取消勾选；底部「应用」后立即重新扫描
4. 列表里没有的仓库：在搜索框输入仓库名（`xiaozhu`，也可以直接粘贴仓库链接）按 **回车** 就加进候选并勾上

说明：
- 多个仓库里有同名文件时只显示一份，**体积大的优先**（一般码率更高）
- 只有页面所在仓库（`music`）的音频走同源直读；其它仓库自动走 jsDelivr / GitHub raw
- 未登录时 GitHub 接口每小时 60 次额度，同时选很多仓库时偶尔会限流，点 **⟳** 重试即可

### 快捷键

| 键 | 作用 | 键 | 作用 |
|---|---|---|---|
| `空格` | 播放 / 暂停 | `N` | 下一首 |
| `← / →` | 后退 / 前进 5 秒 | `P` | 上一首 |
| `↑ / ↓` | 音量 +/− | `M` | 静音 |
| `S` | 随机开关 | `R` | 循环切换 |
| `/` | 聚焦搜索框 | `G` | 打开仓库面板 |
| `Esc` | 关闭面板 / 退出输入框 | | |

### 听本地文件（不上传）

把 mp3 / flac 文件直接**拖进网页窗口**就能播放，文件只在本机内存里，不会上传到 GitHub。

---

## 三、加歌

**方式一：网页上传（少量文件）**

仓库首页 → `Add file` → `Upload files` → 拖入音频 → `Commit changes`。
建议一次 4~5 个文件、总量 25MB 以内，一次提交太多会报 `The file is too large`。

**方式二：脚本批量上传（大量文件，推荐）**

`D:\CloudMusic\_gh_upload\` 里有两个可以直接跑的脚本（需要把有 `repo` 权限的 token 存到 `D:\CloudMusic\_token.txt`）：

- `upload-xiaozhu.mjs` —— 把 `D:\CloudMusic\VipSongsDownload` 里的 mp3 传到 `xyj-music/xiaozhu`，支持断点续传、空仓库首提交
- `bulk-upload.mjs` —— 往 `xyj-music/music` 批量传（按 `_todo.json` 清单）
- `verify-xiaozhu.mjs` / `verify-upload.mjs` —— 传完逐首核对文件大小

**单个文件超过 25MB 怎么办？** 网页传不上去，用 Release 附件：

1. 仓库右侧 `Releases` → `Create a new release`
2. Tag 填 `v1` → 把大文件拖进附件区 → `Publish release`
3. 复制附件地址，形如 `https://github.com/xyj-music/music/releases/download/v1/xxx.mp3`
4. 打开 `docs/index.html`，搜 `EXTRA_TRACKS`，按注释格式填进去再提交

---

## 四、常见问题

**列表一直加载中 / 显示离线列表？**
播放器通过 GitHub 公开接口读文件列表，未登录时每小时 60 次额度，正常够用。失败时会自动用页面内置的离线歌单（384 首）兜底，点 **⟳** 重试即可。

**浏览器提示「拦截了自动播放」/ 点了播放没声音？**
Edge、Chrome 会拦截没有「用户手势」的自动播放（尤其是刷新后自动续播）。
页面会出现 **▶ 点这里播放** 的浮动按钮，点它就行；或在页面任意位置点一下也会自动重试。

**提示「音源加载太慢，自动切换到备用线路」？**
本地双击打开时音频要从 CDN 拉，国内有时会卡住不报错。播放器会在 12 秒内没出声时自动换线路（jsDelivr → GitHub raw）。用 Pages 地址听就没有这个问题。

**提示「这个格式当前浏览器不支持播放」？**
99% 不是格式问题。Edge / Chrome 在音频地址返回错误页（CDN 404、403 限流、超过 20MB）时，会把这种失败统一报成「不支持的格式」。
现在的处理：失败会自动换备用线路（jsDelivr ↔ GitHub raw），全部线路都不通才提示，并且提示里会写清是哪条线路、返回了什么状态码（404 / 403 / 连不上）。
补充：jsDelivr 对单文件有约 20MB 上限，超过 20MB 的歌（如 `C418 - Alpha.mp3`、`C418 - The End.mp3`、`阿南亮子 - Refrain.mp3`）播放器会自动优先走 GitHub raw。

**播放失败、提示文件还没上传？**
歌单里有这首歌但仓库里没有文件（通常是上传没成功），补传后点 **⟳**。

**为什么有的歌显示不出来？**
只识别 `mp3 / flac / m4a / aac / ogg / opus / wav` 后缀，`.ncm` 这类加密格式会被忽略（要先转成 mp3）。

**FLAC 播不了？**
Chrome / Edge / Firefox 都支持；Safari 旧版和部分安卓内置浏览器不支持，页面顶部会提示，换个浏览器。

---

## 五、本地预览（可选）

推荐起个静态服务再打开，跟 Pages 环境一致：

```bash
npx serve docs
# 或
python -m http.server 8080 --directory docs
```

直接双击 `docs/index.html` 也能放，但没有同源音频可用，播放器会自动走 CDN 兜底（jsDelivr 优先，再换 GitHub raw），首次点播可能要等几秒。
另外 `file://` 下浏览器对自动播放限制更严，被拦时点 **▶ 点这里播放**。
