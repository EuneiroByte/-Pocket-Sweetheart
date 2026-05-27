# 提交升级版SKILL到GitHub Spec

## Why
微信QQ恋人灵魂蒸馏 SKILL 已从 v1.0.0 升级到 v2.0.0，需要将更新后的 SKILL.md 提交到 GitHub 仓库 `EuneiroByte/-Pocket-Sweetheart`。

## What Changes
- 将 `/data/user/skills/微信qq恋人灵魂蒸馏/SKILL.md` 复制到仓库 `skills/` 目录下
- 以 conventional commit 格式提交并推送到 origin/main

## Impact
- Affected specs: 无
- Affected code: `/workspace/skills/微信qq恋人灵魂蒸馏/SKILL.md` (新增)

## ADDED Requirements
### Requirement: SKILL v2.0 文件入库
系统应将升级后的 SKILL.md 文件放入仓库并推送到 GitHub。

#### Scenario: 成功提交并推送
- **WHEN** SKILL.md 被复制到仓库目录并提交
- **THEN** 远程 GitHub 仓库应包含最新的 SKILL.md v2.0 文件