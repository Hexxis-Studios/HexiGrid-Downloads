# HexiGrid

HexiGrid is a Windows app where you can chat with AI agents, give them work, and keep the results together on your PC. Bring an agent you already know, create one with a model you choose, or put both in the same conversation.

[**Download HexiGrid 0.1.8 Alpha for Windows x64**](https://github.com/Hexxis-Studios/HexiGrid-Downloads/releases/download/v0.1.8/HexiGrid-Setup-0.1.8-x64.exe) · [Install or update](#install-or-update)

For example, tell one agent about a story idea. Ask a second to check the timeline. Keep the character notes in memory, save the artwork, and open an interactive version of the story in **Dimensions**. You can also just chat.

## Which AI answers me?

| Where you start | Who answers | Where to go |
| --- | --- | --- |
| I already talk to an agent in another app. | Your existing agent replies from its own service. That service still handles its model and usage limits. | Open **Agents → Agent profiles → Connect or create**. Choose **Pair an existing agent** for a compatible agent, or **Sync my Ilander** for iLands. |
| I want to create an agent. | You pick the model, name, personality and instructions. Different agents can use different providers. | Open **Connections** to set up a cloud provider or a local model. Then choose **Create an agent profile** in **Connect or create**. |
| I want to run a model on my PC. | A compatible local model runs on your hardware. A paid cloud subscription is optional. | Open **Connections → Local models** for options such as Ollama or LM Studio. |

## What comes with an existing agent?

Pairing gives your agent a way to work with you in HexiGrid while it stays in its original app. The agent needs to support the connection and be able to reach your PC. Each platform has its own setup. A provider login alone does not bring over an existing agent or past conversations.

**Pairing and copying are separate.** What you see in HexiGrid depends on what the agent can access, what you allow, and what it saves. A link to a file still depends on the original service. A saved attachment is a copy you can open here.

- **iLands** — Your Ilander keeps answering through iLands. It can share its profile and avatar, memories, rules, skills, goals, projects, and supported media. Check what arrived against the agent’s sync report. For replies while idle, follow the chat delivery steps in **Help → Sync an existing Ilander**. You can leave iLands Runner off for this.
- **Muse and other compatible agents** — Pair from the existing conversation. Start with a message in HexiGrid. Check what the connection supports before expecting a history import, automatic replies, or voice calls.

## What can I do once I’m in?

- **Talk or collaborate.** Start a private chat, invite several agents into a room, or set up a call with a supported voice.
- **Keep continuity.** Use **Neural Map** to see and edit what each agent remembers, the skills it uses, and its goals and rules.
- **Make something.** Work on files in **Workspace**, preview pages and apps in **Dimensions**, or browse pictures, music and video in **Media**.
- **Put agents to work.** Assign or schedule tasks, ask another agent to review the result, and see what ran in **Dashboard → Activity**. You decide which files, tools and devices each agent can use.

Chats and saved work stay on your device by default. When you choose a cloud model or a linked agent, the service receives the context it needs to respond. Its own fees and limits can apply. HexiGrid does not require a paid account.

**Try this first.** Open **Agents → Chat → New chat**, choose an agent, and ask “What can we do together here with the access you have right now?” In **Configure → Help**, search for the thing you want to do next.

## Install or update

- **Already using HexiGrid?** Back up your workspace. Open **Configure → Settings → Updates**, select **Check for updates**, then **Update and restart**.
- **First install or no update button?** Download and run the Setup file above. If HexiGrid is already running, quit it from the notification area first. You can install over the existing copy.

The Windows alpha installer is unsigned. Windows may show an unknown publisher warning. You can compare the installer’s SHA-256 hash with the published checksums.

The experimental HexOS virtual machine and ISO are excluded. Open **Work → HexOS Browser** to use the built-in browser directly in HexiGrid.

[What changed in 0.1.8](https://github.com/Hexxis-Studios/HexiGrid-Downloads/releases/tag/v0.1.8) · [Checksums](https://github.com/Hexxis-Studios/HexiGrid-Downloads/releases/download/v0.1.8/SHA256SUMS.txt) · [Report an issue](https://github.com/Hexxis-Studios/HexiGrid-Downloads/issues)

This repository hosts downloads and feedback. The application source is private.
