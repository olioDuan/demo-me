<a href="https://olioduan.github.io/demo-me/examples/yoga-waitlist.html"><img src="assets/zh/logo.png" width="830" alt="demo-me。先点一遍，再让 AI 动手。"></a>

把土豆姐 Lauren Tan 的 [in-your-own-words](https://github.com/cursor/plugins/tree/main/pstack/skills/in-your-own-words)，和 Matt Pocock、Google Antigravity 的 [grill-me](https://github.com/mattpocock/skills) 合在一起的 skill，最后再给你一个能点的 demo。

它解决的痛点，有位开发者在 grill-me 的推文下说过：

> “得先玩到一个 MVP，才答得出下一个问题。”
>
> [Alex Sidorenko，X](https://x.com/asidorenko_/status/2028842025164881920)（译自英文）

我们用三个 AI 模型测试，清单上的 24 个问题，它提出了 **22 个**。[怎么测的](#怎么测的)

```
npx skills add olioDuan/demo-me
```

[点一个真的 demo（英文）](https://olioduan.github.io/demo-me/examples/yoga-waitlist.html) · [其他安装方法](#安装) · [English](README.md)

<p><img src="assets/zh/demo-me.gif" width="600" alt="瑜伽馆老板想加候补。demo-me 先问最晚什么时候能取消，再复述一遍，最后给出能点的 demo。早上 5:40 直接帮睡着的 Mia 约课，她会错过课并被扣一次；先问她就不会。"></p>

## 三层，一次对话

### 1. 先问

<p><img src="assets/zh/1-ask.png" width="600" alt="现在最晚什么时候能取消？开课前都可以，最晚提前 2 小时，或者剩下的你来定。"></p>

一次只问一个问题，并标出它会选哪个。它先问你的处境，因为大家最常忘了说这些。不想再答了，就选“剩下的你来定”。

**来自：** Matt Pocock 的 [grill-me](https://github.com/mattpocock/skills)，以及 Google Antigravity 的 [/grill-me](https://antigravity.google/docs/commands/grill-me/)。

### 2. 复述

<p><img src="assets/zh/2-say-it-back.png" width="600" alt="一段话复述想法，然后问：你是这个意思吗？对，就是这样。不太对。"></p>

它用自己的话写一小段，也写上它替你选的答案。如果你提的某个要求已经对不上了，它会在这一步告诉你，这时还什么都没做。

**来自：** 土豆姐 Lauren Tan 的 [in-your-own-words](https://github.com/cursor/plugins/tree/main/pstack/skills/in-your-own-words)。

### 3. 点着看

<p><img src="assets/zh/3-try-it.png" width="600" alt="早上 5:40 空出一个位子，Mia 还在睡。选了直接帮她约上，7:10 她的手机显示错过了课。"></p>

你会拿到一个网页，样子粗糙，但真的能用。它挑出一到三件你没提过的事，换一个选项，假 App 马上跟着变。

**来自：** 这一层是我们自己的。有些问题，要看到结果才答得出来。

## demo 里能看到什么

<p><img src="assets/inside-the-demo.png" width="830" alt="demo 页面，六个部分标了编号，说明在下面。"></p>

1. **你没提过的事。** 你说空位要自动补上，但没说早上 5:40 空出来怎么办。
2. **会有反应的假 App。** 按钮能点，消息会变。
3. **真能做出来的选项。** 每个都写了好处和代价。都不合适，就写你自己的。
4. **快进时间。** 有些问题要过一会儿才出现。
5. **它替你猜的事。** 全都摆在明面上，猜错的你标出来。
6. **一键复制说明。** 你的想法、你的选择和它的猜测，直接交给写代码的 AI。

## 怎么用

输入 `/demo-me`，后面用一句话说你想做什么：

```
/demo-me <你的想法>
```

做新 App、加一个功能、挪一个按钮都可以：

- “demo me：一个和国外的爸妈打电话的 App”
- “demo me：给我的照片 App 加评论”
- “demo me：睡眠定时按钮放在这个页面的哪里？”

想再来一轮，就把复制的说明贴回来。它会接着你之前的选择，只问新的问题。

## 安装

**Claude Code、Codex、Cursor 等**

```
npx skills add olioDuan/demo-me
```

**不用终端：** 打开 [SKILL.md](skills/demo-me/SKILL.md)，全部复制到你的 AI 聊天里，再在下面写你的想法。普通聊天里问题会以文字出现，你回一个字母就行。

## 先说清楚

- 它帮你做决定，不负责设计整个产品。demo 用完就可以扔。
- 做 demo 要几分钟，慢的模型要久得多。
- 瑜伽馆和 Mia 都是编的例子。

## 怎么测的

2026 年 12 月，我们用 Gemini、GPT 和 DeepSeek 跑了 demo-me，每个项目每个模型各跑一次。

- **瑜伽课候补，3 场：** 清单上有 8 个问题，Gemini 和 DeepSeek 全部提到，GPT 提到 6 个。
- **另外三个项目，9 场，用户由人设卡片扮演：** 7 场达到了事先写好的标准。

这些都是对早期版本的小测试，不算正式评测。

## 致谢

第一层改编自 Matt Pocock 的 `grilling`（MIT），并参考了 Google Antigravity 的 `/grill-me`。第二层改编自 Lauren Tan 的 pstack 里的 `in-your-own-words`（MIT）。两份许可证都在 [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md)。demo-me 与他们没有从属关系，也没有得到他们的背书。

## 许可证

[MIT](LICENSE)
