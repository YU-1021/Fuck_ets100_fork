# 来源说明 / Provenance

本仓库的源码来自原仓库公开 Git 历史中的最后开源版本快照。

## 恢复依据

- 原仓库：https://github.com/laststudio/Fuck_ets100
- 最后含源码提交：4365becb9b4de4be86e2dcbfe62a48ab7eb082f4
- 提交时间：2026-11-20T22:11:12+08:00
- 提交说明：Merge pull request #87 from laststudio/ci/disable-auto-build
- 停止开源提交：b7382f0e4e7e4336e4abbf1d99ae4df5120c1e31
- 停止开源提交说明：chore: 清理源码，仓库只保留发布文档
- 停止开源提交的父提交：4365becb9b4de4be86e2dcbfe62a48ab7eb082f4
- 原仓库仍保留的存档分支：archive/source-2.3.6，指向最后含源码提交

## 本仓库文件处理

- README.md：保留原项目最后开源版本的 README 内容，并在末尾追加 fork 说明。
- README.fork.md：保留本 fork 初始 README 内容。
- DISCLAIMER.md：新增免责声明。
- PROVENANCE.md：新增来源说明。
- 未添加 LICENSE 文件：原仓库未提供明确许可证，本 fork 不代为授权。

## 复现方式

git clone --mirror https://github.com/laststudio/Fuck_ets100.git Fuck_ets100.git
git -C Fuck_ets100.git archive --format=zip --prefix=Fuck_ets100-source-2.3.6/ -o Fuck_ets100-source-2.3.6.zip refs/heads/archive/source-2.3.6
