# 1.0.1 发布验证

验证日期：2026-12-10。此版仅调整 GitHub 项目名、内置更新元数据和发布文档，核心采集、分析与标题算法沿用 1.0.0。

- 相关 Python 回归：33 项全部通过。
- 重新构建正式 EXE，并在隔离的新用户环境验证启动、页面与原生连接、深浅主题、设置导航、完整作者图片、反馈/使用说明及正常退出。
- 启动未打开采集浏览器；新环境没有保存的 API Key；没有捕获页面脚本异常。
- 发布包 EXE、源码记录、原生检查和 ZIP 的哈希关联一致；ZIP 完整性检查通过。
- 首页截图取自本版正式 EXE 的隔离环境，没有使用作者个人历史和密钥。
- 更新元数据指向 WSJ694/SeekTitle；1.0.0 用户须手动下载一次本版。

下面保留 1.0.0 的完整功能基线记录。本版没有重复执行其中所有真实平台或付费模型请求，勿将基线次数误解为本版新增测试次数。

---

# 1.0.0 测试说明

测试日期：2026-12-10。环境：Windows 11、原生 WebView2，新版工作台。

- Python 自动回归：460 项，48 个模块全部通过。
- JavaScript 界面控制检查：43 项全部通过。
- 原生窗口操作：15 组流程通过；没有捕获到页面脚本异常。
- 正式 EXE：启动、设置、深浅色、完整原图、窗口布局与正常退出通过；启动时没有打开采集浏览器。

## 原生窗口压力操作

- Startup is current UI with no legacy controls：通过。
- Create/edit project, fixed topics and forbidden words：通过。
- 30 view switches and all empty tabs：通过。
- 32 settings switches, original QR images, feedback actions：通过。
- 63-second and 90-second preferences persist：通过。
- 100 titles through native generator：通过。
- Copy/favorite/details/keyword evidence/TXT and CSV export：通过。
- 120 result tab switches with 100 titles：通过。
- Cancel a running task and immediately generate again：通过。
- Three unrelated keywords and result switching：通过。
- Service failure shows error and allows retry：通过。
- Light/dark layout at 800/1100/1600 pixels：通过。
- Provider presets, encrypted test key, clear key, connection and CLI actions：通过。
- Triple form submission, project deletion, history reopen and deletion：通过。
- Real pointer press and release spring：通过。

界面与存储测试使用隔离数据和确定的本地服务响应；不代表在每个用户网络或平台账号下都已验证。

## 真实服务检查

| 关键词 | 耗时 | 保留作品 | 最终词池（含规则扩展） |
| --- | ---: | ---: | ---: |
| 圣诞树代码 | 48.99 秒 | 1 | 69 |
| OCS网课助手 | 54.88 秒 | 3 | 121 |

两次真实检索均读取到同行标题、评论蓝黄词、普通评论、搜索联想、相关搜索，并完成一层扩展。OCS 网课助手同时读取到画面文字。
官方趋势返回该关键词未收录，后台问答返回空结果；这些结果记录为实际查询返回空内容，并未伪装成采到数据。画面字幕和合集在本次作品中未出现，不构成已实测取得内容。

当前已配置 AI 服务实测：连接 0.45 秒；研究材料需求分析 85.28 秒；返回 258 个分析词；10 条标题导语与编排生成 2.51 秒，五话题完整性和词序唯一性通过。
以上仅实测当前配置服务；其他服务商的协议和设置通过本地接口测试，未逐个进行真实付费请求。AI 耗时随材料量、模型和网络变化，不能将编排时间当作完整采集与分析耗时。

## 交互与性能记录

100 条结果下连续 120 次切换标签累计 650.8 毫秒。
真实鼠标按压玻璃按钮的缩放：1 → 1.04025 → 1，松开后回到原尺寸。
本轮录到最长主线程任务 620 毫秒；这些数字属于本机测量，不承诺所有设备零卡顿。

## 发布包检查

ZIP 共 477 个文件，完整性检查通过。包内没有作者 API 设置、浏览器 Cookie、登录资料和个人项目文件。
本报告不包含真实密钥、评论原文、登录资料或个人数据路径。
