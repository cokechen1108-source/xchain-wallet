# xChain 钱包

Chrome 插件 **1.2.0**，适用于 xChain RC2 团队测试链 `xctest2`。支持创建钱包、加密备份与恢复、查询余额、收付款、交易记录和测试币领取。插件在浏览器内完成签名。仅用于测试币。

> [!IMPORTANT]
> **水龙头自动恢复（A 方案）**
>
> A 方案的密文和解密能力保存在同一服务器，适合当前团队测试链，尚不能替代异机灾备。
>
> 此处指水龙头的测试币储备私钥。个人钱包的私钥由用户在浏览器内保管，服务器没有个人钱包的解密能力。详见[钥匙保管与恢复边界](docs/恢复与灾备.md)。

## 给使用者

[安装及原目录升级](docs/安装与升级.md) · [钱包状态](https://wallet.xchain-team.workers.dev/v1/status) · [测试币领取页](https://faucet.xchain-team.workers.dev/)

钱包不需要团队服务访问码。自己设置的个人密码用于解锁和恢复钱包，领取页使用单独的领币密码。升级前先保存加密备份并确认自己知道密码，保留原插件和原目录。

## 从源码构建团队插件

使用 Node.js 22 和 npm 10。在仓库根目录执行以下命令。插件已包含所需图标和第三方声明，构建前端无需运行节点或安装 Python SDK。

```sh
cd extension
npm ci --ignore-scripts --no-audit --no-fund
WALLET_ORIGIN=https://wallet.xchain-team.workers.dev \
FAUCET_ORIGIN=https://faucet.xchain-team.workers.dev \
npm run build
```

在 Chrome 120 或更高版本打开 `chrome://extensions/`，开启开发者模式，选择「加载已解压的扩展程序」，加载生成的 `extension/dist/`。GitHub 的源码 ZIP 需要先构建。已安装的用户请按升级说明保留原目录。

直接运行 `npm run build` 会生成本地测试版，默认连接回环地址。构建参数只能是公开入口，不要传入密钥或密码。

## 仓库内容

| 目录 | 用途 |
| --- | --- |
| [extension](extension/) | Chrome Manifest V3、界面、加密备份、地址、选币、签名及交易记录 |
| [backend](backend/) | 钱包接口与独立索引。使用单独的跟随节点校验数据、预检和广播已签名交易 |
| [edge](edge/) | 固定 HTTPS 入口的 Worker、回环转发及请求限制 |
| [docs](docs/) | [开发和离线测试](docs/开发与验证.md)、[安装](docs/安装与升级.md)、[恢复与灾备](docs/恢复与灾备.md) |

仓库保留原插件源码和钱包服务核心代码。额外提供可移植的本地启动入口，网关的域名记录目录改由环境变量指定。团队节点、发币控制器、专用主机的部署配置、实际账本、钱包备份、钥匙和加密副本均不随源码分发。提交代码不会触发测试链部署。
