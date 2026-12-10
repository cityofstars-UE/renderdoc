# RenderDoc 魔改项目与分支跟踪清单

> 快照日期：2026-12-09（Asia/Shanghai）  
> 用途：准备以官方 `baldurk/renderdoc` 为基础新建 fork，并用独立分支跟踪公开的 RenderDoc 魔改项目。  
> 证据来源：GitHub API、公开仓库 README/分支文档、提交记录，以及本工作区内的只读参考克隆。

## 1. 先给结论

1. **最值得优先跟踪的是 `Tinenc/GraphicsDebugger`**：它已经不是简单的字符串替换，而是把命名伪装、导出表改名、注入方式、子进程筛选、D3D12 双代理、Vulkan layer、启动器和诊断工具整合到了一套工程里。
2. **`LesFloraison/RenderDuck` 是最活跃的通用整仓改名 + Detour 分支**：最新提交到 2026-11-05，并且通过完整 `RenderDoc -> RiderDuck` 改名去掉了 `Render` 关键词。
3. **`WhiteLeer/my-renderdoc` 更偏特定游戏/模拟器捕获**：`HSR` 和 `ZZZ` 是两个长期分支，适合参考 Vulkan/EGL/MuMu 和自定义捕获格式，不是通用反检测框架。
4. **`butteruni/renderdoc` 是早期鸣潮/终末地方案**：有历史价值，但后来被 `Tinenc` 系列大量接手和修正。
5. **`Salomelly03/RenderDoc-Hack` 不是完整的 RenderDoc fork**：它是一套自动化改名脚本和 Agent Skill，适合参考“分层替换清单”，不适合单独作为代码主线。
6. **不要把“改名”当成完整方案**：实际有效的分支通常还改了注入路径、模块可见性、启动器/子进程选择、D3D12/DXGI 代理或 Vulkan layer 环境变量。

## 2. 本地只读参考克隆

已拉取并保留以下目录，未删除：

```text
C:\Projects\rdc\.inspect\Tinenc-GraphicsDebugger
C:\Projects\rdc\.inspect\Tinenc-RdcTools
C:\Projects\rdc\.inspect\LesFloraison-RenderDuck
C:\Projects\rdc\.inspect\WhiteLeer-my-renderdoc
C:\Projects\rdc\.inspect\butteruni-renderdoc
C:\Projects\rdc\.inspect\Salomelly-RenderDoc-Hack
C:\Projects\rdc\.inspect\alexwu-RenderDocInlineHook
C:\Projects\rdc\.inspect\deviljz-RenderDocInlineHook
```

注意：这些是 `--filter=blob:none --no-checkout` 的部分克隆，不是 shallow clone。首次 checkout 某个分支时 Git 可能需要联网补齐该分支的 blob；目录本身建议保留。

## 3. 项目总览

| 项目 | 仓库 | 分支数 | 主要方向 | 跟踪优先级 | 备注 |
|---|---|---:|---|---|---|
| TinecmaTool 主仓库 | `Tinenc/GraphicsDebugger` | 14 | 全品牌伪装、注入对抗、D3D12 双代理、游戏专用分支 | A | 当前最完整、最活跃 |
| TinecmaTool 工具仓库 | `Tinenc/GraphicsDebuggerRdcTools` | 7 | 改名工具、线程劫持、manual-map、PE Import、Naraka/MuMu | A/B | 早期组件与实验分支集中地 |
| RenderDuck | `LesFloraison/RenderDuck` | 1 | 整仓 RiderDuck 改名、Detours inline hook、D3D11/D3D12 兼容 | A | 通用性强，Release 完整 |
| my-renderdoc | `WhiteLeer/my-renderdoc` | 3 | MuMu 的 HSR/ZZZ 专用捕获、变体格式、shader/resource export | B | `main` 是干净基线 |
| butteruni/renderdoc | `butteruni/renderdoc` | 3 | 鸣潮/终末地早期改名与注入试验 | B/C | 历史参考，部分命名不一致 |
| RenderDoc-Hack | `Salomelly03/RenderDoc-Hack` | 1 | 自动化分层改名、可选 CrashSight 注入补丁 | C | 不是完整 fork |
| RenderDocInlineHook | `alexwu1984/RenderDocInlineHook` | 1 | RenderDoc 1.17 + MinHook inline hook | C | 2021 年旧分支 |
| RenderDocInlineHook | `deviljz/RenderDocInlineHook` | 1 | 在 alexwu 版本上移除 RenderDoc 特征 | C | inline hook 在最终提交中关闭 |

未纳入跟踪：

- `EricSolshkov/RenderDoc-Hack`：空仓库。
- `neko233-com/RenderDocX`：Rust/GPUI 前端，不是反截帧魔改。
- `xiaofeng94/renderdoc_for_game_data`：游戏数据/纹理/深度导出，不是反检测分支。
- `MonkeyAss-byte/Rdc_Multiple_Graphics_Instance`：主要验证多图形实例，不是同类反检测方案。

## 4. `Tinenc/GraphicsDebugger` 分支明细

仓库：<https://github.com/Tinenc/GraphicsDebugger>  
总体基线：RenderDoc v1.44 系列，部分分支后续合入 RenderDocBread 1.46.142 或更高上游修复。

| 分支 | HEAD / 最后提交 | 相对关系 | 魔改内容 | 建议 | 风险与备注 |
|---|---|---|---|---|---|
| `main` | `1a764693f` / 2026-10-22 | 默认分支，聚合主线 | TinecmaTool 统一品牌；Replay marker、DLL/EXE、shim、Python 模块、Vulkan layer、注册表、窗口类等整套改名；合入 Wuthering-Waves 的 APC 注入、子进程筛选和启动脚本 | **A：核心跟踪** | 分支较旧，后续 `DF研究`/`Steam-Cod` 有很多新修复 |
| `master` | `173d9afb7` / 2026-08-31 | 相对 `main` 落后 24 个提交，无独有提交 | 早期稳定快照，主要包含全局 Hook 管理和初始工具 | 不跟踪 | 已被 `main` 取代 |
| `DF研究` | `b926fccd3` / 2026-12-01 | 相对 `main` 约领先 7、落后 5 | 三角洲行动 WeGame 启动流程；Win32 构建修复；抑制注入后的调试控制台；RenderDocBread 1.46.142；BreadDevelopment 输出；保留 DF 抓帧后端和相机诊断 | **A：DF 目标跟踪** | 与 Steam-Cod 有交叉合并，需保留独立历史 |
| `Arena-Breakout-Infinite` | `408e9f5a3` / 2026-11-27 | 从 DF/通用线分出，约领先 7 | 暗区突围 Infinite 抓帧 Hook；x86 构建修复；启动器工具；合入 Auto Matrix、ExtraUV FBX exporter 和 DF WeGame 流程 | B：仅目标相关时跟踪 | README 仍较旧，实际改动看提交和工具目录 |
| `Steam-Cod` | `1909a0c51` / 2026-12-05 | 基于 v1.44 的长分支，约领先 `main` 47 | DXGI + D3D12 双代理；PEB 三条模块链表摘除；COD 壳进程跳过 IAT Hook；屏蔽 TargetControl 端口；Frame 0 保护；同步 NVMe 写盘和 SEH chunk 防护；COD HQ/MW2019 启动器；RenderDocBread 1.46.142 | **A：最完整 D3D12 方案** | 改动面大，含大量游戏专用判断，不宜直接合回官方主线 |
| `Wuthering-Waves` | `775f08d20` / 2026-10-23 | 主线已合入大部分改动，分支头部余 2 个提交 | Early Bird APC 注入，避免 RemoteThread；`TCM_CHILD_ARGS=-krqlv=hd/sd/uhd`；强制子进程注入；ACE/CrashSight/PlatformProcess 黑名单；一键启动脚本；暴露 `qrenderdoc` 兼容 Python 模块 | **A：鸣潮目标跟踪** | 注入过程仍有部分 `InjectFunctionCall` 使用 RemoteThread，文档已列为遗留 |
| `Naraka` | `002586464` / 2026-10-24 | 相对 `main` 约领先 13、落后 5 | 永不注入 Naraka/ACE/CC 录制辅助进程；Chromium/CEF/Electron 辅助筛选；StartGame 锚定抓帧助手；D3D11 入口解析 fixture；D3D12 对照 fixture；真实 `tempdx12` 路径识别 | B：永劫无间 PC 时跟踪 | 文档记录过 NEAC 初始化错误和受保护进程限制 |
| `Naraka&Mobile` | `c4a480ceb` / 2026-11-03 | 从 `Naraka` 继续，约领先 34 | 导出重定向；从 PEB 隐藏 DLL；线程触发抓帧；Loader callback 布局修正；PC/Mobile 目标选择；启动器和控制中心 GUI；首次移动端抓帧；F12 前置窗口要求 | B：永劫手游时跟踪 | 含大量本机路径和辅助脚本，需清理后再复用 |
| `endfield/import` | `1641783fe` / 2026-10-23 | 相对 `main` 约落后 24，独立导入线 | 通过 `Games.exe` relay 的 APC 链式注入；Vulkan implicit layer 环境变量注入；`launch_games.bat` 和 `launch_endfield.bat`；管理员注册表准备；多工具 layer 互斥说明；Python 模块命名兼容 | B：终末地目标跟踪 | 与 `Wuthering-Waves` 的 APC 实现相似但启动链完全不同 |
| `cursor/ace-inject-bypass` | `5f510a18b` / 2026-09-08 | 历史实验分支，约领先 10、落后 5 | RenderDoc 字符串清理；Qt UI 品牌替换；QueueUserAPC 实验；ACE 子进程注入旁路；更隐蔽的 DLL 加载路径；后续又回退为 CreateRemoteThread；末尾还混入 Batch FBX Exporter | C：只作历史参考 | 分支名和最终实现不一致，后续方案已取代 |
| `cursor/project-memory-rules` | `357fa9d09` / 2026-06-22 | 历史实验分支，约领先 8、落后 5 | 增加 Cursor 项目规则；同时保留旧版品牌替换和注入实验；不是新功能分支 | 不跟踪 | 主要是开发上下文/规则，不是独立方案 |
| `mumu2` | `23446c8f6` / 2026-09-15 | 较早 v1.44 线，相对 `main` 超前和落后都很多 | VS2022 v143 重定向；AppInit 全局 Hook shim 路径修复；RenderDoc MCP 0.3.1；FBX exporter；强制跟踪 `spirv-cross.exe` | C：参考工具集成 | 与反截帧关系较弱，更多是 MuMu/MCP/导出 |
| `wangzhe-scene-restore` | `9ff4e9716` / 2026-09-16 | 场景还原研究线，约领先 50 | 从抓帧反解李白谪仙场景；Blender 5.2 LTS/BlenderMCP；加性混合 FX、背景和 76 draw；主要产出为场景/图片，不是注入器 | 不跟踪 | 属于美术/场景还原，不是反检测 |
| `王者场景还原` | `9b0fc0797` / 2026-10-14 | 在上一分支上再加 1 个提交 | 继承全部场景还原；新增 Vulkan implicit-layer capture 环境变量与 Global Hook 绑定 | C：仅 Vulkan 环境变量参考 | 分支名含中文，CI 建议重命名 |

### `Tinenc/GraphicsDebugger` 重点技术对比

| 技术面 | `main` | `Wuthering-Waves` | `Steam-Cod` | `DF研究` | `Naraka&Mobile` |
|---|---|---|---|---|---|
| 全量品牌改名 | 是 | 是 | 是 | 是 | 是 |
| Replay marker / 导出表 | 已改 | 已改 | 已改 | 已改 | 已改 |
| 注入方式 | 常规 + 部分 APC | Early Bird APC | DXGI/D3D12 双代理 | APC/启动器链 | 导出重定向 + 模块隐藏 |
| 模块隐藏 | 有限 | 有限 | PEB 三链表摘除 | 有限 | PEB/导出重定向 |
| 子进程筛选 | 有 | ACE/CrashSight | COD/Steam 辅助 | DF 启动链 | Naraka/NEAC 辅助 |
| 图形后端 | D3D/Vulkan 通用 | 主要 D3D11 | D3D12 深度适配 | D3D12/DF | D3D11/D3D12 |
| 启动器支持 | 一般 | `-krqlv`/启动脚本 | Steam/Battle.net/HQ | WeGame | PC/Mobile GUI |
| 主要风险 | 版本落后 | 部分 RemoteThread 残留 | 极多游戏专属分支判断 | Bread 集成体积大 | 大量本机路径/脚本 |

## 5. `Tinenc/GraphicsDebuggerRdcTools` 分支明细

仓库：<https://github.com/Tinenc/GraphicsDebuggerRdcTools>  
定位：`GraphicsDebugger` 的早期工具仓库/实验仓库，包含更激进的注入方案和单分支 PoC。

| 分支 | HEAD / 最后提交 | 相对关系 | 魔改内容 | 建议 | 风险与备注 |
|---|---|---|---|---|---|
| `main` | `46f47a211` / 2026-02-28 | 默认分支，早期工具线 | `auto_bypass.py`；文件重命名；DLL 延迟注入；二进制字符串替换；进程枚举 Hook；README 给出基础进程检测、EAC、BattlEye、Vanguard 的能力/限制 | C：工具清单参考 | 不是统一工程，很多是外部脚本操作安装目录 |
| `endfield/import` | `f84dac244` / 2026-06-22 | 导入 `butteruni/renderdoc Endfield` 后重建 | 引入完整 RenderDoc 分支；`rendertest/gfxdiag -> TinecmaTool` 品牌统一；修复 vcxproj/实际产物名；增加 `ENDFIELD_CHANGES.md`、`BRANDING_TINECMATOOL.md` | B：品牌统一历史参考 | 后续主仓库已吸收并继续演进 |
| `tinecmatool/threadctx-inject` | `417cbfd30` / 2026-06-24 | 基于 `endfield/import` | 将 `CreateRemoteThread(LoadLibraryW)` 改为 SetThreadContext 线程劫持；x86/x64 shellcode；完整保存 volatile 寄存器/flags；注入函数调用也可走 hijack；失败回退原实现 | B：注入方式参考 | 在 `CREATE_SUSPENDED` 的 loader 初始化早期劫持可能死锁；当前方案后来改用 Early Bird APC |
| `tinecmatool/manualmap-inject` | `0215c9f84` / 2026-06-25 | 基于 `threadctx-inject` | x64 manual-map PE loader；host-side import/RVA 解析；base relocation、IAT、section protection、TLS、TLS callback、SEH `.pdata` 注册；manual-map 失败回退 thread hijack，再回退 CRT；产物不进入 PEB.Ldr | B：深层隐匿参考 | 仅 x64；TLS 只给劫持线程；delay-load 未处理；AppInit 会绕过 manual-map |
| `tinecmatool/mumu` | `2f2fd6269` / 2026-09-15 | 基于 v1.44，部分提交后重置/重做 | 捕获目标从 `MuMuPlayer.exe` 改为 `MuMuVMMHeadless.exe`；Launch/Global Hook 特殊匹配；SetThreadContext 注入；修复 stub 重命名；TinecmaTool 品牌化 | B：MuMu 参考 | Secure Boot/AppInit 行为受系统版本影响 |
| `tinecmatool/naraka-inject` | `b35d42d44` / 2026-07-26 | 基于 manual-map + Naraka 适配 | NarakaMobile 进程树黑名单；`TINECMATOOL_CHILD_WHITELIST` / 路径前缀；Thread hijack 默认开、manual-map 默认关；磁盘 PE Import 注入作为最后手段；完整 Naraka 自验证脚本 | B：Naraka 专用 | 明确不对抗 NEAC 内核驱动；manual-map 在 hello.exe 测试失败 |
| `tinecmatool/pe-import-inject` | `a59a61e37` / 2026-06-25 | 基于 `endfield/import` 的独立磁盘工具 | 向目标 PE 增加 `.tnc` section 并改写 Import Directory；PoC DLL；鸣潮 `Client-Win64-ShippingBase.dll` patch/restore；`launcher_patcher` 用 dnlib 改写 md5/size 校验方法；带 apply/restore/status 脚本 | C：高风险实验参考 | 修改 PE 会破坏哈希和签名；只支持 x64；必须保留备份；不建议纳入默认构建 |

### `GraphicsDebuggerRdcTools` 注入链对照

```text
CreateRemoteThread + LoadLibraryW
  -> SetThreadContext hijack + LoadLibraryW
  -> manual-map PE（不调用 LoadLibrary，不进入 PEB.Ldr）
  -> 磁盘 PE Import Table patch（由目标自己的 ntdll loader 加载）
```

四种方案不是简单升级关系：

- SetThreadContext 解决的是“创建远程线程”这一条用户态 IOC。
- Manual-map 解决的是内核 image-load/模块枚举和 PEB 可见性。
- PE Import patch 解决的是 host-side `OpenProcess`、`VirtualAllocEx`、`SetThreadContext` 等注入动作，但会直接破坏文件哈希和签名。
- Early Bird APC 适用于“目标由我们以 `CREATE_SUSPENDED` 创建”的启动器链，不是对任意已运行进程的万能方案。

## 6. `LesFloraison/RenderDuck` 分支明细

仓库：<https://github.com/LesFloraison/RenderDuck>  
最新 Release：<https://github.com/LesFloraison/RenderDuck/releases/tag/v1.4>

| 分支 | HEAD / 最后提交 | 相对关系 | 魔改内容 | 建议 | 风险与备注 |
|---|---|---|---|---|---|
| `v1.x` | `9f90732e8` / 2026-11-05 | 唯一公开分支，基于 RenderDoc v1.x 持续合并上游 | 完整 `RenderDoc -> RenderDuck -> RiderDuck` 品牌改名；Python 模块改为 `riderduck`；UI/文档/示例/截图一起改名；Detours export inline hook；Global Hook 支持手动 Launch 和完整路径校验；显示等待中的 PID；D3D11 兼容改进；NVAPI Hook 冲突修复；D3D12 Streamline/捕获崩溃/回放挂起修复 | **A：通用参考线** | 完整改名会破坏第三方 RenderDoc 插件/MCP 对 `renderdoc`、`qrenderdoc` 的识别；建议用原版打开并分析 `.rdc` |

### RenderDuck 的主要提交

| 提交 | 日期 | 内容 |
|---|---|---|
| `6bd6c929a` | 2026-03-08 | `Duckify RenderDoc`：第一轮整仓品牌替换 |
| `2b97f92ab` | 2026-03-11 | `Duckify even more`：继续清理 UI、文档、资源名称 |
| `92fcbea7f` | 2026-04-21 | `Grows into a rider`：最终改为 `RiderDuck`，去掉 `Render` 关键词 |
| `d9b930cba` | 2026-06-28 | Global Hook 增加手动 Launch 选项 |
| `0115381dd` | 2026-06-28 | 引入 Detours export inline hook |
| `8d2ced6d1` | 2026-09-20 | 改进通用 D3D11 Hook 兼容性 |
| `dcbb5b7ba` | 2026-09-26 | 修复 NVAPI Hook 冲突导致的注入崩溃 |
| `05a1d9b98` | 2026-10-15 | 合入 D3D12 Streamline 修复 |
| `9f90732e8` | 2026-11-05 | 修复 D3D12 捕获崩溃、持久映射写入、回放挂起和 DRED 诊断 |

## 7. `WhiteLeer/my-renderdoc` 分支明细

仓库：<https://github.com/WhiteLeer/my-renderdoc>  
基线：RenderDoc v1.45，上游提交 `2fc0bc04cb95499635f63986a55bc6f67849dd9f`。

| 分支 | HEAD / 最后提交 | 相对关系 | 魔改内容 | 建议 | 风险与备注 |
|---|---|---|---|---|---|
| `main` | `a5aaf487f` | 干净基线，无独有修改 | 仅保留官方 v1.45 基线；作者规定游戏适配放在独立长期分支 | 可作为 v1.45 参考 | 不要在这里找魔改 |
| `HSR` | `b97d6f9b2` / 2026-10-15 | 相对 `main` 领先 16 | HSR + MuMu 专用；保留 host EGL/GLES Hook；`.srrdc` 扩展和嵌入 variant marker；UI/CLI 支持自定义扩展；shader shader-export、反射、pipeline、vertex input、texture/buffer 导出；QML texture viewer；Vulkan mesh preview 稳定性修复 | B：星铁/MuMu 时跟踪 | 与特定 HSR 4.6.0 和 MuMu 版本绑定；后续客户端需重新验证 |
| `ZZZ` | `e551c59cb` / 2026-10-15 | 相对 `main` 领先 8 | ZZZ + MuMu；保留 EGL Hook 和 offscreen Vulkan submit；`.zzzrdc` variant marker；过滤崩溃/工具子进程；共享自定义 UI 样式；Texture Viewer/Timeline 改版 | B：绝区零/MuMu 时跟踪 | 原始开发针对 ZZZ 3.0，后续版本需重新验证 |

## 8. `butteruni/renderdoc` 分支明细

仓库：<https://github.com/butteruni/renderdoc>

| 分支 | HEAD / 最后提交 | 相对关系 | 魔改内容 | 建议 | 风险与备注 |
|---|---|---|---|---|---|
| `v1.x` | `76cc0c3b2` / 2026-04-05 | 上游同步基线 | 2026-04 的 RenderDoc v1.x 快照，保留一次 `rdoc_core` 改名回退和上游合并 | C：历史基线 | 本身不是主要魔改分支 |
| `Endfield` | `1e8be51a5` / 2026-08-07 | 相对 `v1.x` 领先 4 | `RenderDoc -> RenderTest -> GfxDiag` 两轮改名；Vulkan layer/环境变量/Android 包名/资源/窗口类；`platformprocess.exe` 黑名单；加固 OpenProcess 权限和空 handle；最后修复 vcxproj 输出名 | B/C：历史参考 | 早期版本存在 `rendertest*` 与 `gfxdiag*` 产物/运行时名不一致，需按最后提交修复 |
| `dev` | `1e0477760` / 2026-04-09 | 相对 `v1.x` 领先 6 | Endfield 改名和黑名单之外，增加 SetThreadContext 注入及其修复；D3D12 hook 试验；“try to fix”提交 | C：实验历史 | 后续 `Tinenc` 已将其系统化并换成 APC/manual-map |

## 9. `Salomelly03/RenderDoc-Hack` 分支明细

仓库：<https://github.com/Salomelly03/RenderDoc-Hack>

| 分支 | HEAD / 最后提交 | 相对关系 | 魔改内容 | 建议 | 风险与备注 |
|---|---|---|---|---|---|
| `master` | `9814094d3` / 2026-04-17 | 单次 `init repo`，非完整源码 fork | Agent Skill + Python 批量改名；Layer 1 文件/窗口/UI；Layer 2 DLL 导出/PDB/Vulkan/RC；Layer 3 运行时字符串（不完整）；指纹数量校验；`--patch-injection` 可把 InjectDLL 改为 SetThreadContext + shellcode | C：改名清单参考 | 仅声明支持 RenderDoc v1.30-v1.43；不包含完整代码树；不能替代对新版 v1.x 的逐项 diff |

该仓库与当前工作最直接可借鉴的是：

- 先做 dry-run，校验每个指纹在目标版本中的出现次数。
- 将“文件名/UI”“导出表/二进制”“运行时字符串/Vulkan/HLSL”分层。
- 生成编译后的二进制重命名脚本。
- 对注入方式单独开关，不要和品牌替换混成一个不可回退的大补丁。

## 10. `RenderDocInlineHook` 分支明细

| 项目 | 分支 | HEAD / 最后提交 | 魔改内容 | 建议 | 风险与备注 |
|---|---|---|---|---|---|
| `alexwu1984/RenderDocInlineHook` | `main` | `9995cc705` / 2021-12-18 | RenderDoc 1.17 加 MinHook inline hook；依赖文件和 Qt/Python/调试 DLL 一起 vendored | C：历史实现参考 | 版本很旧，不能直接作为 v1.x 分支基线 |
| `deviljz/RenderDocInlineHook` | `main` | `cab23dc2c` / 2026-01-23 | 在 alexwu 版本上“去掉 renderdoc 特征”；最终提交说明 inline hook 当前关闭；仍保留 1.17 vendored 依赖 | C：改名参考 | 与新版 RenderDoc 差距大，建议只看思路 |

## 11. 横向技术矩阵

| 技术点 | 主要代表分支 | 具体差异 | 是否建议直接合入新仓库主线 |
|---|---|---|---|
| Replay marker 改名 | Tinecma 全系、butteruni、RenderDuck | 改 `renderdoc__replay__marker` 及 `RDOC_BASE_NAME` 检测逻辑 | 可作为独立补丁分支 |
| DLL/EXE/shim 文件名 | Tinecma、RenderDuck、butteruni | `renderdoc.dll -> rendertest/gfxdiag/TinecmaTool/RiderDuck` | 需统一 vcxproj、运行路径、注册表、启动脚本 |
| 导出函数表 | Tinecma、RenderDuck | `INTERNAL_*`/`RENDERDOC_*` 或整仓符号改名 | 不建议零散改，需全仓一致 |
| Python 模块 | Tinecma、RenderDuck、WhiteLeer | `renderdoc` / `qrenderdoc` / `riderduck` / `TinecmaTool` | 改名会破坏插件/MCP，需保留兼容别名 |
| Vulkan layer | Tinecma、butteruni、Endfield | layer 名、导出符号、JSON、enable/disable env | 必须同步 manifest 和环境变量 |
| Global Hook | Tinecma、RenderDuck、MuMu | AppInit、shim 路径、匹配目标进程、手动 Launch | 易受 Secure Boot/Windows 版本影响 |
| CreateRemoteThread | 官方、早期 butteruni | 最经典注入 IOC | 不应作为唯一方案 |
| SetThreadContext | Tools/threadctx、butteruni/dev | 不创建远程线程，但劫持早期 loader 线程可能死锁 | 适合做回退链的一层 |
| Early Bird APC | Tinecma Wuthering/Endfield | 对 `CREATE_SUSPENDED` 子进程 `QueueUserAPC` | 适合启动器/子进程链 |
| Manual map | Tools/manualmap | 不进入 PEB.Ldr，需处理 reloc/IAT/TLS/SEH | 复杂，仅 x64，适合独立分支 |
| PEB unlink | Steam-Cod、Naraka Mobile | 加载后从三条 Ldr 链表摘除模块 | 会影响 `GetModuleHandle`/模块枚举，需诊断工具 |
| DXGI/D3D12 双代理 | Steam-Cod、DF/Arena | 同时代理 `dxgi.dll` 和 `d3d12.dll`，解决非 Hook device | 游戏专用，不建议合回主线 |
| EGL/MuMu | WhiteLeer、Tools/mumu | EGL/GLES Host 捕获、Headless 目标、offscreen Vulkan | 与模拟器版本绑定 |
| 自定义捕获格式 | WhiteLeer HSR/ZZZ | `.srrdc`/`.zzzrdc` + variant marker | 与普通 `.rdc` 工具链兼容性有限 |
| RenderDocBread/MCP | DF、Arena、Steam-Cod、mumu2 | AI/MCP、Shader Workspace、CBuffer、资源导出、FBX | 功能增强，不是反检测核心 |

## 12. 新仓库建议的分支映射

建议新仓库保留官方 `main`/`v1.x` 干净基线，所有跟踪分支使用 `track/` 前缀。不要把 `&`、中文和空格直接用于 CI 分支名。

| 新仓库分支 | 上游来源分支 | 用途 |
|---|---|---|
| `main` | `baldurk/renderdoc:v1.x` | 官方基线，只合入可验证的上游提交 |
| `track/tinecma-main` | `Tinenc/GraphicsDebugger:main` | TinecmaTool 聚合主线 |
| `track/tinecma-wuwa` | `Tinenc/GraphicsDebugger:Wuthering-Waves` | 鸣潮 Early Bird APC + 子进程链 |
| `track/tinecma-df` | `Tinenc/GraphicsDebugger:DF研究` | 三角洲行动 + RenderDocBread |
| `track/tinecma-steam-cod` | `Tinenc/GraphicsDebugger:Steam-Cod` | D3D12 双代理 + Steam/COD |
| `track/tinecma-naraka` | `Tinenc/GraphicsDebugger:Naraka` | 永劫无间 PC |
| `track/tinecma-naraka-mobile` | `Tinenc/GraphicsDebugger:Naraka&Mobile` | 永劫无间移动端 |
| `track/tinecma-arena-breakout` | `Tinenc/GraphicsDebugger:Arena-Breakout-Infinite` | 暗区突围 Infinite |
| `track/tinecma-endfield` | `Tinenc/GraphicsDebugger:endfield/import` | 终末地 Games.exe relay |
| `track/tinecma-mumu` | `Tinenc/GraphicsDebuggerRdcTools:tinecmatool/mumu` | MuMu Headless 捕获 |
| `track/tinecma-threadctx` | `Tinenc/GraphicsDebuggerRdcTools:tinecmatool/threadctx-inject` | SetThreadContext 注入实验 |
| `track/tinecma-manualmap` | `Tinenc/GraphicsDebuggerRdcTools:tinecmatool/manualmap-inject` | manual-map PE loader |
| `track/tinecma-pe-import` | `Tinenc/GraphicsDebuggerRdcTools:tinecmatool/pe-import-inject` | 磁盘 PE Import patch，高风险 |
| `track/renderduck` | `LesFloraison/RenderDuck:v1.x` | RiderDuck + Detours |
| `track/whiteleer-hsr` | `WhiteLeer/my-renderdoc:HSR` | 星铁 MuMu |
| `track/whiteleer-zzz` | `WhiteLeer/my-renderdoc:ZZZ` | 绝区零 MuMu |
| `track/butteruni-endfield` | `butteruni/renderdoc:Endfield` | 早期 GfxDiag 改名 |
| `track/butteruni-dev` | `butteruni/renderdoc:dev` | SetThreadContext 早期实验 |
| `ref/salomelly-renderdoc-hack` | `Salomelly03/RenderDoc-Hack:master` | 自动改名清单参考，不建为产品分支 |
| `ref/renderdoc-inlinehook` | `deviljz/RenderDocInlineHook:main` | 1.17 inline hook 参考 |

不建议为以下分支建立长期跟踪：

- `Tinenc/GraphicsDebugger:master`：无独有提交且落后主分支。
- `Tinenc/GraphicsDebugger:cursor/project-memory-rules`：主要是开发规则。
- `Tinenc/GraphicsDebugger:cursor/ace-inject-bypass`：已被后续分支取代。
- `Tinenc/GraphicsDebugger:mumu2`、`wangzhe-scene-restore`、`王者场景还原`：除非明确要做 MuMu/场景还原。
- `Tinenc/GraphicsDebuggerRdcTools:main`：只作为脚本/思路索引。

## 13. 建议的仓库操作方式

### 13.1 用独立远程名保留来源

```powershell
git remote add upstream https://github.com/baldurk/renderdoc.git
git remote add tinecma https://github.com/Tinenc/GraphicsDebugger.git
git remote add tinecma-tools https://github.com/Tinenc/GraphicsDebuggerRdcTools.git
git remote add renderduck https://github.com/LesFloraison/RenderDuck.git
git remote add whiteleer https://github.com/WhiteLeer/my-renderdoc.git
git remote add butteruni https://github.com/butteruni/renderdoc.git
```

拉取全部远端分支：

```powershell
git fetch upstream '+refs/heads/*:refs/remotes/upstream/*'
git fetch tinecma '+refs/heads/*:refs/remotes/tinecma/*'
git fetch tinecma-tools '+refs/heads/*:refs/remotes/tinecma-tools/*'
git fetch renderduck '+refs/heads/*:refs/remotes/renderduck/*'
git fetch whiteleer '+refs/heads/*:refs/remotes/whiteleer/*'
git fetch butteruni '+refs/heads/*:refs/remotes/butteruni/*'
```

创建跟踪分支示例：

```powershell
git switch -c track/tinecma-main --track tinecma/main
git switch -c track/tinecma-wuwa --track tinecma/Wuthering-Waves
git switch -c track/tinecma-df --track 'tinecma/DF研究'
git switch -c track/tinecma-naraka-mobile --track 'tinecma/Naraka&Mobile'
git switch -c track/renderduck --track renderduck/v1.x
git switch -c track/whiteleer-hsr --track whiteleer/HSR
```

### 13.2 推荐的管理规则

1. **官方基线只放 `main`。**  
   不让任何游戏专用或未验证的魔改直接进入 `main`。
2. **每个跟踪分支独立存在。**  
   不要把 `Steam-Cod`、`DF研究`、`Naraka&Mobile` 直接相互合并；它们的图形后端和启动链差异很大。
3. **保留来源提交哈希。**  
   README 或 `docs/tracking/` 中记录原始仓库、分支、HEAD、拉取日期。
4. **把“品牌改名”“注入方式”“游戏适配”“捕获格式”拆成独立补丁。**  
   便于上游更新时按层 rebase。
5. **对二进制/第三方文件单独管理。**  
   `RenderDocInlineHook`、`GraphicsDebuggerRdcTools` 和部分 Tinecma 分支包含大量 vendored DLL/exe；不要批量合入官方主线。
6. **优先验证四件事：**
   - Replay marker 导出名与 DLL 检测逻辑一致；
   - `qrenderdoc`/Python 模块兼容别名是否保留；
   - `shim32/64`、DLL、cmd、UI 的实际产物名是否与所有硬编码路径一致；
   - 注入失败时是否能回退并写出明确日志。
7. **对高风险方式设置单独分支和开关：**
   - manual map
   - PE Import patch
   - `SetThreadContext` 线程劫持
   - PEB unlink
   - 启动器文件校验 patch
8. **不要把当前用户的安装目录、游戏路径、账号信息或反作弊日志直接提交。**  
   很多公开分支包含 `C:\...`、`D:\...`、`F:\NarakaMobile` 等本机路径，跟踪时应转入配置模板。

## 14. 逐项风险清单

| 风险 | 涉及项目/分支 | 说明 |
|---|---|---|
| 版本漂移 | 所有分支 | RenderDoc v1.x 更新很快，硬编码函数名、UI 文案、Vulkan manifest 和 VS 工程结构会变化 |
| 产物名不一致 | butteruni 早期、部分 Tinecma 分支 | `vcxproj ProjectName`、`TargetName` 和源码硬编码路径必须同时改 |
| Python API 破坏 | RenderDuck、Tinecma 完整改名 | 第三方插件、MCP、脚本可能仍寻找 `renderdoc`/`qrenderdoc` |
| 插件/MCP 不识别 | RenderDuck | 改名为 `riderduck` 后，常规 RenderDoc MCP 可能找不到进程或模块 |
| shim/Global Hook 失效 | MuMu、butteruni、旧 Tinecma | AppInit_DLLs 在 Secure Boot/新 Windows 版本下行为不同 |
| 内核对象冲突 | 多套 Tinecma 共存 | Vulkan layer 名、共享内存、appinit、注册表都是全局资源 |
| 远程线程 IOC | 官方、butteruni、早期分支 | `CreateRemoteThread + LoadLibraryW` 容易成为检测点 |
| 线程劫持死锁 | Tools/threadctx | loader 尚未完成时直接改 RIP 可能破坏初始化 |
| Manual-map 不完整 | Tools/manualmap | TLS/delay-load/异常表/模块枚举都有边界条件 |
| PE 文件签名/哈希失效 | Tools/pe-import | 直接修改 PE 会破坏签名和完整性校验 |
| 反作弊驱动 | Steam-Cod/Naraka/Wuwa | 不同驱动的检测面不同，不能把某游戏成功当作通用能力 |
| 法律与 ToS | 全部 | 官方 RenderDoc 明确面向自有程序；线上游戏使用可能违反服务条款和许可约束 |

## 15. 最终推荐

### 第一优先级：立即跟踪

- `Tinenc/GraphicsDebugger:main`
- `Tinenc/GraphicsDebugger:Steam-Cod`
- `Tinenc/GraphicsDebugger:Wuthering-Waves`
- `Tinenc/GraphicsDebugger:DF研究`
- `Tinenc/GraphicsDebugger:endfield/import`
- `Tinenc/GraphicsDebuggerRdcTools:tinecmatool/threadctx-inject`
- `Tinenc/GraphicsDebuggerRdcTools:tinecmatool/manualmap-inject`
- `LesFloraison/RenderDuck:v1.x`

### 第二优先级：目标相关时跟踪

- `Tinenc/GraphicsDebugger:Naraka`
- `Tinenc/GraphicsDebugger:Naraka&Mobile`
- `Tinenc/GraphicsDebugger:Arena-Breakout-Infinite`
- `Tinenc/GraphicsDebuggerRdcTools:tinecmatool/mumu`
- `Tinenc/GraphicsDebuggerRdcTools:tinecmatool/naraka-inject`
- `WhiteLeer/my-renderdoc:HSR`
- `WhiteLeer/my-renderdoc:ZZZ`
- `butteruni/renderdoc:Endfield`
- `butteruni/renderdoc:dev`

### 仅作为资料保留

- `Salomelly03/RenderDoc-Hack:master`
- `alexwu1984/RenderDocInlineHook:main`
- `deviljz/RenderDocInlineHook:main`
- `Tinenc/GraphicsDebugger:cursor/ace-inject-bypass`
- `Tinenc/GraphicsDebugger:cursor/project-memory-rules`
- `Tinenc/GraphicsDebugger:mumu2`
- `Tinenc/GraphicsDebugger:wangzhe-scene-restore`
- `Tinenc/GraphicsDebugger:王者场景还原`
- `Tinenc/GraphicsDebuggerRdcTools:main`
- `Tinenc/GraphicsDebuggerRdcTools:tinecmatool/pe-import-inject`（高风险，单独隔离）

## 16. 跟踪记录模板

建议在新仓库为每个跟踪分支增加：

```text
docs/tracking/<project>/<branch>.md
```

模板字段：

```markdown
# <project> / <branch>

- Upstream repository:
- Upstream branch:
- Upstream HEAD:
- Snapshot date:
- Base RenderDoc version:
- Local tracking branch:
- License/notice:

## What changed
- Branding:
- Artifact names:
- Export table:
- Injection path:
- Module hiding:
- Child-process policy:
- Graphics backend:
- Launcher/orchestration:
- Added tools/extensions:

## Validation
- Build:
- Capture:
- Replay:
- Known failures:

## Integration policy
- Mergeable to main: yes/no
- Required feature flags:
- Files that must not be copied blindly:
```

这样后续即使上游分支继续变化，也能区分“来源提交”“本地适配提交”和“尚未验证的实验”。