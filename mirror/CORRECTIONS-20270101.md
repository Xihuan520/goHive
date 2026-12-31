# goHive 镜像校验修正记录（r2）

生成时间：2027-01-01（Asia/Shanghai）

## 结论

首版自动归档的 Git 历史、分支、标签、元数据、附件、Bundle 和校验和没有缺失。首版 `VERIFY.json` 中出现的引用不一致、祖先关系为 `false`，是校验脚本自身的两个问题，不是远端仓库或 Git 数据损坏。

## 首版脚本问题

1. `git ls-remote` 的输出顺序是 `<object-sha>\t<refname>`，而 `git for-each-ref` 使用 `%(refname)\t%(objectname)`，即 `<refname>\t<object-sha>`。首版共用一个解析函数，导致远端引用比对时键值颠倒。
2. 祖先关系检查没有指定 bare Git 目录，进程当前目录不是 Git 仓库，因此命令返回非零并被记录为祖先关系不成立。

## 独立复核结果

- 上游默认分支：`master`
- 上游 HEAD：`56fd9fea64e5353d63640771aec1e5f0bb1e1960`
- 首次完整元数据提交：`6299f8419dc8552916ba65e7b27a1d465f2ce7ff`
- 首次说明更新提交：`8c40eadc1e3f06557df855af8c7403499e89eba9`
- 远端分支：`refs/heads/master`
- 远端标签：`refs/tags/v2.0.0-lp-billion-1.3`
- `git merge-base --is-ancestor 56fd9fea... 8c40ead...` 退出码为 0。
- 首版 `goHive-all-refs-*.bundle` 的 `git bundle verify` 通过。
- 首版 `SHA256SUMS.txt` 中 5 个文件全部校验通过。

## 源码包命名说明

首版源码归档命令虽然使用了镜像提交前缀，但归档引用仍是 bare 仓库中的 `refs/heads/master`；当时该引用指向上游提交 `56fd9fea`，因此首版源码包内容是上游原始源码树。完整镜像元数据和新增说明位于 `goHive-github-metadata-*.tar.gz`，且 Git Bundle 包含镜像提交。

r2 源码包改为直接按最终提交 SHA 执行 `git archive`，因此包含 `mirror/` 归档目录、`MIRROR.md` 和修正记录。

## 附件与协作数据

- GitHub Issue：0；PR：0；评论、Review、时间线和 PR 引用均为 0。
- GitHub Release：0；Release 附件：0。
- Fork：0；Wiki 仓库不存在或已关闭；Actions 运行：0。
- 源码中提取外部 URL：24 个；识别出的可下载图片附件：3 个，均为 README 中的 shields.io SVG 徽章，下载成功且已记录 SHA256。
- 没有需要伪造或猜测的缺失 Release 附件。

## 保留原则

首版 Release、Bundle、源码包、元数据包、校验文件和 `VERIFY.json` 均未删除、未覆盖。r2 新增文件统一使用 `-r2` 后缀；修正后的自动化脚本也单独上传。
