OpenVibeCut is a free, open-source video editor that runs on your computer. Connect a coding agent such as Claude Code or Codex to cut footage, add captions and build graphics. Review and adjust the edit on the browser timeline, then export it locally.

## Make your first video

You’ll need Node.js 22.18 or newer, Google Chrome, and a coding agent.

**macOS and Linux**

```bash
curl -fsSL https://openvibecut.com/install.sh | bash
```

**Windows PowerShell**

```powershell
irm https://raw.githubusercontent.com/manoswe/OpenVibeCut/main/install.ps1 | iex
```

1. Open a new terminal and run `openvibecut`. Leave it running and open [the editor](http://127.0.0.1:4500).
2. Add your footage on the home page. Describe the edit you want and choose an aspect ratio and, optionally, a style.
3. Restart your agent after installation. Type `/openvibecut connect` in Claude Code or `$openvibecut connect` in Codex. For another agent, choose **Connect agent → Other** in the app and paste the prompt into your agent.
4. Answer any questions from the agent, review the cut on the timeline, and select **Export**.

## Find a guide

| I want to… | Guide |
| --- | --- |
| Install on another setup or run from source | [Getting started](https://github.com/manoswe/OpenVibeCut/blob/main/docs/getting-started.md) |
| Work with captions, graphics, timeline edits or styles | [Editing](https://github.com/manoswe/OpenVibeCut/blob/main/docs/editing.md) |
| Use OpenVibeCut from the terminal | [Command reference](https://github.com/manoswe/OpenVibeCut/blob/main/docs/commands.md) |
| Understand how the app and agent work together | [How it works](https://github.com/manoswe/OpenVibeCut/blob/main/docs/how-it-works.md) |
| Contribute to the project | [Contributing](https://github.com/manoswe/OpenVibeCut/blob/main/CONTRIBUTING.md) |

## Update or troubleshoot

Run `openvibecut update` to install the latest published version or `openvibecut doctor` to check your setup. If you report a problem, include your operating system, the OpenVibeCut version, and the steps to reproduce it. [Releases](https://github.com/manoswe/OpenVibeCut/releases) · [Issues](https://github.com/manoswe/OpenVibeCut/issues)

Footage, projects, speech recognition and exports stay on your computer. If your agent uses a hosted provider, the material it reads to edit goes to that provider under your agreement with them.

OpenVibeCut stays free with support from sponsors. [Sponsor the project](https://github.com/sponsors/manoswe)
