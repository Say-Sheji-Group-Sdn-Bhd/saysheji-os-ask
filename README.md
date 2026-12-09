# 研究台 · Research Desk
**不会问也没关系：丢一句粗略的问题，拿回一份有来源、今天就能照着做的完整答案。**
**No need to know how to ask: drop a rough question and get back a complete, sourced answer you can act on today.**

> Saysheji OS · saysheji-os-ask

## 中文

### 它帮你做什么
- 你只说一句模糊的话，它先讲清楚它理解的真正问题，再一次问你最多三个它猜不到的东西。
- 它自己上网做研究，几个研究员同时搜、同时读，你只要等大约 5 到 10 分钟。
- 每个价钱、规定、工具限制，在交给你之前都跟原文核对过。
- 你拿到一份完整答案：一句话结论、什么决定成败、做得好的人怎么做、几条路怎么选、今天 30 分钟内能完成的第一步，还有哪些说法要小心、什么时候要重查。
- 答案显示在屏幕上，同时存成一个 markdown 文件，之后可以回来看，或交给 `boss-pa-project-consultant` 变成真正的项目。

### 适合谁 / 不适合谁
适合：心里有个大方向的问题，但不知道从哪里问起的老板，例如「Claude Code 可不可以帮我回复客人的 WhatsApp?」「我的课要怎么定价?」
不适合：一句回复就能做完的小事，例如改一封 email、看一段代码为什么报错，这种直接叫 Claude Code 做就好；也不适合需要即时数据或正式法律、财务意见的决定。

### 装之前要有
- Claude Code。
- 允许 web search 和 web fetch。第一次搜索可能会跳出权限询问，两个都要允许，研究才跑得起来。
- 其他什么都不用：不用设置，不用笔记系统，不用先装别的 skill。

### 怎么装
最简单：打开 Boss PA 训练网站 bosspa.saysheji.my 的「安装」页，复制那段 prompt 贴进 Claude Code。

想自己打指令：

```bash
npx skills add Say-Sheji-Group-Sdn-Bhd/saysheji-os-ask
```

### 装好之后怎么开始
在新的 Claude Code 对话里，像问朋友一样直接问，例如：**"Claude Code 可不可以帮我回复客人的 WhatsApp?"**

或者点名叫它：输入 **`/saysheji-os-ask`**，后面接你的问题。你用什么语言问，它就用什么语言答。整个过程大约 10 到 15 分钟，大部分时间是等。

### 它不会做的事
- 不会教你「下次应该怎么问」，你来是要答案的。
- 不会假装搜过。网络工具不能用时，它会在答案最上面老实说，只用模型本身知道的内容，并且标明。
- 在你电脑上只看不动：不安装、不下载、不改设置，等你读完答案说 yes 才动手。
- 没核对过的数字不会出现在答案里。

### 更新
跟其他 Boss PA skill 一起，用 boss-pa-update 更新。

## English

### What it does for you
- You say one vague sentence; it tells you how it understood the real question, then asks at most three things it cannot guess, once.
- It researches the web itself, with several researchers searching and reading at the same time, while you wait about 5 to 10 minutes.
- Every price, rule and tool limit is checked against its original source before it reaches you.
- You get one complete answer: the bottom line, what decides success, how people who do it well actually do it, the options and the pick, a first step you can finish in 30 minutes, and which claims to hold loosely and when to recheck.
- The answer shows on screen and is saved as a markdown file you can return to, or hand to `boss-pa-project-consultant` to turn into a real project.

### Who it is for
For: owners with a big, rough question and no idea where to start, such as "can Claude Code reply to my customers on WhatsApp?" or "how should I price my course?"
Not for: small jobs one reply can finish, like fixing an email or explaining a code error (just ask Claude Code directly); nor decisions that need live data or formal legal or financial advice.

### Before you install
- Claude Code.
- Web search and web fetch allowed. The first search may bring up a permission prompt; allow both, or the research cannot run.
- Nothing else: no setup, no note system, no other skill needed first.

### Install
Simplest: open the Install page on the Boss PA training site bosspa.saysheji.my, copy the prompt and paste it into Claude Code.

Or run it yourself:

```bash
npx skills add Say-Sheji-Group-Sdn-Bhd/saysheji-os-ask
```

### Start using it
In a new Claude Code session, ask the way you would ask a friend, for example: **"Can Claude Code help me reply to my customers' WhatsApp?"**

Or call it by name: type **`/saysheji-os-ask`** followed by your question. It answers in the language you write in. A full session takes about 10 to 15 minutes, mostly waiting.

### What it never does
- It never lectures you on how you should have asked. You came for an answer.
- It never pretends to have searched. If the web tools fail, it says so at the top of the answer and labels what comes from the model's own knowledge.
- On your computer it only looks: nothing is installed, downloaded or configured until you have read the answer and said yes.
- No number reaches the answer without being checked.

### Updates
Update it together with your other Boss PA skills, using boss-pa-update.

---
MIT License. Derived from an MIT-licensed original; see LICENSE. © 2026 Say Sheji Group Sdn Bhd for the changes.
Saysheji · 说清楚，做到底。
