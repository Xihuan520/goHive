# goHive 完整镜像归档

- 上游仓库：https://github.com/loveandpeople-DAG/goHive
- 镜像仓库：https://github.com/Xihuan520/goHive
- 归档生成时间：2026-12-31 19:51:42 UTC
- 上游默认分支：`master`
- 上游 HEAD：`56fd9fea64e5353d63640771aec1e5f0bb1e1960`
- 镜像归档 Release：https://github.com/Xihuan520/goHive/releases/tag/mirror-archive-20270101-034819

## 已保留内容

- Git 提交总数（含全部可达引用）：**2**
- 分支：**1**；标签：**1**；PR 引用：**0**
- Issue：**0**；PR：**0**；评论、时间线、Review、Review 评论、改动文件和提交均已导出。
- 外部链接：**24**；成功下载的可识别附件：**3**；失败：**0**。
- Wiki：`上游无可用 Wiki 或已关闭`。
- GitHub Actions 运行记录、工作流定义和可取得的日志已保存。
- 归档 Release 包含 Git Bundle、源码包、完整元数据包、SHA256 校验和与机器可读验证报告。

## 目录

```text
mirror/github/           # 仓库、Release、标签、分支、Actions 等 API 元数据
mirror/issues/           # Issue 正文、评论和时间线
mirror/pulls/            # PR 正文、评论、Review、文件和提交
mirror/attachments/       # 可直接下载的图片、文档、压缩包和 Release 附件
mirror/wiki/             # Wiki Git 历史（如存在）
mirror/external-urls.json # 源码中提取的全部外部 URL
mirror/INDEX.md          # Issue/PR 总索引
mirror/scripts/          # 可复跑的自动化脚本
```

## 复跑与校验

```bash
python3 mirror/scripts/full_github_mirror.py \
  --up loveandpeople-DAG/goHive --target Xihuan520/goHive --repo goHive \
  --run-root /home/user
sha256sum -c SHA256SUMS.txt
git bundle verify <bundle-file>
```

## 边界与失败记录

本镜像不在线创建或改写上游 Issue/PR；协作数据以 JSON、补丁和 Git 引用形式归档。
若附件因上游删除、签名过期、权限不足或第三方限流无法取得，会保留 URL、HTTP 错误和失败清单，不会伪造文件或删除既有归档。

本次自动化抓取没有记录失败项。

## 许可证

上游许可证：**Apache-2.0**；源码与历史的版权归属原作者，详见上游 `LICENSE`。

## 最终镜像提交

`6299f8419dc8552916ba65e7b27a1d465f2ce7ff`

> 注：该 SHA 是首次元数据提交；随后又有一个仅更新归档说明的提交 `8c40eadc1e3f06557df855af8c7403499e89eba9`。校验脚本的字段顺序问题及 r2 修正说明见 `mirror/CORRECTIONS-20270101.md`。

## 2027-01-01 校验修正（r2）

首版 `VERIFY.json` 中的引用不一致和祖先关系警告来自校验脚本错误：`git ls-remote` 与 `git for-each-ref` 的输出字段顺序不同，且祖先检查未显式指定 bare Git 目录。独立复核确认：

- 远端 `master` 与标签 `v2.0.0-lp-billion-1.3` 均存在；
- 上游提交 `56fd9fea64e5353d63640771aec1e5f0bb1e1960` 是镜像提交的祖先；
- 首版 Git Bundle 与 SHA256 校验通过；
- 首版源码包实际归档的是上游 `master` 树（元数据另在 GitHub 元数据包中），r2 源码包改为按最终镜像提交 SHA 归档。

首版 Release 资产全部保留；r2 资产使用 `-r2` 文件名，不覆盖、不删除。
