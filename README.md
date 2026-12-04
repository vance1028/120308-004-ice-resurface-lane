# 室内冰场分区整冰的试滑移交

## 现场口径

machine 的 distance 只有对应 boot 内有效；old 的 blade-on 结合 survey 的路径编号定位。patch 的 covers 是实际刮刀扫面的范围。divider 的 placed 与 removed 均为实物来件。skates 的 passed 只证明 route 和 sectors 同时有效。

共享入口和独立路径由 routes 确认。试滑只对当时围栏布局可用。resurface 的 entered 与 released 来自现场岗位。

## 本地终端

使用 Node.js 24 及 npm，现场资料为合成数据。启动时输出本地端口 port。每个终端可使用单独的 JSON 资料文件。第二个参数可指定本机端口。

    node tools/local-site.mjs inputs.json
    npm test

GET /observations 按 stream 指定资料中顶层数组，cursor 为已读取条数，size 为页长（1 至 100）。响应包含原 records、下一游标 next 与 complete。游标仅反映传输位置，同一游标重复读取不会推进任何设备动作。

POST /receipt 接收含 id、payload 的 JSON，先把收到的对象输出到终端，再以 HTTP 202 回同 id 的 received。该回执仅证明字节已收到，真实现场与业务进度分别由各端资料给出。

## 后续办理的合成资料

limits 仅表示同一演练中的通行能力。handoverRequests 是活动岗的时限和已收到承诺范围，是否真的走另一扇门要由新布局巡查和试滑取证。replays 为相同事件前序下两组互斥的后续来件。plan-start 只是后续整冰安排，实际进入只由 resurface-entered 生效；试滑不让该操作自动退出。
