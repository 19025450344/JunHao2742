# JunHao Skills

JunHao 的开源 AI Skills 仓库。

当前只保留一个 Skill：

| Skill | 解决什么问题 | 状态 |
| --- | --- | --- |
| [`junhao-research`](skills/junhao-research/) | 用用户自己的付费 TikHub API 调研全平台账号、作品、评论、字幕和公开数据，执行前先算请求与费用 | v0.7.1-junhao.1 |

## junhao-research

`junhao-research` 是一个 API-first 的全平台社媒调研 Skill。它会先查端点和价格，再跑 1-3 条小样本，最后在用户确认后批量采集账号、作品、评论、字幕和公开数据，并输出可回溯的 JSON、Markdown、CSV 或 Excel 资产。

它能处理：

- 抖音、小红书、视频号、TikTok、YouTube、B站、快手、微博、Instagram、X、Reddit、知乎等平台；
- 账号资料、作品列表、单条详情、评论、字幕、公开互动和关键词搜索；
- 单篇内容、账号批量、话题调研、评论洞察、逐字稿和结构化表格；
- 端点发现、请求数拆算、费用预估、1-3 条小样本验证、批量采集和脱敏交付。

## 先说清费用

Skill 代码采用 MIT 协议免费开源，但 TikHub 是第三方付费 API：

- 用户自行注册、充值并配置自己的 `TIKHUB_API_KEY`；
- JunHao 不自建、不代理、不转售 TikHub，API 服务、收费、稳定性和售后由 TikHub 负责；
- 每次批量调研前，Skill 会先拆请求数、查询具体端点价格、给出费用预估，只跑 1-3 条样本，确认后再批量；
- 价格、免费额度和端点会变化，以 [TikHub 价格页](https://tikhub.io/pricing)、[接入指南](https://tikhub.io/getting-started)和具体端点文档为准。

## 安装

发布到你自己的 GitHub 后，把下面命令里的 `<your-github-username>` 换成你的 GitHub 用户名：

```bash
npx -y skills@latest add <your-github-username>/junhao-skills \
  --skill junhao-research \
  -y
```

安装后可以直接说：

```text
调用 junhao-research，抓这个小红书账号近 100 条作品和每条一页评论。
先查 TikHub 端点和价格，拆算请求数与预计费用，只跑 1-3 条样本。

调用 junhao-research，调研这 20 个抖音账号。
Skill 免费和 API 付费要分开说明，批量前先给我费用预览。

调用 junhao-research，处理这份已有的社媒 Excel。
保留原始文件，清洗去重后生成账号、作品、评论洞察和选题。
```

## 配置

Key 只放在用户自己的本机环境变量或 macOS Keychain，禁止发到聊天或提交到 Git：

```bash
export TIKHUB_API_KEY="替换成你自己的 Key"
python3 .agents/skills/junhao-research/scripts/tikhub_request.py --check-config
```

更多配置、估价和请求说明见 [`references/configuration.md`](skills/junhao-research/references/configuration.md) 与 [`references/paid-api-route.md`](skills/junhao-research/references/paid-api-route.md)。

## 开源来源

本仓库是基于 [`aslanyushengjiang-coder/shengjiang-skills`](https://github.com/aslanyushengjiang-coder/shengjiang-skills) 的 MIT 开源版本整理出的 JunHao 命名版本。原始版权声明已保留在 [`LICENSE`](LICENSE) 中。

## License

[MIT](LICENSE)
