+++
title = 'Findings'
date = '2026-12-17T00:00:00+01:00'
draft = false
description = 'Security advisories and vulnerabilities I reported and disclosed.'

[[findings]]
title = 'services.writefreely creates admin user with static password'
project = 'nixpkgs'
date = '2026-12-22'
severity = 'High'
url = 'https://github.com/NixOS/nixpkgs/security/advisories/GHSA-2rwr-2hj6-rj55'
summary = 'The services.writefreely NixOS module created the admin user with the well-known password "nixos" unless initialPasswordFile was explicitly configured, allowing anyone who knows the admin username to log in until the password was changed.'

[[findings]]
title = 'dms backup restore: unvalidated symlinks in tar extraction allow arbitrary file write and code execution'
project = 'dux-shell'
date = '2026-12-17'
severity = 'High'
url = 'https://github.com/duxlabs-dev/dux-shell/security/advisories/GHSA-4fq9-8r29-r9cp'
summary = 'Backup restore did not validate symlink targets while extracting the tar archive, allowing arbitrary file writes and code execution as the user running the restore.'
+++

Security advisories and vulnerabilities I reported and disclosed.
