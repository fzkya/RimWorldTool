# RimWorld Mod 管理器（排序 & 红字修复）

> **最新版本：1.1.7.10（2026-12-12）**  
> 更新内容：[RimWorldTool1.1.7.10_更新日志.md](RimWorldTool1.1.7.10_更新日志.md)

## 本地 AI

本地 AI 仅用于 RimTalk，不影响一键汉化和 AI 修复。

下载、分卷合并、校验和 RimTalk 配置请看：

[本地AI下载说明.md](本地AI下载说明.md)

> **详细图文说明（推荐先看）**：双击同目录下的 使用说明.html，会在浏览器里打开完整教程（界面图解、排序步骤、红字修复流程、实战例子、常见问题）。

仿 RimSort 版面的 Windows 小工具：顶部工具栏 + 左侧 mod 表格 + 右侧详情 + 底部状态栏。
纯 PowerShell + WPF，**不需要安装任何运行库**，双击 `run.bat` 启动。

## 界面

- **顶部工具栏**：启动游戏、刷新、自动排序、保存、还原、上移/下移/置顶/置底、配置目录/备份目录
- **Mod 列表页**
  - 搜索框（名称 / packageId / 作者）
  - 筛选下拉：全部 / 已勾选 / 未勾选 / 创意工坊 / 本地 / 版本不匹配 / 未启用
  - 表格列：启用（勾选框）、序号、名称、packageId、版本、作者、状态、来源
  - 右侧：所选 mod 的详细信息（作者、来源、工坊 ID、依赖、loadAfter/Before、目录）+ 简介
  - 底部：已安装 / 已勾选 / 创意工坊 / 版本不匹配 / 当前显示
- **红字修复页**：左侧问题列表，右侧原始日志 + 定位文件 + 修复方案；可「只看勾选的 mod」
- **备份 / 撤销页**：所有修改的备份与一键恢复

## 勾选规则

- **勾选 = 该 mod 参与排序并保持启用**
- **取消勾选 = 保存时从 `ModsConfig.xml` 移除（停用，不再加载）**
- 官方 Core / 5 个 DLC / Harmony 会被强制保留，无法通过取消勾选停用
- 快捷按钮：全选、全不选、反选、仅工坊（只勾选创意工坊订阅的 mod）
- 「自动排序」只对勾选的 mod 排序；未勾选的排在列表末尾且不写入

## 保存时会确认

点「保存」后弹出确认窗口，列出：

- 启用 / 本次停用 / 原本未启用的数量
- 将被停用的 mod 名单
- **依赖缺失警告**（勾了 A 但没勾 A 的依赖）
- 新顺序前 12 项

确认后才写入 `ModsConfig.xml`，并自动备份；可在「备份 / 撤销」页还原。保存后可直接点「启动游戏」验证（右键按钮可改为通过 Steam 启动）。

## 按场景选最优解

同一种红字会先判断上下文，再决定用哪种修法：

| 场景 | 选择 |
|---|---|
| 缺 SoundDef / 贴图 / Effecter 等可选资源 | 注释引用行（低风险，不影响主体） |
| 缺 ThingDef / RecipeDef，且有未启用的定义方 | 启用定义方 |
| 引用写在 `Patches\` 里 | 注释引用行（低风险） |
| 出问题的 DLL 名字含 compat/patch/hans 等 | 只移除该 DLL（低风险） |
| 出问题的 DLL 看起来是核心程序集 | 只移除该 DLL（中风险），并提示可改用停用/更新 |
| 坏掉的 XML 在 `Patches\` | 只移除该 XML 文件（低风险） |
| 坏掉的 XML 在 `Defs\` | 只移除该 XML（中风险），提示会丢失该文件内容 |
| 目标 mod 被其它启用 mod 依赖 | 停用类修复会提示依赖数量，优先用文件级修法 |
## AI 修复（DeepSeek Harness）

规则修不了的红字，可以交给 DSH 的 AI：

1. 先在「红字修复」页扫描一次；
2. 切到「AI 修复」页，提示词会自动生成（包含游戏目录、版本、Harmony 路径、创意工坊目录、Player.log、ModsConfig.xml，以及规则无法自动修复的问题列表）；
3. 点「复制并打开 DSH」→ 在 DeepSeek Harness 里新建会话，粘贴发送；
4. 按 AI 给出的步骤处理（能自动修的仍可回「红字修复」用「一键修复全部」）。

提示词可以手动编辑；也可以「导出 .md」保存。**使用的是 DSH 自己的账号，不需要你的 API key**。工具没有调用 DSH 私有接口，只负责自动找路径、生成请求、复制并唤起应用。
## 红字修复

识别并处理：

| 红字 | 处理 |
|---|---|
| `Mod X has multiple ... named Y` | 找出同名定义文件，保留正确版本，其余改名 `.rwtbak` |
| `Could not resolve cross-reference ...` | 定位定义方/引用方；Lite 冲突可一键停用精简版；定义方未启用可一键启用 |
| `Error in static constructor of X` | 通过堆栈定位 DLL 与 mod，可一键停用 |
| `Could not load Texture2D at 'P'` | 定位引用 XML 块，可一键注释 |
| `Mod X did not load any content` | 定位并一键停用 |
| `Generated pawn incapable of required skill` | 定位 PawnKindDef，**可一键注释该兵种的 `<skills>` 要求** |
| 程序集 / Harmony 补丁异常（MissingMethod、TypeLoad 等） | **优先只移除出问题的 DLL**（保留 mod 的 XML 内容）；找不到 DLL 才停用 |
| XML / 资源加载错误（XML error、找不到类等） | 若能定位到引用缺失类型的定义块，**只注释该定义**；否则只移除坏 XML；再退到 DLL；最后才停用 |
| DefOf 未初始化、数值解析等无害警告 | 标记为低优先级，不参与自动修复 |
| 泛引用缺失（`No X named Y`） | **优先注释掉引用行**（不停用 mod）；否则启用定义方/停用 Lite 或兼容补丁 |
| 未归类的红字 | 能从堆栈/路径归因到 mod 时，提供“停用该 mod”作为最后手段（高风险，最后才用） |
| `Found no good central spot` | 仅说明，通常无害 |
| 补丁 `Failed to find a node`（含 `PatchOperationFindMod` 失败） | 定位补丁文件与失败 xpath，**可一键把 `PatchOperationReplace` 改成条件式**（有旧节点就替换，没有就静默跳过） |

**所有修复都必须经过确认窗口**，窗口里逐条列出：操作类型、文件完整路径、行号范围 / packageId。红字页还提供 **「一键修复全部」**，一次处理所有可自动修复项（仍会先确认）。

修复后需重启游戏，再点「重新扫描」验证。

## 备份机制（自动）

- **改前备份 + 哈希校验**：复制原文件后比对 SHA-256，一致才继续修改；不一致直接中止。
- **manifest 记录**：操作类型、原文件、备份文件、SHA-256、大小、时间。
- **每步落盘**：批量修复时每完成一步就更新 manifest，中途崩溃也能还原。
- **备份 / 撤销页可「校验备份」**：逐个比对哈希，发现备份被改动/丢失会列出。
- **恢复后校验**：还原后再比对哈希，不一致会提示。
- **修完可回滚**：每次「一键修复全部」会记成一批；重启复扫后如果红字仍在，红字页的「回滚上次修复」会高亮成「回滚上次修复（N 条仍报错）」，点一下整批还原（备份页也有「撤销上次修复」）。

低风险与中风险的自动修复同样走这套备份流程，不会因为“安全”就跳过备份。
## 路径识别失败

在工具目录建 `config.json`：

```json
{
  "GamePath": "F:\\SteamLibrary\\steamapps\\common\\RimWorld",
  "ConfigPath": "C:\\Users\\你的用户名\\AppData\\LocalLow\\Ludeon Studios\\RimWorld by Ludeon Studios"
}
```

或命令行参数：`-GamePath` / `-ConfigPath`。

## 调试命令

```powershell
# 只跑数据检查（不开界面）
powershell -NoProfile -ExecutionPolicy Bypass -File RimWorldTool.ps1 -SelfTest

# 只构建界面，验证 UI 无异常
powershell -STA -NoProfile -ExecutionPolicy Bypass -File RimWorldTool.ps1 -BuildUiTest
```

## 文件结构

```
RimWorldTool\
  run.bat                 启动器
  RimWorldTool.ps1        入口 / 自检
  lib\Core.ps1            路径识别、ModsConfig、About.xml
  lib\Sorter.ps1          拓扑排序 + 启发式
  lib\LogIssues.ps1       Player.log 解析与修复方案
  lib\Fixes.ps1           备份 / 应用 / 撤销
  lib\Ui.ps1              WPF 界面（RimSort 风格）
  backups\                自动备份（运行后生成）
```

## 注意事项

- **保存前请关闭游戏**，否则 RimWorld 退出时会写回 `ModsConfig.xml` 覆盖结果（状态栏会提示）。
- 停用内容 mod 可能影响旧存档，建议先用新存档验证。
- 创意工坊 mod 更新会覆盖修过的文件，更新后重新扫描、重新修复即可。
- 工具不会自动下载或更新 mod，也不修改游戏本体。
