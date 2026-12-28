---
"@executor-js/runtime-dynamic-worker": patch
"@executor-js/runtime-quickjs": patch
"@executor-js/runtime-deno-subprocess": patch
"@executor-js/runtime-workerd-subprocess": patch
"executor": patch
---

Code run through `execute` now has two hours by default before it is stopped, up from one hour, so a script that waits on a long job finishes in one call. The MCP bridge response deadline and the session alarm ceiling now cover a full two-hour execution plus the browser-approval wait and margin (126 minutes), so a legitimate two-hour `execute` call no longer fails with `Execution lost: the session was reset before it produced a result. Re-run the call.` A caller can still pass a shorter `timeoutMs`.
