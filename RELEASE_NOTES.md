# SeekTitle 1.0.2 · 搜索标题生成器

**让每次创作，都有搜索流。**

SeekTitle 是面向抖音内容创作者的 Windows 工具：输入主题关键词，采集同主题作品与评论中的搜索线索，用 AI 分析需求，再生成带五个话题的标题。支持多关键词依次处理、项目固定话题与禁用词、复制收藏和 TXT / CSV 导出。

![SeekTitle Windows 工作台](https://github.com/WSJ694/SeekTitle/raw/main/docs/images/workspace.png)

## 下载和运行

**[点击下载 Windows 64 位版 ZIP](https://github.com/WSJ694/SeekTitle/releases/download/v1.0.2/SeekTitle-1.0.2-Windows-x64.zip)**

1. 下载下方 Assets 中的 **`SeekTitle-1.0.2-Windows-x64.zip`**。
2. 右键 **全部解压缩**，进入解压后的文件夹。
3. 双击 **搜索标题生成器.exe**，保留旁边的 `_internal` 文件夹。
4. 在 **设置 → 连接与偏好** 中填写自己的 AI Key，测试连接。
5. 设置项目和固定话题，输入关键词，点击 **一键生成标题**；首次需要本人登录抖音。

适用 Windows 10/11 64 位，需要 Edge / WebView2。无需安装 Python 或 Node.js。`Source code` 是文档仓库包，请选择 Windows ZIP。每位用户使用自己的 AI Key，发布包不含作者的密钥、登录资料与个人项目。

## 本版更新

- 历史结果提供“退出历史，开始新创作”；清空工作台时保留历史、项目和收藏。
- 话题组从正文后续行开始，不能占标题开头或第一行；固定话题仍连续并保持设置顺序。
- 新项目不再预填豆包/即梦专属话题；升级时只清除与旧版示例完全相同的默认话题，用户修改过的话题及历史记录保留。
- 生成前审核相关搜索词、评论蓝词、同行话题和 AI 导语，排除旁支任务与设备类别错配，原始采集材料仍保留查看。
- 复用本轮研究时复用主题及候选词相同的审核记录；关键词或候选变化后重新审核。
- Windows 应用名仍为“搜索标题生成器”；项目、历史与本机加密设置继续保留。
- 1.0.1 用户可用软件内更新检查获取本版；旧版本按其发布说明升级。

[完整使用指南](https://github.com/WSJ694/SeekTitle/blob/main/docs/使用指南.md) · [功能与更多截图](https://github.com/WSJ694/SeekTitle) · [测试报告](https://github.com/WSJ694/SeekTitle/blob/main/TEST_REPORT.md)

附件 `SHA256SUMS.txt` 用于检查下载完整性，`TEST_REPORT.md` 记录已完成测试及实测限制。

反馈邮箱：**262457917@qq.com**，也可通过仓库 Issues 或软件 **设置 → 问题反馈** 联系。
