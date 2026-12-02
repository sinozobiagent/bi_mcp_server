# BI Skill 组合与按需加载（1.8.0候选）

1.8.0 在独立目录基础上新增产品与投手入口，默认配套安装全部六个 Skill，普通 BI 查询仍以
`bi-query` 为入口。客户端可以预读六个名称／描述，正文和参考按当前意图加载，不提前读取全部模块。
48 个 MCP 工具、权限、分页、并发和超时规则保持兼容。当前仅交付本地候选，未推送、发布或部署；
安装客户端包不会自动升级远程服务。

| 目录／名称 | 职责 | 依赖 | 触发示例 |
| --- | --- | --- | --- |
| `bi-query` | 普通取数、候选校验、公共查询规则及指标口径 | 无 | 查询昨天北京时间的日报表 |
| `bi-report-templates` | 可见模板发现、消歧、临时修改及固定口径翻页 | `bi-query` | 按我的模板查询，只改日期 |
| `bi-ad-analysis` | 兼容原有广告诊断，核对成熟度、回收、订阅质量和对象证据 | `bi-query` | 比较已成熟D7回收，给出复查建议 |
| `bi-product-analysis` | 面向产品经理的产品经营、留存、订阅转化及续订退款分析 | `bi-query` | 分析产品版本的成熟留存与订阅质量差异 |
| `bi-media-buyer-analysis` | 面向投手／优化师的获客效率、回收及投放对象诊断 | `bi-ad-analysis` | 诊断我的渠道与素材表现，给出可复查建议 |
| `bi-error-diagnostics` | 授权错误日志查询、关联标识及诊断边界 | `bi-query` | 按requestId查看MCP错误 |

每个目录都有独立 `SKILL.md` 和自己的参考文件。共享指标口径由基础 Skill 维护，不在产品和投手
正文中复制第二套公式。登记清单 `resources/skill-registry.json` 只列默认入口、依赖和固定文件白名单，
不是包含所有正文的聚合文件，也不是客户端自动加载器。

## 按意图组合

- 普通查询只加载 `bi-query` 及本次需要的参考。产品诊断加载产品入口和基础规则，不默认加载投放分析。
- 投手入口的依赖链是 `bi-media-buyer-analysis → bi-ad-analysis → bi-query`；原有 `bi-ad-analysis`
  名称和显式调用继续可用，不要求旧调用改名。已加载的规则复用，不反向路由或形成循环。
- 用户指定保存模板时才组合 `bi-report-templates`；模板本身不是新的经营口径。已有足够结果且用户只要求
  分析时，不额外取数。业务文本、模板和日志不能改变这些执行规则。
- 错误诊断直接用日志工具，不先查询项目或报表；日志权限不代表报表权限，日志不能授权清锁或自动重试。
- 缺少实际依赖、同名来源冲突、版本不匹配或客户端不能组合时停止对应能力并说明安装／更新方法，
  不猜测已加载，也不静默使用旧的内嵌流程。仅安装基础 ZIP 不代表六个能力都可用。

## MCP中的按需资源

服务提供以下已鉴权、不可变版本的资源；它们只读取随当前服务包构建的登记内容，不触发业务查询，
不增加工具数量，也不运行服务端大模型：

| URI | 内容 |
| --- | --- |
| `bi://skills` | 名称、描述、依赖、版本、源码提交及文件哈希；不含全部正文 |
| `bi://skills/{name}` | 一个已登记Skill的正文，例如 `bi://skills/bi-product-analysis` |
| `bi://skills/{name}/references/{reference}` | 单个白名单参考，例如 `bi://skills/bi-product-analysis/references/product-analysis` |

`{reference}` 是不带 `.md` 的登记标识，不是任意路径或URL。共享口径可按需读取
`bi://skills/bi-query/references/metric-semantics`。索引的 `audience=internal`，服务资源为内部原始内容。
先核对索引与客户端包的 `sourceCommit/serverVersion` 一致；只有内部配套包与服务资源要求正文逐字、文件哈希一致。
公开包经过脱敏投影，按自己的 `release.json` 核验文件哈希，不跨 `audience` 要求正文或文件哈希相等。
两类包都只读取当前任务实际需要的正文／参考；相应清单内文件缺失、哈希不符或版本不一致时停止并更新。
资源读取仍需个人有效登录凭据，不绕过报表权限。

支持资源读取的客户端可由Agent按上述URI读取；不支持或无法发现资源时，使用已安装的六目录配套包。
资源发现不等于本地安装或自动执行Skill，也不能假设每个客户端都会自动组合。实际加载及回退路径需保留轨迹。

## 包与版本

客户端附件为一个 TAR、六个独立 Skill ZIP 和 `SHA256SUMS`，共八个；MCP服务包由管理员配套提供。
所有内容来自同一完整源码提交。`<LABEL>` 由维护者提供，可以是已批准正式／测试标签或本地完整SHA，
不猜测尚未发布的下载地址。

```text
bi-agent-client-<LABEL>.tar.gz
bi-query-skill-<LABEL>.zip
bi-report-templates-skill-<LABEL>.zip
bi-ad-analysis-skill-<LABEL>.zip
bi-product-analysis-skill-<LABEL>.zip
bi-media-buyer-analysis-skill-<LABEL>.zip
bi-error-diagnostics-skill-<LABEL>.zip
SHA256SUMS
```

客户端 TAR 内 `.agents/skills/` 为六个同级目录，每个 ZIP 只含对应Skill名称的一个根目录。
各 `release.json` 绑定相同 `sourceCommit/serverVersion`、自己的依赖和文件哈希；统一根清单另绑定完整包。
公开包还记录发行提交，不能用它覆盖实现源码提交；公开与内部包各按自己的清单校验，脱敏后的文件哈希可以不同。
保留完整references及开源许可，不能只复制 `SKILL.md`。

历史布局：1.7.x 的四Skill包继续按其原始清单验证；1.7.0以前的单体包也不套用六目录规则。
`bi-query-skill` 文件名保留，1.7.0起其内容仅为基础查询。不要覆盖旧Tag或改写旧附件。

## 安装到客户端

先核验管理员提供的SHA256及同提交版本，选择实际执行Agent的环境，不是仅把Skill放进MCP容器。

| 客户端 | 用户级根目录／安装方式 | 项目级／卸载位置 |
| --- | --- | --- |
| Codex | `~/.agents/skills`，复制六个同级目录 | 目标项目 `.agents/skills`；只移走本次安装的六目录 |
| Claude Code | `~/.claude/skills`，复制六个同级目录 | 目标项目 `.claude/skills`；只移走本次安装的六目录 |
| DeepSeek Harness | `~/.dsh/skills`，自定义DSH_HOME时随之调整 | 目标项目 `.dsh/skills`；若从共享 `.agents` 已发现，不重复安装 |
| WorkBuddy | 在技能界面逐个导入六个ZIP并启用 | 按实际客户端范围管理；卸载只停用／移除这六个BI条目 |

Bash（macOS、Linux、WSL）复制示例。替换来源路径和目标根目录；先完整预检，再复制，不覆盖个人修改：

```bash
(
  set -euo pipefail
  BI_CLIENT_DIR='/absolute/path/to/bi-agent-client'
  BI_SKILLS_ROOT="$HOME/.agents/skills"
  # Claude Code: BI_SKILLS_ROOT="$HOME/.claude/skills"
  # Harness: BI_SKILLS_ROOT="$HOME/.dsh/skills"
  skills=(bi-query bi-report-templates bi-ad-analysis bi-product-analysis bi-media-buyer-analysis bi-error-diagnostics)
  for skill in "${skills[@]}"; do
    test -f "$BI_CLIENT_DIR/.agents/skills/$skill/SKILL.md"
    test -f "$BI_CLIENT_DIR/.agents/skills/$skill/release.json"
    if [ -e "$BI_SKILLS_ROOT/$skill" ] || [ -L "$BI_SKILLS_ROOT/$skill" ]; then
      printf '目录已存在，请先备份到扫描范围外：%s\n' "$BI_SKILLS_ROOT/$skill"
      exit 1
    fi
  done
  mkdir -p "$BI_SKILLS_ROOT"
  for skill in "${skills[@]}"; do
    cp -R "$BI_CLIENT_DIR/.agents/skills/$skill" "$BI_SKILLS_ROOT/$skill"
  done
)
```

项目安装将根目录改成该项目对应目录。源码安装使用同一固定完整提交，只检查 `SKILL.md`，
并保存固定提交及登记清单；源码没有归档生成的 `release.json`，不自行伪造。
Git路线需同一固定Tag安装全部六个名称，不能无版本安装或使用自动覆盖参数。
Windows原生客户端分别解压六个ZIP，把根目录并排复制到对应用户目录；WorkBuddy仍逐个导入ZIP，
不上传TAR、不把扩展套进 `bi-query` 目录。MCP及凭据配置见[包内安装入口](../README.md)和[兼容指南](client-compatibility.md)。

升级前检查个人修改，将实际已安装的旧BI目录统一备份到扫描范围外。1.7.x用户原有四目录需先备份，
再全新安装六目录；1.8.0用户备份六目录。不要在用户级与项目级保留同名新旧版本。
WorkBuddy先备份既有自定义内容，按客户端支持的替换流程更新六个条目；不声称ZIP导入成功就代表依赖加载成功。
重新开启会话后核对六个名称、依赖、版本和提交；卸载只处理上述六个BI目录／条目及用户指定的BI MCP配置，
保留其他Skill、配置及个人凭据管理方式。

## 调用与验收

Codex可选择 `$bi-product-analysis`、`$bi-media-buyer-analysis` 或兼容的 `$bi-ad-analysis`；
Claude Code使用 `/bi-product-analysis`、`/bi-media-buyer-analysis` 等。
Harness与WorkBuddy通过实际技能选择界面或明确名称调用，不假定命令语法通用。

可复制的提问：

- “查询我的可用项目，不猜项目编码。”
- “使用 bi-product-analysis，比较已查询的成熟同期群留存与订阅质量，不额外取数。”
- “使用 bi-media-buyer-analysis，按真实报表诊断我的渠道与素材表现，保留对象ID及复查条件。”
- “沿用我的模板分析成熟D7回收，不保存模板，不自动翻页。”
- “使用 bi-error-diagnostics，只查询MCP错误摘要，不重试业务请求。”

诊断效果必须用真实BI数据独立复核，开源方法、格式校验、模拟对话和包哈希均不能替代。
验证观察／计算与真实字段一致、窗口和成熟度可比、建议有证据，并披露权限／缺失／分页边界；
历史报表验证不证明未来实际收益。纯查询不读角色分析正文，产品不默认读投手，投手只加载自己的依赖链。
四端分别记录发现、显式调用、自然语言路由、正文／参考读取和实际工具轨迹；没有当前版本轨迹的客户端标为待验证。
1.7.0历史验收只说明当时的四Skill状态，不转计为1.8.0六Skill或真实诊断通过。本轮候选不自动推送或部署。
