> [!NOTE]
> 两个主力 Telegram 后台 —— **TG-WEB-DL-bot** 与 **TGUnbanBot-Plus** —— 目前是私有仓库。
> 想自部署、想看 `wrangler` 配置，或者发现某个库已经不维护了，[开个 issue](https://github.com/tyransol/tyransol/issues/new) 说一声就行。

<div align="center">

<h1>Edge first, server never.</h1>

<img width="420" src="https://raw.githubusercontent.com/rzashakeri/rzashakeri/main/intro.gif" alt="intro" />

<h6>
  <img src="https://github.com/tyransol.png" height="60" alt="tyransol" /> Meet the 边缘鲸 🐋 <img src="https://github.com/tyransol.png" height="60" alt="tyransol" />
</h6>

<p> 能放到边缘的逻辑，就不放在一台要续费的机器上：<b>Telegram 机器人</b>、无服务器文件管线、一小堆没人盯着也不会挂的脚本。 </p>

<p> 没有 VPS，没有 systemd，没有凌晨三点爬起来重启的进程 —— 只有 Worker、D1，和一条 <code>wrangler deploy</code>。 </p>

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=21&pause=1400&color=38BDF8&center=true&vCenter=true&width=780&height=44&lines=%E6%8A%8A%E8%83%BD%E5%8A%9B%E6%94%BE%E5%88%B0%E8%BE%B9%E7%BC%98%EF%BC%8C%E8%AE%A9%E9%83%A8%E7%BD%B2%E5%8F%AA%E5%89%A9%E4%B8%80%E6%AD%A5;Cloudflare+Workers+%2B+D1+%2B+Turnstile;Telegram+%E5%8F%8C%E5%90%91%E6%9C%BA%E5%99%A8%E4%BA%BA%E4%B8%8E%E7%BE%A4%E7%AE%A1%E7%90%86" alt="typing" />

</div>

<h2>Steps to get started</h2>

<ol>
  <li>先读 <a href="https://github.com/tyransol/TG-WEB-DL-bot">TG-WEB-DL-bot</a> README 顶部的「项目说明」—— 仓库来源、运行时、依赖的存储都写在那张表里</li>
  <li>自部署只看三样：<code>wrangler.toml</code> 的 <code>name</code>、D1 的 <code>database_id</code>、以及 Dashboard 里的密钥</li>
  <li>密钥一律用 <code>wrangler secret put</code> 写入，<code>.dev.vars</code> 已在 <code>.gitignore</code> 里 —— 不要提交进仓库</li>
  <li>想要前端那半边，看 <a href="https://github.com/tyransol/shirone-theme">shirone-theme</a>：Astro 7 + Svelte 5 的 Material 3 Expressive 主题</li>
  <li>跑不通就 <a href="https://github.com/tyransol/tyransol/issues/new">开 issue</a>，带上 <code>wrangler tail</code> 的输出那一段，比截图好定位</li>
</ol>

<p>更细的部署笔记写在每个仓库自己的 README 里，不在这里堆。</p>

<div align="justify">

<a href="https://github.com/tyransol"><img src="https://img.shields.io/badge/GitHub-tyransol-181717?style=for-the-badge&logo=github&logoColor=white" /></a>
&nbsp;&nbsp;&nbsp;&nbsp;
<a href="https://github.com/tyransol?tab=repositories"><img src="https://img.shields.io/badge/Repositories-ALL-6366f1?style=for-the-badge&logo=github&logoColor=white" /></a>
&nbsp;&nbsp;&nbsp;&nbsp;
<img src="https://img.shields.io/badge/EDGE-NATIVE-F38020?style=for-the-badge&logo=cloudflare&logoColor=white" />
&nbsp;&nbsp;&nbsp;&nbsp;
<img src="https://komarev.com/ghpvc/?username=tyransol&label=PROFILE+VIEWS&color=6366f1&style=for-the-badge" />
&nbsp;&nbsp;&nbsp;&nbsp;
<img src="https://img.shields.io/badge/License-MIT-3da639?style=for-the-badge&logo=opensourceinitiative&logoColor=white" />

</div>

<p></p>

## 🐋 关于我

<table>
  <tr>
    <td align="center" width="110"><img src="https://github.com/tyransol.png" width="64" height="64" /><br/>tyransol</td>
    <td align="left">
      Cloudflare 边缘网络上的一套小工具集：<b>Telegram 机器人</b>、<b>无服务器存储</b>、<b>内容转换脚本</b>。<br/>
      相信「少一层服务器，就少一处会挂的地方」，也相信配置应该写在 Dashboard 里、密钥应该永远不进仓库。
    </td>
  </tr>
</table>

```yaml
name:     tyransol
where:    Cloudflare 边缘网络
doing:    Telegram Bot · Serverless 后端 · 无服务器文件与内容管线
belief:   能用边缘函数解决的，就不要养一台服务器
stack:    Workers / Pages Functions / D1 / Queues / Workers AI / Turnstile
langs:    JavaScript · TypeScript · Astro · Svelte
food:     白米饭，配什么都行
```

## My favorite tools and technologies ⚙️

> 经常用、也愿意继续用的那些

<table>
  <tr>
    <td align="center" width="96"><img src="https://skillicons.dev/icons?i=cloudflare" width="48" height="48" alt="Cloudflare" /><br>Cloudflare</td>
    <td align="center" width="96"><img src="https://skillicons.dev/icons?i=js" width="48" height="48" alt="JavaScript" /><br>JavaScript</td>
    <td align="center" width="96"><img src="https://skillicons.dev/icons?i=ts" width="48" height="48" alt="TypeScript" /><br>TypeScript</td>
    <td align="center" width="96"><img src="https://skillicons.dev/icons?i=nodejs" width="48" height="48" alt="Node.js" /><br>Node.js</td>
    <td align="center" width="96"><img src="https://skillicons.dev/icons?i=sqlite" width="48" height="48" alt="SQLite" /><br>D1 / SQLite</td>
    <td align="center" width="96"><img src="https://skillicons.dev/icons?i=astro" width="48" height="48" alt="Astro" /><br>Astro</td>
    <td align="center" width="96"><img src="https://skillicons.dev/icons?i=svelte" width="48" height="48" alt="Svelte" /><br>Svelte</td>
    <td align="center" width="96"><img src="https://skillicons.dev/icons?i=vite" width="48" height="48" alt="Vite" /><br>Vite</td>
  </tr>
  <tr>
    <td align="center" width="96"><img src="https://skillicons.dev/icons?i=workers" width="48" height="48" alt="Cloudflare Workers" /><br>Workers</td>
    <td align="center" width="96"><img src="https://skillicons.dev/icons?i=git" width="48" height="48" alt="Git" /><br>Git</td>
    <td align="center" width="96"><img src="https://skillicons.dev/icons?i=github" width="48" height="48" alt="GitHub" /><br>GitHub</td>
    <td align="center" width="96"><img src="https://skillicons.dev/icons?i=bash" width="48" height="48" alt="Bash" /><br>Shell</td>
    <td align="center" width="96"><img src="https://skillicons.dev/icons?i=md" width="48" height="48" alt="Markdown" /><br>Markdown</td>
    <td align="center" width="96"><img src="https://skillicons.dev/icons?i=vscode" width="48" height="48" alt="VS Code" /><br>VS Code</td>
    <td align="center" width="96"><img src="https://skillicons.dev/icons?i=linux" width="48" height="48" alt="Linux" /><br>Linux</td>
    <td align="center" width="96"><img src="https://skillicons.dev/icons?i=docker" width="48" height="48" alt="Docker" /><br>Docker</td>
  </tr>
</table>

## 🚀 在跑的项目

<div align="center">

<a href="https://github.com/tyransol/shirone-theme">
  <img src="https://github-readme-stats.vercel.app/api/pin/?username=tyransol&repo=shirone-theme&hide_border=true&title_color=38BDF8&icon_color=a855f7&text_color=c9d1d9&bg_color=0d1117" />
</a>
<a href="https://github.com/tyransol/CloudFlare-ImgBed">
  <img src="https://github-readme-stats.vercel.app/api/pin/?username=tyransol&repo=CloudFlare-ImgBed&hide_border=true&title_color=38BDF8&icon_color=a855f7&text_color=c9d1d9&bg_color=0d1117" />
</a>
<a href="https://github.com/tyransol/epub2md">
  <img src="https://github-readme-stats.vercel.app/api/pin/?username=tyransol&repo=epub2md&hide_border=true&title_color=38BDF8&icon_color=a855f7&text_color=c9d1d9&bg_color=0d1117" />
</a>
<a href="https://github.com/tyransol/check-flink">
  <img src="https://github-readme-stats.vercel.app/api/pin/?username=tyransol&repo=check-flink&hide_border=true&title_color=38BDF8&icon_color=a855f7&text_color=c9d1d9&bg_color=0d1117" />
</a>

</div>

| 项目 | 一句话 | 形态 |
| :-- | :-- | :-- |
| 🔒 **TG-WEB-DL-bot** | Telegram 私聊双向机器人后台：消息转发、Web 管理面板、群话题双通道、广告与刷屏拦截、Turnstile 门禁、WebRTC 与设备指纹 | Workers / Pages + D1 |
| 🔒 **TGUnbanBot-Plus** | 群组自助解封 + 反广告：多群管理、四层广告检测、黑名单导出、GKY 联查、314 条离线用例 | Workers + D1 + Queues |
| **shirone-theme** | Material 3 Expressive 风格的表达型博客主题 | Astro 7 + Svelte 5 |
| **CloudFlare-ImgBed** | 无服务器图床与文件存储 | Pages + R2 |
| **epub2md** | EPUB 转 Markdown | Node.js |
| **check-flink** | 友链批量连通性检查 | 脚本 |

<sub>🔒 标记的两个仓库是私有的，卡片接口读不到，所以只在表格里列。</sub>

## Github stats 📊

<details>
  <summary><b>GitHub Profile Stats 📈</b></summary>
  <br/>
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=tyransol&show_icons=true&hide_border=true&title_color=38BDF8&icon_color=a855f7&text_color=c9d1d9&bg_color=0d1117&include_all_commits=true&count_private=true&rank_icon=percentile" />
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=tyransol&layout=compact&hide_border=true&title_color=38BDF8&text_color=c9d1d9&bg_color=0d1117&langs_count=8" />
  <br/>
</details>

<details>
  <summary><b>Contribution Graph 📅</b></summary>
  <br/>
  <img width="100%" src="https://ghchart.rshah.org/38bdf8/tyransol" alt="contribution chart" />
  <br/>
</details>

<details>
  <summary><b>Streak &amp; 年度概览 🔥</b></summary>
  <br/>
  <img height="170" src="https://streak-stats.demolab.com?user=tyransol&hide_border=true&background=0D1117&stroke=38BDF8&ring=a855f7&fire=F38020&currStreakLabel=38BDF8&sideLabels=c9d1d9&dates=8b949e&currStreakNum=ffffff&sideNums=ffffff" />
  <br/>
  <img width="100%" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=tyransol&theme=github_dark" />
  <br/>
</details>

<details>
  <summary><b>Profile Views 👁️</b></summary>
  <br/>
  <img src="https://komarev.com/ghpvc/?username=tyransol&label=PROFILE+VIEWS&style=for-the-badge&color=38bdf8" />
  <br/>
</details>

<details>
  <summary><b>贡献热力蛇 🐍</b></summary>
  <br/>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/tyransol/tyransol/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/tyransol/tyransol/output/github-contribution-grid-snake.svg" />
    <img alt="snake" src="https://raw.githubusercontent.com/tyransol/tyransol/output/github-contribution-grid-snake.svg" width="100%" />
  </picture>
  <br/>
</details>

## Recent GitHub Activity ✅

<div align="center">

<img width="49%" src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=tyransol&theme=github_dark" />
<img width="49%" src="https://github-profile-summary-cards.vercel.app/api/cards/productive-time?username=tyransol&theme=github_dark&utcOffset=8" />

</div>

<sub>左边是提交最多的语言，右边是按小时（UTC+8）的提交分布 —— 明显偏夜里。</sub>

## 📮 找到我

<div align="center">

<a href="https://github.com/tyransol"><img src="https://img.shields.io/badge/GitHub-tyransol-181717?style=for-the-badge&logo=github&logoColor=white" /></a>
<a href="https://github.com/tyransol?tab=repositories"><img src="https://img.shields.io/badge/Repos-ALL-6366f1?style=for-the-badge&logo=github&logoColor=white" /></a>
<img src="https://img.shields.io/badge/%E4%B8%8A%E6%B8%B8-cmliu%2FCF--Workers--TGUnbanBot-6b7280?style=for-the-badge&logo=github&logoColor=white" />
<img src="https://img.shields.io/badge/License-MIT-3da639?style=for-the-badge&logo=opensourceinitiative&logoColor=white" />

<br/><br/>

<sub>边缘优先 · 少一层服务器，就少一处会挂的地方</sub>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:a855f7,55:6366f1,100:0ea5e9&height=120&section=footer&animation=fadeIn" width="100%" />

</div>

<h2>🦖 One more thing</h2>

<div align="center">

<img width="100%" src="https://raw.githubusercontent.com/saadeghi/saadeghi/master/dino.gif" alt="dino game" />

<sub>断网时浏览器里那条龙。它现在住在这页最底下 —— 想真玩，拔网线，随便开个网页。</sub>

</div>
