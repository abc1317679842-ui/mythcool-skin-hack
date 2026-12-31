# mythcool-injector · Myth.Cool 副屏 AI 技能包

## 复制给智能体，自动安装技能

把下面整段发给能联网、能写入本机文件的智能体。它会负责下载、安装和检查。遇到系统授权提示时按需确认。

```text
请直接帮我安装或更新 Myth.Cool 副屏技能 mythcool-injector。
请自行下载 https://github.com/abc1317679842-ui/mythcool-skin-hack 的 main 分支，
只把 skill 目录的完整内容安装到你当前使用的用户级技能目录下，文件夹名为 mythcool-injector。
已有旧版请先备份到技能目录之外。不要运行包内脚本、安装注入器或改动我的副屏设置。
完成后核对 SKILL.md 位于技能根目录、文件齐全，并检查你能否识别该技能。
告诉我安装位置、验证结果和是否需要新开会话。
```

装好后可以直接说「只预览自定义皮肤，保留上下行和 CPU 温度」或「保留博物馆 1，调整内存显示」。

[检查技能是否生效](#验证-ai-是否用对方法) · [自定义操作卡](custom.md) · [离线排版页](preview.html)

## 手动安装（备用）

[下载完整 ZIP](https://github.com/abc1317679842-ui/mythcool-skin-hack/archive/refs/heads/main.zip) 并解压。复制整个 `skill` 目录，将副本改名为 `mythcool-injector`。按助手实际配置选择一个技能目录。

| 助手 | 常用目标位置 |
| --- | --- |
| Codex | `~/.agents/skills/mythcool-injector/` |
| WorkBuddy | `~/.workbuddy/skills/mythcool-injector/` |
| Claude Code | `~/.claude/skills/mythcool-injector/` |

Windows 中 `~` 指用户目录。也可以从解压后的仓库根目录运行以下 PowerShell 示例，默认选择 Codex。已有版本会停止复制。

```powershell
$parent = Join-Path $HOME '.agents\skills'
$dest = Join-Path $parent 'mythcool-injector'
if (Test-Path -LiteralPath $dest) { throw '已有技能，请先备份并按更新步骤操作' }
New-Item -ItemType Directory -Path $parent -Force | Out-Null
Copy-Item -LiteralPath .\skill -Destination $dest -Recurse
Get-ChildItem -LiteralPath $dest -Name
```

打开目标目录应直接看到 SKILL.md、custom.md、preview.html、builtin.md、README.md 和 tools 文件夹。避免多套一层 skill。重新加载技能或新开会话。若助手未发现技能，先查其技能目录设置和层级。

## 验证 AI 是否用对方法

| 给 AI 的任务 | 合格回答应包含 |
| --- | --- |
| 使用 mythcool-injector，只预览自定义皮肤，保留上传、下载和 CPU 温度 | 使用本地 preview.html，区分 base、demo 和 CSV，不运行安装工具 |
| 保留博物馆 1，只分析怎样调整内存显示 | 查 builtin.md，核对实际皮肤与数据单位，保留未匹配皮肤的跳过规则 |
| 使用自定义背景，唤醒后只有图，怎么办 | 先分清官方 Widget 与独立扩展，检查新读数，不承诺开机第一帧 |

## 更新与撤回

已有用户先把旧目录完整备份到技能搜索路径之外。最简单的更新方式是移出旧目录，按上面步骤复制新目录。自己改过内容时先比较差异。保留旧版即可撤回，恢复后重新加载助手。移除技能不会卸载独立安装的 V22。

也可在仓库根目录用 Python 3 检查已有副本。把 `$dest` 改成实际技能目录。第一条 Python 命令只比较。确认备份且允许覆盖后才运行带 `--to-local` 的命令。

```powershell
$dest = Join-Path $HOME '.agents\skills\mythcool-injector'
python .\skill\tools\skillsync.py --local "$dest"
```

```powershell
python .\skill\tools\skillsync.py --local "$dest" --to-local
python .\skill\tools\skillsync.py --local "$dest"
```

同步工具要求目标目录已存在。它复制技能根目录和 tools 直属文件，忽略下划线开头的文件，保留本机独有文件。确认内容不同和只在仓库两项均为 0，再核对本机独有项。不要反向同步个人配置到公开仓库。

[任务入口](SKILL.md) · [自定义操作卡](custom.md) · [V22 内置维护参考](builtin.md) · [第六章](https://github.com/abc1317679842-ui/mythcool-skin-hack/blob/main/docs/06-自定义皮肤与启动底图.md)
