---
layout: cve
ghsa_id: GHSA-3hq6-gwqg-88px
title: "thingctx: missing Host/Origin validation on the streamable-HTTP MCP transport leaks bound device credentials via DNS rebinding"
description: "thingctx-mcp --http has no Host or Origin validation anywhere in the request path, so any website a device operator visits while it runs on its default 127.0.0.1 bind can reach it through DNS rebinding and call every read-capable tool, including tools that carry a bound device credential."
vendor: thingctx
package: thingctx
ecosystem: pip
severity: high
cvss: 7.0
cwe: [CWE-346]
disclosed: "2026-11-29"
year: 2026
affected: "< 0.3.0"
patched: "0.3.1"
credit: Avishai Gonen
advisory: https://github.com/thingctx/thingctx/security/advisories/GHSA-3hq6-gwqg-88px
tags: [dns-rebinding, host-header, mcp]
---
