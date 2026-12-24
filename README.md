# 运营林同学 · AI 运营 Skills

面向内容创作者和运营从业者的可复用 AI 工作流，把选题研究和公众号排版变成可执行的 Agent Skills。

## 技能目录

| Skill | 解决的问题 | 使用说明 |
| --- | --- | --- |
| [content-topic-workflow](content-topic-workflow/) | 对标账号研究、表格数据分析、历史表现比较与选题推荐 | [选题工作流使用说明](content-topic-workflow/使用说明.md) |
| [yunyinglin-wechat-layout](yunyinglin-wechat-layout/) | 按运营林同学的经典版或实操版风格完成微信公众号 HTML 排版 | [公众号排版使用说明](yunyinglin-wechat-layout/README.md) |

## 安装与调用

从 GitHub 下载或克隆此仓库，分别将所需的**完整技能子目录**（包含 `SKILL.md`、参考文件和资源）放到支持 Agent Skills 的客户端技能目录。例如 Codex 的 `~/.codex/skills/`。其他客户端以各自安装方式为准。

```text
~/.codex/skills/
├── content-topic-workflow/
│   ├── SKILL.md
│   ├── assets/
│   ├── agents/
│   └── references/
└── yunyinglin-wechat-layout/
    ├── SKILL.md
    └── references/
```

### 选题情报工作流

```text
用 $content-topic-workflow 分析我提供的对标数据，
结合我的账号定位、目标读者和个人经验，给出5个有证据的选题方向。
```

支持导入 Excel/CSV 等数据，也支持在用户自己授权的采集工具可用时接入数据；不附带接口额度、真实账号数据或后台定时器。

### 微信公众号排版

```text
用 $yunyinglin-wechat-layout 排版这篇公众号文章。
采用浅蓝居中章节标题和亮蓝步骤小标题，保留正文，
生成可复制的 HTML 和带复制按钮的预览页。
```

经典版适合认知、职场和方法论内容；实操版适合 AI 实践、工具演示与工作流分享。使用者应提供自己的署名及稿件。

## 注意事项

- 技能本身不提供 API 密钥、付费接口额度、账号凭证或后台服务。
- 实际运行能力依赖宿主客户端的文件、网页、数据及渲染工具；具体测试范围和限制请看各技能说明。
- 不要提交自己的私有配置、密钥、个人账号数据或未公开稿件。
- 本仓库为公开可见；暂未指定开源许可证。

