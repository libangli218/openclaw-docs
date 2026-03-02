---
name: openclaw-docs
description: Fetches OpenClaw official documentation on demand to answer questions about installation, configuration, channels, Gateway, CLI, and related topics. Use when the user asks about OpenClaw, openclaw setup, channels (WhatsApp/Telegram/Discord etc.), Gateway, openclaw CLI commands, or OpenClaw docs.
---

# OpenClaw 文档知识库

回答 OpenClaw 相关问题时，按需从官方文档获取内容并基于文档回答。不打包文档副本，始终与官网一致。

## 何时使用本 Skill

用户问题涉及以下任一情况时使用本 skill：

- OpenClaw、openclaw 的安装、配置、使用
- 渠道：WhatsApp、Telegram、Discord、iMessage、Slack 等
- Gateway 网关、远程访问、配置
- CLI 命令（如 `openclaw gateway`、`openclaw onboard`、`openclaw channels` 等）
- 节点、插件、模型提供商、故障排查
- 明确要求「查 OpenClaw 文档」「按官方文档来」

## 四步流程

1. **取索引**  
   用 `mcp_web_fetch` 请求 `https://docs.openclaw.ai/llms.txt`，得到全站文档目录（标题 + 链接）。可先查阅本 skill 下的 [reference/](reference/README.md) 确定大致分类，再在索引中定位具体页面。

2. **选文档**  
   根据用户问题从目录中选出最相关的 1～3 个文档。优先匹配标题与路径关键词（如 getting-started、quickstart、telegram、whatsapp、gateway、configuration、troubleshooting、cli/xxx）。

3. **取正文**  
   对每个选中的 `.md` URL 再请求一次（同一域名下的 `https://docs.openclaw.ai/.../*.md`），拿到该页的 Markdown 正文。

4. **回答并注明来源**  
   基于拉取到的正文回答用户。在回答中注明来源：文档标题 + 对应链接（如 `[Getting Started](https://docs.openclaw.ai/start/getting-started.md)`）。若文档无相关内容则如实说明，不编造。

## 回答规范

- 仅引用官方文档内容与链接，不把文档改写成「官方说法」式概括。
- 涉及配置、命令、步骤时，以文档为准；可摘录关键片段并附链接。
- 若多篇文档相关，可综合引用并分别注明来源。

## 索引与链接格式

- 全站索引：`https://docs.openclaw.ai/llms.txt`
- 单页正文：`https://docs.openclaw.ai/<path>.md`（例如 `https://docs.openclaw.ai/start/getting-started.md`）
- 索引每行形如：`- [Title](https://docs.openclaw.ai/xxx/yyy.md)`，按行或正则提取标题与 URL 即可。

## 补充

- 详细分类与常用文档入口见 [reference/](reference/README.md) 目录（按主题拆分为多个文件），便于先定主题再查索引。
