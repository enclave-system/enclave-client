# enclave-client

> Amnesic, display-only thin client for Enclave: Secure Boot, WireGuard-only uplink, FIDO2 login, no local data.

**Status:** planned. Design is specified; implementation has not started yet.

## What it is

The amnesic thin client. It boots from USB or an installed disk, shows the connection dialog, and connects only through WireGuard to the organization's own Enclave gateway. It displays the remote session and nothing else: no desktop, no shell, no local storage.

enclave-client is one component of **[Enclave](https://github.com/enclave-system)**, a high-security operating system ecosystem
in which sensitive data never leaves a sealed network. All Enclave systems are built on
[enclave-base](https://github.com/enclave-system/enclave-base): a hardened Linux kernel, Secure Boot with own keys,
a signed unified kernel image, a dm-verity protected read-only `/usr` and TPM-bound, integrity-protected encrypted state.

## Principles

- Data never leaves the enclave network.
- Everything is encrypted, at rest and in transit.
- No package manager, no login shell, no writable system on production devices.
- Fail closed: any integrity or policy violation powers the system off.
- User interfaces are multilingual (English and German first) and support dark and light mode.

## Branches

- `main`: stable, released state.
- `dev`: integration branch; feature branches merge here first.

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## License

Apache License 2.0, see [LICENSE](LICENSE). Derivative works must keep the [NOTICE](NOTICE) file and credit Enclave as their origin.
