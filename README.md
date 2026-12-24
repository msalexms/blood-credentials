# blood-credentials

**Saved passwords for Blood.** Save, read and delete secrets where the system keeps them: the Credential Manager on Windows, and the desktop's keyring on Linux. The way to the keyring, D-Bus and the Secret Service API, is written here in Blood. It runs no other program. No dependencies.

Requires Blood 0.0.19. Blood is pre-alpha, so expect this library to change with it.

## Install

In your `package.blood`:

```blood
deps: [
    Dep { name: "credentials", source: .Git { url: "https://github.com/msalexms/blood-credentials", tag: "v0.1.0" }, caps: [.Net, .Env, .Random], allow_ffi: true }
]
```

Your own package also has to declare that it uses FFI, or `provide` of `WinCredSys` is refused:

```blood
ffi: Ffi {}
```

Then run `blood pkg lock`.

## Use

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

## API

| Function | What it does |
| --- | --- |
| `set(service, user, secret)` | saves the secret, or replaces the one there was |
| `get(service, user)` | the secret, or `.None` |
| `delete(service, user)` | deletes it, and says whether there was one |
| `target_name(service, user)` | the name it has in the Credential Manager |
| `MAX_SECRET`, `MAX_USER` | the limits of Windows |

## Where they go

Both are the places and names of the Rust crate [keyring](https://crates.io/crates/keyring), so a
program in Rust and one in Blood share what they save.

| | |
| --- | --- |
| Windows | a generic credential called `<user>.<service>`, with the secret in UTF-16 |
| Linux | an item of the default collection with the attributes `service` and `username`, and the secret in UTF-8 |

Any program run by the same person can read them. That is how both systems work.

## Standards

| Document | What is covered |
| --- | --- |
| [Secret Service API 0.2](https://specifications.freedesktop.org/secret-service/latest/) | searching, saving, reading, deleting, unlocking, prompts, and making the default collection |
| | sessions with `dh-ietf1024-sha256-aes128-cbc-pkcs7`, and `plain` when the service has nothing else |
| [D-Bus 0.43](https://dbus.freedesktop.org/doc/dbus-specification.html) | what a client of the session bus needs: messages of both byte orders, `EXTERNAL` authentication, calls and signals |

## Limits

- On Linux there must be a session bus and a keyring, such as GNOME Keyring, KWallet or KeePassXC.
  Without them, as in most servers, every call fails with a `CredentialError` that says so.
- Tested on Linux with GNOME Keyring, and in both directions with `keyring` 4.2 from Rust. Nobody has
  tried KWallet or KeePassXC yet.
- Windows itself can lose a credential when several programs save or delete theirs at the same
  instant. It happens to programs in any language; saving again is enough.
- If the keyring is locked, the call waits while the system asks for its password.
- The bus is reached by a socket with a path, as today's systems have it: neither abstract sockets,
  nor TCP, nor `DBUS_COOKIE_SHA1`.
- On macOS every call fails: it has no keychain support yet.
- Nobody has audited this code.

## Develop

```sh
blood test
```

The tests save secrets under the name `blood-credentials-tests` and delete them. On Linux they need
an unlocked keyring; `.github/workflows/test.yml` shows how to have one without a desktop.

## License

MIT, see [LICENSE](LICENSE).
