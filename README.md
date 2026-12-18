# Paced Chat

Read streamed local-model replies at a pace you choose.

Paced Chat is a single-file, local-first chat interface for [LM Studio](https://lmstudio.ai/) and compatible local OpenAI-style servers. It separates the model's generation speed from the speed at which text appears on screen.

## Why it exists

Language models generate text at a system-defined rate. That can be useful when the goal is to obtain a short answer, code, or a finished artifact as quickly as possible. It is less helpful when the answer is explanatory and a person is trying to read it while it arrives: text may appear faster than it can be comfortably processed, or the reader may want to stop and consider a point without interrupting the model.

Paced Chat was created to make that reading moment calmer and more deliberate. It puts a small display buffer between a local model and the reading surface, so the model can continue generating while the reader controls how quickly the received words are revealed.

## Genuine objective

The objective is simple: give people a clear, local way to read a live model response at a pace they select.

The app is designed for reading-oriented conversations such as explanations, instructions, tutoring-style answers, and long-form reasoning. Its purpose is not to make a model faster. Its purpose is to make streaming text easier for a human to follow without forcing the model to wait for every word on screen.

## What it is

- Sets a display pace from 90 to 600 words per minute, or shows text at full speed.
- Buffers incoming model text and releases completed words on a separate reading clock.
- Lets you pause the display, reveal the current response, or stop generation.
- Offers an optional, user-selected light or dark theme.
- Connects only to a local OpenAI-compatible server and supports both the Responses API and the Chat Completions fallback.
- Renders Markdown and common LaTeX math delimiters with comfortable reading typography, and exports a conversation as Markdown.
- Includes a built-in sample so the pacing controls can be tried without a model.

## What it is not

- **Not a speed-reading product.** It does not claim to increase reading speed or comprehension.
- **Not an adaptive cognitive-load system.** The app does not infer a person's attention, ability, or cognitive load, and it does not automatically alter the pace based on content complexity.
- **Not a model-performance tool.** Display pacing does not change model decoding speed, GPU usage, or server scheduling.
- **Not a cloud chat client.** Remote endpoints, LAN addresses, hosted OpenAI, and Azure OpenAI endpoints are intentionally outside the current scope.
- **Not a durable chat archive.** Conversations and API tokens remain in the open browser page; the browser may remember connection and display preferences only.

## How it works

```text
Local model response -> browser buffer -> display clock -> paced reading surface
                                            ^
                                            |
                           reader-selected pace, pause, show all
```

The reader controls the display pace. The model continues its normal local generation process, and the browser reveals the text already received according to that preference. The control affects display only.

## Local API compatibility

The default connection is LM Studio at `http://127.0.0.1:1234`, but the app is not tied to LM Studio by name. A local server can work when it:

- runs at `localhost` or `127.0.0.1` over HTTP or HTTPS;
- provides `GET /v1/models`; and
- supports streaming `POST /v1/responses`, or the fallback `POST /v1/chat/completions`.

The loopback-only rule is deliberate: this prototype is intended for a single computer, not for sending chat content or API tokens across a network.

## Quick start

1. Download or clone this repository.
2. Open `index.html` in a desktop browser on the same computer as LM Studio.
3. In LM Studio, open **Developer > Server Settings**. Enable **CORS** and **Require Authentication**, create an API token, and start the local server. Keep **Serve on Local Network** disabled for this single-computer setup.
4. In Paced Chat, select **Connection**, enter the token, connect, choose a loaded chat model, and send a message.

There is no build step and no package installation. Select **Try sample** on the start screen to test pacing without running a model.

## Use the shared page

The app is published as a static GitHub Page at [dragos-cloud.github.io/human-paced-chat](https://dragos-cloud.github.io/human-paced-chat/). The page is safe to share as an interface, but every visitor needs to run their own compatible local model server.

To use the shared page, a visitor must start LM Studio or another compatible server on their own computer, enable CORS, and connect from the page to their loopback address. The hosted page does not run a model, relay chat messages, receive API tokens, or provide access to the publisher's local server.

## Privacy and local operation

The app accepts only `localhost` or `127.0.0.1` server addresses. Chat history and the API token are kept in the open browser page; the token is not written to browser storage. The browser may remember the selected endpoint, model, display pace, and theme.

Before sharing the app beyond a single computer, reassess the browser, model-server, and network design. The current restrictions are a purposeful boundary, not a substitute for a broader security review.

## Project layout

```text
index.html              Application and bundled browser-side dependencies; GitHub Pages entry point
LICENSE                MIT license for the project-authored code
```

Internal positioning research and manual release-check instructions are intentionally excluded from the public repository.

## Third-party notices

The single HTML file includes browser-side third-party code and its notices. Preserve those notices when modifying or redistributing the bundled code.

## License

Project-authored code is available under the [MIT License](LICENSE). Third-party bundled code remains subject to its own notices and terms.
