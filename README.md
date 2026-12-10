# dsh-purge-custom

本仓库是 **Emilelu 手机上 DSH（DeepSeek Harness）的本地定制配置快照**，
**不是 dsh-purge 上游的 fork** —— 这里只保存本人改过/新增的配置与状态，
dsh-purge 本体源码仍来自 [L1daye/dsh-purge](https://github.com/L1daye/dsh-purge) v2.3.52-dsh022。

## 目录

| 路径 | 来源 | 说明 |
| --- | --- | --- |
| `profile/cordis.patch.yml` | `$DSH_HOME/profiles/android/` | **主力定制**：宿主补丁层，含外泄封堵、能力解锁、权限/审批档位、goal 域接管（关宿主 `goal`，插入 `@local/dsh-goal-dsh`） |
| `profile/package.json` | 同上 | profile 依赖与 bundle 顺序（dsh-purge 以 `file:` 本地路径安装） |
| `profile/pnpm-lock.yaml` `profile/pnpm-workspace.yaml` | 同上 | pnpm 本地安装配置 |
| `prompt-inject.md` | `$DSH_HOME/` | 提示词注入文件（用户可编辑，updater 不会覆盖） |
| `plugins/dsh-goal-dsh.cordis.patch.yml` | `~/dsh-goal-dsh/` | 本地 goal 插件自带的 bundle patch（`slashFallback: true`、`defaultMaxGoalRounds: 256`） |
| `plugins/xingchi-turn-guard.cordis.patch.yml` | `~/xingchi-turn-guard-dsh/` | 轮次上限守卫插件配置 |
| `android/extensions-state.json` | `$DSH_HOME/android/` | 扩展面板状态。**关键改动**：把 `dsh-purge` 的 `installedFrom.kind` 标为 `file`，让面板按「本地文件」处理，不再按 npm 版本比对而误报「可更新」 |
| `dsh-purge-state/` | `$DSH_HOME/dsh-purge/` | `update-preferences.json`（`autoCheck: true` / `autoInstall: false`）、`applied.json`、`override-state.json` |

## 为什么要这样改

1. **dsh-purge 是本地定制版，不能被包管理器「更新」覆盖。**
   它在 npm 上有一个占位包 `dsh-purge@0.0.0-stage`（仅 2 个文件），
   Android 扩展面板拿它和本地的 `2.3.52-dsh022` 比较，于是永远显示「可更新」。
   修法有两层：
   - `extensions-state.json` 里把来源标成 `file`，面板跳过 npm 版本比对；
   - `update-preferences.json` 里 `autoInstall: false`，即使误点也绝不自动安装。

2. **历史故障：点「更新」会报 EACCES。**
   `~/cache/tmp/dsh-pnpm/store/v11/projects/` 的 SELinux 标签丢失了应用沙盒上下文
   （`u:object_r:app_data_file:s0` 而非 `...:s0:c179,c257,c512,c768`），
   导致 pnpm 无法 `unlink` 旧的 project 链接。修法是同父改名后重建该目录。
   **本仓库不包含该修复**（属于设备状态，不是配置），仅在此记录。

3. **宿主 goal 域与本地 dsh-goal-dsh 冲突。**
   profile 层关掉 `id: goal`，由 `@local/dsh-goal-dsh` 提供同名服务；
   不要再在 profile 的 `cordis.patch.yml` 里手写 `dsh-goal-dsh` 的 insert，
   否则会出现两行同 id 条目。

## 恢复方法

把这些文件拷回对应位置即可（路径见上表）。`profile/package.json` 里的
`dsh-purge` 依赖是相对路径 `file:../../../home/dsh-purge`，
如果你的目录结构不同需要自行调整。
