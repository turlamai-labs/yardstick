# Security policy

**English** · [简体中文](SECURITY.zh-CN.md)

PROJECT is PURPOSE. It has no network surface: anything that can call it
can do what it does.

## Reporting a vulnerability

Open a private security advisory at
<https://github.com/turlamai-labs/PACKAGE/security/advisories/new>. Include
the version, the input and the full error message.

## Scope

Reports are welcome for: crashes on malformed input, where every entry
point must raise a positioned error rather than escape with a host
exception. Out of scope: anything that requires running untrusted
programs, which PROJECT is not designed for.
