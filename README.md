# PetMate Releases

This repository hosts PetMate DMG release assets only. No source code is stored here.

## 首次打开 / First Launch

在另一台没有安装 `PetMate Local Dev` 证书的 Mac 上，从 GitHub 下载 DMG 后首次打开，macOS 会加上 quarantine 并提示「无法验证开发者」或「Apple 无法验证此 App 是否包含恶意软件」，默认不能直接双击启动。

任选一种方式打开：

1. 右键点击 `PetMate.app` →「打开」→「仍要打开」。
2. 打开「系统设置 → 隐私与安全性」，在安全性区域点「仍要打开」。
3. 终端执行（只清 quarantine，不要用 `xattr -cr`）：

```bash
xattr -dr com.apple.quarantine /Applications/PetMate.app
open /Applications/PetMate.app
```

`xattr -cr` 会清掉 PetMate 内部 helper 的代码签名扩展属性，导致签名校验和自动更新失败，不要使用。
