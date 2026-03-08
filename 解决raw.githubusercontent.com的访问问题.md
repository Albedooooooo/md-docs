# 解决 raw.githubusercontent.com 的访问问题

## 问题描述

众所周知，由于一些原因，`raw.githubusercontent.com` 遭受了 DNS 污染，所以有的时候即使开了科学上网也访问不了。

---

## 解决办法

### 方法一：手动添加 hosts 记录

也可以更改一些"可靠"的 DNS：
- 国内的：阿里 DNS 等
- 国外的：Google DNS、NextDNS 等（一般国外的都不会对 GitHub 搞事情）

**参考文章**：https://github.com/maxiaof/github-hosts

⚠️ **注意**：域名解析可能会有变动，如果出现问题建议从上面重新获取解析记录。

---

## 修改 hosts 文件的位置

将 hosts 记录添加到以下位置：

| 操作系统 | hosts 文件位置 |
|---------|--------------|
| Windows | `C:\Windows\System32\drivers\etc\hosts` |
| macSOs | `/etc/hosts` |
| Linux | `/etc/hosts` |

**建议**：把路由器上的 DNS 也改了，这样更方便。

---

## GitHub hosts 记录

```text
# GitHub Hosts Start
140.82.112.26    alive.github.com
140.82.113.25    live.github.com
185.199.108.154  github.githubassets.com
140.82.113.21    central.github.com
185.199.110.133  desktop.githubusercontent.com
185.199.110.153  assets-cdn.github.com
185.199.110.133  camo.githubusercontent.com
185.199.110.133  github.map.fastly.net
146.75.121.194   github.global.ssl.fastly.net
140.82.121.4     gist.github.com
185.199.111.153  github.io
140.82.121.3     github.com
192.0.66.2       github.blog
140.82.121.5     api.github.com
185.199.108.133  raw.githubusercontent.com
185.199.110.133  user-images.githubusercontent.com
185.199.111.133  favicons.githubusercontent.com
185.199.108.133  avatars5.githubusercontent.com
185.199.111.133  avatars4.githubusercontent.com
185.199.109.133  avatars3.githubusercontent.com
185.199.108.133  avatars2.githubusercontent.com
185.199.108.133  avatars1.githubusercontent.com
185.199.108.133  avatars0.githubusercontent.com
185.199.108.133  avatars.githubusercontent.com
140.82.121.10    codeload.github.com
3.5.28.69        github-cloud.s3.amazonaws.com
54.231.140.73    github-com.s3.amazonaws.com
54.231.135.129   github-production-release-asset-2e65be.s3.amazonaws.com
52.217.161.241   github-production-user-asset-6210df.s3.amazonaws.com
3.5.29.105       github-production-repository-file-5c1aeb.s3.amazonaws.com
185.199.109.153  githubstatus.com
140.82.113.18    github.community
51.137.3.17      github.dev
140.82.113.22    collector.github.com
13.107.42.16     pipelines.actions.githubusercontent.com
185.199.109.133  media.githubusercontent.com
185.199.108.133  cloud.githubusercontent.com
185.199.111.133  objects.githubusercontent.com
# GitHub Hosts End
```

---

## 更新记录

- 创建日期：2026-03-07
- 来源：https://blog.hangge.tech/2024/08/27/%E8%A7%A3%E5%86%B3raw-githubusercontent-com%E7%9A%84%E8%AE%BF%E9%97%AE%E9%97%AE%E9%A2%98/
