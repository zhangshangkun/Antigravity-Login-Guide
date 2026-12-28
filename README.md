# 反重力（Antigravity）登录问题解决办法（喂饭级教程）

> 整理自「喂饭级教程」PDF，汇总 Antigravity 登录时遇到的各类问题及解决方案。适合新手对照操作，按顺序排查即可。

📅 最后更新：2026 年 12 月

---

## 📌 关于 Antigravity

**Antigravity 2.0** 是类似 Codex 的桌面智能体——Vibe-Coding 选手必备。

可用于如下模型：

| 模型 | 说明 |
| --- | --- |
| Gemini 3.5 Flash | 超快响应、工作效率 up up |
| Claude Opus 4.6（Thinking） | 深度思考模型 |
| Gemini 3.1 Pro（High） | 高阶推理 |

软件内可选模型包括：Gemini 3.5 Flash（Medium / High / Low）、Gemini 3.1 Pro（Low / High）、Claude Sonnet 4.6（Thinking）、Claude Opus 4.6（Thinking）、GPT-OSS 120B（Medium）等。

---

## 📋 问题汇总

1. 在浏览器成功登录账号、但不跳转反重力
2. count ineligible（账号不符合资格）
3. 需要扫描二维码验证 / Further Action/verify
4. 同 captive portal 字样（网络问题）
5. 其他登录问题

---

## 1️⃣ 在浏览器成功登录账号、但不跳转反重力

**现象**：浏览器显示 `You have successfully authenticated.`（You should be redirected back to the product.），但反重力一直转圈（Welcome to Antigravity → Awaiting Authentication...）。

**原因**：网络问题，浏览器和反重力走的不是同一条网络通路。

### 1.1 调整网络设置

打开魔法工具的 **tun 模式 / 虚拟网卡模式**。如果还不跳转，再尝试 1.2。

### 1.2 下载 Antigravity Tools

下载链接：https://github.com/lbjlaq/Antigravity-Manager/releases

操作步骤：

1. 进入 releases 页面，选最新版本，点击 **Show all** 展开全部资源；
2. 找到与操作系统对应的版本（如 Windows 下载 `Antigravity.Tools_4.2.1_x64-setup.exe` 后缀的安装包）；
3. 下载后打开 Antigravity Tools，点击右上角 **添加账号**；
4. 点击 **OAuth 授权**，登录账号后点击 **一键切换**，即可打开反重力。

**日常使用**：打开 Tools，点击右上角账号管理图标，勾选账号，点击转换按钮，就能打开 Antigravity。

> 💡 如果 Antigravity 里出现任何报错，点击左下角 **设置 → Account → Sign Out**，退出重新登录即可，多试几次一般就好了。

---

## 2️⃣ count ineligible（账号不符合资格）

**现象**：页面显示 `Sorry, this account is ineligible to use Antigravity` / `Authentication failed`。

**原因**：账号地区不符合。

### 排查步骤

1. 打开 https://policies.google.com/terms 查看谷歌账号地区（页面底部「国家/地区版本」）；
2. 打开 https://antigravity.google/docs/faq 查看反重力支持的账号地区，确认自己的账号地区是否在列表中（支持地区包括：Qatar、Saudi Arabia、Singapore、South Korea、Sri Lanka、Nepal、Tajikistan、Thailand、Timor-Leste、Türkiye、Turkmenistan、United Arab Emirates、Uzbekistan 等）。

### 解决办法

申请修改账号地区到反重力支持的区域，等谷歌回应即可：

- 访问 https://policies.google.com/country-association-form ，登录自己的账号即可申请修改地区；
- ⚠️ **注意：修改该项每年仅允许一次**，修改成功后一年之内不允许再次修改。

**填写参考**：

- **方法 1**：有佬说直接写「我住这」，直接通过，45 个号都是这样过的；
- **方法 2**：选择最后一项「以上都不是」，参考模板：「我因工作需要用到 xxx，请帮我更改到 xxx」。

---

## 3️⃣ 需要扫描二维码验证 / Further Action/verify

**现象**：反重力登录时需要 verify 账号信息，点击 verify 后提示「Further action is required to use Antigravity」，需扫码验证。

页面提示：`Further action is required to use Antigravity` → 点击 **Verify** 或 **Sign in again**。

### 3.1 需要扫描二维码验证

浏览器登录谷歌账号后需要扫描二维码（页面显示「验证您的信息后才能继续」）。

- **首选**：尝试用手机的**原生相机**扫码，有概率不需要发送短信就能完成验证（比如小米）。当然记得打开魔法。
- 如果是正常浏览器扫码，会让你发短信——短信要么发不出去，要么发出去没反应。

**次选方案**：使用 Google Authenticator

1. 手机设置里搜索「应用管理/应用基础设置」，打开相关选项；
2. 下载 Google Authenticator（前提要开魔法）；
3. 在 Google Authenticator 里登录一个正常的谷歌账号；
4. 需要把将要登录反重力的谷歌账号和正常账号放在一起（重合）；
5. 打开谷歌相册，选择相机扫码（记得打开魔法）；
6. 看到界面后基本就稳了，点「是」、继续，就会显示通过验证。

> ✅ 验证通过后，返回反重力，选择 **Sign in again**，再次登录该谷歌账号即可。
>
> 如果重复登录仍显示需要 verify，参考 3.2 的解决方案。

### 3.2 反复 verify → sign in again 循环

**现象**：浏览器显示身份验证成功，但回到反重力 sign in again 后，仍然显示需要 verify。

**原因**：反重力需要**年龄验证**。

**解决办法**：按提示完成年龄验证即可。打开对应链接（如 `verification.google.com/...`），可选择自信报送（证件）验证，或身份证件验证。

---

## 4️⃣ 同 captive portal 字样（网络问题）

**现象**：出现 captive portal 相关字样（`There was an unexpected issue setting up your account`，Post 请求 `daily-cloudcode-pa.googleapis.com/v1/internal/onboardUser` 报 EOF 错误）。

**原因**：网络错误，魔法节点质量太差。

**解决办法**：魔法切换其他节点、打开魔法的 **tun 模式 / 虚拟网卡模式**，重试即可。

---

## 5️⃣ 其他登录问题

### 5.1 该账号已登录但一直转圈？

**原因**：反重力里该账号的 Google 登录状态失效。

**解决办法**：在反重力里选择功能 → 账号管理，选择该账号退出，重新登录该账号即可。

### 5.2 出现「服务器错误」字样（内部错误）

**原因**：地区问题。

**解决办法**：重启即可。

### 5.3 同 captive portal 字样

**原因**：统一考虑网络问题。

**解决办法**：切换节点，打开魔法的 **tun 模式 / 虚拟网卡模式**，重试即可。

---

## ✅ 反重力登录最佳实践

- 遇到同类问题，先确认**是否成功体验过一次**——成功过一次的账号后续会稳定很多，属于「索求必备」的步骤。
- 反重力可使用如下模型（推荐）：
  - Gemini 3.5 Flash（对环功、工作所需的 token 友好）
  - Claude Opus 4.6（Thinking）

---

## 💬 联系方式

### 🟢 微信群

扫码加入微信群，咨询、交流、售后问题：

![微信群二维码](./images/wechat-group-qr.png)

> 微信群「落岑 AI-订阅售后 2 群」，二维码 7 天内有效；若过期，可加 QQ 群 `661406492` 或联系客服获取最新入群二维码。

### 💬 QQ

**QQ 号：`1078300734`**

添加 QQ 联系，交流 Antigravity 登录问题与账号服务。

**QQ 群号：`661406492`**

扫码或搜索群号即可加入，咨询下单、查询订单、售后问题。

### 💬 微信号

**微信号：`Zhangsk0926`**

添加微信可咨询下单、查询订单、售后问题（微信群二维码过期时也可先加微信）。

---

## 🛒 链动小铺

需要账号服务、成品号、代充等，可前往链动小铺：

👉 **https://wzyp.cn/shop/luocen**

店铺内含 Claude、GPT、Gemini、Grok、Codex 等多种订阅与成品号服务，自动发货，价格透明。

### 🔵 Gemini 订阅 / 账号商品

> 与本教程直接相关的 Gemini 商品（反重力 Antigravity 可用），价格以店铺实时页面为准，商品名可点击直达详情。

**官方正价代充**（卡充自助充值，质保一个月订阅，可开票）

| 商品 | 价格 |
| --- | --- |
| [Gemini Pro 官方代充【菲区卡充自助充值】](https://wzyp.cn/item/kovt51) | **¥150** |
| [Gemini Pro 官方代充【日区卡充自助充值】](https://wzyp.cn/item/2m1111) | **¥155** |
| [Gemini Pro 官方代充【美区卡充自助充值】](https://wzyp.cn/item/xpzbc6) | **¥160** |
| [Gemini Ultra 5X 官方代充【日区卡充自助充值】](https://wzyp.cn/item/l765eq) | **¥740** |
| [Gemini Ultra 5X 官方代充【美区卡充自助充值】](https://wzyp.cn/item/2dukdt) | **¥820** |
| [Gemini Ultra 20X 官方代充【美区卡充自助充值】](https://wzyp.cn/item/4jl5y2) | **¥1,600** |

**成品号 / 自助开通**

| 商品 | 价格 |
| --- | --- |
| [Gemini Pro 3个月会员自助开通CDK1次（协议开通不质保订阅）](https://wzyp.cn/item/94hnzy) | **¥17** |
| [Gemini 代开3个月 可以使用 Gemini 4 模型（仅开通，风险未知，掉了无售后）](https://wzyp.cn/item/uufbyn) | **¥26.8** |
| [Gemini 白号成品号｜已过 18+ 免改区｜包反重力 Antigravity 可用｜带 RT 带 2FA](https://wzyp.cn/item/r3hgbs) | **¥47** |
| [Gemini Pro 3个月反重力成品号带RT（协议开通不质保订阅）](https://wzyp.cn/item/zgke85) | **¥65** |

> ⚠️ 成品号类商品收到后请**第一时间修改密码**；协议开通类不质保订阅掉线，购前请看清商品说明。

---

## 🎯 最后总结

1. 登录问题优先排查**网络**（tun 模式 / 虚拟网卡）；
2. 账号资格问题查**地区**，按流程申请修改；
3. 验证问题先手机原生相机扫码，不行再用 Authenticator；
4. 报错先退出重登、重启、换节点，多试几次一般都能解决。

如果这份教程对你有帮助，欢迎收藏，遇到问题随时回来查看。
