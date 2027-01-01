# Scali restarts PKLITE-file reversing: Claude writes an unpacker, but disassembly handoff remains awkward

Category: Applications and clients · Other AI-assisted work
Record date: 2026-12-22
Stage: In progress

At 05:55:59 Beijing time on December 22, 2026, Scali (@Scalibq) says they would normally use IDA but find AI integration awkward in the disassembler they have used for years. They may have to save disassembly as plain text for Claude rather than navigate and edit it in the same interactive tool. They plan to tell Claude to obtain PKLITE tooling first next time. PKLITE compresses older executables; the file name and target program are not public here.

In the earlier author thread, a 05:31:43 post reports forty minutes of Claude work and a notice that usage exceeds 90%. A 05:40:21 reply explains the request was disassembling a PKLITE-packed file: lacking the tool, Claude wrote its own unpacker. Scali thinks unpacking manually first would have saved substantial effort but does not know why later work still took so long. A 05:48:07 reply merely plans to inspect results after resuming the session. At 06:42:08 the author explains that this reversing project began manually about three years earlier and was shelved, now restarted to compare how quickly AI can regain the old progress and eventually finish it.

This window's new candidate, at 19:14:42, specifies the next step: ask Claude to make the program run on a 128k machine. Scali says the earlier manual research already achieved that target and identified where space could be saved. A supplementary parent at 19:07:31 says the resumed Claude session produced code with more readable logical variable names than another output. This is the author's impression, not a correctness metric.

A post-window supplement at 20:07:53 says Claude met the target, choosing savings similar to the author's and finding that barely 2k of a reserved 16k stack was used. Scali's earlier manual work left the stack alone and found more savings elsewhere. At 20:39:58, the author identifies the machine as a PCjr and says Claude has not realized a 128k machine is slower than one with expanded memory, which they plan to explain. These later reports are not in-window candidates, and memory savings do not establish solved hardware timing or performance.

These remain author reports of tool friction, code output and memory progress. Rebuildable source, target files, byte comparisons, memory measurements and hardware logs were not obtained; unpacker correctness, original-source recovery and project completion are not established. Forty minutes and 90% are not total engineering effort or a token count. Only the thread was read here; no PKLITE tool or target was downloaded or analysis executed. REA is unmentioned; status remains in progress.

The two historical candidate snapshots show 0 likes/31 views and 1 like/37 views. This window's 128k candidate has 1 like, 57 views, 0 reposts and 2 replies. Supplementary thread posts are not additional candidates; the 16k/2k stack figures remain author claims.

## Sources

- [Scali on PKLITE and plain-text disassembly handoff, December 22, 2026 at 05:55:59 Beijing time](https://x.com/i/status/2135132196729970720)
- [Scali's AI restart goal for a roughly three-year-old project, December 22, 2026 at 06:42:08 Beijing time](https://x.com/i/status/2135143810103492699)
- [Supplementary original thread: forty minutes and usage notice, December 22, 2026 at 05:31:43 Beijing time](https://x.com/i/status/2135126091111207259)
- [Supplementary author explanation of the PKLITE file and Claude-written unpacker, December 22, 2026 at 05:40:21 Beijing time](https://x.com/i/status/2135128265010675731)
- [In-window candidate: asking Claude for a 128k-machine version, December 22, 2026 at 19:14:42 Beijing time](https://x.com/i/status/2135333202206019625)
- [Supplementary parent: more readable Claude output, December 22, 2026 at 19:07:31 Beijing time](https://x.com/i/status/2135331394222202933)
- [Post-window supplement: reported success and stack savings, December 22, 2026 at 20:07:53 Beijing time](https://x.com/i/status/2135346584237805915)
- [Post-window supplement: PCjr memory/speed limitation still to explain to the model, December 22, 2026 at 20:39:58 Beijing time](https://x.com/i/status/2135354658956906553)

[中文](../scali-claude-pklite-disassembly-tooling-friction.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/apps.md)
