# 设备层面修复记录（需要 root）

这些不是配置，是设备状态修复，需要 root 才能完成。

## 故障：扩展面板点「更新」报 EACCES

```
[EACCES] EACCES: permission denied, unlink
'/data/user/0/io.github.jackwener.dsh/cache/tmp/dsh-pnpm/store/v11/projects/<hash>'
```

### 根因

pnpm 商店目录的 **SELinux 标签丢了应用沙盒类别**：

| 路径 | 错误标签 | 正确标签 |
| --- | --- | --- |
| `.../dsh-pnpm/store` | `u:object_r:app_data_file:s0` | `u:object_r:app_data_file:s0:c179,c257,c512,c768` |
| `.../dsh-pnpm/store/v11` | 同上 | 同上 |
| `.../store/v11/projects/<hash>` | 同上 | 同上 |

文件属主/权限都正常（`u0_a435:u0_a435_cache`，`0755`），
但缺了 `c179,c257,c512,c768` 这几个 MLS 类别 → app 进程连 `lstat` 之外的操作全被 SELinux 拒绝，
连 `rm` 都不行。**只有 root 能修。**

### 修复步骤

```sh
# ① 同父改名（不需要目标 inode 权限，app 身份就能做）
su -c "mv <store>/v11/projects <store>/v11/projects.broken.$(date +%s)"
mkdir -p <store>/v11/projects

# ② 补回 SELinux 类别（必须 root）
su -c "chcon u:object_r:app_data_file:s0:c179,c257,c512,c768 \
  <store> <store>/v11 <store>/v11/files <store>/v11/projects"

# ③ 删掉坏目录
su -c "rm -rf <store>/v11/projects.broken.*"

# ④ 权限规整
su -c "chmod 2755 <store>/v11/projects <store>/v11/files"
```

修完 `<store>` 下整棵树标签一致，`pnpm install` 在 app 身份下 `exit 0`。

## 说明：root 只在修标签时用

pnpm 本身是以 app 身份（`u0_a435`）跑的，不需要 root；
用 root 跑 `pnpm install` 会留下 root 属主文件，**不要**那样做。
