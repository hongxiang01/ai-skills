# 接入新 Agent、自定义场景与二次开发

配置存在 `~/.config/agent-cast/config.json`（可用环境变量 `AGENT_CAST_CONFIG` 指定其他路径），所有助手共用一份，里面不存任何密钥。

## 成员是一条启动命令，不是固定模型

同一个命令行程序可以登记成多个成员。支持六种接入方式：

- `codex`：Codex 命令行。
- `claude`：Claude Code 命令行。
- `agy`：Antigravity 命令行。它的模型名自带推理深度（比如以 `-high` 结尾）。
- `zcode`：智谱 ZCode 命令行。它不走 ACP，每次单轮执行并取回结果；模型在 ZCode 自己的设置里选。
- `openclaw`：OpenClaw 命令行。它的 ACP 需要后台常驻服务，因此改用无头单次运行命令；每次都是新一轮，不支持续聊。
- `acp`：其余支持 Agent Client Protocol 的工具或你自研的 Agent。脚本内置了轻量客户端，只要启动命令能在标准输入输出上提供 ACP 服务就能直接接入。

手动添加一个成员：

```bash
cast.py member <名字> <codex|claude|agy|zcode|openclaw|acp> [--] <启动命令…> [--model M] [--effort E] [--env-file F] [--family 厂商]
```

如果启动命令本身带有 `--model`、`--effort` 或 `--env-file` 参数，把启动命令放在 `--` 后面，避免被脚本误解析。

加完直接按需使用即可，也可以跑 `cast.py test <名字>` 试跑确认。`agents.json` 里登记了 `cast.py setup` 自动识别的清单，想让它自动认出新工具，往里加一条即可：`short` 是平时聊天时的简称，`login` 是它的登录子命令（没有可不写），`family` 是它跑的是哪家的模型（如 `openai`、`anthropic`、`google`；能接任意厂商模型的工具不写）。

**主控是谁都行。** 主控是 Claude Code、Codex、Antigravity 或 DeepSeek Harness 时会被自动认出并跳过；其他工具或自定义成员当主控时，调用加 `--me <它的成员名>`。没手动排过顺序的场景，和主控同一家模型的成员会自动排到最后（比如在 Antigravity 里出方案，不会先找 Gemini CLI），因为同一家的模型盲区相近；`set --first` 只记首选，其余照这条默认规则排，`set --order` 排过的顺序照写的来。`member` 手动加的成员用 `--family` 标明厂商，比如 `cast.py member claude-glm claude claude --env-file ~/.config/glm.env --family zhipu`。

**用同一个程序接其他模型**（例如把 Claude Code 或 OpenCode 接到国产模型或中转接口）：把需要的环境变量写进你自己保管的文件，一行一个 `KEY=VALUE`，用 `--env-file` 指过去并起一个新成员名，比如 `cast.py member claude-glm claude claude --env-file ~/.config/glm.env`。某个工具的登录态留不住时，也可以用同样的方式管理长期凭据。这个文件包含密钥，注意只保留本人可读权限。

**各工具按平时的工作方式运行。** 脚本不切换特殊权限模式，任务里的操作按正常流程放行；只看不改、不提交等边界写在任务最前面。只读场景结束后会自动比对目录快照，有文件被改动就会告警。

运行 `cast.py models <成员>` 可以查看该成员可选的模型和思考深度。

## 自定义场景

内置场景在 `scenes/` 目录。自己加的场景放在 `~/.config/agent-cast/scenes/`，这样升级 skill 时不会被覆盖；和内置场景同名时，优先使用你自己的版本。

文件名就是场景名（小写字母、数字、连字符），格式如下：

```markdown
---
no: 6                 （可选：在引导列表里排第几）
name: 给人看的名字
say: 平时怎么触发，{who} 会替换成默认成员名，比如“让 {who} 看看这页文案”
gist: 一句话说明接下来会做什么
when: 什么时候用这个场景
access: read          （read 表示只看不改；write 表示允许改给它的目录）
exec: false           （可选：写 false 会交代它不要运行项目代码和测试，只靠阅读）
effort: high          （可选：默认思考深度）
max_rounds: 2         （可选：包含首轮在内最多几轮）
diff: true            （可选：任务没带改动内容时，自动附上未提交的改动）
prefer: codex claude  （可选：默认优先顺序，填成员名，未列出的排在后面）
task: 目标和为什么 怎样算做完 （可选：任务里需讲清的要素，空格隔开）
after: 拿到回答后的处理方式 （可选：脚本会在结果末尾提示给主助手）
---
派出去时放在任务最前面的说明：交代对方要做什么、按什么格式返回。

=== 再来一轮 ===
（可选）追问或复核时放在前面的说明。
```

只看不改、不提交、不再转派这些公共约束，脚本会根据 `access` 和 `exec` 自动拼到任务开头，场景文件里不用重复写。

比如你可以加一个只读的“审文案”场景，让另一个模型从普通读者的角度检查页面文字顺不顺口。

返回格式里要求标明“查过”还是“推测”、每个风险写清“怎么发生”、同根因问题合并成一条，是这套流程里最管用的三条约束。强模型不写也经常能做好，稍弱的模型少了这三条容易把一个小问题拆成好几条、评级偏高，自定义场景时建议保留。

## 模型和思考深度

默认不锁死模型，让各工具用自己的默认配置，模型更新改名时无需手动维护。场景里的 `effort` 只是默认建议：如果某个工具没有对应档位，会回退到它自己的默认；只有通过 `cast.py set` 明确指定的模型或深度才是硬要求，不匹配时会直接报错并列出可选项。

顺位、模型和深度都按“场景 + 成员”独立保存。只想临时改一次，调用 `cast.py run` 时带上 `--to <成员> --model M --effort E` 即可，不会改写保存的默认配置。

### 按任务选择模型

主控在派发时分别指定复杂度和风险。可以先预览，预览会读取已配置的官方额度信息，不发送任务或创建工作树。

```bash
cast.py run review . "检查本次修改" --complexity simple --risk high --dry-run
```

复杂度可选 `simple`、`normal`、`complex`，默认深度分别为 medium、high、xhigh。风险可选 `low`、`normal`、`high`。普通风险至少按 normal 处理，高风险直接使用 critical 档。配置了 routing 时只对 members 中列出的成员应用策略，其他成员保留原有设置。未启用策略且未传这两个参数时沿用原有配置。Antigravity 已带档位后缀的模型会按显式深度改写后缀。

可在配置文件顶层加入 `routing`。下面的成员名和模型名仅作示例，使用前按本机 `models` 输出填写。

```json
{
  "routing": {
    "defaults": {"ask": "simple"},
    "complex": ["跨服务"],
    "high_risk": ["退款"],
    "members": {
      "sample": {
        "models": {
          "simple": ["a-fast", "b-pro"],
          "normal": ["a-main", "b-pro"],
          "work.normal": ["b-pro", "a-main"],
          "complex": ["b-pro"],
          "critical": ["b-pro"]
        },
        "efforts": {"critical": "xhigh"},
        "catalog": ["a-fast-medium", "a-main-high", "b-pro-medium", "b-pro-high", "b-pro-xhigh"],
        "pools": {"a-": "Pool A", "b-": "Pool B"}
      }
    }
  }
}
```

- 主控参数优先。缺省时只在任务正文匹配本地关键词，未命中按场景 defaults 或 normal 处理。模型按“场景.档位”再按档位查找。一次指定模型或场景固定模型会锁定候选。复杂和高风险任务按目标深度覆盖旧场景档位，用户本次明确指定的参数优先。
- `catalog` 是 Antigravity 的完整可用型号清单。只会从中选取符合深度的候选。不同成员可以用 `efforts` 映射自己的深度名称。
- `pools` 将型号前缀映射到 `agy usage` 第一列。任意剩余窗口为零就跳过全池，候选用尽再看下一成员。未配置、限时内读不到或无法解析时无法预判余额。检测到认证失败或账号停用时停止。点名成员不会换成员，续聊固定上次选用的模型。遇到固定模型不支持的升档会明确报错，请另起支持该档位的任务。
- 运行中明确额度不足时按池记录冷却。只有禁止执行命令的只读任务、目录快照未变、没有点名或续聊时，才可改用不同池的候选再派一次。能改文件或执行命令的任务中断后应先核对现场。快照无法检测外部操作。

## 二次开发与改脚本本身

遇到新问题时，优先把逻辑修进脚本并补一条用模拟助手跑的测试，而不是往说明文档里堆叮嘱。在仓库根目录跑通这两条检查即可：

```bash
python3 tests/lint_agent_cast.py
python3 -m unittest discover -s tests -p 'test_agent_cast.py'
```

第一条做静态和结构校验（语法、未定义变量、场景与名录格式、文档里的命令参数和链接、密钥扫描）；第二条用模拟助手把所有护栏和流程完整走一遍，不消耗真实额度。

可调节的环境变量：
- `AGENT_CAST_TIMEOUT`：单轮最长等待分钟数（默认 60）
- `AGENT_CAST_RETRY_COOLDOWN`：失败后冷却秒数（默认 300）
- `AGENT_CAST_HEARTBEAT`：等待期间心跳提示间隔秒数（默认 60）

## 关于接入持续集成审查

这个 skill 定位在本机开发时的按需多模型协作。如果要给仓库的每个合并请求自动做强制门禁审查，建议用独立的持续运行服务来做，不在这里展开。
