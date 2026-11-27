# 客户端使用教程

老狗机场支持所有主流代理客户端。注册后登录控制台，复制订阅地址，导入任意客户端即可。

> **注册入口**：https://laogou.biz/register?ref=AL168B2AEB

---

## 目录

1. [获取订阅地址](#获取订阅地址)
2. [Clash Verge / Clash for Windows](#clash-verge)
3. [Shadowrocket（小火箭，iOS）](#shadowrocket)
4. [v2rayN（Windows）](#v2rayn)
5. [sing-box](#sing-box)
6. [通用导入方法](#通用导入方法)

---

## 获取订阅地址

1. 打开 [注册/登录入口](https://laogou.biz/register?ref=AL168B2AEB)，注册并登录。
2. 进入控制台 / 订阅页面。
3. 找到「订阅地址」或「一键订阅」，点击复制。

> 订阅地址是你的私有凭证，**请勿泄露**给他人。

---

## Clash Verge

Clash Verge Rev 是跨平台（Windows / macOS / Linux）推荐客户端。

1. 下载安装 [Clash Verge Rev](https://github.com/clash-verge-rev/clash-verge-rev/releases)。
2. 打开后进入「订阅（Profiles）」。
3. 粘贴订阅地址，点击「导入」。
4. 在「代理（Proxies）」中选择一个节点（推荐香港 / 新加坡）。
5. 打开「系统代理」开关即可。

---

## Shadowrocket

Shadowrocket（小火箭）是 iOS 端付费客户端。

1. 在 App Store 购买并安装 Shadowrocket。
2. 打开老狗机场控制台，在 iOS 端复制订阅地址（或使用二维码）。
3. 回到 Shadowrocket，点击右上角「+」→「类型选择 Subscribe」→ 粘贴订阅地址 →「完成」。
4. 点击「更新订阅」，选择一个节点。
5. 打开全局路由开关，选择「代理」模式。

> 也可直接在控制台扫码导入：Shadowrocket → 左上角扫码图标 → 扫描订阅二维码。

---

## v2rayN

v2rayN 是 Windows 端客户端。

1. 下载 [v2rayN](https://github.com/2dust/v2rayN/releases)。
2. 打开后进入「订阅分组」。
3. 粘贴订阅地址，点击「更新订阅」。
4. 在节点列表选择一个节点，右键「设为活动服务器」。
5. 底部选择「自动配置系统代理」。

---

## sing-box

sing-box 是新一代内核，配置灵活，跨平台。

1. 从 [sing-box 官方](https://github.com/SagerNet/sing-box/releases) 下载对应平台版本。
2. 在控制台复制 sing-box 订阅地址。
3. 按所选 GUI（如 NekoBox / Clash Meta 等）的说明导入订阅。
4. 选择节点并开启系统代理。

---

## 通用导入方法

几乎所有客户端都支持以下三种导入方式之一：

| 方式 | 说明 |
| :--- | :--- |
| **订阅链接** | 粘贴订阅 URL，客户端自动拉取节点列表 |
| **二维码** | 控制台生成的订阅二维码，客户端扫码导入 |
| **手动配置** | 复制节点参数（协议 / 地址 / 端口 / 加密 / 密码）手动填写 |

> 若订阅更新失败，先检查网络能否访问官网；必要时更换备用域名 `LAOGOUYUN.COM` 或 `LAOGOU.DE`。

---

## 常见连接问题速查

| 现象 | 处理 |
| :--- | :--- |
| 订阅导入失败 | 确认订阅地址完整、无多余空格；换备用域名 |
| 连接超时 | 换一个节点；检查本地防火墙/代理是否冲突 |
| 流量异常消耗 | 控制台查看流量明细，确认是否开启了系统代理+全局 |
| 节点掉线 | 智能路由会自动切换，也可手动换节点 |

更多问题见 [faq.md](faq.md)。
