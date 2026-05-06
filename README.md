# lazy-outlookEmailPlus

[懒猫微服](https://lazycat.cloud) 上的 [Outlook Email Plus](https://github.com/ZeroPointSix/outlookEmailPlus) 一键部署 ——
自托管 Outlook 邮箱注册池：批量管理账号、自动提取验证码、OAuth Token 工具、临时邮箱集成。

## 安装

下载最新 lpk：[Releases](https://github.com/microlazy-apps/lazy-outlookEmailPlus/releases/latest)

```sh
lpk-manager install ./cloud.lazycat.app.outlook-email-plus-*.lpk
```

或在懒猫应用商店搜索「Outlook Email Plus」直接安装。

## 首次安装填写

- **登录密码**（默认 `admin123`，建议改）
- 其他参数（`ALLOW_LOGIN_PASSWORD_CHANGE` / GPTMail）通常用默认值

`SECRET_KEY` 由懒猫 `stable_secret` 自动生成并跨重启 / 升级保留。

## 使用

装好后访问 `https://outlook-email-plus.{你的微服域名}`，用配置的密码登录。

## 数据持久化

- `/lzcapp/var/persist/`  —— SQLite 数据库（账号、token、加密敏感字段）
- `/lzcapp/var/runtime/`  —— 运行时缓存
- `/lzcapp/var/plugins/`  —— 用户插件

## 开发

仓库结构：上游以 git subtree 形式存放在 `vendor/outlookEmailPlus/`。
上游已自带可用的 Dockerfile，本 wrapper 只提供 lazycat manifest /
deploy-params / 构建配置，**没有 patch**。

详细开发说明见 [CLAUDE.md](CLAUDE.md)。

## License

Apache-2.0。Upstream outlookEmailPlus (`vendor/outlookEmailPlus/`) 也是
Apache-2.0 —— 见 `vendor/outlookEmailPlus/LICENSE`。
