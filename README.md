<div align="center">

<img src="assets/oosp-banner.svg" alt="OOSP — Object-Oriented Software Practice" width="100%">

<br><br>

![standard](https://img.shields.io/badge/standard-living-6da66d?style=flat-square)
![language](https://img.shields.io/badge/language-agnostic-6d8bb1?style=flat-square)
![spec](https://img.shields.io/badge/spec-16%20sections-d4a373?style=flat-square)
![convention](https://img.shields.io/badge/convention-over--config-c97a6d?style=flat-square)
![entropy](https://img.shields.io/badge/entropy-down-6da66d?style=flat-square)

![Markdown](https://img.shields.io/badge/AI%20spec-Markdown-000000?style=flat-square&logo=markdown&logoColor=white)
![HTML5](https://img.shields.io/badge/human%20docs-HTML-E34F26?style=flat-square&logo=html5&logoColor=white)

**站在巨人的肩上**

![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Stripe](https://img.shields.io/badge/Stripe-635BFF?style=flat-square&logo=stripe&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Anthropic](https://img.shields.io/badge/Anthropic-D97757?style=flat-square&logo=anthropic&logoColor=white)

<br>

一套 **语言无关、适配任何程序** 的工程执行标准——分层、每个业务对象一个类、组合非继承、约定胜于配置,让系统 **越改越简单**。

<br>

[![READ THE SPEC](https://img.shields.io/badge/READ-THE%20SPEC-d4a373?style=for-the-badge)](oosp.html)
&nbsp;
[![AI VERSION](https://img.shields.io/badge/AI%20VERSION-oosp.md-6d8bb1?style=for-the-badge)](oosp.md)
&nbsp;
[![REFERENCE LIBRARY](https://img.shields.io/badge/REFERENCE-LIBRARY-6da66d?style=for-the-badge)](references/index.html)

</div>

---

## 这是什么

**OOSP**(Object-Oriented Software Practice)是一套语言无关的工程执行标准。它不绑定语言或框架,只规定目标状态与做法,适配后端、前端、命令行与服务。

它有两份形态,各司其职:

| 文件 | 给谁看 | 形态 |
|------|--------|------|
| [`oosp.html`](oosp.html) | 给人看 | 图文并茂的完整手册,带分层、迁移、覆盖率等多张图 |
| [`oosp.md`](oosp.md) | 给 AI 看 | 精简版,只留必须遵守的高信号规则;在 `CLAUDE.md` 引用即强制 |

> 内容太多,AI 反而不遵守。所以人看的版本求全、求美,AI 看的版本求短、求准。

## 核心理念

<div align="center">

<img src="assets/oosp-layers.svg" alt="OOSP 分层架构" width="680">

</div>

- **分层**:Web / App / Service 同层(入口),都向下调用 **API**;API → Business → DataAccess;Common 放工具函数,供所有层调用。
- **每个业务对象一个类**,禁止一个类管多个对象。
- **组合非继承**;逻辑用无状态的类,数据用对象承载。
- **约定胜于配置**:用固定约定(分层、命名、文件路径、测试位置)取代配置和每次的选择。
- **主动降熵**:每加一个需求,顺带把它触及的代码迁成规范结构并删旧——让系统越改越简单。
- **前端**:禁止 SPA,页面与组件用统一模板,样式不进页面。

## 文档导航

| 入口 | 说明 |
|------|------|
| [规范 · 网页版 `oosp.html`](oosp.html) | 给人看的完整手册(图文并茂) |
| [规范 · 精简版 `oosp.md`](oosp.md) | 给 AI 看,CLAUDE.md 引用即强制 |
| [参考文档库 `references/`](references/index.html) | 思想来源,逐篇图文并茂 |

> 网页版(`.html`)在 GitHub 上点开是源码视图;开启 GitHub Pages 或本地打开即可看到渲染效果。

## 参考文档库

规范蒸馏自以下业内权威资料,每篇都整理成图文并茂的单页,见 [`references/`](references/index.html):

| 来源 | 取了什么 |
|------|----------|
| [A Philosophy of Software Design](references/a-philosophy-of-software-design.html) | 复杂度三症状、深 vs 浅模块、define errors out of existence |
| [TigerStyle](references/tiger-style.html) | 断言纪律、命名学 |
| [Building Effective Agents](references/building-effective-agents.html) | Agent 复杂度梯度、ACI / poka-yoke |
| [Effective Context Engineering](references/effective-context-engineering.html) | 最小高信号集、right altitude |
| [Painless Functional Specs](references/painless-functional-specs.html) | spec 是强制提前 design 的工具 |
| [The Twelve-Factor App](references/twelve-factor-app.html) | 配置与运行 |
| [K8s API Conventions](references/k8s-api-conventions.html) | 声明式、spec/status 分离 |
| [Online Migrations at Scale](references/stripe-online-migrations.html) | 在线迁移四阶段 |
| [Idempotency](references/stripe-idempotency.html) | 幂等键、退避加抖动 |
| [How SQLite Is Tested](references/how-sqlite-is-tested.html) | 覆盖率分档、故障注入 |
| [Antithesis](references/antithesis-deterministic-simulation.html) | 决定性模拟测试 |
| [Using LLMs to Write Code](references/using-llms-to-write-code.html) | 人 / AI 分工 |
| [Software 2.0](references/software-2-0.html) | 写约束与目标,让模型搜出程序 |
| [Aider Repo Map](references/aider-repo-map.html) | 结构性压缩 > 截断 |

## 怎么用

在你项目的 `CLAUDE.md` 里加一句,其余规则全在 `oosp.md`:

```
读取 oosp.md 并必须遵守。
```

然后每个任务:先定落哪层、接口的入/出/错、不变量;先写测试;再实现;最后对照交付自查并真正跑测试。改老代码时,碰哪片就先把哪片迁成规范结构,不在老代码上堆叠。

真正的强制点是钩子与 CI(见规范第 14 节):AI 读到后会检查项目是否已接入,缺则提示安装。

---

<div align="center">

**分层 · 每个业务对象一个类 · 组合非继承 · 约定胜于配置 · 越改越简单**

</div>
