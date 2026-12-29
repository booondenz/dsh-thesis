# 排查

## 装了但没反应 / 工具看不见

宿主在装载前会先看 manifest 的 `engines.dsh`；有它时**只**按它判断（没有时才检查
`@deepseek-ai/dsh*` 的 `peerDependencies`）。**不满足就把这一行静默 `disabled`**
（stderr 只有一句 `dsh: disabling profile plugin row …`）。本插件 2.3.0 声明：

```
engines.dsh: ^0.4.0-rc.2
```

排查顺序：

1. 确认 dsh 版本：插件的 `engines.dsh` 下界就是实测运行期（当前 0.4.0-rc.2）；宿主版本更旧时请升级
   DSH，或安装对应旧版插件（2.2.x 面向 0.2.x），不要靠版本豁免硬装。
2. 跑 `npm run test:host-load`：它用**宿主自己的预检函数**判断真实副本会不会被停用。
   桌面版要用 Electron 自带 Node 跑（见 `docs/host-api.md` §7.8），否则普通 `node` 看不到 asar，
   会退回 npx 缓存里的旧宿主。
3. 跑 `npm run test:host`：真实 cordis 装配 + 真实工具注册表；需要 DSH 0.4 的依赖农场，
   可用 `DSH_FARM` 指向其 `@deepseek-ai` 目录。
4. 装了插件管理器却报 `installation rejected`：多半是旧版本缓存。`dsh plugin add dsh-thesis@<确切版本>` 钉住版本，
   或 `pnpm cache delete dsh-thesis` 后再装。

## 重启后还是旧行为

- `dsh plugin add` 装的是 **npm 上的那一版**，改了源码不重装不会生效；本地开发用
  `node scripts/install-into-profile.ts --profile web`（把 profile 指到本仓库，重启生效）。
- DSH 没有 TS 加载器：**必须先 `npm run build`**（产出 `lib/`），直接指向源码不会工作。
- 确认改到的是同一个 profile：`--profile web` 要和实际启动参数一致。

## 说了话但没弹那道选择题

自动驾驶只在「**论文工作区** + **主 agent** + **还没有意图规格**」时问。看会话日志：

| 日志 | 含义 |
|---|---|
| `已有意图规格` | `00-管理/意图规格.md` 已存在，不再重复问（删掉它或换工作区可重新选）|
| `意图选择题没有拿到答案` | UI 不接受非工具调用的问题卡片，或你取消了 |
| `宿主没有 userQuestions 服务` | 这套组合没有问答面 |
| `宿主没有 goals 服务` | 只会跑一轮，不自动续轮 |

前三行都意味着：插件有意**不猜**你的意图。直接说话即可，工具都在。

## 关卡没问就过了

`autopilot.gateApproval` 被设成了 `false`。改成 `true` 就恢复「过人卡必须由人拍板」。

## PDF 读不出文字

扫描版（没有文本层）、加密 PDF、只有 CID 字体且无 ToUnicode 映射的 PDF 抽不出内容。
工具会**如实说明原因**，不会编造。处理办法：先用 OCR 或另存一份带文本层的 PDF 再摄取。

## `.pptx` 没生成

幻灯的真相是 Markdown（`07-答辩/PPT.md`），`.pptx` 交给外部工具：

```bash
npx -y @marp-team/marp-cli 07-答辩/PPT.md --pptx
# 或
pandoc 07-答辩/PPT.md -o 07-答辩/PPT.pptx
```

两者都没有时，`thesis_slides convert` 会写一份 `07-答辩/PPT转换说明.md`（探测结果 + 确切命令 + 退出码），
**绝不假装成功**。装了 marp 之后重跑即可。

## 图没有导出成 PNG

论文插图的真相是 `.drawio` 源文件（`06-论文/assets/图/`），PNG 由外部工具导出。三条路：

1. 装桌面版（推荐）：`winget install --id JGraph.Draw -e`，装完重跑 `thesis_figure action=export`；
2. 在线版：https://app.diagrams.net → 打开 `.drawio` → 文件 → 导出为 → PNG（缩放 300%）；
3. VS Code：安装 `hediet.vscode-drawio`，打开 `.drawio` 后 `F1` → `Draw.io: Export`。

`thesis_figure action=export` 会把探测结果、确切命令、退出码写进 `06-论文/assets/图/导出说明.md`，
**绝不假装成功**。装了桌面版但不在 PATH 时，在配置里写 `figure.drawioPath`。

## 论文里图片显示不出来 / 位置不对

- 路径：章节里的图片路径**相对章节文件**（`06-论文/章节/`），标准写法是 `../assets/图/x.png`；
  写成相对仓库根的 `06-论文/assets/图/x.png` 也能解析，但换编辑器预览会挂。
- 图题：图片下一行的 `![图 4-1 系统总体架构图](…)` 就是图题来源；alt 为空时 docx 里不会有图题。
- 查一遍：`thesis_figure action=check` 会列出断链、缺图题、旧导出与编号跳号。

## 旧格式打不开

`.doc` / `.xls` / `.ppt` 不支持，先另存为 `.docx` / `.xlsx` / `.pptx`。

## 工具写到别的目录去了？

不会，但会**报错**：配了 `workspace` 却找不到 `00-管理/进度台账.md` 时，工具直接失败而不是退回 cwd 探测。
这正是防「写错地方」的设计。要么改 `workspace`，要么先在工作区跑 `thesis_init`。

## 读文件失败 vs 文件不存在

两者严格区分：读失败（权限 / IO）会抛错并保持原文件不动，绝不会用默认值覆盖。
「读不出来 ≠ 不存在」是整个仓库的硬约束。

## 中文乱码

工作区里的文件统一 UTF-8（无 BOM）。Windows 上用 PowerShell 查看时加 `-Encoding utf8`：

```powershell
Get-Content 00-管理\进度台账.md -Encoding utf8
```

## 代价与限速

- 自动续跑每一轮都是一次完整模型调用，`autopilot.maxGoalRounds` 是唯一刹车；调小它比事后心疼便宜。
- 外部命令（pandoc / marp / git）走 `spawnSync`：有超时，**没有信号传递**（按下停止不会杀掉子进程）。
