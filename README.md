# CCF 学术导航

[打开在线版](https://tan-1017.github.io/ccf-navigator/) · [下载离线版](https://github.com/Tan-1017/ccf-navigator/raw/refs/heads/main/ccf-navigator.html)

面向计算机与交叉学科的投稿查询工具。按研究方向和 CCF 等级筛选会议与期刊，查看会议截稿倒计时、中文会址、录用率，以及期刊的中科院分区和影响因子。

## 快速使用

- **找会议**　切换到「会议」，选择研究领域和「30 天内截止」。点击会议名称，查看各轮摘要与全文截止时间。未截稿的会议可导出 `.ics` 日历文件。
- **查期刊**　切换到「期刊」，输入简称、全称、ISSN 或出版社。例如，搜索 `TIM` 可以找到 *IEEE Transactions on Instrumentation and Measurement*。点击简称可查看大类和小类分区。
- **比较结果**　点击表头切换升序或降序。按 `/` 聚焦搜索框。页面支持手机浏览和日夜模式。

## 数据范围

当前版本采用 **2026 年 12 月 30 日** 的数据快照。倒计时随设备时钟更新，会议日程与期刊指标不会自动联网刷新。

| 目录 | 收录范围 | 数据说明 |
| --- | --- | --- |
| 会议 | 10 个研究方向，2026–2028 年共 630 个会议届次 | 截稿时间为北京时间（UTC+8），会议日期为举办地当地日期。录用率附统计年份。 |
| 期刊 | 20 个研究方向，共 1,201 种期刊 | 291 种收录于 CCF 第七版国际期刊目录，其余为计算机相关扩展期刊。 |
| 期刊指标 | 1,187 种有中科院大类分区，1,176 种有影响因子 | 采用 2025 年中科院升级版分区和 2025 年期刊影响因子（JIF）。缺失值不按零处理。 |

期刊的「未收录」仅指未列入上述 CCF 目录。以 TIM 为例，它属于扩展方向「仪器仪表/传感与测量」，仍可查询分区与影响因子。

## 数据来源

- 会议日程与录用统计参考 [CCFDDL](https://ccfddl.cn/) 和 [ccf-deadlines 数据快照](https://github.com/ccfddl/ccf-deadlines/tree/7f35329f5129f0c4960a0ee4d6811706aa10f09e)。
- 期刊目录参考 [CCF 第七版目录](https://www.ccf.org.cn/ccf/contentcore/resource/download?ID=112CF3BF7E1140ACEB271ADAED12A67ADFABB8FF099E40C2759502A85C8A281F) 和 [CCF Call for Paper](https://ccfcfp.com/journals/)。分区与影响因子参考 [ShowJCR 数据快照](https://github.com/hitfyd/ShowJCR/tree/4687a8f608f20aaf004299992f5d347dba009361)。

投稿前请核对会议官网的最新征稿通知。期刊分区认定以所在单位要求为准。

## 离线使用与部署

下载 [`ccf-navigator.html`](https://github.com/Tan-1017/ccf-navigator/raw/refs/heads/main/ccf-navigator.html) 后，双击即可在浏览器中离线查询，无需安装依赖。访问会议官网等外部链接时需要联网。

仓库中的 [`home.html`](./home.html) 是 GitHub Pages 的首页模板。部署时，它把同一份 `ccf-navigator.html` 发布到[网站根网址](https://tan-1017.github.io/ccf-navigator/)。更新页面或数据只需修改 `ccf-navigator.html`。
