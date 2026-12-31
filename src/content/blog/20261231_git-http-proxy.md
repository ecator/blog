---
title: Git HTTP代理配置
description: 介绍只有HTTP代理的情况下配置Git的代理
pubDate: "2026-12-31"
updatedDate: "2026-12-31"
tags: ["git", "http", "代理"]
---


Git如果有时候走SSH协议可能无法被正确代理，所以可以走HTTP协议然后走代理。

## 1. 设置代理（仅 HTTP / HTTPS 协议生效）

> 将 `127.0.0.1:7890` 替换为你实际的本地代理地址和端口

### 全局代理（所有 HTTP / HTTPS 仓库生效）

```bash
# HTTP 代理
git config --global http.proxy http://127.0.0.1:7890
git config --global https.proxy http://127.0.0.1:7890

# SOCKS5 代理（本地解析 DNS）
git config --global http.proxy socks5://127.0.0.1:7890
git config --global https.proxy socks5://127.0.0.1:7890

# SOCKS5h 代理（远端代理服务器解析 DNS，可避免 DNS 污染）
git config --global http.proxy socks5h://127.0.0.1:7890
git config --global https.proxy socks5h://127.0.0.1:7890
```

### 仅对 GitHub 生效（不影响国内仓库如 Gitee）

```bash
git config --global http.https://github.com.proxy http://127.0.0.1:7890
```

---

## 2. 取消代理

```bash
# 取消全局代理
git config --global --unset http.proxy
git config --global --unset https.proxy

# 取消仅针对 GitHub 的代理
git config --global --unset http.https://github.com.proxy
```

---

## 3. 查看与验证当前配置

```bash
# 查看所有全局配置及其来源文件
git config --global --list --show-origin

# 单独查看代理项
git config --global --get http.proxy
git config --global --get https.proxy
```

当然也可以通过下面的命令实际查看是否真的用到了代理：

```bash
GIT_CURL_VERBOSE=1 git ls-remote https://github.com/git/git.git HEAD
```

如果看到类似`Establishing HTTP proxy tunnel to github.com:443`这样的信息那么就说明确实用到了代理。

---

## 4. 实际修改的文件

执行 `git config --global` 时，Git 会直接读写用户主目录下的 `.gitconfig` 文件：

* **Windows:** `C:\Users\<你的用户名>\.gitconfig`（即 `%USERPROFILE%\.gitconfig`）
* **Linux / macOS:** `~/.gitconfig`（即 `$HOME/.gitconfig`）

**文件内容示例（INI 格式）：**

```ini
[http]
	proxy = http://127.0.0.1:7890
[https]
	proxy = http://127.0.0.1:7890
[http "https://github.com"]
	proxy = http://127.0.0.1:7890
```

> 说明：`[http "[https://github.com](https://github.com)"]` 是 Git INI 配置的子节语法，表示仅对该 URL 生效。