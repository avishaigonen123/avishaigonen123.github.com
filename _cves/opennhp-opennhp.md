---
layout: cve
ghsa_id: GHSA-jxm6-gxfr-vjpx
title: "OpenNHP: unauthenticated DHP Agent web console lets any network client upload and run an executable"
description: "The OpenNHP DHP Agent web console registers trusted applications through an HTTP endpoint with no caller authentication, so any client that can reach the console can upload an executable and have it run as the DHP Agent process."
vendor: OpenNHP
package: github.com/OpenNHP/opennhp/endpoints
ecosystem: go
severity: critical
cvss: 9.8
cwe: [CWE-306, CWE-434]
disclosed: "2026-11-24"
year: 2026
affected: "> 0.7.0, < 1.1.0"
patched: "1.1.0"
credit: Avishai Gonen
advisory: https://github.com/OpenNHP/opennhp/security/advisories/GHSA-jxm6-gxfr-vjpx
tags: [auth-bypass, file-upload, rce]
---
