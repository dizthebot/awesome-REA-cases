# LLM/Ghidra research on Sigma fp firmware: a retelling of Open Gate and RAW-to-SD claims

Category: Hardware and interoperability · Other AI-assisted work
Record date: 2026-12-22
Stage: Needs verification

At 23:57:45 Beijing time on December 22, 2026, a camera-service story separately cites Sigma fp. It says overseas developers used an LLM with Ghidra to analyze firmware, finding uncropped full-frame 3.5K Open Gate readout and up to 100 fps with a Super 16 crop, then modifying lossless compression so high-specification RAW video could be written directly to ordinary SD cards without an external SSD. The target is sensor readout, frame rate and recording pipelines, not AI-generated imagery.

To locate attributable research, supplementary reading uses ijigen/fpSup's README pinned to b7a707f60b063bac087f03cd83465e7af6f132b5, committed October 23, 2026 at 00:11:19 Beijing time, before the window. Author bei/Xia Xiaoyu/ijigen says PTP focus failed during recording, prompting AI-assisted firmware decompilation that found other interfaces and AutoRun, with the human recognizing the value of memory-writing capability. The project offers a USB Shell, research notes and AI skills, limited to Sigma fp firmware 5.02; these do not directly work on fp L or other revisions. The document credits Vitaly Li with announcing the Open Gate milestone first and explicitly warns that AI notes contain errors and modifications can cause failed recordings, data loss or an unusable camera.

This related project's document does not establish it as the candidate's unnamed developer or independently certify the combination of 3.5K, 100 fps, Ghidra and lossless RAW-to-SD claims. The corresponding original report, mode table, samples, card model and sustained-recording tests remain absent. Different authors' work is not fused into one person or simultaneous support for all modes, and RAW-to-SD is not declared production-stable. Retained as an unverified retelling with concrete scope and risks from related research, not a flashing guide. Separate from the Nikon route and remote service. No firmware, decompiler output or patch was downloaded, Ghidra run, imagery generated or device connected; REA use is unspecified.

Same candidate snapshot: 6 likes, 1,084 views, 0 reposts, 3 replies. 3.5K, 100 fps and recording results are all unchecked retellings.

## Sources

- [Sigma fp LLM/Ghidra research retelling within a camera-service story, December 22, 2026](https://x.com/i/status/2135404434750669304)
- [Pre-window related evidence: pinned fpSup README, October 23, 2026 Beijing time, not certification of all candidate specifications](https://github.com/ijigen/fpSup/blob/b7a707f60b063bac087f03cd83465e7af6f132b5/README.md)

[中文](../sigma-fp-ai-ghidra-video-firmware-retelling.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/hardware.md)
