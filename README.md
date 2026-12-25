# GitDeck-TestPlugin

A deliberately passive Decky Loader plugin for testing GitDeck's GitHub release installation, update, downgrade and removal flows. The only functionality is a static panel with a visible build version.

## Safety properties

- No Python backend, root flag, shell commands, executables or binaries.
- No plugin-initiated network requests, filesystem access, settings writes, timers, event subscriptions or game modifications.
- No dependencies to install or bundled third-party code. Uses the React runtime already supplied by Decky.
- Decky itself will still download and install plugin files and may create its normal plugin directories and logs.

## Build

Python 3.8+ is sufficient; no pip or npm packages are required.

```sh
python build.py 1.0.0
python build.py 1.0.1
```

The release ZIPs appear in `releases/`. The package version and visible frontend version are generated from the same input. Every installable archive contains one `GitDeck-TestPlugin/` directory with `plugin.json`, `package.json`, `dist/index.js` and this README. The source ZIP is not an installable release asset.

## Publish

1. Upload the contents of the source archive to the new repository.
2. Create GitHub release `v1.0.0` and attach `GitDeck-TestPlugin-v1.0.0.zip` as a release asset. Do not use GitHub's automatically generated source ZIP.
3. Add the repository URL to GitDeck and install that release. Open the Decky plugin and check that it says `Installed version: v1.0.0`.
4. Publish `v1.0.1` with `GitDeck-TestPlugin-v1.0.1.zip` attached. Check for an update and install it. Verify the panel now shows `v1.0.1`.
5. Test reinstall, downgrade if supported, persistence after restart, and uninstall. Check that the plugin no longer appears in Decky.

The two releases intentionally differ only by their version. If both releases are already published, select the older one first if GitDeck supports choosing release versions.

## Compatibility and verification

Uses Decky's ES module entry point (package type `module`, `dist/index.js` default factory) and host-provided `SP_REACT.createElement`. No private backend interfaces are called. The archives can be checked with `python verify.py releases/*.zip` (or pass each filename separately on Windows). A real Steam Deck smoke test is required to confirm loader compatibility and installation behavior.

References: https://github.com/SteamDeckHomebrew/decky-loader and https://github.com/SteamDeckHomebrew/decky-plugin-template.
