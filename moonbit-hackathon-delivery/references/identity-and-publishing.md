# 账号、真实贡献与发布

适用：首次提交前、切换账号/机器、创建仓库、推送、发布 Mooncakes、登记队员。只读取确认所需的身份字段，不输出 token、登录文件或 SSH 配置内容。

## 默认先本地，身份逐项目指定

没有默认发布账号。项目开发完成先保存在本地，不自动上传、创建 remote 或登录 Mooncakes。GitHub owner/repo、Git author/committer、Mooncakes 发布账号和 namespace 可按不同项目分别设置，不能从当前登录、模板、已有 remote 或上一项目推断。

身份未指定时继续本地开发：需要模块名可使用明确标为临时的本地 namespace，repository 等可选元数据留空，正式地址与申报身份写待定；不要填入历史账号。不得为保持提交数冒用继承的全局 Git 身份；缺少可核实提交身份时保留源码与真实阶段日志，待用户指定后处理提交，不伪造时间或重写已公开归属。用户提供目标后统一更新模块/import、元数据、文档及对应项目局部 Git 配置，并重跑受影响验证。

## 谁应该提交、谁算贡献者

| 身份 | 应如何确定 | 未指定时的处理 |
|---|---|---|
| 报名者/队长 | 真实参赛者本人或其明确授权的队长；使用真实队员 GitHub ID | 以用户实际报名资料为准，不猜姓名/联系方式 |
| GitHub 仓库 owner | 用户指定的个人或有权限的组织 | 待指定，不创建远程仓库 |
| GitHub 上传账号 | 已获授权且有目标仓库写权限的账号 | 待指定，不借用当前登录 |
| Git author | 对应实际负责该变更的贡献者；AI 代理经本人授权提交其负责并审阅的 AI 辅助工作 | 未核实时不冒用全局身份；保留源码与阶段记录 |
| Git committer | 实际把变更形成提交/合并的人，保留真实记录 | 与本次实际提交者核实，通常与 author 相同 |
| Co-author/贡献者 | 实际参与且同意署名者；贡献关联取决于提交中的有效身份 | 不为了榜单添加无贡献账号 |
| Mooncakes 登录者 | 具有模块 namespace 发布权限的真实登录账号 | 待指定，不启动登录或发包 |
| 模块 namespace | 登录者拥有或平台明确授予权限的 namespace | 正式 namespace 待定；本地临时名不能当发布目标 |

仓库 owner、上传账号、提交作者和 GitHub Contributors 是不同概念。改 repo owner、origin、`user.name` 或由某人 push，并不会自动把历史贡献归给该人。GitHub 按提交 email 关联账号；使用该贡献者已验证邮箱或 GitHub 提供的 noreply 地址。仓库组织名可以与模块 namespace 不同，只要权限和来源说明有效。

AI 代理/工具不虚构成真实参赛队员。按工具要求和用户偏好如实披露 AI 协助；真实人类合作者才以其认可的身份登记队员和共同作者，工具署名不能当人类团队贡献证明。上游作者、外部贡献者与报名队员也不能混为一谈。

移植、fork、维护他人项目必须保留原许可、作者和可追溯上游历史/来源；本期新增工作用明确提交或 PR 证明。禁止把别人的历史 author 改成报名账号。发现误用身份先纠正当前 repo 配置；已公开历史不为“刷贡献”重写，必要的历史修复另按用户授权处理。

## 首次提交前核对

在**目标项目目录**执行只读检查：

```sh
gh api user --jq '{login,id}'
git config --show-origin --get user.name
git config --show-origin --get user.email
git remote -v
git log -5 --format='%h %an <%ae> | %cn <%ce>'
```

远程 URL 若意外嵌入 token，不原样展示；先隐藏敏感段并修复 URL。查看 email 只输出本次必要的身份，避免收集全机器账号信息。

对**新项目/后续本人贡献**使用 repo 局部配置，不能批量修改全局身份污染其他项目：

```sh
git config --local user.name '<已核实的贡献者名称>'
git config --local user.email '<该账号已验证邮箱或官方 noreply>'
```

从本项目指定账号的设置或可靠已有证据核实 noreply，不瞎编数值 ID，不使用电脑登录名、`root@host` 或上个项目邮箱。检查新提交的 author/committer 与预期相符后再推送。真实团队成员分别保留自己的提交；合并既有贡献不得统一洗成队长名字。

## GitHub 发布

1. 确认当前任务授权创建/公开/推送到目标仓库。授权清楚就直接执行，不重复确认。先完成文件清理和可审阅版本。
2. 读取目标仓库现状。不存在才创建；若存在检查 owner、内容、权限和默认分支，不能覆盖其他项目。
3. 新建公开仓库时保留真实本地历史；配置不含凭据的 remote，正常推送。已有开发公开授权时尽早公开调研/方案，再持续提交；若用户要求延后公开，准确披露首次公开时间。
4. 查询 `gh repo view <owner/repo> --json nameWithOwner,visibility,defaultBranchRef,url`。检查实际默认分支包含最终文件/提交，不假定它叫 main。
5. 检查最终 SHA 的 CI，不能只拿前一次绿色结果。可用 `gh run list --repo <owner/repo> --commit <sha>`，选择对应运行，再看 status/conclusion 与失败步骤。
6. 创建与版本一致的 tag/release，正文用 UTF-8 notes 文件传给 `--notes-file`。不要把本地源码备份、Linux 快照或凭据作为 release 附件。正常推送成功后无需额外 API 复写。
7. 最终核对本地 HEAD、远程默认分支 SHA、tag 的代码来源；后续仅文档变更时区分包代码冻结提交和最终材料提交。

示例占位值应先替换，不照抄到未知仓库：

```sh
gh release create v<version> --repo <owner/repo> --target <verified-sha> --title '<project> <version>' --notes-file <project-local-notes>
```

### 网络失败的有限恢复

先确认 GitHub 上远端 HEAD，避免超时后重复创建/推送。优先修复网络或使用已有官方认证方式。不要关闭 TLS 校验、把 token 塞进 remote、强推或重建公开历史。

仅在正常 Git 传输持续失败且已认证 GitHub API 可用、原推送仍在授权范围内时，才考虑 Git Data API：保留本地真实 parent/tree/author/committer/message；提交前确认远端 parent 未变化；逐项验证生成对象，更新 ref 使用 `force:false`。不能重造日期或为了 SHA 匹配任意修改元数据；难以保留原提交时停止该恢复路径并说明。恢复脚本留在私有工作目录，不变成每个参赛库的功能。

## Mooncakes：浏览器和 CLI 分别核对

官方参考：[Use and publish packages](https://docs.moonbitlang.com/en/latest/toolchain/moon/package-manage-tour.html)、[Module Configuration](https://docs.moonbitlang.com/en/latest/toolchain/moon/module.html)。命令与配置以当前工具链帮助为准。

### 登录与 namespace

1. 记录 `moon version --all` 与实际 MOON_HOME。独立工具链、Linux、Windows 可能使用不同 credentials；GitHub CLI 登录和浏览器登录也互不代表 Mooncakes CLI 已登录。
2. 首次注册按当前 `moon register --help` 与官方页面；已有账号按 `moon login --help` / `moon login`。使用官方 OAuth/GitHub 登录流程。用户自行输入密码/二次验证码；仅在具体等待登录时提示用户完成这一动作。
3. 登录用户必须是**本项目指定的目标账号**。目标未指定时保持本地，不启动登录；发现其他现成账号时不能“先借它发包”。如果浏览器账号错，切换至目标账号后重新授权；不要靠改 `moon.mod` 绕过权限。
4. 如凭据格式包含 username/login，只读取该非敏感字段作核对，不打印整个 JSON。登录证据不明确时不能用 token 内容推测用户；通过官方账户页面/CLI 结果确认。
5. 检查 `moon.mod`（旧项目兼容读取 `moon.mod.json`）：`name` 为实际有权限的 `<namespace>/<module>`；替换模板 username；version 使用未发布的语义版本；license、description、repository、readme 与当前项目一致。组织 repo 与个人 namespace 可以不同。

登录产生的 `credentials.json` 是秘密，存于工具链/用户配置中而非源码。通常沿用正式凭据存储。切换 MOON_HOME 必须转移凭据时，只在当前授权环境内最小化临时复制，目标目录先忽略，完成后删除临时副本；不把 Windows 登录文件传给远端或打包，不删除用户原有凭据。临时复制绝不是登录其他账号的方法。

### 发布前与发布

1. 确认版本尚未发布；失败重试前也先查询它是否已存在。版本已存在时不要尝试覆盖；修复代码后按变更递增版本。
2. 完成 check/build/test、README 命令、公开 API 检查和来源许可；对实际配置调用当前支持的 `moon package --list`、`moon package`，检查归档清单及内容，详见分发边界。
3. 如当前命令支持，可用 `moon publish --dry-run` 查看准备过程；它不能替代真实归档检查或发布后安装。以 `--help` 确认行为，不假设所有版本支持相同参数。
4. 已授权且账号/文件/测试均正确后执行 `moon publish`。记录 module、version、响应和公开 URL，隐去 token/授权码；凭据操作不进入日志。
5. 核对确切版本 `https://mooncakes.io/docs/<namespace>/<module>@<version>` 与公开 registry 元数据，确认版本、许可证、repo 正确。旧浏览器标签不会自动变成新版本。
6. 发布若报错/超时，先查询目标版本。存在且可安装则验证其内容，不盲目再发；不存在才按明确错误修复重试。权限不符不切换到他人账户，版本冲突不覆盖，核心测试失败不忽略。

### 必须从发布包独立消费

在项目内忽略目录（例如 `_build/consumer-checks/<unique>`）创建独立消费模块，避免污染主模块和父 workspace。公开注册表测试不能处于把依赖重定向为本地源码的 moon.work 中。

```sh
moon add <namespace>/<module>@<exact-version>
```

确认解析出的确切版本，导入**公开子包**并执行代表性 API。不是只 import 编译空程序，也不是跑库本身的测试冒充消费。支持几个后端就验证相应后端；原生系统库在 Linux 从下载包编译 C 桥、链接并真实调用，确认头文件/必要源码随包存在。

发布前还可从实际 zip 解包，在独立 `moon.work` 中做本地消费验证，尽早发现漏文件和 API 问题；这不能替代发布后的 registry 消费。分别记录库测试数、消费者测试数、环境和实际结果，不能把库 + 消费者计数混为增长。

### CI 与凭据

普通公共 CI 执行 check/build/test/示例/归档消费，不需要发包凭据。不把个人 token 写入 workflow 或公开变量；用户未要求自动发包时不增加 release 自动发布权限。若明确需要自动发布，再按平台当前支持的秘密管理和最小权限设计。

## 贡献身份的官方参考

- [GitHub commit email](https://docs.github.com/en/account-and-profile/how-tos/email-preferences/setting-your-commit-email-address)：提交 email 与账号关联、repo 局部设置。
- [Multiple authors](https://docs.github.com/en/pull-requests/how-tos/commit-changes/creating-a-commit-with-multiple-authors)：真实共同作者及其关联 email。
- [Missing contributions](https://docs.github.com/en/account-and-profile/how-tos/contribution-settings/troubleshooting-missing-contributions)：分支、邮箱和显示延迟等条件；不能把贡献图显示延迟误判为需要重写历史。

以上流程经验核对日期为 2026-10-15；未来使用时以当前平台文档、权限和 CLI 行为验证。
