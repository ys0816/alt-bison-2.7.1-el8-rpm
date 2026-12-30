![Header image](./images/header.jpg)

# Bison 2.7 EL8 RPM Mirror

## 1. Overview

This repository provides a mirror of the original Bison 2.7 RPM packages distributed by CloudLinux for EL8.

The packages are redistributed without any modifications to the original RPM files or their contents.

## 2. Original Distribution

The original RPM packages are distributed through the CloudLinux 8.9 [updates-testing](https://archive.repo.cloudlinux.com/cloudlinux/8.9/updates-testing/) repository.

- **Distribution:** CloudLinux 8.9
- **Repository:** updates-testing
- **Architecture:** x86_64
- **Binary Packages:**
  - alt-bison
  - alt-bison-debuginfo
  - alt-bison-debugsource
  - alt-bison-devel
  - alt-bison-runtime
- **Source RPM:** alt-bison-2.7.1-1.el8.src.rpm
- **Source Files:** SOURCES/ and SPECS/
- **Version:** 2.7.1-1.el8

## 3. Purpose

This repository exists to provide Bison 2.x RPM packages for building PHP 5.x from source using `rpmbuild`.

PHP 5.x requires Bison 2.x for parser generation, but support for Bison 3.x was not available in the PHP 5 build system.

In particular, the PHP 5.6 documentation specifies Bison versions >= 2.4, < 3.0.

PHP Bug [#69055](https://bugs.php.net/bug.php?id=69055) also documents the incompatibility between PHP 5.6 and Bison 3.0.

As Bison 3.x is commonly provided by newer Linux distributions, obtaining Bison 2.x can be inconvenient when maintaining legacy PHP 5.x build environments.

This repository makes the original CloudLinux Bison 2.7 RPM packages available for EL8 environments.

## 4. Installation and Compatibility

The `alt-bison` package provides parser generator functionality equivalent to standard Bison 2.7.1.

- The Bison executable is installed at `/usr/bin/bison`, the same path used by the standard `bison` package.
- `alt-bison` cannot coexist with the standard `bison` package because their installed file paths overlap.

## 5. Package Integrity

- Original RPM packages distributed by CloudLinux.
- No modifications have been made to the original RPM files.
- No source code or packaging changes have been introduced.
- This repository is an unofficial mirror and is not affiliated with or endorsed by CloudLinux.

## 6. License

Bison is free software distributed under the GNU General Public License, version 3 or later (GPLv3+).

The original RPM packages are redistributed without modification and remain subject to their respective original license terms.

Please refer to the original package metadata and accompanying license information for details.

## 7. References

- [CloudLinux 8.9 updates-testing Repository](https://archive.repo.cloudlinux.com/cloudlinux/8.9/updates-testing/)
- [PHP 5 Documentation – Installation on Unix Systems](https://php-legacy-docs.zend.com/manual/php5/en/install.unix)
- [PHP Bug #69055 – Bison 3.0.2 not supported](https://bugs.php.net/bug.php?id=69055)
- [GNU Bison](https://www.gnu.org/software/bison/)
