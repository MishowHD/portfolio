+++
title = 'Findings'
date = '2026-12-17T00:00:00+01:00'
draft = false
description = 'Advisory di sicurezza e vulnerabilità divulgate pubblicamente.'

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
summary = "Il restore dei backup non validava i target dei symlink durante l'estrazione dell'archivio tar, consentendo la scrittura arbitraria di file e l'esecuzione di codice come l'utente che esegue il restore."
+++

Advisory di sicurezza che ho segnalato e divulgato pubblicamente. Ogni voce rimanda al report completo su GitHub.
