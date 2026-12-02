# lntano.icu

个人作品档案站。单文件静态页，零依赖，日夜双主题。

## 结构

```
index.html   首页（HTML + CSS + JS 全在一个文件里）
404.html     Nginx error_page 指向的自定义 404
```

没有构建步骤，没有包管理器，没有外部字体和 CDN 请求。改完直接覆盖到服务器即可。

## 主题

主题由 `html[data-theme="light"]` 覆盖一组 CSS 变量实现，默认夜间。

| | 夜间 | 白昼 |
|---|---|---|
| 底色 | `#090909` | `#fbf9f5` |
| 主色 | `#8fc08a` 中绿 | `#d37857` 陶土橙 |
| 鼠标光晕 | `rgba(143,192,138,.11)` | `rgba(248,206,116,.16)` |

选择存在 `localStorage['lntano-theme']`，`<head>` 里有一段内联脚本在样式表之前先落到 `html` 上，刷新不会闪白。

右上角按钮只有太阳和月亮两个图标，夜间显太阳（去白昼），白昼显月亮（回夜间）。

全站只有两处带色：导航左侧圆点、首屏 `PERSONAL ARCHIVE`。其余一律灰阶，主按钮在夜间是浅底黑字、白昼是黑底浅字。

## 交互

- 滚动入场：`IntersectionObserver` + 逐项延迟，`prefers-reduced-motion` 下全部关闭
- 鼠标光晕：`requestAnimationFrame` 节流，只改 transform
- 档案行 hover：竖线亮起、编号变色、元信息浮现。**只在 `hover:hover` 和 `pointer:fine` 的设备上启用**（`body.hov`），手机点完不会卡在高亮态
- 门禁面板：点作品卡片先出一个「暗号」面板，根据输入回不同台词，再跳真实地址
- 标签联动：hover 某标签，含该标签的作品高亮、其余变暗

## 部署

```bash
scp index.html 404.html root@<server>:/var/www/mysite/
```

Nginx 里需要 `error_page 404 /404.html;`，并给站点根目录 `root /var/www/mysite;`。

站点体积约 34KB，gzip 后约 11KB。

## 靶场

作品卡片不写死地址，用当前域名 + 端口拼出来：

```js
a.href = location.protocol + '//' + location.hostname + ':' + a.dataset.labPort
```

所以换域名、加 HTTPS 都不用改代码。靶场本身在另外两个仓库：

- [`zangyo-ctf`](https://github.com/fecant/zangyo-ctf) — 残業 · 五阶段 Web 密室
- [`sqli-challenge`](https://github.com/fecant/sqli-challenge) — SQL 城堡 · 四级阶梯

两个都靠 Nginx Basic Auth 挡在外面，没有直接公开。
