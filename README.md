# Bubble

Bubble is a private Windows desktop app for working with Claude Code, Codex, and Antigravity in one project chat. Each provider uses its own CLI sign-in.

## Windows setup

Install Node.js and npm, then install and sign in to the provider CLIs you want to use. Open Command Prompt in the Bubble folder.

- To run from source, run `npm install` once, then `Start-Bubble.cmd` to build and launch Bubble.
- For an unpacked Windows app, run `Install-Bubble.cmd`. It installs dependencies and builds `release\win-unpacked\Bubble.exe`.
- For a Windows setup installer, run `npm run package:setup` after installing dependencies. It produces `Bubble-Setup-<version>.exe` in `release\`.

Bubble stores app data in `%APPDATA%\Bubble` and Antigravity data in `~/.gemini/bubble`.

## Design and AI assistance

Bubble's Figma design gives the app its frosted-glass interface and logo. Use List to find projects, chats, and messages. Project chat context can be exported to `BUBBLE.md`. [Development log](docs/PROGRESS.md)

Astra assisted with the initial scaffold, and Codex assisted with documentation and repository cleanup. [Third-party notices](docs/third-party/THIRD_PARTY_NOTICES.md)

The Figma exports are available as [individual PNGs](bubble-figma-exports/) and as a [ZIP archive](bubble-figma-exports.zip).
