---
layout: cve
ghsa_id: GHSA-jh4m-87hw-rjqw
title: "happy-platform-mcp: DNS rebinding lets any website run ServiceNow reads, writes and server-side scripts through the default loopback MCP server"
description: "Happy Platform MCP's Express HTTP/SSE transport has no Host or Origin validation and, on the default loopback bind, no bearer token, so a web page can reach it through DNS rebinding and drive ServiceNow reads, writes and server-side script execution with the server's credentials."
vendor: Happy-Technologies-LLC
package: happy-platform-mcp
ecosystem: npm
severity: low
cwe: [CWE-306, CWE-346]
disclosed: "2026-11-28"
year: 2026
affected: "< 6.0.0"
patched: "6.0.0"
credit: Avishai Gonen
advisory: https://github.com/Happy-Technologies-LLC/happy-platform-mcp/security/advisories/GHSA-jh4m-87hw-rjqw
tags: [dns-rebinding, host-header, mcp]
---
