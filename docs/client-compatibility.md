# 客户端连接与 Skill 安装

1.8.0候选默认配套安装六个独立Skill，正文按意图加载；各客户端根目录和安装步骤见[Skill组合指南](skill-composition.md)。Skill发现、显式调用和跨Skill组合分别验收，未取得真实轨迹不计通过。

六个名称为 `bi-query`、`bi-report-templates`、`bi-ad-analysis`、`bi-product-analysis`、
`bi-media-buyer-analysis`、`bi-error-diagnostics`。普通查询以 `bi-query` 为入口，产品分析依赖基础查询，
投手分析按 `bi-media-buyer-analysis → bi-ad-analysis → bi-query` 组合，原广告入口保持兼容。
统一客户端TAR及六个独立ZIP均保留各目录完整参考、许可和release.json；只安装基础ZIP不包含角色分析。

所有客户端使用管理员通过内部渠道提供的 Streamable HTTP 地址。
示例 `https://mcp.example.com/mcp` 必须由用户在本地替换；示例不包含可用凭据。

| 客户端 | MCP 模板 | 个人凭据 | Skill |
| --- | --- | --- | --- |
| Codex App / CLI | codex.toml.example | BI_ACCESS_TOKEN 进程环境变量 | 用户或项目的 .agents/skills 下六个同级目录 |
| Claude Code | claude.mcp.json.example | 请求头引用 ${BI_ACCESS_TOKEN} | .claude/skills 下六个同级目录 |
| DeepSeek Harness | deepseek-harness.yaml.example | ${credential:BI_ACCESS_TOKEN} 凭据提供方 | .dsh/skills 下六个同级目录或受支持的共享目录 |
| WorkBuddy | workbuddy.mcp.json.example | 在个人 MCP 配置中本地填写占位符 | 分别导入六个独立 Skill ZIP |

Codex App 的 Windows 手动安装与环境变量设置见包内 README。
模板需要合并，不覆盖其他服务。不要把个人配置、登录截图、Cookie 或业务响应上传到发行仓库。
不同客户端的变量语法不能混用；WorkBuddy 桌面版本不保证展开环境变量。
更新环境变量或个人配置后完全退出并重新启动客户端，使用新会话核对工具和技能状态。

验证分为：配置解析、工具连接、Skill 发现、自然语言实际调用、授权与业务结果对照。
某一层成功不能代替其他层验收。缺少或失效凭据必须拒绝访问，权限未知必须停止；
保留用户指定的筛选和指标，不以删除条件的方式取得数据。

macOS/Linux、Windows、WSL 和远程执行器在各自实际运行的环境配置。
本文不宣称所有客户端版本或操作系统均已实测；以发布说明中的实际验收范围为准。

## MCP按需资源

服务提供需要鉴权的 `bi://skills` 索引，列出名称、描述、依赖、版本、源码提交及文件SHA256；
索引的 `audience=internal` 表明资源为服务内原文；它不包含全部正文。按当前意图读取 `bi://skills/{name}`，需要参考时再读取
`bi://skills/{name}/references/{reference}`，参考标识不带扩展名。
例如共享口径为 `bi://skills/bi-query/references/metric-semantics`。

先比较索引与配套包 `release.json` 的 `sourceCommit/serverVersion`。资源原文按索引哈希核验，
内部客户端包与服务资源逐字／逐文件哈希一致；公开投影包按自身清单核验，
脱敏投影可能改变字节，不跨audience套用文件哈希。
资源存在不代表客户端自动安装或模型已经读取，也不保证每个客户端支持资源组合。
客户端无法读取资源时使用本地六目录配套包；依赖缺失、同名冲突或版本不一致时停止并更新，
不要猜测使用了最新正文。服务端资源读取不启动模型，不新增业务工具；工具数仍为48。

## 更新和验收

升级前将旧BI Skill备份到扫描目录之外，保留个人修改；同一名称不要同时留在用户级和项目级目录。
从同一个完整提交更新MCP与六Skill，核对可信渠道提供的 `SHA256SUMS`、根清单及各包身份。
部署不需要为角色分析修改BI、Redis、现有限流或模型配置；已有等待时间及凭据方式沿用当前配置。
仅更新Skill包不会升级远程服务，把Skill放入容器也不等于完成客户端安装。

四客户端分别记录48工具发现、六Skill元数据、显式调用、自然语言路由、正文／参考读取及实际工具轨迹。
只有元数据、SDK或包校验通过时不能宣称客户端分析通过；未完成的轨迹和真实历史样本标为待验证。
真实历史数据核对只验证诊断依据，不能证明未来收益提升。本轮候选不自动推送、发布或部署。
