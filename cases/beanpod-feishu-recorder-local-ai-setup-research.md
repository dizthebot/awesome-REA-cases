# 飞书录音豆不再续费？BeanPod本地同步与AI配置的调研，而非实测

分类：硬件与设备互通 · 未确认使用 REA
记录日期：2026-12-22
阶段：相关项目

2026年12月22日19:26:26（北京时间），@KadenyiRuth说自己899元买的飞书录音豆半年会员到期后需69元／月，于是调查开源替代方案，推荐andyhuo520/beanpod，建议让Codex等AI工具协助安装和配置，把自己的录音同步到Mac。作者明确最终没有折腾，而是打算卖掉设备改用Get录音卡；这不是候选作者已跑通BeanPod的报告。

补读2026年11月17日20:47:29北京时间提交0e883bbe的固定README，早于窗口，仅作项目背景。豆仓是非官方macOS 26客户端，目标为Anker soundcore D3200录音豆，协议整理归功tacshi/Soundcore，提供本地下载、转写、整理与MCP／命令行Agent连接。文档只称测试过已在官方App开通且固件04.92的录音豆；从未开通设备的可用性未知，同一设备只能连接一个客户端，另一个GetSeed GSC10适配尚未真机测过。

候选把2.5G称为安装包内存占用，项目文档则将约2.5GB列为本机整理模型大小，不能据此给出应用内存或包体测量。收费、月费和绕开官方App的说法是候选作者调研口径；不是绕过付费云端服务授权的实测，也不证明AI完成了原始协议逆向。未安装或执行目标代码、操作录音豆、取得私人录音或验证节省费用，保留related-project、rea unknown。

候选快照：1赞、255浏览、0转发、1回复；899元、半年会员、69元／月是作者经历，不是统一售价或经验证省费。

## 来源

- [KadenyiRuth的BeanPod调研及自己未实施的说明，2026-12-22](https://x.com/i/status/2135336154467643733)
- [窗口前背景：固定BeanPod README、协议归属与固件测试限制，2026-11-17](https://github.com/andyhuo520/beanpod/blob/0e883bbe9daff0c1f13ea6ad4e3165ea2b2fc734/README.md)

[English](en/beanpod-feishu-recorder-local-ai-setup-research.md) | [返回目录](../README.zh-CN.md)
