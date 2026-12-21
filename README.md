# ElevenLabs speech plugin for BroCrew

This repository is a clean source export of the ElevenLabs plugin maintained and integration-tested with BroCrew. It contains no app history, no key and no audio. Its release workflow builds the archives for macOS arm64 and Windows x64, runs the tests against a made-up ElevenLabs, and emits the entry for BroCrew’s plugin list. People install it from Settings → Plugins and enter their own ElevenLabs key on its page; they run no commands.

The text agents send to speak goes to ElevenLabs and uses credits on the person’s own account. Playback and the built-in intro voice on Windows have not been run on a real Windows PC.
