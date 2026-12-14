# ambient-ext

车载氛围灯扩展面板的自用更新源。仓库里只放说明，真正的安装包在 Releases。

## 每次发版的步骤

1. 打开 Releases → **Draft a new release**
2. **Choose a tag** 填版本号，比如 `0.5.0`（不用加 v，加了也认）
3. Release title 随便写
4. 把 `氛围灯扩展_xxx.apk` 拖进下方的 **Attach binaries**
5. Publish release

App 端「命令台 → 关于 → 检查更新」会请求：

```
https://api.github.com/repos/YunBian233/ambient-ext/releases/latest
```

取 `tag_name` 当版本号（跟本机 versionName 逐段比数字），取资产里第一个 `.apk` 的下载地址。所以：

- tag 必须是版本号样式，否则判断不出新旧
- 一个 release 里只放一个 apk，避免拿到旧的

## 为什么仓库要公开

App 里不带 token，只能匿名读 API。私有仓库会直接 404。
