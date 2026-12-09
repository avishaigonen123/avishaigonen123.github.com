---
layout: cve
ghsa_id: GHSA-65qr-q97r-h26h
title: "git-mcp-server: browser DNS rebinding lets websites commit, push and destroy data through the unauthenticated local HTTP transport"
description: "git-mcp-server 2.x served its HTTP transport with no caller authentication and no Host/Origin validation, so a web page the user visited could reach it through DNS rebinding and run git operations (commit, push, reset, clean) on the user's repositories. Fixed in 3.0.0, a rewrite that binds to loopback and rejects non-loopback origins; the maintainer closed the advisory without publishing it."
vendor: cyanheads
package: "@cyanheads/git-mcp-server"
ecosystem: npm
severity: critical
cvss: 9.0
cwe: [CWE-306]
disclosed: "2026-08-20"
year: 2026
affected: "<= 2.15.1"
patched: "3.0.0"
credit: Avishai Gonen
advisory: https://github.com/cyanheads/git-mcp-server
tags: [dns-rebinding, host-header, mcp]
---
