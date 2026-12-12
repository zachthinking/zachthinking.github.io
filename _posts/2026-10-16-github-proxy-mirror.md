---
layout: post
title: "GitHub 加速镜像最新可用地址（2026年12月实测）"
date: 2026-10-25 12:00:00 +0800
modified_date: 2026-12-12
last_modified_at: 2026-12-12
description: "2026 年 12 月国内实测 GitHub 加速镜像，提供 raw 文件、源码包、release 附件和 git clone 可用地址及一键复制示例。"
categories: [GitHub, 教程]
tags: [github, 镜像, 加速, ghproxy]
toc: true
related: [docker-desktop-mirror, huggingface-mirror]
---

**最新说明**：GitHub 直连在国内时好时坏，raw 和 release 下载经常超时。以下加速地址于 **2026 年 12 月 12 日在国内网络实测**（raw 文件、源码包、release 附件、`git clone` 四种方式逐项验证，示例均使用真实仓库 `octocat/Hello-World`）。

<div style="border:1px solid #bfdbfe;background:#eff6ff;padding:14px 16px;margin:16px 0;border-radius:8px;font-size:14px;line-height:1.8;color:#1f2937;">
  <strong>不想逐条试？</strong>
  打开 <a href="https://mirroradar.com/github/?utm_source=github_io&amp;utm_medium=article&amp;utm_campaign=mirror_radar&amp;utm_content=github_article_top" data-cta="github_article_top" target="_blank" rel="noopener" style="color:#1d4ed8;font-weight:600;">镜像雷达</a>，按你当前的网络自动测速，直接给出可用线路和加速链接。
  <span style="color:#6b7280;">也可以</span> <a href="#mirror-list" style="color:#1d4ed8;">继续看下方实测列表 ↓</a>
</div>

<h2 id="mirror-list">2026 年 12 月实测列表</h2>

- `https://gh-proxy.com/`（首选，四项全部通过；大文件建议配合断点续传）
- `https://xsadwsd.kdns.fr/`（四项全部通过；Release 下载较快）
- `https://github.ednovas.xyz/`（四项全部通过；延迟偏高）
- `https://tvv.tw/`（四项全部通过）
- `https://ghproxy.imciel.com/`（四项全部通过）
- `https://fastgit.cc/`（四项全部通过）

以前常被推荐的 `ghproxy.net` 本次复测源码包返回 500、clone 超时；`ghfast.top` 复测失败，已一起移出推荐列表。

用法：**把原始 GitHub 链接完整拼在镜像地址后面**即可，不用改链接本身。

<div style="border-left:4px solid #2b6cb0;background:#f7f8fa;padding:12px 16px;margin:16px 0;font-size:14px;color:#3f3f3f;">
  🔭 在线测速和最新线路：<a href="https://mirroradar.com/github/?utm_source=github_io&utm_medium=article&utm_campaign=mirror_radar&utm_content=github_article" data-cta="github_article" target="_blank" rel="noopener" style="color:#2b6cb0;">镜像雷达 · GitHub</a>
</div>

<div style="border-left:4px solid #2b6cb0;background:#f7f8fa;padding:12px 16px;margin:16px 0;font-size:14px;color:#3f3f3f;">
  🐳 Docker Hub 也拉不动？另一篇实测教程：<a href="/posts/docker-desktop-mirror/" style="color:#2b6cb0;">Windows Docker Desktop 配置国内镜像源</a>
</div>

## 一键复制

<div style="border:1px solid #e1e4e8;border-radius:6px;padding:16px;margin:16px 0;">
  <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:8px;">
    <strong>git clone 加速（示例）</strong>
    <button onclick="copyBlock('cmd-clone')" style="padding:6px 12px;font-size:12px;cursor:pointer;border:1px solid #ccc;border-radius:4px;background:#fff;">一键复制</button>
  </div>
  <pre id="cmd-clone" style="margin:0;font-size:13px;overflow:auto;background:#f6f8fa;padding:12px;border-radius:6px;">git clone https://gh-proxy.com/https://github.com/octocat/Hello-World</pre>
</div>

<div style="border:1px solid #e1e4e8;border-radius:6px;padding:16px;margin:16px 0;">
  <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:8px;">
    <strong>raw 文件加速（示例）</strong>
    <button onclick="copyBlock('cmd-raw')" style="padding:6px 12px;font-size:12px;cursor:pointer;border:1px solid #ccc;border-radius:4px;background:#fff;">一键复制</button>
  </div>
  <pre id="cmd-raw" style="margin:0;font-size:13px;overflow:auto;background:#f6f8fa;padding:12px;border-radius:6px;">https://gh-proxy.com/https://raw.githubusercontent.com/octocat/Hello-World/master/README</pre>
</div>

<div style="border:1px solid #e1e4e8;border-radius:6px;padding:16px;margin:16px 0;">
  <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:8px;">
    <strong>release 附件加速（示例）</strong>
    <button onclick="copyBlock('cmd-release')" style="padding:6px 12px;font-size:12px;cursor:pointer;border:1px solid #ccc;border-radius:4px;background:#fff;">一键复制</button>
  </div>
  <pre id="cmd-release" style="margin:0;font-size:13px;overflow:auto;background:#f6f8fa;padding:12px;border-radius:6px;">https://gh-proxy.com/https://github.com/lightpanda-io/browser/releases/download/1.0.2/lightpanda-x86_64-linux</pre>
</div>

第一个镜像失效时，把前缀换成列表里的其他地址即可。

## 只下载单个文件：jsDelivr CDN

如果只需要仓库里的**单个源码文件**（不是 release 附件），用 jsDelivr 更稳——它是正规 CDN，国内有节点，基本不会失效：

<div style="border:1px solid #e1e4e8;border-radius:6px;padding:16px;margin:16px 0;">
  <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:8px;">
    <strong>jsDelivr 格式</strong>
    <button onclick="copyBlock('cmd-jsdelivr')" style="padding:6px 12px;font-size:12px;cursor:pointer;border:1px solid #ccc;border-radius:4px;background:#fff;">一键复制</button>
  </div>
  <pre id="cmd-jsdelivr" style="margin:0;font-size:13px;overflow:auto;background:#f6f8fa;padding:12px;border-radius:6px;">https://cdn.jsdelivr.net/gh/octocat/Hello-World@master/README</pre>
</div>

注意 jsDelivr 的格式和镜像不同：不是拼接原链接，而是 `gh/用户名/仓库名@分支/路径`。它**不能**下载 release 附件，也不能 `git clone`。

## 怎么确认加速生效了

- `git clone`：速度从几 KB/s 提升到几百 KB/s 以上即为生效；
- 浏览器/ curl 下载：对比直连和镜像的同一文件，能下完且文件大小一致；
- 校验文件完整性：`shasum -a 256 文件名`，和 release 页面公布的校验值对比。

## 已失效地址（避坑）

以下曾经流行的地址请直接跳过（除特别标注外，结果为 2026 年 10 月 25 日复测）：

- `ghfast.top`（2026 年 12 月 12 日复测下载失败，已移出推荐列表）
- `git.669966.xyz`（2026 年 12 月 12 日复测连接超时，已移出推荐列表）
- `ghproxy.net`（2026 年 12 月 12 日复测源码包返回 500、clone 超时）
- `gh.idayer.com` / `ghfile.geekertao.top`（2026 年 12 月 12 日复测全部请求返回 429 限流）
- `gh.llkk.cc`（2026 年 11 月 12 日复测连接超时）
- `ghproxy.com` / `mirror.ghproxy.com`（原最大镜像站，已关停）
- `github.moeyy.xyz`（连接失败）
- `ghproxy.cc`（连接失败）
- `hub.gitmirror.com`（连接失败）
- `gitclone.com`（404，已关停）
- `kkgithub.com`（连接失败）
- `gh.ddlc.top`（限流 429，偶尔可用）

## 常见问题

**为什么这些镜像经常换？**
这类服务多为个人/小团队用爱发电，服务器成本和风控压力大会导致关停或换域名，所以本文会持续更新。建议收藏，失效时回来看最新列表。

**镜像安全吗？**
镜像本质是中转代理，理论上可以看到传输内容。下载可执行文件时务必核对发布页的哈希值；**不要**在镜像地址后面拼接任何需要登录的链接。

<!-- Toast 提示 -->
<div id="copy-toast" style="position:fixed;top:20px;left:50%;transform:translateX(-50%);background:#333;color:#fff;padding:8px 16px;border-radius:6px;font-size:13px;opacity:0;transition:opacity 0.3s;z-index:9999;">已复制到剪贴板</div>

<script>
function copyBlock(id) {
  const text = document.getElementById(id).innerText;
  navigator.clipboard.writeText(text).then(function() {
    const toast = document.getElementById("copy-toast");
    toast.style.opacity = "1";
    setTimeout(function() { toast.style.opacity = "0"; }, 1500);
  });
}
</script>

