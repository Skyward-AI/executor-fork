---
"executor": patch
---

An MCP `execute` call that runs longer than eleven minutes no longer fails with `Execution lost: the session was reset before it produced a result. Re-run the call.` The bridge response deadline now covers the sixty-minute runtime execution timeout plus the browser-approval wait and margin (66 minutes), and the session alarm no longer destroys a session mid-way through a legitimate sixty-minute execution.
