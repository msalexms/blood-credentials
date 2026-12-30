<p align="center"><img src=".github/header.svg" alt="blood-credentials: Saved passwords in the Windows and Linux system keyrings" width="100%"></p>

# blood-credentials

[![CI](https://github.com/msalexms/blood-credentials/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/msalexms/blood-credentials/actions/workflows/test.yml) [![Release](https://img.shields.io/github/v/release/msalexms/blood-credentials?color=d3202f)](https://github.com/msalexms/blood-credentials/releases) ![Blood 0.0.26](https://img.shields.io/badge/Blood-0.0.26-d3202f) ![Platforms: Linux, Windows](https://img.shields.io/badge/platform-Linux%20%7C%20Windows-grey) [![Licence: MIT](https://img.shields.io/badge/licence-MIT-grey)](LICENSE)
[![BloodPkg](https://bloodpkg.org/badge/msalexms/blood-credentials.svg)](https://bloodpkg.org/pkg/msalexms/blood-credentials/)

**Saved passwords for Blood, kept where the system keeps them.**

Save, read and delete secrets in the Credential Manager on Windows and in the desktop's keyring on
Linux. The way to the keyring, D-Bus and the Secret Service API, is written here in Blood. It runs no
other program and has no dependencies.

Requires Blood 0.0.26. With Blood 0.0.23, use [`v0.1.1`](https://github.com/msalexms/blood-credentials/tree/v0.1.1); with Blood 0.0.19, [`v0.1.0`](https://github.com/msalexms/blood-credentials/tree/v0.1.0). Blood is pre-alpha, so expect this library to change with it.

## Features

- Three calls, `set`, `get` and `delete`, the same code on both systems.
- The same names as the Rust crate [keyring](https://crates.io/crates/keyring), so programs in both languages share what they save.
- Secrets are encrypted on their way to the keyring when the service can.
- A locked keyring asks the person for its password, and a missing default keyring is made.

## Install

In your `package.blood`:

```blood
deps: [
    Dep { name: "credentials", source: .Git { url: "https://github.com/msalexms/blood-credentials", tag: "v0.1.2" }, caps: [.Net, .Env, .Random], allow_ffi: true }
]
```

Then run `blood pkg lock`. `provide` `WinCredSys` in `main`, and name it in the `needs` of the functions that use it.

## Quick start

```blood
namespace app

pub fn main() -> u8 {
    provide { std.sys.Host, credentials.WinCredSys } {
        try {
            credentials.set("my-app", "user", "hunter2")?
            let saved = credentials.get("my-app", "user")? ?? "nothing"
            std.sys.Stdio.eprintln("saved: $saved")
            let _ = credentials.delete("my-app", "user")?
        } catch {
            credentials.CredentialError { message, .. } => {
                std.sys.Stdio.eprintln(message)
                return 1
            },
        }
    }
    0
}
```

The code is the same on both systems, also `WinCredSys`, which does nothing on Linux.

## Guide

### Where they go

| | |
| --- | --- |
| Windows | a generic credential called `<user>.<service>`, with the secret in UTF-16 |
| Linux | an item of the default collection with the attributes `service` and `username`, and the secret in UTF-8 |

Any program run by the same person can read them. That is how both systems work.

## API

| Name | What it is |
| --- | --- |
| `set(service, user, secret)` | saves the secret, or replaces the one there was |
| `get(service, user)` | the secret, or `.None` |
| `delete(service, user)` | deletes it, and says whether there was one |
| `target_name(service, user)` | the name it has in the Credential Manager |
| `CredentialError` | what the calls fail with: the Windows error `code`, or 0, and a `message` |
| `MAX_SECRET`, `MAX_USER` | the limits of Windows |

## Platforms

| System | Where | Notes |
| --- | --- | --- |
| Windows | Credential Manager | |
| Linux | Secret Service | every change is tested with GNOME Keyring |

On macOS every call fails: it has no keychain support yet.

## Standards

| Document | What is covered |
| --- | --- |
| [Secret Service API 0.2](https://specifications.freedesktop.org/secret-service/latest/) | searching, saving, reading, deleting, unlocking, prompts, and making the default collection |
| | sessions with `dh-ietf1024-sha256-aes128-cbc-pkcs7` (the group of [RFC 2409](https://www.rfc-editor.org/rfc/rfc2409#section-6.2), HKDF of [RFC 5869](https://www.rfc-editor.org/rfc/rfc5869), AES-128-CBC), and `plain` when the service has nothing else |
| [D-Bus](https://dbus.freedesktop.org/doc/dbus-specification.html) | what a client of the session bus needs: messages of both byte orders, `EXTERNAL` authentication, calls and signals |

Of D-Bus, not covered: abstract sockets, TCP and `DBUS_COOKIE_SHA1`. The bus is reached by a socket
with a path, as today's systems have it.

## Limits

- On Linux there must be a session bus and a keyring, such as GNOME Keyring, KWallet or KeePassXC.
  Without them, as in most servers, every call fails with a `CredentialError` that says so.
- Tested on Linux with GNOME Keyring, and in both directions with `keyring` 4.2 from Rust. Nobody has
  tried KWallet or KeePassXC yet.
- On Linux, when the keyring has several items with the same service and user, the calls fail instead
  of choosing one.
- Windows itself can lose a credential when several programs save or delete theirs at the same
  instant. It happens to programs in any language; saving again is enough.
- If the keyring is locked, the call waits while the system asks for its password.
- Nobody has audited this code.

## Development

```sh
blood test
```

The tests save secrets under the name `blood-credentials-tests` and delete them. On Linux they need
an unlocked keyring; `.github/workflows/test.yml` shows how to have one without a desktop.

## Related

- [blood-ssh](https://github.com/msalexms/blood-ssh): the logins whose passwords are worth keeping.
- [blood-sessions](https://github.com/msalexms/blood-sessions): saved SSH sessions, without their passwords.

## Licence

MIT, see [LICENSE](LICENSE).
