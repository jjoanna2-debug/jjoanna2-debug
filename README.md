![Jean-Claude Joanna — open-source engineering](assets/masthead.svg)

I work on the parts of software people notice when something goes wrong: a reply leaves from the wrong account, a media player blames the network for an invalid URL, or an app hangs when you quit. Most of my patches start with a small question: **what actually happened, and what did the software tell you happened?**

[Selected work](#selected-open-source-work) · [Open pull requests](#current-upstream-work) · [Contribution record](CONTRIBUTIONS.md) · [Contact](#work-with-me)

## Selected open-source work

I’ve authored [39 merged pull requests across 11 external projects](https://github.com/pulls?q=is%3Apr+author%3Ajjoanna2-debug+is%3Amerged+-user%3Ajjoanna2-debug). Maintainers have also carried my patches into other releases and projects. I credit those separately in my [contribution record](CONTRIBUTIONS.md).

### Apple Mail · When a retry sends a second email

![A sealed envelope beside the words “After send.”](assets/mail-plate.jpg)

An SMTP server can accept a message and then disconnect before it confirms delivery. A caller that sees only “failed” might send the same message twice. I [preserved partial and uncertain delivery outcomes](https://github.com/sweetrb/apple-mail-mcp/pull/357) so callers can tell which recipients were accepted and when it’s unsafe to retry.

On the composition side, I [bound replies to their source mailbox](https://github.com/sweetrb/apple-mail-mcp/pull/350) and [kept new text outside Mail’s quoted history](https://github.com/sweetrb/apple-mail-mcp/pull/337). XERJ selected the native-editor change as a worked example in its corpus.

[![XERJ Corpus Hub contributor](https://hub.xerj.org/contributors/jjoanna2-debug/badge.svg)](https://hub.xerj.org/contributors/jjoanna2-debug)

### Native apps · What the user sees

![A projector lens beside the words “In focus.”](assets/native-plate.jpg)

| Project | What I changed |
| --- | --- |
| [IINA](https://github.com/iina/iina/pull/6189) | Distinguished malformed URLs from network failures so the error points to the right problem. |
| [Retransmission](https://github.com/retransmission/retransmission/pull/256) | Moved blocking gateway validation off the session thread so it doesn’t hold up shutdown. |
| [Markdown Preview](https://github.com/pluk-inc/markdown-preview/pull/152) | Kept Quick Look’s local image reads inside the document’s directory. |

### Developer tools · The first run matters

![A patchbay beside the words “First run.”](assets/tools-plate.jpg)

I [fixed a startup failure](https://github.com/stickerdaniel/linkedin-mcp-server/pull/854) in LinkedIn MCP, then [added its installable Codex plugin](https://github.com/stickerdaniel/linkedin-mcp-server/pull/863). In [liteparse](https://github.com/run-llama/liteparse/pull/313), I fixed nested batch-output paths in both the Rust CLI and the Python binding.

### Rust · Inside a checkout

![A typesetter’s workbench beside the words “Bench notes.”](assets/lab-plate.jpg)

In [my Rust repository lab](https://github.com/jjoanna2-debug/test-project-tbd), I build tools that inspect a checkout without following it indefinitely or reading arbitrary amounts of data. The repository doctor reports credential patterns and GitHub Actions configuration problems as text, JSON, or annotations.

## Current upstream work

| Project | Open pull request |
| --- | --- |
| IINA | [Save playlist entries relative to the playlist](https://github.com/iina/iina/pull/6190) · [Check the plugin repository’s actual default branch](https://github.com/iina/iina/pull/6191) |
| Transmission | [Prevent shutdown hangs during UPnP gateway validation](https://github.com/transmission/transmission/pull/8984) |
| Daytona | [Document how to extend Sapat providers](https://github.com/daytona/content/pull/181) |

## Work with me

I’m available for security reviews, difficult bug fixes, repository maintenance, and technical writing. [Get in touch on LinkedIn](https://us.linkedin.com/in/jeanclaudejoanna) or [sponsor my open-source work](https://github.com/sponsors/jjoanna2-debug).
