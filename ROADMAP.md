# Roadmap

## Screenshot-to-chat workflow

Make copying a screenshot and pasting it into an AI chat fast and clear, including when SuperShot closes immediately afterwards.

- [ ] Make the preview's **Copy** action prominent with an icon and text label, while retaining `Ctrl+C`.
- [ ] Show a Libadwaita toast such as **“Copied to clipboard — paste with Ctrl+V”** after a successful copy when the preview remains open.
- [ ] Add **Copy & Close** to copy the rendered image without writing a file, then close the preview and application.
- [ ] Send a desktop notification confirming the copy when the window closes immediately and an in-app toast would not be visible.
- [ ] Use `gdk4::Clipboard::store_async` before closing so the clipboard manager can retain the image after SuperShot exits; wait for completion and handle failure without discarding the copied image silently.
- [ ] Verify copy and paste after application exit on GNOME and KDE, covering Wayland and X11 where supported.
- [ ] Test the copy-only, save-and-copy and Copy & Close paths, including that copy-only does not create an output file.
- [ ] Update all translations, keyboard-shortcut documentation and the README.

## Optional Quick Copy mode

- [ ] Add an opt-in **Quick Copy** flow: capture → clipboard → notification → close, skipping preview and file saving.
- [ ] Define how Quick Copy interacts with the configured capture mode and whether annotation is skipped.
- [ ] Consider a copy-on-hover control as an additional shortcut, keeping the primary action visible and keyboard accessible.

## Packaging

- [ ] Recover the pending Launchpad riscv64 build with `snapcraft remote-build --recover` when its queue advances.
- [ ] Inspect the resulting snap and publish SuperShot 1.3.2 for riscv64 after a successful build.
- [ ] Keep amd64, arm64 and armhf releases independent of future riscv64 queue delays.

## Reliability and release engineering

- [ ] Pin GitHub Actions and downloaded build bootstrap tools to immutable, verifiable versions where practical.
- [ ] Review write probes and output creation in shared directories for symlink, collision and permission edge cases.
- [ ] Evaluate image dimension, decoded-memory and processing-time limits for malformed or excessively large input images.
- [ ] Exercise the complete release workflow on the next tag to confirm that GitHub release notes include the matching `docs/CHANGELOG.md` section.
