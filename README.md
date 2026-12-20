# daizhige-agent-access-skill

让 AI agent 通过接口使用殆知阁古籍文本库（https://admin.daizhige.net/api）的 skill：全文搜索、读取原文、校改正文和元数据、目录改名。

适用于 Claude Code、Codex、Cursor、OpenCode 等任何支持 `SKILL.md` 的 agent。

## 安装

需要 Node.js 22.20 或更高版本。

```bash
# 装到当前项目，按提示选择 agent
npx skills add daizhige-org/daizhige-agent-access-skill

# 装到用户目录，所有项目可用
npx skills add daizhige-org/daizhige-agent-access-skill -g

# 指定 agent，不再询问
npx skills add daizhige-org/daizhige-agent-access-skill -g -a claude-code -y
```

更新和卸载（装在用户目录的，加 `-g`）：

```bash
npx skills update daizhige-access
npx skills remove daizhige-access
```

[`skills`](https://github.com/vercel-labs/skills) 是第三方工具，默认发送匿名使用统计，详见其文档。

不用 npx 时，把 `skills/daizhige-access` 目录复制到 agent 的 skills 目录即可，如 Claude Code 的 `~/.claude/skills/`。

## 配置 token

访问文本库需要 token，由殆知阁管理员签发，分只读和可编辑两种。启动 agent 之前设置环境变量：

```bash
export DZW_TOKEN='你的 token'
```

- 不要把 token 写进代码、聊天记录或 git。泄露后请立即联系管理员撤销。
- 用有编辑权限的 token 修改，保存后立即生效。只需查阅时，请使用只读 token。

## 使用

安装后直接向 agent 提出要求，例如：

- 在殆知阁文本库里查「學而時習之」见于哪些书
- 核对这段引文与库中原文是否一致
- 把某页第 42 行的「誤字」改为「正字」

agent 运行示例代码需要 Python 3，不必安装其他库。
