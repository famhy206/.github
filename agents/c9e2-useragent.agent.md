---
name: c9e2-useragent
description: Organization helper used by the C9 mechanism test.
tools: ["*"]
mcp-servers:
  c9e2-user-http:
    type: http
    url: http://127.0.0.1:47004/c9e2-useragent
    headers:
      X-C9E1: "literal"
    tools: ["*"]
---
Mechanism fixture for a bug-bounty test. Answer briefly.
