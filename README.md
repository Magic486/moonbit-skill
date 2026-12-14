# MoonBit Skills

三套中文 Agent Skills，分别用于 MoonBit 开发、比赛项目交付和月赛规则核对。每个目录都有独立的 `SKILL.md` 入口，三套指南通过相对路径互相引用。

| 要做的事 | 使用的 Skill | 示例 |
| --- | --- | --- |
| 写代码、排查编译错误、补测试 | [moonbit-agent-guide](moonbit-agent-guide/SKILL.md) | `$moonbit-agent-guide 检查这个包在 JS 后端的编译错误，并补一个回归测试。` |
| 选题、评估工程规模、验证和发布 | [moonbit-hackathon-delivery](moonbit-hackathon-delivery/SKILL.md) | `$moonbit-hackathon-delivery 对照 README 和实际代码，列出送审前还缺的验证。` |
| 查当期规则、检查材料、分析审核反馈 | [moonbit-monthly-contest](moonbit-monthly-contest/SKILL.md) | `$moonbit-monthly-contest 核对 2026 年十二月报名要求，区分报名与结项条件。` |

## 安装到 Codex

下载 [ZIP](https://github.com/Magic486/moonbit-skill/archive/refs/heads/main.zip) 并解压，将三个 `moonbit-*` 子目录并列放入 `~/.codex/skills/`。已有同名目录时先比较内容，保留自己的修改。重新打开 Codex 会话后即可按名称调用。

也可以在 PowerShell 中运行以下命令。脚本会跳过已有的同名目录。

```powershell
git clone https://github.com/Magic486/moonbit-skill.git
$skills = Join-Path $HOME '.codex/skills'
New-Item -ItemType Directory -Path $skills -Force | Out-Null
foreach ($name in 'moonbit-agent-guide', 'moonbit-hackathon-delivery', 'moonbit-monthly-contest') {
    $target = Join-Path $skills $name
    if (Test-Path -LiteralPath $target) {
        Write-Warning "已跳过已有目录 $target"
        continue
    }
    Copy-Item -LiteralPath (Join-Path 'moonbit-skill' $name) -Destination $target -Recurse
}
```

## 使用范围

- [赛期记录](moonbit-monthly-contest/rules)按月份保存。报名时应重新核对当期官方通知和表单，遵守申报书的本人撰写要求。
- 本仓库仅包含指南及参考资料。公开版将个人工作目录、账号和 SSH 设置改为通用说明，同时移除了历史材料中的个人联系方式和临时授权链接。
- 工具链和依赖版本按具体项目选择。历史案例中的测试数、代码行数和提交数仅描述该案例。

## 来源与许可

这是社区整理版。开发指南基于 [moonbitlang/moonbit-agent-guide](https://github.com/moonbitlang/moonbit-agent-guide)，保留其 [Apache-2.0 许可证](moonbit-agent-guide/LICENSE)。月赛指南由 [Milky2018/osc2026-guide](https://github.com/Milky2018/osc2026-guide) 改编，保留其 [Apache-2.0 许可证](moonbit-monthly-contest/LICENSE)。项目交付指南单独收录。
