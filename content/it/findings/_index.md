+++
title = 'Findings'
date = '2026-12-17T00:00:00+01:00'
draft = false
description = 'Advisory di sicurezza e vulnerabilità che ho segnalato e divulgato pubblicamente.'

[[findings]]
title = 'dms backup restore: unvalidated symlinks in tar extraction allow arbitrary file write and code execution'
project = 'dux-shell'
date = '2026-12-17'
severity = 'High'
url = 'https://github.com/duxlabs-dev/dux-shell/security/advisories/GHSA-4fq9-8r29-r9cp'
summary = "Il restore dei backup non validava i target dei symlink durante l'estrazione dell'archivio tar, consentendo la scrittura arbitraria di file e l'esecuzione di codice come l'utente che esegue il restore."
+++

Advisory di sicurezza e vulnerabilità che ho segnalato e divulgato pubblicamente.
