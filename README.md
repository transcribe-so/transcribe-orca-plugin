# Transcribe so for Orca

Find who said what and exactly when in a YouTube video, podcast or recording, from the coding agents you run in
[Orca](https://github.com/stablyai/orca).

This plugin offers the hosted [transcribe.so](https://transcribe.so) MCP server to your agents. Paste a link and ask
for a transcript with speaker labels and timestamps, chapters, quotes with who said it and when, subtitles (SRT or
VTT), a translation or a short clip. You can also ask questions about one recording or all of them, with answers
that cite the speaker and the moment.

## Install

1. In Orca, open **Settings**, **Plugins**, search for **Transcribe so**, install it and approve the access Orca shows.
   The publisher is **transcribe-so**. It needs Orca 1.4.276 or later.
2. Open **Settings**, **MCP servers**. Under **From plugins**, choose **Sign in** next to **Transcribe so** and allow
   access in your browser. Orca keeps this sign-in, so you do it once and not in each agent.
3. Start a new agent session and ask, for example: "Who said what in this video?" with a link.

Orca offers MCP servers to the agents it supports for them, such as Claude Code, Codex and OpenCode. Open
**Transcribe so** on the **MCP servers** page to see which of your agents can use it and to switch it on or off for
each one. Some agents, such as Cursor and Grok, read only their own MCP file, so Orca asks before it adds the server there.

## Disclosure

- Configuration only: one manifest file, no local code, no commands, no credentials in the plugin.
- The plugin is free. It connects to your own transcribe.so account, and tools that start work there, such as a new
  transcription or a clip, can use paid usage of that account. Your agent can ask for the price first.
- Every tool call goes to https://transcribe.so/mcp. Media links you pass are fetched by transcribe.so. If you ask an
  agent to transcribe a file on your computer, it can upload that file to the file storage of transcribe.so.
- Tools run with the access of your account. Besides reading, they can start transcriptions, rename or move
  recordings, and delete them.
- Transcription and AI steps run on infrastructure transcribe.so operates and on trusted third-party providers acting
  on its behalf, as the privacy policy describes.
- The tool set is served by the remote server and is not covered by the version of this plugin.
- Tool reference: https://transcribe.so/developers/docs
- Privacy policy: https://transcribe.so/privacy-policy
- Support: support@transcribe.so

Published by SUNMOON.CO PTE. LTD., the company behind transcribe.so. Not affiliated with or endorsed by Orca or
Stably AI.

## License

MIT
