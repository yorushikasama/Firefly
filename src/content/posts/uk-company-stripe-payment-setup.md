---
title: 一人注册英国公司 & 跨境收款指南
published: 2026-05-20
description: 大陆个人做独立站收款，PayPal 风控严、第三方支付贵。这份指南完整记录一条自助跑通的路径：租英国地址、Companies House 注册公司、开通 Wise 银行账户、接 Stripe 收单、申请 UTR 税号，206 步实拍截图，初期总费用约 £200。
tags: [跨境收款, Stripe, Wise, 英国公司, 独立站]
category: 技术
image: ./images/uk-company-stripe-payment-setup.avif
slug: uk-company-stripe-payment-setup
author: Cunningham520
sourceLink: https://www.nodeloc.com/t/108111
licenseName: CC BY-NC 4.0
licenseUrl: https://creativecommons.org/licenses/by-nc/4.0/
---

> 低成本 · 合规 · 亲测跑通的境外收款方案 租英国地址 → 注册英国公司 → 开通 Wise → 开通 Stripe / Shopify Payment → 申请 UTR 全流程 206 步实拍截图 · 初期总费用约 £200 · 最快 2 天完成

## 第一章 这份指南解决什么问题

### 1.1 写在前面

> 感谢信任！我相信看这份指南的朋友都是想挣海外的钱。那么绕不开的一个问题就是海外收单——简单理解就是：用户下单，我们把这笔钱收到自己口袋里。

目前（2026 年 5 月），中国大陆的公司主体或者个人，如果想在独立站收款，常见的方式主要有以下几种：

| 方式 | 问题 |
| --- | --- |
| ❌ PayPal | 风控极其严格。在国内合规运营的商家，经常莫名其妙被限制功能甚至封号。我本人也深受其苦。 |
| 💸 支持国内主体的第三方支付 （如 LianLian Global、钱海） | 贵。接入费、年费、手续费加在一起，对刚起步的创业者很不友好。 |
| ⚠️ 其他方式 （如用大陆护照在香港以个人身份开 Stripe） | 确实有人在用，但封号风险同样很高，稳定性没有保障。 |

每个人的精力都是有限的，大家肯定想把更多时间放在自己的业务上，而不是每天担心账号哪天突然没了，辛辛苦苦挣的钱拿不回来。

> ✅ 重点 所以这份指南分享的，就是一个低成本的、合规的、我亲自跑通过的境外收款方案——通过注册英国公司，再用英国公司开通 Stripe 支付工具，从根本上解决收款问题。

### 1.2 为什么是 Stripe

说实话，如果你是独立开发者、运营独立站、个人创业者，Stripe 几乎是唯一的答案。

它是全球独立站的标配。Shopify、WooCommerce 这些主流建站平台，原生支持最好的就是 Stripe，接入简单，几乎不需要额外折腾。如果你是运营独立站，那么可以直接用英国公司开通 Shopify Payment，因为 Shopify Payment 的底层就是 Stripe。

覆盖率极高，买家信任度强。Stripe 是目前全球使用最广泛的支付工具之一，大多数海外买家都用过它付款，看到 Stripe 结账不会有任何陌生感和抵触，转化率自然更高。

用英国公司开通的 Stripe，是目前最稳定的合规方案。这也是这份指南存在的核心原因。

## 第二章 实操前需要了解的问题

### 2.1 前期准备

![步骤 1](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/001.jpg)

|  | 事项 | 是否必备 | 说明 |
| --- | --- | --- | --- |
| 01 | 手机 ＋ 电脑 | 必备 | 手机用于接收验证码和扫码认证，电脑用于填写注册表单。两者缺一不可，建议同时准备好再开始。 |
| 02 | 中国护照 | 必备 | 用于 gov.uk 注册公司时的身份验证流程。请确保护照在有效期内，且信息页清晰完整。 |
| 03 | 境外银行卡 | 非必备 | 主要用于开通 Wise 付款。如果没有，可以找淘宝代付款服务，或换用空中云汇、万里汇替代 Wise。 |

### 2.2 全流程与费用总览

![步骤 2](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/002.jpg)

|  | 步骤 | 费用 | 耗时 |
| --- | --- | --- | --- |
| 01 | 租用英国地址 | £26 / 年 | 当天可用 |
| 02 | 注册英国公司 | £100 | 约 1 天（次日审核通过） |
| 03 | 开通 Wise 账户 | £50（开户押金） | 当天可用 |
| 04 | 开通 Stripe / Shopify Payment | 免费 | 当天可用 |

> ✅ 重点 自己办理，无需中介。初期总费用约 200 英镑，最快 2 天完成。

### 2.3 每年维护费用

英国公司每年需要维护的事项有：年度账目（Annual Accounts）、企业所得税申报（CT600）、确认申明（Confirmation Statement）、VAT Return（如已注册 VAT）。

对于业务比较简单、流水较少的初创公司，仅每年的确认申明需要花费每年 50 英镑，年度账目、企业所得税申报都可以通过自己记账配合 AI 免费提交。

对于业务复杂的公司，就需要请会计来负责处理每年的维护任务。费用就要根据业务和会计的复杂度来定了，越复杂成本越高。

### 2.4 其他常见问题

#### 2.4.1 什么是 Wise

可以把 Wise 理解为银行账户，Stripe 是收单工具。Stripe 收进来的钱，需要有一个银行账户来承接。Wise 就是这样一个银行账户。

银行账户那么多，为什么大家都选择 Wise？

第一，开户门槛低。传统银行（比如汇丰、巴克莱）开英国公司账户，大多数要求本人到英国当地面签，对国内的人来说基本卡死了。Wise 全程线上开户，不需要去英国，这是最核心的原因。

第二，专门为跨境场景设计。Wise 支持几十种货币，换汇用的是实时中间价，手续费透明，没有隐藏费用。传统银行换汇汇率差、手续费高，Stripe 提现一次可能损失好几个点。

第三，和 Stripe 无缝对接。Stripe 提现支持直接打到 Wise 的英国银行账户，操作非常顺畅，基本是跨境电商的标配组合。

#### 2.4.2 开通 Wise 的支付问题

> ⚠️ 注意 开通 Wise 最后需要用境外银行卡支付（比如香港），不支持国内银行卡（即使是 Visa）。如果没有境外银行卡，可以找第三方服务解决，但要注意选择靠谱的服务商，别被骗了。

#### 2.4.3 为什么不用 1stformation 这类代办服务

以前，用 1stformation 这类代办服务是比较省心和省钱的选择，他能帮你搞定地址＋注册公司全流程，并且价格不贵。但现在，这类代办公司已经不再为中国大陆客户服务。我亲自踩过坑了：付款后，订单取消，款项原路退回了。

留给我们的出路就是自己租地址＋自己注册这套流程。

### 2.5 六步总览

| 步骤 | 内容 | 本指南章节 | 是否必做 |
| --- | --- | --- | --- |
| 第一步 | 租用英国地址 | 第三章 | 必做 |
| 第二步 | 注册英国公司 | 第四章 | 必做 |
| 第三步 | 开通 Wise 银行账户 | 第五章 | 必做 |
| 第四步 | 开通 Stripe 收单 | 第六章 | 必做 |
| 第五步 | 开通 Shopify Payment | 第七章 | 可选 |
| 第六步 | 申请英国公司税号 UTR | 第八章 | 必做（不做要罚款） |

## 第三章 第一步：租用英国地址

> ℹ️ 说明 全程请使用电脑操作。

### 3.1 为什么需要英国地址

在英国注册公司都需要一个英国的真实地址，用来接收 Companies House 和 HMRC 邮寄的资料。所以在租用前，一定要搞清楚服务商能否帮你扫描纸质文档并通过 Email 发给你。

OfficeServ 是我本人使用的服务商，收费便宜（26 英镑一年，目前看是最便宜的），且包含文件扫描转发。但请注意，地址不在 London，我的在 Mildenhall。我的目的是能注册公司，所以只要是在英国我都能接受。如果对地址有特殊要求的，就不要选这家了，不过收费也会更贵，一般在 70 英镑左右。

网站链接地址：https://www.office-serv.co.uk/1

操作下来，会获得类似这样的地址：

> Suite 301 45 City Road London EC1Y 1HQ

### 3.2 操作步骤（共 11 步）

步骤 1 打开 OfficeServ 官网首页：https://www.office-serv.co.uk/1

![步骤 3](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/003.webp)

步骤 2 点击顶部导航栏的 Registered Address Services

![步骤 4](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/004.webp)

步骤 3 进入 UK Registered Address Services 页面，向下滚动查看套餐

![步骤 5](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/005.webp)

步骤 4 三档套餐：STANDARD £22/年、PREMIUM £32/年、PRESTIGE £39/年（均为不含税价）。仅用于注册公司，选最便宜的 STANDARD 即可，点击 BUY NOW

![步骤 6](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/006.webp)

步骤 5 结算页第一部分：核对金额（小计 £22.00 ＋ 增值税 20% £4.40 ＝ 合计 £26.40）。填写 Account Information：名、姓、邮箱、手机号（区号选 +86，用中国手机号即可）。「Is your company already registered at companies House?」选 No（我们还没注册）

![步骤 7](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/007.webp)

步骤 6 填写 Company Information：Proposed Registered Company Name 填你准备注册的公司名称；Business Activity 简单描述业务内容

![步骤 8](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/008.jpg)

步骤 7 「Do you need to add additional directors or company officers?」选 No（一人公司不需要）。Billing Address 处点击 Enter manually 手动填写

![步骤 9](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/009.webp)

步骤 8 手动填写 Billing Address（Street、Building/Floor Number、County、Postcode、City、Country）。必须真实，后续会有地址验证。Mail Forwarding 处勾选 Same as Billing Address（与账单地址一致）

![步骤 10](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/010.webp)

步骤 9 「Would you like to claim your FREE ANNA business account?」选 No。勾选下方两个条款声明，点击 CONTINUE TO PAYMENT

![步骤 11](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/011.webp)

步骤 10 支付页：核对 SUBTOTAL £22.00 / Standard Rate (20%) £4.40 / TOTAL £26.40，填写银行卡信息。这一步国内信用卡可以支付，点击 Make Payment

![步骤 12](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/012.webp)

步骤 11 支付成功后会收到 Registered Office Service 邮件。ACCOUNT NO 一定要保存好，后面有用。邮件里给出 Option #1 / #2 / #3 三种地址写法，它们指向同一个地址，注册公司时按其中一种精确填写即可

![步骤 13](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/013.webp)

## 第四章 第二步：注册英国公司

### 4.1 开始之前

有了地址，就可以去 Companies House 注册英国公司了。

注册英国公司的特点是：几乎全是选择题。但流程多（总共有 100+ 步骤），交互也不太符合中国人习惯，不懂的很容易选错。所以我把操作的每一步都截图保存下来了，供大家一步一步跟着操作。

> ✅ 重点 请准备好电脑 💻 和手机 📱，以及 2 个小时的整块时间。操作入口： https://www.gov.uk/register-a-company-online

整个流程分为三个阶段：电脑端第一阶段（步骤 1–59）→ 手机端身份认证（步骤 60–77）→ 电脑端第二阶段（步骤 78–122）。

### 4.2 电脑端第一阶段（步骤 1–59）

步骤 1 打开注册入口 https://www.gov.uk/register-a-company-online，向下滚动页面

![步骤 14](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/014.jpg)

步骤 2 找到并点击绿色按钮 Register now

![步骤 15](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/015.jpg)

步骤 3 「Are you starting a new application?」选 Yes，点 Continue

![步骤 16](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/016.jpg)

步骤 4 「Check if you can use this service」说明页，直接点 Continue

![步骤 17](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/017.jpg)

步骤 5 「Identity verification」页面，选 Yes，点 Continue

![步骤 18](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/018.jpg)

步骤 6 「Are you able to pay for this application using a card or PayPal?」（注册费 £100）选 Yes，点 Continue

![步骤 19](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/019.jpg)

步骤 7 「Are any directors or persons with significant control on the Companies House secure register?」选 No，点 Save and continue

![步骤 20](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/020.jpg)

步骤 8 提示接下来将创建 Government Gateway user ID，点击 Create Government Gateway user ID

![步骤 21](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/021.jpg)

步骤 9 输入邮箱地址。建议使用谷歌邮箱等境外邮箱，国内邮箱不一定能正常收到英国政府的邮件

![步骤 22](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/022.jpg)

步骤 10 打开邮箱取出 6 位验证码，填入「Enter code to confirm your email address」，点 Confirm

![步骤 23](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/023.jpg)

步骤 11 「What is your full name?」填写真实姓名的拼音，例如 SAN ZHANG

![步骤 24](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/024.jpg)

步骤 12 创建 Government Gateway 密码（10 位以上），牢记并妥善保存

![步骤 25](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/025.jpg)

步骤 13 系统生成 Government Gateway user ID（12 位数字）。务必截图保存，系统同时也会发送到你的邮箱

![步骤 26](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/026.jpg)

步骤 14 提示需要设置额外的安全验证（additional security），点 Continue

![步骤 27](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/027.jpg)

步骤 15 「Add a way to get access codes」推荐选择第一项 Authenticator app for smartphone or tablet，最稳妥

![步骤 28](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/028.jpg)

步骤 16 提示需要在手机上安装 authenticator app，去应用市场或 App Store 下载

![步骤 29](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/029.jpg)

步骤 17 「Set up your authenticator app」页面出现二维码，用验证器 App 扫描（也可手动输入 Secret key）

![步骤 30](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/030.jpg)

步骤 18 推荐使用微软的 Microsoft Authenticator，大厂出品、稳定可靠

![步骤 31](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/031.jpg)

步骤 19 「Which email address do you want to use for this application?」选择刚才注册用的那个邮箱

![步骤 32](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/032.jpg)

步骤 20 「What is your relationship to the company?」选 Company director（公司director），点 Save and continue

![步骤 33](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/033.jpg)

步骤 21 「Will the company be a 'Community Interest Company'?」选 No（不是社区利益公司）

![步骤 34](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/034.jpg)

步骤 22 「Will the company be 'limited by shares' or 'limited by guarantee'?」选 Limited by shares（股份有限公司）

![步骤 35](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/035.jpg)

步骤 23 Company name：输入公司名（不要带 LTD / LIMITED 结尾，系统会自动加）。下方选择结尾形式，建议选 Limited，比较常规。可先用 Check the company name against an existing trademark 检查重名

![步骤 36](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/036.jpg)

步骤 24 Registered email address：选择第一项（使用前面填写的公司邮箱）

![步骤 37](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/037.jpg)

步骤 25 确认注册邮箱无误，点 Confirm and continue

![步骤 38](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/038.jpg)

步骤 26 「What is the company's registered office address?」——中国用户搜不到英国邮编时，直接点 Enter address manually 手动输入

![步骤 39](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/039.jpg)

步骤 27 手动填写第三章租到的英国地址。示例：Address line 1 = 45 City Road，Town = London，Postcode = EC1Y 1HQ，Country = United Kingdom。填完点 Save and continue

![步骤 40](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/040.jpg)

步骤 28 确认注册地址无误，点 Confirm and continue

![步骤 41](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/041.jpg)

步骤 29 「Where will the company be registered?」按地址所在地选，通常是 England and Wales（另有 Northern Ireland 北爱尔兰、Scotland 苏格兰、Wales 威尔士）

![步骤 42](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/042.jpg)

步骤 30 「What is the company's principal place of business?」选第一项（与注册地址相同）

![步骤 43](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/043.jpg)

步骤 31 「Give us one or more ways to contact 公司名」——填邮箱即可，电话可以留空

![步骤 44](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/044.jpg)

步骤 32 「Is the new company replacing another business?」选 No（全新公司，不是接手已有生意）

![步骤 45](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/045.jpg)

步骤 33 「When will the company start trading?」一般选第一项 On the same date it gets set up（公司成立当天起营业）

![步骤 46](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/046.jpg)

步骤 34 「In its first 3 months will the company do any of the following?」（发工资、付利息、收版税等）——按实际情况，一般起步公司选 No

![步骤 47](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/047.jpg)

步骤 35 「What will the company be doing?」输入业务关键词（例如 internet）搜索 SIC 行业代码，选择匹配项。示例：Retail sale via mail order houses or via Internet（47910）

![步骤 48](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/048.jpg)

步骤 36 核对已选的业务活动，点 Confirm and continue。需要多个行业可点 Add another business activity

![步骤 49](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/049.jpg)

步骤 37 「Has anyone on this application ever sent a Secure Register form to ask Companies House for protection?」选 No

![步骤 50](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/050.jpg)

步骤 38 提示即将设立公司董事，需先完成身份验证。点击页面中的 Verify your identity for Companies House 链接（建议在新标签页打开，方便稍后回到本页）

![步骤 51](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/051.jpg)

步骤 39 打开 GOV.UK 身份验证指南页（Verify your identity for Companies House），向下滚动阅读

![步骤 52](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/052.jpg)

步骤 40 滚动到底部，点击绿色按钮 Verify your identity

![步骤 53](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/053.jpg)

步骤 41 「We're taking you to GOV.UK One Login」——点击 Go to GOV.UK One Login

![步骤 54](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/054.jpg)

步骤 42 点击 Create your GOV.UK One Login 创建账户（若已有账户可直接 Sign in）

![步骤 55](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/055.jpg)

步骤 43 输入 One Login 使用的邮箱地址（可以和前面同一个），并同意条款，点 Continue

![步骤 56](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/056.jpg)

步骤 44 打开邮箱取出 6 位验证码填入，点 Continue

![步骤 57](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/057.jpg)

步骤 45 创建 One Login 密码（至少 8 位，包含字母和数字）

![步骤 58](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/058.jpg)

步骤 46 「Choose how to get security codes」选择 Authenticator app（身份验证器应用）

![步骤 59](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/059.jpg)

步骤 47 「Set up an authenticator app」——用 Microsoft Authenticator 扫描页面上的二维码

![步骤 60](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/060.jpg)

步骤 48 输入验证器 App 生成的 6 位验证码，点 Continue

![步骤 61](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/061.jpg)

步骤 49 「You've created your GOV.UK One Login」账户创建成功，点 Continue

![步骤 62](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/062.jpg)

步骤 50 输入邮箱收到的安全验证码，完成邮箱验证

![步骤 63](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/063.jpg)

步骤 51 提示以后可以用 GOV.UK One Login 登录，点 Continue

![步骤 64](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/064.jpg)

步骤 52 「Has your identity been verified for Companies House?」选 No（第一次做，还没验证过）

![步骤 65](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/065.jpg)

步骤 53 页面说明将引导你完成身份验证。推荐 Route 1：使用 GOV.UK One Login 手机应用——最快，只要手机和护照

![步骤 66](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/066.jpg)

步骤 54 「Where do you live?」选 Another country（我们在中国，选第二项）

![步骤 67](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/067.jpg)

步骤 55 「Do you have a passport with a biometric chip?」选 Yes（中国护照都有生物识别芯片）

![步骤 68](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/068.jpg)

步骤 56 「Are you on a computer or a tablet right now?」选第一项 Yes - I am on a computer or tablet

![步骤 69](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/069.jpg)

步骤 57 「Do you have access to an iPhone or Android phone?」选第一项 Yes

![步骤 70](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/070.jpg)

步骤 58 页面出现下载 GOV.UK One Login App 的二维码，用手机扫码下载

![步骤 71](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/071.jpg)

步骤 59 在 App Store 或应用市场安装 GOV.UK One Login（Government Digital Service 出品）

![步骤 72](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/072.jpg)

### 4.3 手机端身份认证（步骤 60–77）

手机端认证操作流程，请准备好护照。以下截图按步骤编号顺序阅读。

步骤 60 打开 App，点击底部 Sign in with GOV.UK One Login

![步骤 73](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/073.jpg)

步骤 61 点击 Sign in（若还没有账户可点 create a GOV.UK One Login）

![步骤 74](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/074.jpg)

步骤 62 输入注册时使用的邮箱地址，点 Continue

![步骤 75](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/075.jpg)

步骤 63 输入 One Login 密码，点 Continue

![步骤 76](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/076.jpg)

步骤 64 提示输入验证器 App 中显示的 6 位安全码

![步骤 77](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/077.jpg)

步骤 65 切换到 Authenticator 应用（可能需要先解锁）

![步骤 78](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/078.jpg)

步骤 66 在 Authenticator 中找到 GOV.UK One Login 对应条目，读取 6 位验证码

![步骤 79](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/079.jpg)

步骤 67 回到 One Login 填入验证码，点 Continue

![步骤 80](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/080.jpg)

步骤 68 「Allow Face ID」——点击 Allow Face ID 允许人脸认证（后续刷脸要用）

![步骤 81](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/081.jpg)

步骤 69 「Continue to prove your identity」——准备好护照，点 Continue

![步骤 82](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/082.jpg)

步骤 70 「Do you have a passport with a biometric chip?」选 Yes，点 Continue

![步骤 83](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/083.jpg)

步骤 71 用相机对准护照的照片页（个人信息页），按提示对齐后拍摄

![步骤 84](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/084.jpg)

步骤 72 确认拍到的护照照片清晰完整，点 Continue

![步骤 85](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/085.jpg)

步骤 73 「How to scan the chip in your photo ID」——按图示把手机平放在护照上，点 Start scan。扫描过程中不要移动手机和护照

![步骤 86](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/086.jpg)

步骤 74 「Scan in progress / Ready to Scan」——芯片读取中，保持手机不动

![步骤 87](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/087.jpg)

步骤 75 「Scan your face with your selfie camera」——摘掉墨镜、口罩等遮挡物，点 Start 开始刷脸。注意屏幕会闪烁彩色光

![步骤 88](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/088.jpg)

步骤 76 把脸放进椭圆框内，按屏幕指引完成人脸扫描

![步骤 89](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/089.webp)

步骤 77 出现「Return to GOV.UK on your computer or tablet」即表示手机端已完成，回到电脑端网页继续

![步骤 90](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/090.webp)

### 4.4 回到电脑端（步骤 78–122）

步骤 78 电脑端页面一直在等待（转圈），保持页面打开，不要关闭或刷新

![步骤 91](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/091.jpg)

步骤 79 验证完成后，第 3 步的 Continue 按钮变为可点击状态，点击它

![步骤 92](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/092.jpg)

步骤 80 「We've successfully matched you to the photo on your ID」——面部与证件照匹配成功，点 Continue

![步骤 93](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/093.jpg)

步骤 81 「What country do you live in?」下拉选择 China

![步骤 94](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/094.jpg)

步骤 82 「Enter your address」——填写你在中国的真实居住地址（Apartment / Building number / Building name / Street name / Town / Postal code / Region），并填写「When did you start living at this address?」的年份

![步骤 95](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/095.jpg)

步骤 83 「Confirm your details」——仔细核对，确认后点 I confirm my details are correct。注意：确认之后不能再修改

![步骤 96](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/096.jpg)

步骤 84 「We need to check your details」——点 Continue，最多等待 30 秒，期间不要刷新或关闭页面

![步骤 97](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/097.jpg)

步骤 85 「Continue to the service you need to use」——点 Continue to the service

![步骤 98](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/098.jpg)

步骤 86 Identity verification complete（身份验证完成）。页面显示你的 Companies House personal code，务必立刻保存，后面多处要用到

![步骤 99](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/099.jpg)

步骤 87 继续向下滚动阅读提示（此码只分享给你信任的人），点击 Continue

![步骤 100](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/100.jpg)

步骤 88 回到之前注册公司的那个标签页，在 Identity verification 处点击 Continue

![步骤 101](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/101.jpg)

步骤 89 填写董事信息：Title（可选）、First name、Middle name(s)（可选）、Last name；「是否用过其他名字」选 No；Nationality 选 Chinese；填写 Date of birth

![步骤 102](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/102.jpg)

步骤 90 如果忘记 personal code，可在 GOV.UK One Login 的 Manage account 页面点 Copy 复制。注意：这个码相当于身份凭证，不要泄露给不相干的人

![步骤 103](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/103.jpg)

步骤 91 把 Companies House personal code 粘贴到表单底部对应位置，点 Save and continue

![步骤 104](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/104.jpg)

步骤 92 「What is the correspondence address for 你的名字?」——选第一项，即已租用的英国地址

![步骤 105](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/105.jpg)

步骤 93 「What is the home address for 你的名字?」——选 A different address（居家地址和公司地址不同，选第二个）

![步骤 106](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/106.jpg)

步骤 94 点击 Enter address manually 手动输入

![步骤 107](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/107.jpg)

步骤 95 手动填写你在中国的真实居住地址，Country 填 China，点 Save and continue

![步骤 108](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/108.jpg)

步骤 96 确认居家地址无误，点 Confirm and continue

![步骤 109](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/109.jpg)

步骤 97 「Confirm the identity verification statement」——勾选确认框，点 Save and continue

![步骤 110](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/110.jpg)

步骤 98 「Does 公司名 want to receive filing reminders by email?」选 Yes。很重要，会提醒你每年的申报截止日

![步骤 111](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/111.jpg)

步骤 99 选择接收申报提醒的邮箱地址，选自己常用的那个

![步骤 112](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/112.jpg)

步骤 100 「Do you want to add another director?」一人公司选 No

![步骤 113](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/113.jpg)

步骤 101 核对董事信息，勾选 Confirm where director lives 和 Agree to become a director 两项，点 Save and continue

![步骤 114](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/114.jpg)

步骤 102 「You're about to set up the company's shareholders」股东设置说明页（公司至少要有一名股东，每名股东至少持有一股），点 Save and continue

![步骤 115](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/115.jpg)

步骤 103 「Is 你的名字 a shareholder?」选 Yes（一人公司自己就是股东）

![步骤 116](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/116.jpg)

步骤 104 「Would you like to add another shareholder?」选 No

![步骤 117](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/117.jpg)

步骤 105 「Check and confirm shareholder details」——核对股东姓名和地址，点 Confirm and continue

![步骤 118](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/118.jpg)

步骤 106 「Do you want to use the most common type of shares?」选 Yes（普通股 Ordinary shares）

![步骤 119](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/119.jpg)

步骤 107 「How many shares does 你的名字 own?」选 Other amount，一般填 100 股

![步骤 120](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/120.jpg)

步骤 108 「Choose a value for each share」选 £1（每股 1 英镑）

![步骤 121](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/121.jpg)

步骤 109 核对股东与股份信息：100 股 × £1 ＝ 公司股本总额 £100，确认无误后继续

![步骤 122](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/122.jpg)

步骤 110 阅读 Providing PSC information（重大控制人信息）与 Identity verification 说明，点 Continue

![步骤 123](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/123.jpg)

步骤 111 系统根据前面的回答判定你是 PSC（Person with Significant Control，具有重大控制权的人），点 Continue

![步骤 124](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/124.jpg)

步骤 112 「Does 你的名字 have the right to appoint or remove the majority of company directors?」选 Yes

![步骤 125](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/125.jpg)

步骤 113 「Confirm the identity verification statement」——勾选确认框，点 Save and continue

![步骤 126](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/126.jpg)

步骤 114 核对 PSC 信息，勾选 Confirm where person in control lives 与 Confirm control of the company，点 Save and continue（Add another PSC 不用点）

![步骤 127](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/127.jpg)

步骤 115 Model articles of association（章程范本）。「Do you want to use model articles?」选 Yes，一人公司用范本即可

![步骤 128](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/128.jpg)

步骤 116 「Do you agree to form the company?」——勾选两个确认框，点 Save and continue

![步骤 129](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/129.jpg)

步骤 117 Electronic authentication（电子认证）——勾选确认框，点 Save and continue

![步骤 130](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/130.jpg)

步骤 118 核对公司信息汇总（注册地址、注册地、公司联系方式、公司接管、会计年度等），确认无误后点 Confirm and continue

![步骤 131](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/131.jpg)

步骤 119 核对个人（董事 / PSC）信息汇总，勾选「I understand that this registration application can't be changed after I proceed」，点 Confirm and send application

![步骤 132](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/132.jpg)

步骤 120 「You're about to make a secure payment of £100」——点击 Make payment

![步骤 133](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/133.jpg)

步骤 121 「How do you want to pay?」——Credit or debit card 或 PayPal 均可，国内信用卡可以支付，点 Continue to payment

![步骤 134](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/134.jpg)

步骤 122 支付完成后一般第二天审核通过，会通过邮箱收到 Certificate of Incorporation（公司注册证书）等公司文件

![步骤 135](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/135.jpg)

> ✅ 重点 至此，公司注册申请已提交。支付完成后一般第二天审核通过，你会在邮箱收到公司注册证书等文件。别忘了第八章的 UTR 申请，那才是最后一环。

---

## 第五章 第三步：开通 Wise 银行账户

### 5.1 开始之前

Wise 用来承接 Stripe 收进来的钱。开户全程线上，不需要去英国。

> ⚠️ 注意 第一步：点击本链接进入 Wise 官网 https://wise.com/invite/dic/zongfur1 第二步：按照下面的步骤操作。 注意：最后付款环节需要境外银行卡，国内卡（即使是 Visa）不行。

### 5.2 操作步骤（共 30 步）

步骤 1 通过邀请链接 https://wise.com/invite/dic/zongfur1 打开 Wise 官网（含免手续费额度），输入邮箱开始注册

![步骤 136](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/136.jpg)

步骤 2 「您现在想开设什么类型的账户？」选 企业账户（在国际上开展业务或从事自由职业）

![步骤 137](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/137.jpg)

步骤 3 「您的企业位于哪个国家/地区？」选 英国

![步骤 138](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/138.jpg)

步骤 4 用手机号做双重身份验证：区号选 +86，填中国手机号，点发送验证码

![步骤 139](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/139.jpg)

步骤 5 输入短信收到的 6 位验证码，点完成

![步骤 140](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/140.jpg)

步骤 6 创建 Wise 登录密码

![步骤 141](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/141.jpg)

步骤 7 「您在企业或组织中担任什么职务？」选第一个：董事或股东

![步骤 142](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/142.jpg)

步骤 8 「在公司注册处名册中查找您的企业」——搜索你的公司名称。在 Companies House 注册成功的英国公司这里都能搜到；搜不到时可点手动输入详细信息

![步骤 143](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/143.jpg)

步骤 9 选中公司后企业信息自动带入：国家/地区 英国、公司类型 有限、注册企业名称、注册号码、成立日期

![步骤 144](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/144.jpg)

步骤 10 确认注册地址——地址也会自动带入（因为 Companies House 上已经填好了，Wise 真的做得不错），点保存并继续

![步骤 145](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/145.jpg)

步骤 11 「选择您企业的所属行业」——按自己的实际情况填写行业与细分行业，企业规模选 2-10 即可

![步骤 146](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/146.jpg)

步骤 12 「说明企业的业务内容」——企业概况认真、具体地写，有助于快速通过审核

![步骤 147](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/147.jpg)

步骤 13 「分享您的网站或在线资料」——有网站最好填上，有助于审核；没有可点「我没有网站」

![步骤 148](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/148.jpg)

步骤 14 「确认营业地址」——检查一遍后点确认并继续

![步骤 149](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/149.jpg)

步骤 15 「请从名单中选择您的姓名」（从 Companies House 获取的信息）——选自己的名字

![步骤 150](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/150.jpg)

步骤 16 「介绍您自己」——居住国家/地区选中国；法定名字和中间名、法定姓氏须与身份证件上的拼音一致；填出生日期

![步骤 151](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/151.jpg)

步骤 17 「输入您在中国大陆的地址」——会有地址校验，请务必填写真实住址

![步骤 152](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/152.jpg)

步骤 18 「选择您的方案」——基本版免费但功能受限；要收款必须选 尊享版（50 GBP 单次付款），点获取尊享版

![步骤 153](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/153.jpg)

步骤 19 「选择收款货币」——建议把币种全部勾选上，点继续

![步骤 154](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/154.jpg)

步骤 20 「使用 Wise 的目的是什么？」——选第四项：向供应商和承包商付款并收取商品和服务款项

![步骤 155](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/155.jpg)

步骤 21 「确认您的企业董事」——按实际情况填写名字、姓氏、出生日期、居住国家/地区（中国大陆）

![步骤 156](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/156.jpg)

步骤 22 「确认您的企业主」——即持股 25% 或以上的所有人，一人公司就是自己，点继续

![步骤 157](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/157.jpg)

步骤 23 「提供您的财务信息」——企业的主要收入来源、企业的税务居民身份、税号、控股人税务申报地，点立即体验

![步骤 158](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/158.jpg)

步骤 24 「主要收入来源是什么？」——按实际情况选择（如销售商品或服务）

![步骤 159](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/159.jpg)

步骤 25 「验证您的身份」——身份证签发国家/地区选 中国大陆，准备好护照

![步骤 160](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/160.jpg)

步骤 26 「使用护照验证身份」——上传护照照片页（小于 10MB，JPEG 或 PNG）

![步骤 161](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/161.jpg)

步骤 27 「您预期每个月通过 Wise 账户结算的金额是多少？」——刚起步选 501–5,000 GBP 比较合适，金额太小不好过审

![步骤 162](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/162.jpg)

步骤 28 「获取港元账户详细信息」——点同意并继续

![步骤 163](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/163.jpg)

步骤 29 「您希望如何付款？」——借记卡和信用卡都可以，但国内发行的卡不行，即使是 Visa 也不行。作者用的是香港的银行卡。也可以让可靠的朋友代付，或找靠谱的代付服务，注意别被骗

![步骤 164](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/164.jpg)

步骤 30 付款明细：一次性开户费 50 GBP。很多境外卡是美元或港元账户，可以点「使用其他币种支付」切换币种；如果卡里没有英镑账户，可能会扣款不成功

![步骤 165](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/165.jpg)

---

## 第六章 第四步：开通 Stripe 收单

### 6.1 开始之前

有了英国公司和 Wise 账户，就可以开通 Stripe 了。注册入口： https://stripe.com/gb

> ℹ️ 说明 本章需要用到两样东西：公司注册号码 CRN（在 Companies House 查询，见步骤 10–11），以及 Wise 的 sort code 和账号（见步骤 23–25）。

### 6.2 操作步骤（共 30 步）

步骤 1 打开 https://stripe.com/gb 开始注册，点 Get started 或 Sign up with Google

![步骤 166](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/166.webp)

步骤 2 完成创建账户：填邮箱地址、全名，国家/地区选 英国，点创建账户

![步骤 167](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/167.webp)

步骤 3 回答几个问题：商家名称填英国公司名称，业务所在地选 英国

![步骤 168](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/168.webp)

步骤 4 描述你的业务——这里好好填，有利于过审。信息越充分，Stripe 给出的配置建议越贴合

![步骤 169](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/169.jpg)

步骤 5 Stripe 根据描述给出推荐的产品组合（如 收单 + Invoicing），点继续

![步骤 170](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/170.jpg)

步骤 6 沙盒（测试环境）说明页，可以先浏览了解，点继续

![步骤 171](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/171.webp)

步骤 7 进入 Dashboard 后，点右上角切换到 真实账户，开始激活流程

![步骤 172](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/172.webp)

步骤 8 「我们需先填写一些基本信息」：商家类型选 Company，公司类型选 Private company，点继续

![步骤 173](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/173.webp)

步骤 9 填写商家信息：法定商家名称（公司名）、国家或地区、英国公司注册处编号 CRN、公司地址（填租用的英国地址）

![步骤 174](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/174.webp)

步骤 10 CRN 可到 Companies House 的 Search the register 页面查询：输入公司名称搜索

![步骤 175](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/175.jpg)

步骤 11 搜索结果中公司名后面的那一串就是注册号码 CRN

![步骤 176](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/176.jpg)

步骤 12 「验证您的商家代表身份」：法定姓名要和 Companies House 上保持一致；填职位、出生日期、家庭住址（填国内真实的居家住址）

![步骤 177](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/177.webp)

步骤 13 继续填写代表信息——电话号码此处改为中国电话，点继续

![步骤 178](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/178.jpg)

步骤 14 「受益所有者」——即持有 25% 或以上股份的人。点击 受益所有者 进入添加

![步骤 179](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/179.webp)

步骤 15 「添加或移除所有者」——点新增，选择本人，添加受益人

![步骤 180](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/180.webp)

步骤 16 「请审核并进行电子签名」——填好受益人的英文名，点继续

![步骤 181](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/181.jpg)

步骤 17 「添加或移除董事」——点新增，选择本人，添加董事

![步骤 182](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/182.webp)

步骤 18 「我们需要验证您的董事信息」——选择验证方法。推荐 电子签署（即时验证）；另一种是上传支持性文件，需要 1–5 天

![步骤 183](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/183.jpg)

步骤 19 董事电子签名——填写英文签名，完成签署

![步骤 184](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/184.webp)

步骤 20 「您将通过 Stripe 提供哪些产品或服务？」——选择类别与行业，描述认真填写，有利于过审

![步骤 185](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/185.webp)

步骤 21 「为客户添加公开详情」：对账单描述填站点网址（例如 XXX.net）；简称填公司名或站点名（例如 Nike）；客户支持电话建议关掉，保护自己的隐私

![步骤 186](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/186.webp)

步骤 22 「添加提现账户」：所在地选 GBP-英国，银行账户国家选 United Kingdom，填 分类代码 sort code 和 账号——这两项都在 Wise 的 account details 中

![步骤 187](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/187.webp)

步骤 23 打开 Wise 首页，点击 Current account

![步骤 188](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/188.webp)

步骤 24 在账户页点击 Account details

![步骤 189](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/189.webp)

步骤 25 「Choose a currency to view your details」选 British pound，页面上这两串数字就是分类代码 sort code 和 账号

![步骤 190](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/190.webp)

步骤 26 「保障您的账户安全」——添加至少一种即可：支付密钥、安全密钥、验证器应用或电话号码

![步骤 191](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/191.webp)

步骤 27 保存您的备份代码——这串字符一定要保存好，然后点「我已保存了我的备份代码」

![步骤 192](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/192.webp)

步骤 28 「对您的销售自动收税」——根据实际情况填写，也可以先点跳过

![步骤 193](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/193.webp)

步骤 29 「向客户展示您为气候所做的贡献」（Stripe Climate）——刚起步的话这项先不要，点「不，谢谢」

![步骤 194](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/194.webp)

步骤 30 最后审核并提交所有信息，点 同意并提交。没问题的话就提审了，审核时间通常 1 天以内

![步骤 195](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/195.webp)

---

## 第七章 第五步：开通 Shopify Payment（可选）

有了英国公司，就可以在 Shopify 开通 Shopify Payment 了，前提是把 Shopify 的相关地址全部改成英国。

> ℹ️ 说明 Shopify Payment 的底层就是 Stripe。如果你运营的是 Shopify 独立站，用它比单独接 Stripe 更省事。

### 7.1 操作步骤（共 3 步）

步骤 1 进入 Shopify 后台 Settings → General，把 Business details 中的公司信息全部改为英国公司信息；下方 Store contact details 里的地址也一并改成英国地址

![步骤 196](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/196.webp)

步骤 2 进入 Settings → Locations，在 All locations 处添加英国地址，并在 Default location 处把英国地址设为默认

![步骤 197](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/197.webp)

步骤 3 进入 Settings → Payments，在此处就可以开始激活 Shopify Payments 了

![步骤 198](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/198.webp)

---

## 第八章 第六步：申请英国公司税号 UTR（必做，不做要罚款）

> ⚠️ 注意 这是公司注册的最后一环。之所以放在第六步，是因为收到公司注册成功邮件后，要等 2–4 周，收到 HMRC 的邮件后才可以开始行动。

### 8.1 第零步：收到公司注册成功邮件

公司注册申请通过后，你会收到 Companies House 的确认邮件：Congratulations, your company XXX LTD is now registered。

![步骤 199](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/199.webp)

再过 4–6 周，会收到地址服务商给的邮件（Letter Received - Mail Scan Link）：

![步骤 200](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/200.webp)

点击邮件中的 Mail Scan Link，就能拿到 HMRC 信件的扫描件，里面写着 Activation Code for Corporation Tax（企业所得税激活码）。

![步骤 201](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/201.webp)

> ⚠️ 注意 激活码有有效期（通常 30 天），收到后请尽快完成激活，逾期需要重新申请。

收到地址服务商的邮件后（如下两张示例），就可以开始下面的步骤：

![步骤 202](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/202.jpg)

![步骤 203](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/203.jpg)

### 8.2 第一步：登录 HMRC 账户

打开 www.gov.uk/hmrconline，用你的 Government Gateway 账号登录（就是注册公司时拿到的 12 位 user ID ＋ 密码）。

![步骤 204](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/204.webp)

### 8.3 第二步：选择 Corporation Tax

登录后在服务列表中找到并点击 Corporation Tax。

![步骤 205](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/205.webp)

### 8.4 第三步：选择 Activate（激活）

点击 Activate for Corporation Tax。

### 8.5 第四步：输入激活码

将信件中的激活码输入进去，点击确认。

### 8.6 第五步：激活成功

完成后你就可以在线管理公司的 Corporation Tax，UTR 也会显示在账户里。

![步骤 206](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/uk-company-stripe-payment-setup/206.webp)

> ✅ 重点 至此，英国公司注册流程全部完成 🎉

---

## 附录

### 附录 A 费用速查表

| 项目 | 金额 | 频率 | 说明 |
| --- | --- | --- | --- |
| 英国注册地址（OfficeServ STANDARD） | £22 ＋ VAT £4.40 ＝ £26.40 | 每年 | 含文件扫描转发 |
| Companies House 注册费 | £100 | 一次性 | 支付后次日一般审核通过 |
| Wise 企业账户尊享版 | £50 GBP | 一次性 | 必须开通才能收款 |
| Stripe / Shopify Payment 开通 | 免费 | — | 按笔收取交易手续费 |
| 初期合计 | 约 £200 | — | 最快 2 天完成 |
| 确认申明 Confirmation Statement | £50 | 每年 | 业务简单的公司唯一必付的年费 |
| 年度账目 ＋ CT600 | 可 £0 | 每年 | 自己记账＋AI 辅助可免费提交 |

### 附录 B 网址与入口速查表

| 用途 | 网址 |
| --- | --- |
| 租用英国地址（OfficeServ） | https://www.office-serv.co.uk/1 |
| 注册英国公司入口 | https://www.gov.uk/register-a-company-online |
| 查询公司注册号 CRN（Companies House） | Search the register（在 Companies House 官网搜索公司名） |
| 开通 Wise（邀请链接） | https://wise.com/invite/dic/zongfur1 |
| 开通 Stripe（英国站） | https://stripe.com/gb |
| HMRC 在线服务（申请 UTR） | www.gov.uk/hmrconline |

### 附录 C 注册公司关键选项速查表

注册英国公司几乎全是选择题。下表汇总了一人公司场景下的标准答案，遇到不确定的可以对照查。

| 步骤 | 问题 | 选择 |
| --- | --- | --- |
| 3 | Are you starting a new application? | Yes |
| 5 | Identity verification | Yes |
| 6 | Able to pay using a card or PayPal? | Yes |
| 7 | Directors or PSC on the secure register? | No |
| 20 | What is your relationship to the company? | Company director |
| 21 | Community Interest Company? | No |
| 22 | Limited by shares or by guarantee? | Limited by shares |
| 23 | 公司名结尾 | Limited |
| 26 | Registered office address | Enter address manually（填英国地址） |
| 29 | Where will the company be registered? | England and Wales |
| 30 | Principal place of business | 与注册地址相同 |
| 32 | Replacing another business? | No |
| 33 | When will the company start trading? | On the same date it gets set up |
| 34 | First 3 months 发工资/付利息等? | No |
| 35 | 业务活动 SIC 代码 | 按实际业务搜索，如 47910 |
| 37 | Secure Register form? | No |
| 52 | Identity verified for Companies House? | No |
| 54 | Where do you live? | Another country |
| 55 | Passport with a biometric chip? | Yes |
| 81 | What country do you live in? | China |
| 89 | Nationality | Chinese |
| 92 | Correspondence address | 已租用的英国地址 |
| 93 | Home address | A different address（国内真实住址） |
| 98 | Filing reminders by email? | Yes |
| 100 | Add another director? | No |
| 103 | Is 你 a shareholder? | Yes |
| 104 | Add another shareholder? | No |
| 106 | Most common type of shares? | Yes（Ordinary shares） |
| 107 | How many shares? | Other amount → 100 |
| 108 | Value for each share | £1 |
| 112 | Right to appoint or remove directors? | Yes |
| 115 | Use model articles? | Yes |

### 附录 D 术语表

| 术语 | 含义 |
| --- | --- |
| Companies House | 英国公司注册处，负责公司注册与年度信息申报 |
| HMRC | 英国税务海关总署，负责税务事项（企业所得税、VAT 等） |
| CRN（Company Registration Number） | 公司注册号码，开 Stripe 时要填 |
| UTR（Unique Taxpayer Reference） | 唯一纳税人编号，申请见第八章，不办要罚款 |
| Government Gateway user ID | 12 位数字账号，登录 HMRC 与 Companies House 用 |
| GOV.UK One Login | 英国政府统一登录系统，身份认证（刷护照＋人脸）走这里 |
| Companies House personal code | 身份验证完成后拿到的个人识别码，注册流程中多处要用 |
| PSC（Person with Significant Control） | 重大控制人，一人公司即你自己 |
| SIC code | 英国标准行业分类代码，注册时描述业务用 |
| Confirmation Statement | 确认申明，每年必须提交，费用 £50 |
| CT600 | 企业所得税申报表，每年提交 |
| Sort code | 英国银行分类代码，与账号一起用于收款 |
| Model articles of association | 公司章程范本，一人公司直接用范本即可 |

一人注册英国公司&跨境收款指南（整合版）.pdf (13.9 MB)

---

> 本文整理自 [NodeLoc 原帖](https://www.nodeloc.com/t/108111)，作者 Cunningham520。206 步截图已镜像至图床，具体政策与费用请以各平台最新页面为准。
