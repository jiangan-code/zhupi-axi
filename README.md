<h1 align="center">朱批 · zhupi-axi</h1>
<p align="center">
  <a href="https://github.com/jiangan-code/zhupi-axi/actions/workflows/ci.yml"
    ><img alt="CI" src="https://img.shields.io/github/actions/workflow/status/jiangan-code/zhupi-axi/ci.yml?style=flat-square&label=ci"
  /></a>
  <a href="https://github.com/jiangan-code/zhupi-axi/actions/workflows/release-please.yml"
    ><img alt="Release" src="https://img.shields.io/github/actions/workflow/status/jiangan-code/zhupi-axi/release-please.yml?style=flat-square&label=release"
  /></a>
  <a href="https://www.npmjs.com/package/zhupi-axi"
    ><img alt="npm" src="https://img.shields.io/npm/v/zhupi-axi?style=flat-square"
  /></a>
  <a href="https://img.shields.io/badge/platform-macOS%20%7C%20Linux%20%7C%20Windows-blue?style=flat-square"
    ><img alt="Platform" src="https://img.shields.io/badge/platform-macOS%20%7C%20Linux%20%7C%20Windows-blue?style=flat-square"
  /></a>
  <a href="LICENSE"
    ><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-C93F2B?style=flat-square"
  /></a>
</p>

<h3 align="center">Agent 呈卷，执笔朱批——当富文本也装不下你的审阅。</h3>

<p align="center"><strong>简体中文</strong> · <a href="README.en.md">English</a></p>

<p align="center">
  <img alt="朱批 zhupi-axi 交互闭环示意" src="assets/zhupi-banner.svg" width="960" />
</p>

HTML 是新一代图卷，**朱批（Zhupi）**是人机共阅的批注案台。

古人阅卷校书，讲究「朱笔圈点、丹铅勘误」——看中哪句便在眉端直批，何须另修一封长信描述“第三页左数第二行”。
今天你的智能体把方案、对比、架构图或报告写成网页呈上案头，**朱批**在本地浏览器中为你展卷：想改哪里，直接点选哪里、落下批语，智能体便能原样领批修订。
从此告别反复截图框选，也不用再打字解释“左边第二个框再往右一点”。

## 入案安装

```sh
npx skills add jiangan-code/zhupi-axi --skill zhupi
```

随后直接召唤你的智能体：

```text
/zhupi 我们在这里推敲一下技术方案
```

或者什么都不装，把下面这句话发给任何能跑命令行工具的智能体：

```text
用 `npx -y zhupi-axi` 把我们刚才讨论的内容写成一份交互式产品计划或技术方案。
```

支持 Claude Code、Codex、OpenCode、GitHub Copilot CLI、Cursor 与 VS Code。
[会话钩子（Session Hook）、插件与源码安装方式](docs/install.md)

## 执笔能做什么

- **朱笔直指，免去口述** - 点选页面任意元素或划选文字段落，直接写下眉批送回智能体，定位分毫不差。
- **白板亲手改图** - 智能体画出的 Mermaid 图表可一键展开为交互白板，随手挪移节点、重拉连线。
- **逐轮校勘比对** - 每一轮修订都会列出改动清单，顺着批注逐处核验上下文变化。
- **版式错位自检** - 自动查出被截断、溢出或遮挡的文字与控件，由你勾选需要智能体返工修复的条目。
- **开箱即呈好卷** - 内置多套可视化谱录（Playbooks），引导智能体默认产出层次分明的方案页、对比表与设计探索稿。
- **合卷随时外发** - 一键将本地资源内联导出为单个离线 HTML 文件，或在需要时发布为在线访问链接。

## 案头隐私边界

朱批把所有网页图卷与批注记录保存在你的本机案头。朱批可自动监听 Tailscale 组网地址；当监听 Tailscale 或其他非本地环回地址时，能访问该审阅端口的设备无需登录即可打开审阅页，详见[网络绑定说明](docs/reference.md#network-binding)。
只有在你主动执行 `zhupi-axi share` 时，页面才会发布到第三方托管服务 [ht-ml.app](https://ht-ml.app)（默认公开访问，加上 `--private` 则生成口令保护）。
默认不向任何第三方发送遥测数据；若在自定义构建中配置了匿名命令计数，也可随时通过 `ZHUPI_AXI_TELEMETRY=0` 关闭，你的文件与提示词绝不外传。

## 机枢流转

朱批遵循 [AXI](https://axi.md)（Agent eXperience Interface）规范：专为智能体打造的命令行交互界面，无需配置或常驻 MCP 服务器。

```text
智能体呈卷 page.html  →  zhupi-axi page.html 本地展卷  →  你执笔圈点眉批  →  智能体领批修订原文件
```

- [参考手册](docs/reference.md) - 完整命令、参数、环境变量与键盘快捷键
- [自托管分享服务](docs/self-hosting-share.md) - 对接你自己的内网或私有分享后端

## 参与贡献

详见 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 致谢

本项目基于 [Kun Chen](https://github.com/kunchenguid) 开源的 [`lavish-axi`](https://github.com/kunchenguid/lavish-axi)（MIT License），保留其核心 AXI 本地 HTML 审阅闭环，并以中国传统古籍校勘与奏折「朱批」文化重塑品牌与文档体验。
