# BI MCP 客户端与 Skill

本仓库仅分发客户端配置、完整 Skill 和安装包，不包含服务端源码、真实业务数据或个人凭据。
服务地址由管理员通过内部渠道提供，示例 `https://mcp.example.com/mcp` 必须在本地替换。

1.8.3 默认安装六个独立Skill：`bi-query`（BI默认入口）、`bi-report-templates`、`bi-ad-analysis`、`bi-product-analysis`、`bi-media-buyer-analysis`、`bi-error-diagnostics`。正文按意图加载，不预读所有模块。每个目录及ZIP单独隔离，安装与依赖见[组合指南](docs/skill-composition.md)。

## 下载与校验

从本仓库对应版本的 Release 下载八个附件：客户端TAR、六个Skill ZIP和SHA256SUMS。
在 Windows PowerShell 中可执行以下命令。版本号以发布通知为准：

```powershell
$ErrorActionPreference = 'Stop'
$version = 'v1.8.3'
$dir = Join-Path $env:USERPROFILE "Downloads\bi-agent-$version"
New-Item -ItemType Directory -Force -Path $dir | Out-Null
Set-Location $dir
$base = "https://github.com/sinozobiagent/bi_mcp_server/releases/download/$version"
foreach ($file in @("bi-agent-client-$version.tar.gz", "bi-query-skill-$version.zip", "bi-report-templates-skill-$version.zip", "bi-ad-analysis-skill-$version.zip", "bi-product-analysis-skill-$version.zip", "bi-media-buyer-analysis-skill-$version.zip", "bi-error-diagnostics-skill-$version.zip", 'SHA256SUMS')) {
    Invoke-WebRequest -Uri "$base/$file" -OutFile $file
}
foreach ($line in Get-Content .\SHA256SUMS) {
    $expected, $file = $line.Trim() -split '\s+', 2
    if ((Get-FileHash -LiteralPath $file -Algorithm SHA256).Hash -ne $expected) {
        throw 'Checksum mismatch; stop installation'
    }
    Write-Host "OK: $file"
}
```

macOS/Linux 用户同样下载八个附件，执行 `shasum -a 256 -c SHA256SUMS` 或
`sha256sum -c SHA256SUMS`，通过后解压客户端 TAR。不要执行未经校验的安装脚本。

## Windows Codex App：无需 CLI

1. 在文件资源管理器中分别解压六个 Skill ZIP，把六个同级文件夹复制到
   `%USERPROFILE%\.agents\skills\`。保留各自SKILL.md、references及release.json。
   已有同名文件夹时先备份到技能扫描目录之外，不直接覆盖个人修改。
2. 登录管理员提供的 BI 网站，从自己的登录会话取得访问凭据。
   在 Windows“编辑账户的环境变量”中新增用户变量 `BI_ACCESS_TOKEN`，值仅为个人 token，
   不带 Bearer 前缀。不要将值粘贴到聊天、项目配置或本仓库。
3. 在 App 设置的 MCP servers 中添加 Streamable HTTP 服务，名称 `bi`，
   URL 填管理员提供的真实地址，Bearer token 环境变量填 `BI_ACCESS_TOKEN`。
   若界面没有环境变量项，在用户 `.codex/config.toml` 中合并以下配置，不覆盖其他服务器：

```toml
[mcp_servers.bi]
url = "https://mcp.example.com/mcp"
bearer_token_env_var = "BI_ACCESS_TOKEN"
startup_timeout_sec = 30
tool_timeout_sec = 600
```

4. 完全退出并重新打开 App，新建本地会话，输入：
   “使用 bi-query Skill，通过 BI MCP 查询我可以访问的项目列表。”
   `/mcp` 可查看连接状态。401 时检查个人凭据和 App 环境；
   环境未刷新时注销 Windows 后重新登录。不要绕过鉴权。

解压后的目录应为 `.agents/skills/bi-query/SKILL.md`，不要额外套一层同名文件夹。
WSL 或远程执行环境需要在实际执行 Agent 的环境安装和配置，不能依靠 Windows 主机目录自动生效。

## 从固定 Tag 安装

已安装 Git 和 Node.js ≥22.20 的用户，可在项目目录执行：

```bash
npx --yes skills@1.9.0 add 'https://github.com/sinozobiagent/bi_mcp_server.git#v1.8.3' --skill bi-query --skill bi-report-templates --skill bi-ad-analysis --skill bi-product-analysis --skill bi-media-buyer-analysis --skill bi-error-diagnostics --agent codex --copy
```

Claude Code 改用 `--agent claude-code`。无需 Node.js 的用户直接安装 ZIP。
Claude Code 的用户级技能目录为 `~/.claude/skills/bi-query`。

## 其他客户端与使用

配置模板和兼容说明位于 `docs/`。Skill 安装和 MCP 注册是两个独立步骤；
模板中的示例地址不能直接用于真实查询，个人凭据必须在客户端本地提供。
WorkBuddy分别导入六个ZIP；Harness安装六个同级目录。

连接后先查询当前身份的项目候选，再按 Skill 选择报表、时间范围、时区、指标和筛选。
项目、人员、渠道等值必须来自真实授权候选，不猜测，不删除用户条件绕过权限。
工具不可用或没有真实返回时，应说明未执行，不能编造业务数值。

## 版本与兼容

`release.json` 中 `sourceCommit` 标识实现源码提交（验收状态另看本版报告），`distributionCommit` 标识公开发行提交；
二者不同是正常的。版本、工具数量、policyVersion、逐文件哈希和 Release 的 SHA256SUMS
用于核对安装包。不得用新包覆盖旧 Tag 或旧附件。
客户端发布不表示远程 MCP 已部署到同一提交，也不替代个人鉴权、四端或业务数据验收。
卸载只删除这六个BI技能（历史1.7.x为原四个）和对应 MCP 配置，不会自动撤销个人凭据。


## 产品与投手入口及按需资源

产品经理用 `bi-product-analysis`，投手／优化师用 `bi-media-buyer-analysis`。
投手依赖链为 `bi-media-buyer-analysis → bi-ad-analysis → bi-query`，原ad名称仍可直接调用。
Codex可显式输入 `$bi-product-analysis`／`$bi-media-buyer-analysis`，Claude Code用相应 `/名称`；
其余客户端使用实际支持的技能选择方式。已有真实结果足够时不重复查询。

服务鉴权资源 `bi://skills` 提供名称、依赖、版本及文件哈希；按需读取 `bi://skills/{name}`
和 `bi://skills/{name}/references/{reference}`（参考标识不带 `.md`），先核对同一完整提交与版本。
索引的 `audience=internal` 表示资源返回内部原始内容；仅内部配套包与服务资源要求正文逐字、文件哈希一致。
本公开包经过脱敏投影，与资源核对相同 `sourceCommit/serverVersion`，文件哈希按本包自己的 `release.json` 校验，
不跨受众要求正文哈希相等。资源不自动安装本地Skill、不运行服务端LLM，也不绕过报表权限；不支持资源的客户端使用本地六目录。
依赖缺失、版本不一致或无加载轨迹时停止相应能力并说明，不猜测组合已通过。

升级前备份实际已安装目录到扫描范围外：历史1.7.x四目录，1.8.0六目录；再安装同提交的全部六目录，
不要混装或在用户级与项目级保留同名版本。WorkBuddy按客户端流程更新六个条目并重开会话核验依赖。
历史包沿用原清单，不覆盖旧Tag和附件。

1.8.0候选仅本地交付，不代表已公开发布或远程部署。真实BI诊断、四端自然语言及跨Skill组合
未取得当前版本轨迹的部分必须标为待验证；静态格式、模拟对话、开源方法和包哈希不能代替真实验收。
