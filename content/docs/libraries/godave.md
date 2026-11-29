---
title: GoDave
weight: 4
description: GoDave provides the DAVE end-to-end encryption interface DisGo voice uses, plus Go bindings for Discord's libdave.
---

[GoDave](https://github.com/disgoorg/godave) is what makes DisGo voice work with **DAVE**, Discord's audio & video end-to-end
encryption protocol. It contains three Go modules:

| Module | What it is | CGO |
|---|---|---|
| `github.com/disgoorg/godave` | The `Session` interface and `SessionCreateFunc` type DisGo programs against, plus a no-op session | no |
| `github.com/disgoorg/godave/libdave` | Low-level bindings to Discord's C++ [libdave](https://github.com/discord/libdave) | yes |
| `github.com/disgoorg/godave/golibdave` | A ready-to-use `godave.Session` built on `libdave`, which is what you plug into DisGo | yes |

This page covers GoDave itself: what DAVE is, installing libdave and choosing an implementation. For joining channels,
sending and receiving audio, see [Voice](/docs/disgo/voice).

## What is DAVE?

DAVE ("Discord Audio & Video End-to-End Encryption") encrypts every Opus frame with keys that only the call
participants know. Keys are negotiated with [MLS](https://www.rfc-editor.org/rfc/rfc9420) over extra voice gateway opcodes
(key packages, proposals, commits, welcomes, transitions). Discord's servers forward the encrypted frames without
being able to read them. The full spec is in the [DAVE protocol whitepaper](https://daveprotocol.com).

For a bot, this means:

- Its voice connection has to take part in the MLS group: announce key packages and process commits and welcomes.
- Every outgoing Opus frame is encrypted *before* the usual transport encryption, and every incoming frame is decrypted after it.
- Whenever someone joins or leaves the channel, the group changes epoch, and for a short time there is no usable key.

DisGo's voice package does the protocol plumbing and calls into a `godave.Session` for the cryptography.

{{< callout type="warning" >}}
Discord now requires DAVE for voice connections. DisGo's **default** session factory is `godave.NewNoopSession`, which
encrypts nothing and logs *"Using noop dave session. Please migrate to an implementation of libdave or your audio connections will stop working on 01.03.2026"*.
That date has passed, so **configure a real implementation** (golibdave or dave-go below) for any bot that uses voice.
{{< /callout >}}

## How DisGo uses it

DisGo v0.20.0 depends on `github.com/disgoorg/godave v0.3.0`. You choose the implementation with a voice manager option:

```go
client, err := disgo.New(token,
	bot.WithGatewayConfigOpts(gateway.WithIntents(gateway.IntentGuilds, gateway.IntentGuildVoiceStates)),
	bot.WithVoiceManagerConfigOpts(
		voice.WithDaveSessionCreateFunc(golibdave.NewSession),
		// optional: a dedicated logger for the DAVE sessions
		voice.WithDaveSessionLogger(slog.Default().With(slog.String("name", "dave"))),
	),
)
```

For every voice connection, DisGo calls the `SessionCreateFunc` with your bot's user ID and a callbacks object, and it
forwards the DAVE opcodes to the session. You can get the session of a connection with `conn.DAVE()`. The most useful method on it is
`Ready()`, which reports whether an encrypted epoch is active. DisGo's audio sender already waits for `Ready()` before
pulling frames from your `OpusFrameProvider`, so you don't send audio in the clear during the handshake.

The interface (abridged):

```go
type SessionCreateFunc func(logger *slog.Logger, userID UserID, callbacks Callbacks) Session

type Session interface {
	MaxSupportedProtocolVersion() int
	Ready() bool
	Close() error
	Encrypt(ssrc uint32, frame []byte, encryptedFrame []byte) (int, error)
	Decrypt(userID UserID, frame []byte, decryptedFrame []byte) (int, error)
	AddUser(userID UserID)
	RemoveUser(userID UserID)
	// ... plus one On* method per DAVE voice gateway opcode
}
```

Because DisGo only depends on this interface, you can switch implementations without touching the rest of your voice code.

## Implementations

| Implementation | Module | Notes |
|---|---|---|
| **golibdave** (recommended) | `github.com/disgoorg/godave/golibdave` | Wraps Discord's official libdave. Needs CGO, a C toolchain, pkg-config and the libdave shared library at build *and* run time. |
| **dave-go** (third party) | `github.com/thomas-vilte/dave-go` | Pure Go implementation by a community member, no CGO. Use `voice.WithDaveSessionCreateFunc(session.CreateFunc())` from `github.com/thomas-vilte/dave-go/session`. v0.5.1 builds with DisGo v0.20.0 and needs Go 1.26. Not maintained by disgoorg. |
| noop | `godave.NewNoopSession` | DisGo's default; passes frames through unencrypted. Only useful for tests now. |

DisGo's repository has a runnable example for each: [`_examples/voice/godave`](https://github.com/disgoorg/disgo/tree/master/_examples/voice/godave)
and [`_examples/voice/dave_go`](https://github.com/disgoorg/disgo/tree/master/_examples/voice/dave_go).

## Installing libdave

golibdave links dynamically against `libdave` and finds it with `pkg-config` (`#cgo pkg-config: dave`). GoDave ships install
scripts in [`scripts/`](https://github.com/disgoorg/godave/tree/master/scripts). They download Discord's prebuilt binaries
when available and otherwise build from source (which needs `git`, `make` and `cmake`). Read the scripts before you run them.

The libdave version a GoDave release expects is in [`libdave/release.txt`](https://github.com/disgoorg/godave/blob/master/libdave/release.txt).
It's **v1.3.0** at the time of writing. When you update GoDave across a minor version, check this file and reinstall libdave if it changed.

{{< tabs >}}
{{< tab name="Linux / macOS / WSL" >}}
```sh
curl -fsSLO https://raw.githubusercontent.com/disgoorg/godave/master/scripts/libdave_install.sh
chmod +x libdave_install.sh
# optional: choose the compiler, e.g. export CC=/usr/bin/clang CXX=/usr/bin/clang++
./libdave_install.sh v1.3.0
```

This installs into `~/.local/lib`, `~/.local/include` and writes `~/.local/lib/pkgconfig/dave.pc` (with an rpath, so you
don't need `LD_LIBRARY_PATH`). It offers to add this line to your `~/.bashrc` / `~/.zshrc`:

```sh
export PKG_CONFIG_PATH="$HOME/.local/lib/pkgconfig:$PKG_CONFIG_PATH"
```
{{< /tab >}}
{{< tab name="Windows" >}}
```powershell
Invoke-WebRequest https://raw.githubusercontent.com/disgoorg/godave/master/scripts/libdave_install.ps1 -OutFile libdave_install.ps1
Set-ExecutionPolicy RemoteSigned -Scope Process
.\libdave_install.ps1 v1.3.0
```

This installs into `%LOCALAPPDATA%\libdave\{bin,lib,include}`, writes `%LOCALAPPDATA%\pkgconfig\dave.pc` and adds both
`%LOCALAPPDATA%\libdave\bin` (for `libdave.dll` at run time) and the pkgconfig directory to your **user** `PATH` / `PKG_CONFIG_PATH`.
Open a new terminal afterwards so the variables are picked up.

You also need:

- a C compiler for CGO, e.g. [MSYS2](https://www.msys2.org/) MinGW-w64 `gcc`, and `CGO_ENABLED=1`
- a `pkg-config`. GoDave's CI uses `choco install pkgconfiglite`.

If you use **MSYS2's pkg-config (pkgconf)**, it rewrites the `prefix` based on where the `.pc` file is, and you end
up with a wrong include path like `-IC:/Users/you/AppData/include` (`dave.h: No such file or directory`). Turn that off:

```powershell
$env:PKG_CONFIG_DONT_DEFINE_PREFIX = "1"
```
{{< /tab >}}
{{< tab name="Alpine (musl)" >}}
Discord doesn't publish musl binaries, so build from source:

```sh
apk add build-base cmake ninja zip unzip curl git pkgconfig perl nasm go
export VCPKG_FORCE_SYSTEM_BINARIES=1
export CC=/usr/bin/gcc CXX=/usr/bin/g++
export CXXFLAGS="-Wno-error=maybe-uninitialized"
FORCE_BUILD=1 ./libdave_install.sh v1.3.0
```
{{< /tab >}}
{{< /tabs >}}

Check that pkg-config can find it, then check it from Go:

```sh
pkg-config --cflags --libs dave
```

```go {filename="main.go"}
package main

import (
	"fmt"

	"github.com/disgoorg/godave/libdave"
)

func main() {
	fmt.Println("libdave max protocol version:", libdave.MaxSupportedProtocolVersion())
}
```

```sh
go get github.com/disgoorg/godave/golibdave@v0.3.0
CGO_ENABLED=1 go run .
# libdave max protocol version: 1
```

### Docker and cross-compiling

Because golibdave uses CGO with a shared library:

- You can't build with `CGO_ENABLED=0` or ship a `FROM scratch` image. Install libdave in the build stage, and copy
  `libdave.so` into the runtime image (or install it there too).
- Cross-compiling needs a C cross-compiler and a libdave built for the target.

If that's too much hassle for your deployment, use the pure Go **dave-go** implementation instead.

## Logging

libdave's own log output goes through `slog`. By default only errors are logged:

```go
libdave.SetDefaultLogger(slog.Default())
libdave.SetDefaultLogLoggerLevel(slog.LevelDebug)
```

## Version compatibility

| GoDave | Works with |
|---|---|
| `godave v0.3.0`, `golibdave v0.3.0`, `libdave v0.3.0` | DisGo v0.20.0 (compiled and linked against libdave on Windows/MinGW for this page) |
| `godave v0.1.0` | DisGo v0.19.6 |

The `Session` interface gained `Ready()` in v0.2.0 and `Close()` in v0.3.0. An implementation must match the GoDave
version your DisGo pulls in, so update DisGo, GoDave and golibdave together.

## See also

- [Voice](/docs/disgo/voice): joining channels, sending and receiving audio
- [ffmpeg-audio](https://github.com/disgoorg/ffmpeg-audio): a ready-made `OpusFrameProvider` backed by ffmpeg
- [libdave on GitHub](https://github.com/discord/libdave)
