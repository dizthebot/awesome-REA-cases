# Sigma fp固件的LLM／Ghidra研究：Open Gate与RAW写卡转述

分类：硬件与设备互通 · 其他 AI 逆向
记录日期：2026-12-22
阶段：待验证

2026年12月22日23:57:45（北京时间），一篇相机服务故事独立举Sigma fp为例，称海外开发者用大模型配Ghidra分析固件，发现Open Gate 3.5K全幅无裁切读取、Super16裁切最高100fps，并修改无损压缩，使高规格RAW视频可直接写普通SD卡而不外挂SSD。目标是相机传感器读取、帧率和记录管线，不是AI生成影像。

为寻找可归属研究，补读ijigen/fpSup固定README，b7a707f60b063bac087f03cd83465e7af6f132b5，提交2026年10月23日00:11:19北京时间，窗口前。作者bei／夏曉雨／ijigen自述因PTP对焦在录像时失效，转向AI辅助固件反编译，发现其他接口与AutoRun，并由人识别内存写入能力的价值；项目提供USB Shell、研究笔记和AI技能，限定Sigma fp固件5.02，不能直接用于fp L或其他版本。文档说Open Gate里程碑由Vitaly Li先宣布，并明确AI笔记存在错误、修改可能导致录像失败、数据丢失或相机不可用。

此相关项目文档不能证明就是候选所指开发者，也没有独立认证候选的3.5K、100fps、Ghidra和无损压缩写卡组合。候选仍缺对应原始报告、模式表、样片、卡型号与持续记录测试；不把不同作者成果拼成一人或所有模式同时支持，更不将RAW写卡说成量产稳定功能。以未核转述保留，并提供相关项目的具体范围与风险，而非刷写指南。与同帖Nikon及远程服务分开；未下载固件、反编译输出或补丁，未运行Ghidra、生成影像或连接设备，REA未说明。

同一候选快照：6赞、1084浏览、0转发、3回复；3.5K、100fps与写卡效果均为未核转述。

## 来源

- [相机服务故事中的Sigma fp大模型／Ghidra研究转述，2026-12-22](https://x.com/i/status/2135404434750669304)
- [窗口前相关补证：fpSup固定README，2026-10-23北京时间，不能认证候选全部规格](https://github.com/ijigen/fpSup/blob/b7a707f60b063bac087f03cd83465e7af6f132b5/README.md)

[English](en/sigma-fp-ai-ghidra-video-firmware-retelling.md) | [返回目录](../README.zh-CN.md)
