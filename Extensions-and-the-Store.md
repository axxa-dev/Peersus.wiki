# Extensions and the Store

Peersus starts with **no extension**. An extension adds pages, actions and settings, and it is a program of its own:
it does its own work in its own process, and Peersus shows what it draws and passes it your input.

## The Store

The Store lists the extensions the maintainer **admitted**: their source is on the
[`extensions` branch](https://github.com/axxa-dev/Peersus/tree/extensions) and each version has a signed approval
(release `extension/<id>/v<version>`). Peersus verifies the signature and the bytes before installing.

A signature proves which bytes were approved, not that an extension is harmless.

## Installing one

1. Open the Store and choose an extension.
2. Read its **license** and **notice**. Every extension must carry both, Peersus itself draws the pages, and nothing is
   installed until you accept. A change of even one word asks again.
3. Grant permissions when the extension asks, per device. You can revoke them later.

Each extension has its own **automatic update** switch. A package from outside the Store first shows an extra warning
you must scroll to the end and then press and hold.

## What an extension can and cannot do

- It runs in its own process; a WebAssembly extension runs in an interpreter with limits on memory, work, calls,
  frames and bytes (on Android in an isolated service). A heavy or broken extension slows only itself.
- It is rate limited; one that misbehaves is stopped or restarted on its own, and the rest of Peersus continues.
- WebAssembly is the only format the Store installs. A native library or executable, if an author offers one, is
  installed by hand and runs with your user's rights.
- On desktop, the helper process is not yet an operating-system sandbox.

Write or submit one: [[Submitting an Extension]]. Contract: [extension store](https://github.com/axxa-dev/Peersus/blob/main/docs/extension-store.md).
