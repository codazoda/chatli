# Chatli

A web based chat interface for any CLI AI harness.

Built specifically for an AI chat harness CLI like Ollama, Claude Code, Codex, or Open Code, but probably workable with any interactive CLI.

A server runs in the background and launches any CLI and pipes that to the web based chat interface.

The CLI runs are named.

The server may not keep the CLI's running permanently. This is because it's primarily built to interface with an AI harness. These cache some tokens and timout after a specific period of time, such as 1 hour for Claude Code. The server should kill the CLI after a configurable timeout period.

The GUI is a Built to Last Web App (https://joeldare.com/built-to-last-web-app). Because this has a server component the entire application will not be built to last, only the GUI will be.


## Tech Decisions

- Build it in Node JS


## How to Build it

1. Create the initial HTML page as a Built to Last Web App (https://joeldare.com/built-to-last-web-app).
