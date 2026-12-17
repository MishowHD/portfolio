+++
title = 'Findings'
date = '2026-12-17T00:00:00+01:00'
draft = false
description = 'Public security advisories and vulnerability reports I disclosed.'

[[findings]]
id = 'GHSA-4fq9-8r29-r9cp'
title = 'dms backup restore: unvalidated symlinks in tar extraction allow arbitrary file write and code execution'
project = 'dux-shell'
date = '2026-12-17'
severity = 'High'
cvss = '8.4'
cwes = ['CWE-22', 'CWE-59']
affected = '>= 1.6.0, < 2.2.0'
patched = '2.2.0'
url = 'https://github.com/duxlabs-dev/dux-shell/security/advisories/GHSA-4fq9-8r29-r9cp'
summary = 'Backup restore did not validate symlink targets while extracting the tar archive, allowing arbitrary file writes and code execution as the user running the restore.'
+++

Public security advisories I reported and disclosed. Each entry links to the full report on GitHub.
