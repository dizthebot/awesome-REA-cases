# Revive让Kindle 4续用：Claude写新桌面，REA研究遗失源码的旧程序

分类：硬件与设备互通 · REA
记录日期：2026-12-22
阶段：进行中

2026年12月22日18:48:21（北京时间），Almiqdad Yahya（@MiqdadGreeb）说自己的Kindle 4仍可工作，但Amazon年内结束支持，于是用Claude和REA研究、赋予新用途，并邀请使用和贡献。短链展开到miqdadgithub/K4，项目名为Revive。

补读窗口后2026年12月23日04:01:38北京时间提交e4b6458c的README及reverse-engineering文档，具体逆向对象不是整个Amazon阅读服务：作者第一版Revive源码遗失，设备上只留下home与revive-session两个编译程序。项目记录以REA 7.0.0、Ghidra 12.2只读分析，查看字符串、交叉引用和伪代码，定位启动、返回原桌面、电源事件、设置和绘制等行为，以指导新版重写；Ghidra输出不是原始源码。

文档将分工写为作者决定功能并测一台Kindle 4，Claude Code编写代码、测试、文档与图片，REA／Ghidra研究旧二进制。新版Rust桌面接KOReader阅读，另有日历和任务；只支持非触屏Kindle 4、4.1.x固件，须事先具备越狱、KUAL、MRInstaller和KOReader，本项目不提供越狱。它不是恢复Amazon购书或带复制保护内容阅读。

项目称可返回原桌面，但开机按Back的恢复路径尚未真机测试。首页截图由程序用示例数据在电脑绘制，外框也是绘图，不当作独立设备照片。未取得旧二进制、构建项目、运行测试或操作Kindle；一台真机、功能与性能仍为项目报告。补充文档晚于窗口，不能反填为候选发布时已核实的全部功能，保持in-progress。

候选快照：0赞、44浏览、0转发、0回复；补充README的32毫秒首页与约3秒开书为项目自报，未测性能。

## 来源

- [MiqdadGreeb的Kindle 4续用与Claude／REA自述，2026-12-22](https://x.com/i/status/2135326569195590109)
- [窗口后补充：Revive固定README、分工与一台真机边界，2026-12-23北京时间](https://github.com/miqdadgithub/K4/blob/e4b6458cb519ac8b060a14c0e6d6e3efd42641ff/README.md)
- [窗口后补充：遗失源码的两个旧程序与只读逆向记录，同一固定提交](https://github.com/miqdadgithub/K4/blob/e4b6458cb519ac8b060a14c0e6d6e3efd42641ff/docs/reverse-engineering.md)

[English](en/miqdadgreeb-kindle4-claude-rea-revival.md) | [返回目录](../README.zh-CN.md)
