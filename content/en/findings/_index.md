+++
title = 'Findings'
date = '2026-12-17T00:00:00+01:00'
draft = false
description = 'Security advisories and vulnerabilities I reported and disclosed.'

[[findings]]
title = 'dms backup restore: unvalidated symlinks in tar extraction allow arbitrary file write and code execution'
project = 'dux-shell'
date = '2026-12-17'
severity = 'High'
url = 'https://github.com/duxlabs-dev/dux-shell/security/advisories/GHSA-4fq9-8r29-r9cp'
summary = 'Backup restore did not validate symlink targets while extracting the tar archive, allowing arbitrary file writes and code execution as the user running the restore.'
+++

Security advisories and vulnerabilities I reported and disclosed.
