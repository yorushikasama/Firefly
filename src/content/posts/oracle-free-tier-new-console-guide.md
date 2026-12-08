---
title: 【2026版】甲骨文免费永久四台云服务器开通指南
published: 2026-02-02
description: 甲骨文云控制台改版后，旧教程的流程大多失效。本文按新版界面完整走一遍：添加 VNIC 与子网、创建 AMD/ARM 免费实例、配置路由与防火墙，让新开的机器能正常 SSH 和 ping 通。
tags: [Oracle Cloud, 甲骨文, ARM, 云服务器, 免费]
category: 技术
image: ./images/oracle-free-tier-new-console-guide.avif
slug: oracle-free-tier-new-console-guide
author: 憨憨的小木屋
sourceLink: https://mp.weixin.qq.com/s/ZGXPae6ar7cjY4iZ8oY9zA
licenseName: CC BY-NC 4.0
licenseUrl: https://creativecommons.org/licenses/by-nc/4.0/
---

> **时效提醒（2026-12 复核）**：本文写于 2026 年 2 月。甲骨文已于 **2026 年 6 月 15 日**将 Always Free 的 Ampere A1 额度从 4 OCPU / 24 GB 减半为 **2 OCPU / 12 GB**（1500 OCPU 小时 + 9000 GB 小时/月），这是官方文档的现行口径。文中提到的「4c24g」「开四台」按新额度已不成立，实际操作请以控制台显示的 Always Free 标识为准。AMD Micro 仍是 2 台 1C1G、块存储仍是 200 GB，这两项未变。存量 4C24G 实例一旦被终止，无法再按旧配额重建。站内另有一篇 [甲骨文免费机实战记录](/posts/oracle-cloud-free-tier-arm-amd-proxy/) 记录了配额调整前后的实测数据，可对照阅读。

## 一、注册&可选配置

一般情况下我建议是开两台1c1g的amd云服务器，然后再开一台4c24g的arm服务器，当然你想开四台也可以，可以任意组合，因为甲骨文免费条件有一个是每人免费200g硬盘，但是每个服务器最低50g硬盘，也就是说你可以开任意四台，只要四台服务器硬盘大小合计不超过200g就行，也就是说你可以选择两台1c1g amd加上2台2c12g arm服务器，当然1台amd 3台arm这样组合，甚至你可以只开一台4c24g arm但是硬盘拉满200g都行，任意组合，只要知道免费配额是两台amd，4c24g的arm，合计200g硬盘即可。

## 二、添加vnic&子网

登录甲骨文后，有可能是默认语言是英语，在右上角个人哪里设置语言为简体中文即可。

![步骤 1](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/oracle-free-tier-new-console-guide/001.png)

在新建机器前，需要首先添加vnic以及配置子网，不然在新建实例的时候是勾选不了配置ipv4公网以及ipv6公网的，以前是没这一步，不知道甲骨文改了干啥。

进入到网络-虚拟云网络，添加vnic，填入这个vnic名称，ipv4 cidr块填入“10.0.0.0/16”，当然ipv4 cidr你也可以自定义，勾选分配ipv6前缀，其他的都不用改动，然后创建。

![步骤 2](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/oracle-free-tier-new-console-guide/002.png)

![步骤 3](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/oracle-free-tier-new-console-guide/003.png)

之后进入刚刚建立的这个vnic-子网，创建子网，同样的输入子网名称，ipv4 cidr块填入“10.0.0.0/24”，这里是子网的ipv4 cidr不是vnic的，再填入ipv6前缀，ipv6前缀前面已经自动分配了，所以只需要填入“01”或者其他字符即可，如果你不知道是啥意思照着我的来即可，其他的都不用改动，创建子网。

![步骤 4](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/oracle-free-tier-new-console-guide/004.png)

![步骤 5](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/oracle-free-tier-new-console-guide/005.png)

这时候vnic和子网均已经建立好了，不过还没有配置路由表，路由是不通的，但是没关系，后面我们自动配置即可，现在先不管。甲骨文这个默认没路由是真坑爹，我一开始搞了半天，我还那么怎么路由都不通，，，网上教程都过期了也没人说个这个事。

## 三、创建免费示例

子网搞定后就可以新建免费实例了，进入到计算-实例，创建实例，先填入实例名称，当然你用默认的也可以，然后更改系统镜像，当然你不更改也行，但是默认的是甲骨文自己的系统，我只能说不好用，我选择ubuntu，ubuntu分为精简版和常规版，看自己喜好，我是选择精简版不需要太多组件。

![步骤 6](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/oracle-free-tier-new-console-guide/006.png)

![步骤 7](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/oracle-free-tier-new-console-guide/007.png)

![步骤 8](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/oracle-free-tier-new-console-guide/008.png)

在选择镜像这里就会分出两个架构，一个是x86也就是amd机子用的，另一个就是arrch64，arrch64就是arm架构，如果你要开amd的机子，就选择常规版本，如果要开arm架构的机子，选择arrch64版本的系统。

然后选择配置，amd的机子只能是1c1g，不能更改的，最多只能建立两个amd的免费机子，他这里会显示“符合始终免费条件”，只有这一种配置是免费的，其他的要花钱！！！！有些地区会提示“服务限制状态”这个说明当前资源紧张，但是没太大影响，能开出实例就行。在展开的高级选项里面，取消掉全部监控，就是“Oracle Cloud Agent”。

![步骤 9](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/oracle-free-tier-new-console-guide/009.png)

![步骤 10](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/oracle-free-tier-new-console-guide/010.png)

如果镜像选择的是arm架构的，那这里配置这里也只能是amr架构的服务器，可以更改arm服务器配置，免费的最大4c24g，不要超了，超了得收费。注意，有些地区有其他规格的配置，请务必选择“符合始终免费条件”的配置。

![步骤 11](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/oracle-free-tier-new-console-guide/011.png)

我在第一节说了，甲骨文免费账号最大是能开四台服务器，可以任意组合，反正不管怎么样，别超了免费额度就行，超了免费额度会收费，免费账户又没绑定银行卡，会直接停机（应该是吧，我没超过不清楚）。

剩下的配置都不用管，然后进入到第二部分，这一部分也是不用管，直接默认设置即可。

![步骤 12](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/oracle-free-tier-new-console-guide/012.png)

在第三步，配置网络，选择刚刚建立的vnic和子网，勾选分配公网ipv4和分配公网ipv6，如果你一开始没建立vnic，这里是选不了的，一定要新建vnic后再建立实例才能勾选上分配公网ip。还需要添加ssh密钥，甲骨文在创建实例的时候是不支持密码登录ssh的，只能密钥，你可以选择甲骨文自动生成密钥，或者是上传自己的密钥都行，但是，如果是用甲骨文生成的密钥，请务必下载并保存好自己的私有密钥，不下载的话等下ssh登陆不上。

![步骤 13](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/oracle-free-tier-new-console-guide/013.png)

![步骤 14](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/oracle-free-tier-new-console-guide/014.png)

![步骤 15](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/oracle-free-tier-new-console-guide/015.png)

进入到第四部分，设置硬盘大小，默认且最小值是50g，不管是arm还是amd都是一样，而且整个账号共享200g的免费磁盘，我这里是开了两个50g的amd，还剩下100g的额度，就全分给了arm，如果是你是其他组合，自行分配硬盘大小，反正不要总和超过200g。注意默认的vpu，也就是磁盘性能是10，非常拉跨，直接拉满120，放心不收费。

![步骤 16](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/oracle-free-tier-new-console-guide/016.png)

最后确认无误，就可以创建实例了。有童鞋可能会问，为什么预估成本里面是有费用，不用管，实际上是0成本，免费的放心用。

![步骤 17](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/oracle-free-tier-new-console-guide/017.png)

当然了，创建实例可能会失败，爆api错误，为什么呢，因为你所在的地区没配额了，就是说你所在的地区开不出一台免费服务器，例如我这个账号地区能开出amd，但是arm机子开不出来，没配额，只能等有人下车（被封号）或者甲骨文扩容，有些地区人非常多，不但arm开不出来，amd也不行。不过嘛，这个是针对免费账户来说的，如果是如飞账户不受配额限制，具体请看下一节内容。

![步骤 18](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/oracle-free-tier-new-console-guide/018.png)

如果有配额，那就能正常创建，建好后就可以在实例那看到自己的机子和对应的ip地址，但是现在路由还没解决，是连不上这个服务器的。配额针对的是账户所在的整个地区，而不是正对你单个账户，你免费账户开不出来，别人也是开不出来的。

![步骤 19](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/oracle-free-tier-new-console-guide/019.png)

## 四、免费账户&升级

上面说了，免费账户受到地区配额的影响，会开不出来免费示例，但是升级账户是不受影响。那什么是免费账户呢？注册成功，没有绑定支付方式没有主动升级的，都是免费账户。登录的时候是有提示自己是免费账户，免费账户是有一个月300美元（或等值货币）的赠送金。

![步骤 20](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/oracle-free-tier-new-console-guide/020.png)

这个赠送金是只有一个月有效，你可以去开更高配置的服务器，花钱享受下甲骨文更贵的机器实例，反正一个月后赠金就消失了。注意，赠金消失不代表免费机器也消失，任何账户都可以使用免费机器，你不升级永远是免费账户，永远都可以用免费的服务器，当然了升级账户也是可以用免费的服务器。

免费账户是没有支付方式的，有人肯定会问，那注册的时候不是要绑卡吗？那个只是验证，不会加入到账户的支付方式里面。有人肯定会想，如果这样的话，我能不能一张卡注册多个甲骨文账号呢？恭喜你，你的账户马上就会被封了，甲骨文虽然是不会把验证卡加入到账户的支付方式，但是也依然会记录验证卡信息，一旦一卡多用，封号。

如果要升级也，，，，不简单，点击升级后会跳转到“升级和管理付款”页面，先添加自己的银行卡信息，会扣费120美元（或等额货币）验证，会退还，然后点击升级，如果运气好，就可以等待甲骨文的审核，没问题就是升级成功。

![步骤 21](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/oracle-free-tier-new-console-guide/021.png)

那如果运气不好呢？当然是著名的abc了，就是和注册甲骨文一样的提示，升级和注册账户都一样，看运气。但是，很多人都说，注册甲骨文后立马在同一个ip下升级，会更容易升级成功，这个还是很随缘，没人说得准。而且就算升级了，也要甲骨文审核，如果审核失败，大概率就是封号，拜拜。

![步骤 22](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/oracle-free-tier-new-console-guide/022.png)

升级号有什么好处呢？可以无视区域配额开免费实例，可以跨区域开服务器（当然是要收费的，硬盘费每个月就得好几刀）。免费号你只要不升级，永远不会扣钱，所以没必要就不要升级。

## 五、封号

甲骨文封号很迷，除了我刚刚说的一卡多号大概率封号外，莫名其妙也会封号，我6年前那个号就是莫名其妙被封了，反正随缘，当然其他人也有老号，活了6年的也大有人在。我只能说我运气比较倒霉。

有人会问，那我升级账户，不是免费账户会不会封号？包会的，甲骨文才不管你这的那的，就算你每个月实打实的花了钱，也会被封号，不过我听说花了钱的封号了也可以找客服解封（疑似，道听途说的罢了）。

所以说，运气，是注册和使用甲骨文的必要条件。我上面也说了，如果地区没免费实例配额怎么办，等人被封号就会释放了，你就可以去捡漏，要不然就等甲骨文扩容。

而且甲骨文封号不会和你说的，没有邮件通知，等你哪天发现机器断连，然后你会发现明明自己没改过密码但是登录甲骨文账号提示“密码错误”，那非常不幸，被封号了，你可以换个验证卡换个邮箱重新开始注册甲骨文。

## 六、配置路由&防火墙

回到最初的话题，刚刚新建了实例，也有ip地址，但是此时路由是不通的，但是没关系，可以让系统自动配置路由信息。进入具体实例信息，转到网络，点击最下面的“将公共子网连接到Internet”连接，然后系统就可以自动配置路由信息了。

![步骤 23](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/oracle-free-tier-new-console-guide/023.png)

![步骤 24](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/oracle-free-tier-new-console-guide/024.png)

![步骤 25](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/oracle-free-tier-new-console-guide/025.png)

等他配置好，你就可以用ipv4连接上服务器ssh了，但是，他这个自动化程序只会配置ipv4路由，ipv6依然是不通，不过没关系，我们手动配置下就行。还是在实例-网络这里，点击附加vnic路由表，进入路由规则，新建一条，刚刚已经自动生成ipv4路由表了，照葫芦画瓢新建ipv6的就行，提醒ipv6目的地是“::/0”。

![步骤 26](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/oracle-free-tier-new-console-guide/026.png)

![步骤 27](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/oracle-free-tier-new-console-guide/027.png)

这样ipv6也通了，小提示，如果再次新建实例也是用这个vnic，那路由表只需要配置一次，只要vnic相同就不用再配置路由表了。

不过，此时你会发现，自己能ssh连接到服务器，但是ping不同，因为防火墙没配置。回到刚刚具体实例-网络部分，点击子网，进入具体的子网规则配置，再转到安全，进入默认的安全配置。

![步骤 28](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/oracle-free-tier-new-console-guide/028.png)

![步骤 29](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/oracle-free-tier-new-console-guide/029.png)

再进入安全规则，可以看到默认是只有ssh也就是22端口放行，icmp都是有条件的放行，自然是ping不通。直接分别添加“::/0”和“0.0.0.0/0”放行全部协议，这样相当于放行了ipv4和ipv6全部端口，这时候就可以ping通服务器了。

![步骤 30](https://cdn.jsdelivr.net/gh/yorushika333-ship-it/blog-img/oracle-free-tier-new-console-guide/030.png)

不过放行全部是不太安全，可以只放行自己所需要的端口即可。注意了，如果其他实例子网相同，则防火墙规则也一样，所以如果需要不同的服务器不同的防火墙规则，请分配不同的子网。vnic下面有子网，不同的实例可以不同vnic，也可以同一个vnic但是不同子网。

还有一点，就是系统内也是有防火墙的，默认是只放行几个端口，如果需要其他端口记得放行系统内部防火墙，如果不知道命令，那就谷歌。所以你可以选择在子网那放行全部防火墙，然后配置系统内部防火墙，也是可以的。

至此，所有的配置均已完成，享受自己的甲骨文机器吧。
