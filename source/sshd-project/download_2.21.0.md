---
type: sshd
title: Apache SSHD 2.21.0 Release
version: 2.21.0
---

# Overview

## Bug Fixes

* [GH-397](https://github.com/apache/mina-sshd/issues/937) SFTP: handle trailing slashes in directory names in `mkdir`and `rmdir`.
* [GH-742](https://github.com/apache/mina-sshd/issues/742) Fix SFTP for NOFOLLOW_LINKS on operating systems other than Linux.
* [GH-929](https://github.com/apache/mina-sshd/issues/929) Load heartbeat properties when heartbeats are started in `ClientConnectionService.startHeartBeat()`.
* [GH-935](https://github.com/apache/mina-sshd/issues/935) `SttySupport`: use `Locale.ROOT` when matching pty mode names, so that `stty -a` output is parsed correctly under Turkish and other locales with non-ASCII case mappings.
* Fix a rare race in key exchanges.

## New Features

None.

## Potential Compatibility Issues

None.

## Major Code Re-factoring

None.

# Getting the Distributions

* Source distributions:
    * [Apache Mina SSHD {{< version >}} Sources (.tar.gz)](https://www.apache.org/dyn/closer.lua/mina/sshd/{{< version >}}/apache-sshd-{{< version >}}-src.tar.gz) [PGP](https://downloads.apache.org/mina/sshd/{{< version >}}/apache-sshd-{{< version >}}-src.tar.gz.asc) [SHA512](https://downloads.apache.org/mina/sshd/{{< version >}}/apache-sshd-{{< version >}}-src.tar.gz.sha512)
    * [Apache Mina SSHD {{< version >}} Sources (.zip)](https://www.apache.org/dyn/closer.lua/mina/sshd/{{< version >}}/apache-sshd-{{< version >}}-src.zip) [PGP](https://downloads.apache.org/mina/sshd/{{< version >}}/apache-sshd-{{< version >}}-src.zip.asc) [SHA512](https://downloads.apache.org/mina/sshd/{{< version >}}/apache-sshd-{{< version >}}-src.zip.sha512)
* Binary distributions:
    * [Apache Mina SSHD {{< version >}} Binary (.tar.gz)](https://www.apache.org/dyn/closer.lua/mina/sshd/{{< version >}}/apache-sshd-{{< version >}}.tar.gz) [PGP](https://downloads.apache.org/mina/sshd/{{< version >}}/apache-sshd-{{< version >}}.tar.gz.asc) [SHA512](https://downloads.apache.org/mina/sshd/{{< version >}}/apache-sshd-{{< version >}}.tar.gz.sha512)
    * [Apache Mina SSHD {{< version >}} Binary (.zip)](https://www.apache.org/dyn/closer.lua/mina/sshd/{{< version >}}/apache-sshd-{{< version >}}.zip) [PGP](https://downloads.apache.org/mina/sshd/{{< version >}}/apache-sshd-{{< version >}}.zip.asc) [SHA512](https://downloads.apache.org/mina/sshd/{{< version >}}/apache-sshd-{{< version >}}.zip.sha512)

PGP signing public keys for all releases are available in the [Apache MINA KEYS file](https://downloads.apache.org/mina/KEYS).

Please report any feedback to [users@mina.apache.org](mailto:users@mina.apache.org).
