# Repository Guidelines

## Project Structure

- `src/litra-cam.swift` is the macOS daemon entry point. It uses CoreMediaIO to watch camera activity, rescans when devices change, and invokes the `litra` CLI when a USB-connected light is present.
- `src/launch-agent` is the launchd plist template. The root `Makefile` substitutes `@BIN@` and `@LOG@` during installation. `README.md` covers setup, service management, and troubleshooting.

## Build and Run

Use macOS with the Xcode Command Line Tools (`xcode-select --install`). Install the runtime CLI with `brew install litra`. The daemon checks `/opt/homebrew/bin/litra` and `/usr/local/bin/litra` in that order.

- `make build` compiles the daemon with `swiftc` and CoreMediaIO, producing `./litra-cam`.
- `./litra-cam` runs in the foreground and prints camera events to the terminal. Stop any running service instance before starting a foreground copy.
- `make install` builds and loads the per-user LaunchAgent. Override the default `/usr/local` installation prefix with `PREFIX=...`. Use `make redeploy` to rebuild and restart an existing installation or `make uninstall` to remove it.

## Coding Style

Use four spaces for Swift indentation and lower camel case for functions and variables, as in `allCameraDevices()` and `cameraStates`. Use tabs for Makefile recipes and two spaces for plist XML. Follow the surrounding formatting. The repository has no configured formatter or linter.

## Testing

The repository has no automated test suite or coverage target. After `make build`, verify behavior on a Mac with a camera and a Logitech Litra. Confirm the first camera activation turns the light on and the last deactivation turns it off. Check that overlapping camera sessions avoid duplicate commands, plugging or unplugging a camera triggers a rescan, and disconnecting the Litra skips CLI calls. For Makefile installations, inspect `~/Library/Logs/litra-cam.log`.

## Commits and Pull Requests

Use short, action-oriented commit subjects, following examples such as `Fix domain` and `Rescan cameras on hardware change`. In pull requests, explain the behavior change, link related issues when available, and record the build and hardware checks performed. Include relevant log excerpts for daemon or launchd changes.
