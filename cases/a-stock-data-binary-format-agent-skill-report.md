# a-stock-data：把通达信二进制格式等数据接口细节封进Agent Skill

分类：应用与客户端 · 未确认使用 REA
记录日期：2026-12-22
阶段：相关项目

2026年12月22日17:33:00（北京时间）的候选推荐simonlin1212/a-stock-data，背景是A股行情、研报和资金数据分散、参数和格式各异。帖子称一个自包含Skill汇总34个数据源、87个端点、15层结构，处理腾讯K线分段参数、通达信二进制格式和东财Referer请求头，并可由Claude Code、Codex、OpenClaw等调用。其解决的是将既有数据源行为与格式封装给Agent使用的问题；没有证据说明这些协议研究由AI完成，因此为related-project、rea unknown。

候选原帖补取返回Tweet not found，但封存全文和短链仍可读，链接展开确认仓库。补读2027年1月1日06:29:11北京时间提交4f55da14的README，该窗口后文档已是16层、106个端点、37个数据源，不以这些数字替换候选的历史口径。文档确认结构化Markdown内嵌Python的Skill、Agent兼容与格式封装，并记录复权、分红、解禁等数值修正及通达信部分行情命令失效，不能把有接口说明等同实时数据正确或长期可用。

未执行Skill、安装库、登录数据源或获取行情；34／87／15和约12600星仅是候选推荐者当时的说法，不是本合集复测或当前仓库统计。不评估交易收益，也不把无需鉴权的宣传推广为所有数据源都无限制。

候选快照：226赞、25438浏览、45转发、13回复；约12600星为原帖说法，非GitHub独立快照。

## 来源

- [a-stock-data推荐与历史接口口径，2026-12-22封存候选](https://x.com/i/status/2135307607472742632)
- [窗口后补充：固定README与数据修正限制，2027-01-01北京时间](https://github.com/simonlin1212/a-stock-data/blob/4f55da14b845758471698f431ba1b194910308fa/README.md)

[English](en/a-stock-data-binary-format-agent-skill-report.md) | [返回目录](../README.zh-CN.md)
