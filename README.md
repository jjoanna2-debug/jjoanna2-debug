<img src="assets/masthead.svg" width="100%" alt="Jean-Claude Joanna — open-source engineering">

I work on the parts of software people notice when something goes wrong: a reply leaves from the wrong account, a media player blames a perfectly good URL, or an app hangs when you quit. Most of my patches start with a small question: **what actually happened, and what did the software tell you happened?**

[Apple Mail](#apple-mail--when-a-retry-sends-a-second-email) · [Native apps](#native-apps--what-the-user-sees) · [Developer tools](#developer-tools--installation) · [Rust lab](#rust--inside-a-checkout) · [Open PRs](#current-upstream-work) · [Contribution record](CONTRIBUTIONS.md) · [Contact](#work-with-me)

## Selected open-source work

I’ve authored [39 merged pull requests across 11 external projects](https://github.com/search?q=is%3Apr+author%3Ajjoanna2-debug+is%3Amerged+-user%3Ajjoanna2-debug+is%3Apublic&type=pullrequests). Maintainers have also carried my patches into other releases and projects. I credit those separately in my [contribution record](CONTRIBUTIONS.md).

### Apple Mail · When a retry sends a second email

[![01 · After send. A translucent envelope on stone.](assets/folio-mail.webp)](https://github.com/sweetrb/apple-mail-mcp/pull/357)

An SMTP server can accept a message and disconnect before the sender receives its acknowledgment. A caller that sees only “failed” might send the same message twice. I [preserved partial and uncertain delivery outcomes](https://github.com/sweetrb/apple-mail-mcp/pull/357) so callers can tell which recipients were accepted and when it’s unsafe to retry.

On the composition side, I [bound replies to their source mailbox](https://github.com/sweetrb/apple-mail-mcp/pull/350) and [kept new text outside Mail’s quoted history](https://github.com/sweetrb/apple-mail-mcp/pull/337). On October 28, 2026, [XERJ featured that native-editor change](https://hub.xerj.org/contributors/jjoanna2-debug) as a worked example, crediting me and the [upstream Mail project](https://github.com/sweetrb/apple-mail-mcp).

[![XERJ Corpus Hub contributor](https://hub.xerj.org/contributors/jjoanna2-debug/badge.svg)](https://hub.xerj.org/contributors/jjoanna2-debug)

<details>
<summary><strong>Mail fixes, releases, and downstream ports</strong></summary>

<details>
<summary>Apple Mail attachment reads</summary>

I bounded decoded inline results to 3 MiB,
with larger attachments directed to `save-attachment` and the separate
25 MiB IMAP save limit unchanged. The change validates the native file being
read, checks IMAP part completeness, and accounts for the full serialized
response. Rob Sweet carried my commit from
[#362](https://github.com/sweetrb/apple-mail-mcp/pull/362) into
[#365](https://github.com/sweetrb/apple-mail-mcp/pull/365), preserving its
authorship; #362 closed unmerged. It shipped in
[v2.20.51](https://github.com/sweetrb/apple-mail-mcp/releases/tag/v2.20.51).
Synthetic fixtures and a local protocol server cover the new inline path;
live-provider behavior was not tested. A separate [upstream fix in
v2.20.55](https://github.com/sweetrb/apple-mail-mcp/releases/tag/v2.20.55)
handles attachment names that use different Unicode normalization forms.

</details>

<details>
<summary>Apple Mail SMTP outcomes and source identity</summary>

In
[#357](https://github.com/sweetrb/apple-mail-mcp/pull/357), I made partial
recipient acceptance and lost final acknowledgments explicit so callers can
distinguish them from successful submissions and avoid unsafe full retries.
I also bound unscoped numeric reply and forward sources to the correct account
and preserved their original MIME quotations. The change shipped in
[v2.20.49](https://github.com/sweetrb/apple-mail-mcp/releases/tag/v2.20.49)
and was also included in
[v2.20.50](https://github.com/sweetrb/apple-mail-mcp/releases/tag/v2.20.50).
Upstream later [refined certificate error handling in v2.20.78](https://github.com/sweetrb/apple-mail-mcp/releases/tag/v2.20.78):
a rejected certificate during the handshake means the message was never
sent, while a connection reset after submission can still leave the outcome unknown.

</details>

<details>
<summary>Apple Mail composition</summary>

I fixed silent SMTP fallback, ambiguous sender
selection, and literal template substitution in
[#329](https://github.com/sweetrb/apple-mail-mcp/pull/329), released in
[v2.20.30](https://github.com/sweetrb/apple-mail-mcp/releases/tag/v2.20.30).
My changes preserve Bcc in private drafts and Sent copies without exposing
it in delivered messages. Rob Sweet confirmed the routing and substitution
bugs, added a README clarification, and merged the fixes after all seven
applicable checks passed.

</details>

<details>
<summary>Apple Mail schema security</summary>

I migrated the vulnerable Zod 3 dependency
to patched Zod 4 while preserving all 52 tools' schema contracts, integer
validation, and string-valued template records. Rob Sweet carried my
[#326](https://github.com/sweetrb/apple-mail-mcp/pull/326) forward unchanged in
[#327](https://github.com/sweetrb/apple-mail-mcp/pull/327), which merged with
co-author credit for my work. He verified a byte-identical rebuild and live IMAP
parity; Node 20, 22, and 24 checks, IMAP integration, the version guard, and
CodeQL passed. The change shipped in
[v2.20.29](https://github.com/sweetrb/apple-mail-mcp/releases/tag/v2.20.29).

</details>

<details>
<summary>Zod migration across the Apple MCP projects</summary>

Rob Sweet adapted my approach
for [Apple Numbers #106](https://github.com/sweetrb/apple-numbers-mcp/pull/106),
[Apple Photos #114](https://github.com/sweetrb/apple-photos-mcp/pull/114), and
[Apple Notes #307](https://github.com/sweetrb/apple-notes-mcp/pull/307).
All three merged on October 24, with each PR crediting my original work.
The ports preserve the existing schemas and integer behavior across 26
Numbers tools, 21 Photos tools, and 89 Notes tools. Numbers shipped in
[v1.2.11](https://github.com/sweetrb/apple-numbers-mcp/releases/tag/v1.2.11),
Photos in [v2.1.22](https://github.com/sweetrb/apple-photos-mcp/releases/tag/v2.1.22),
and Notes in [v2.15.11](https://github.com/sweetrb/apple-notes-mcp/releases/tag/v2.15.11).

</details>

<details>
<summary>Apple Mail SMTP delivery</summary>

I fixed IMAP reply and forward routing in
[#214](https://github.com/sweetrb/apple-mail-mcp/pull/214), released in
[v2.17.8](https://github.com/sweetrb/apple-mail-mcp/releases/tag/v2.17.8).
My changes preserve reply-thread headers, reject unrelated sending identities,
and prevent silent transport fallback and lost forward content.
The [maintainer's review](https://github.com/sweetrb/apple-mail-mcp/pull/214#issuecomment-5551476302)
explains the cross-account sending issue and the regression tests.

</details>

<details>
<summary>Apple Mail MCP</summary>

I hardened account-scoped mail operations, sender
authorization, attachment limits, and file creation in
[#97](https://github.com/sweetrb/apple-mail-mcp/pull/97).
The maintainer verified 392 unit tests, 47 integration
tests, and a reproducible bundle before it shipped in [v2.8.10](https://github.com/sweetrb/apple-mail-mcp/releases/tag/v2.8.10).

</details>

<details>
<summary>Dependency security</summary>

I addressed the `brace-expansion` vulnerability
across the legacy CommonJS and current paths in
[#119](https://github.com/sweetrb/apple-mail-mcp/pull/119)
and [#123](https://github.com/sweetrb/apple-mail-mcp/pull/123).
I included a 10,000-character reproduction to demonstrate the performance
problem and kept the fix compatible with existing callers.

</details>

<details>
<summary>Apple Mail hardening</summary>

My August contributions covered a repository threat model
([#158](https://github.com/sweetrb/apple-mail-mcp/pull/158)), atomic batch
source pairing ([#159](https://github.com/sweetrb/apple-mail-mcp/pull/159)),
ambiguous message IDs ([#160](https://github.com/sweetrb/apple-mail-mcp/pull/160)),
exclusive attachment creation ([#161](https://github.com/sweetrb/apple-mail-mcp/pull/161)),
bounded IMAP attachment reads ([#162](https://github.com/sweetrb/apple-mail-mcp/pull/162)),
disabled-by-default mail rules ([#164](https://github.com/sweetrb/apple-mail-mcp/pull/164)),
the Codex MCP runtime pin ([#166](https://github.com/sweetrb/apple-mail-mcp/pull/166)),
constrained outbound attachment reads ([#168](https://github.com/sweetrb/apple-mail-mcp/pull/168)),
and shared validation schemas ([#169](https://github.com/sweetrb/apple-mail-mcp/pull/169)).
These changes shipped in [v2.10.31](https://github.com/sweetrb/apple-mail-mcp/releases/tag/v2.10.31).

</details>

<details>
<summary>Downstream dependency fixes</summary>

Rob Sweet credited my original dependency
finding in his fixes for [Apple Notes #113](https://github.com/sweetrb/apple-notes-mcp/pull/113),
[Apple Numbers #49](https://github.com/sweetrb/apple-numbers-mcp/pull/49),
and [Apple Photos #60](https://github.com/sweetrb/apple-photos-mcp/pull/60).

</details>

<details>
<summary>Shared Mail skill guidance</summary>

I aligned the shared skill with SMTP delivery
outcomes, numeric reply-source scope, and native-editor requirements in
[#360](https://github.com/sweetrb/apple-mail-mcp/pull/360). This merged
documentation change does not alter runtime behavior and is included in
[v2.20.51](https://github.com/sweetrb/apple-mail-mcp/releases/tag/v2.20.51).

</details>

<details>
<summary>Efficient Mail lookups</summary>

I cached receiving-server lookups alongside
mailbox names, sharing their expiration and invalidation while preserving
literal Inbox scope when the host cannot be read. I also completed the
scoped-error documentation in [#352](https://github.com/sweetrb/apple-mail-mcp/pull/352),
merged on October 30. Rob confirmed that both #351 follow-ups are complete.
The change is included in
[v2.20.45](https://github.com/sweetrb/apple-mail-mcp/releases/tag/v2.20.45).

</details>

<details>
<summary>Apple Mail Inbox routing</summary>

I fixed a Gmail workaround that also matched
Proton because both expose an All Mail folder. Search, listing, and recent-mail
statistics now check the receiving server before applying that workaround,
preserving the requested Inbox for other providers. I also distinguished a
missing account from a missing mailbox without relaxing explicit scope.
[#351](https://github.com/sweetrb/apple-mail-mcp/pull/351) merged on October 30
and shipped in [v2.20.44](https://github.com/sweetrb/apple-mail-mcp/releases/tag/v2.20.44).
Live checks confirmed Proton Inbox routing and retained Gmail behavior;
missing-account handling has regression-test coverage. All seven applicable
upstream checks passed. This fixes source lookup, not the separate loss of
reply relationships during cross-client draft synchronization.

</details>

<details>
<summary>Apple Mail scoped replies and forwards</summary>

I added explicit source-account
and mailbox selection in
[#350](https://github.com/sweetrb/apple-mail-mcp/pull/350), merged on October 30.
The fix rejects ambiguous or changed source messages, preserves exact mailbox
selection, and gives Mail's native editor a bounded time to become available.
Rob Sweet independently reran all 1,462 unit tests and reproduced the build
before merging. The change shipped in the
[v2.20.43 plugin release](https://github.com/sweetrb/apple-mail-mcp/releases/tag/v2.20.43).

</details>

<details>
<summary>Apple Mail native-editor composition</summary>

I added an opt-in mode to the
existing send, draft, reply, and forward tools in
[#337](https://github.com/sweetrb/apple-mail-mcp/pull/337), released in
[v2.20.37](https://github.com/sweetrb/apple-mail-mcp/releases/tag/v2.20.37).
It bypasses the AppleScript body setter that put new text inside quotations,
preserves native reply history, and checks sender selection and editor focus.
Clipboard recovery respects newer clipboard owners and checks its size budget
before capturing data. I verified local draft save–close–reopen behavior,
retained reply headers, quotation separation, and exact clipboard restoration.
Rob Sweet independently verified all 1,340 unit tests and the rebased CI
checks before merging; he did not repeat the live Mail UI tests.
Provider-side conversation identity after a fresh server import remains
unverified. XERJ's [Apple Mail MCP corpus](https://hub.xerj.org/corpus/sweetrb--apple-mail-mcp)
covers the whole repository at this merged revision, not only the files
changed in the selected commit.

</details>

<details>
<summary>Apple Mail plugin and native composition</summary>

I built a self-contained plugin
archive and an HTML renderer that keeps new text consistent with Mail's native
font size while preserving paragraph spacing. Rob Sweet combined my work from
[#333](https://github.com/sweetrb/apple-mail-mcp/pull/333) and
[#334](https://github.com/sweetrb/apple-mail-mcp/pull/334) in
[#336](https://github.com/sweetrb/apple-mail-mcp/pull/336), with co-author credit,
and released it in [v2.20.33](https://github.com/sweetrb/apple-mail-mcp/releases/tag/v2.20.33).
The release includes guarded packaging, optional artwork, portable plugin
manifests, and update guidance. The later #337 release adds native-editor
composition directly to the existing MCP tools as an opt-in mode.

</details>

<details>
<summary>Apple Mail reply quotations</summary>

I prevented unreadable originals from silently
disappearing from replies in [#331](https://github.com/sweetrb/apple-mail-mcp/pull/331),
merged on October 25. The fix recovers text from raw MIME where possible and
stops an incomplete reply when recovery fails. Rob Sweet independently verified
a live cross-account reply with its original quotation and thread headers;
all seven applicable checks passed. The fix shipped in
[v2.20.31](https://github.com/sweetrb/apple-mail-mcp/releases/tag/v2.20.31).
Outer quotation styling and the separately reported
historical Proton thread failures remain outside this fix.

</details>

<details>
<summary>Apple Mail plugin setup</summary>

I wrote the Codex setup guide and provider OAuth
design in [#330](https://github.com/sweetrb/apple-mail-mcp/pull/330), now merged.
The guide distinguishes plugin installation, macOS permissions, and mailbox
authentication. The merged design documents provider sign-in requirements;
it does not implement a sign-in service.

</details>

</details>

### Native apps · What the user sees

[![02 · Before playback. A coastline on a strip of film.](assets/folio-playback.webp)](https://github.com/iina/iina/pull/6189)

**IINA** used to flag a valid URL as invalid when a video failed to load. I [changed the error message](https://github.com/iina/iina/pull/6189) so you know whether to edit the address or investigate playback.

I also [moved gateway validation off Retransmission’s session thread](https://github.com/retransmission/retransmission/pull/256) so it doesn’t hold up shutdown, and [limited Markdown Preview’s local image reads](https://github.com/pluk-inc/markdown-preview/pull/152) to the document’s directory.

<details>
<summary><strong>Native app contributions</strong></summary>

<details>
<summary>Markdown Preview</summary>

I fixed Quick Look asset containment in
[#152](https://github.com/pluk-inc/markdown-preview/pull/152) and added native
trackpad pinch zoom in [#156](https://github.com/pluk-inc/markdown-preview/pull/156),
both credited in [v0.0.29](https://github.com/pluk-inc/markdown-preview/releases/tag/v0.0.29).
I also repaired large-document selection in read mode with
[#185](https://github.com/pluk-inc/markdown-preview/pull/185), released in
[v0.0.34](https://github.com/pluk-inc/markdown-preview/releases/tag/v0.0.34).

</details>

<details>
<summary>Snapzy</summary>

I removed Quick Access dismissal lag by separating immediate
UI removal from deferred cleanup in
[#256](https://github.com/duongductrong/Snapzy/pull/256).

</details>

<details>
<summary>Make Interfaces Feel Better</summary>

I contributed licensing and interface polish
in [#1](https://github.com/jakubkrehel/make-interfaces-feel-better/pull/1).

</details>

<details>
<summary>IINA</summary>

I separated malformed URL input from valid network URLs that fail
while opening in [#6189](https://github.com/iina/iina/pull/6189). My Swift fix
merged into `develop` and closed [#6134](https://github.com/iina/iina/issues/6134).

</details>

<details>
<summary>Retransmission</summary>

I moved blocking UPnP gateway validation off the session
thread during shutdown in
[#256](https://github.com/retransmission/retransmission/pull/256), preserving
miniupnpc ownership and diagnostic status while handling empty discovery
results explicitly. Both core maintainers approved the
final revision, and the full CodeQL and cross-platform Sanity matrix passed
before merge. The squash commit credits me as its author.

</details>

</details>

<a name="developer-tools--the-first-run-matters"></a>

### Developer tools · Installation

[![03 · The first run. Two interlocking pieces of paper.](assets/folio-install.webp)](https://github.com/stickerdaniel/linkedin-mcp-server/pull/863)

**LinkedIn MCP.** I [fixed a startup failure](https://github.com/stickerdaniel/linkedin-mcp-server/pull/854), then [packaged the server and workflow as an installable Codex plugin](https://github.com/stickerdaniel/linkedin-mcp-server/pull/863). Installing it doesn’t sign you in.

**liteparse.** I [fixed nested batch-output paths](https://github.com/run-llama/liteparse/pull/313) in both the Rust CLI and the Python binding.

<details>
<summary><strong>Developer tool contributions</strong></summary>

<details>
<summary>GoalBuddy</summary>

I aligned runtime receipt contracts ([#28](https://github.com/tolimarchuk/goalbuddy/pull/28)),
exposed residual Codex state ([#29](https://github.com/tolimarchuk/goalbuddy/pull/29)),
added deterministic reset cleanup ([#30](https://github.com/tolimarchuk/goalbuddy/pull/30)),
and fixed local-board rendering for multiple active tasks ([#34](https://github.com/tolimarchuk/goalbuddy/pull/34)).

</details>

<details>
<summary>liteparse</summary>

I fixed batch-output paths for nested input directories in
both the Rust CLI and Python binding in
[#313](https://github.com/run-llama/liteparse/pull/313).

</details>

<details>
<summary>Impeccable</summary>

I fixed a stale callback race that could let an older toast
animate or remove a newer one in [#271](https://github.com/pbakaus/impeccable/pull/271).

</details>

<details>
<summary>TokenTelemetry</summary>

I made the default dashboard loopback-only while
preserving explicit remote access in
[#299](https://github.com/VasiHemanth/tokentelemetry/pull/299). I also corrected
the Node 20.9 minimum, updated vulnerable frontend dependencies, and resolved
existing lint failures. The maintainer reproduced the LAN exposure and
verified both launch modes before merging all three of my commits.
The maintainer’s separate [lockfile fix (#300)](https://github.com/VasiHemanth/tokentelemetry/pull/300)
landed first so existing installations also pick up dependency updates
when only the lockfile changes.

</details>

<details>
<summary>LinkedIn MCP</summary>

I restored fresh-install initialization in
[#854](https://github.com/stickerdaniel/linkedin-mcp-server/pull/854) by keeping FastMCP below v4 while
tool registrations still depended on the removed `exclude_args` argument.
I aligned project, lock, and wheel metadata and added a regression test.
It shipped in [v4.23.3](https://github.com/stickerdaniel/linkedin-mcp-server/releases/tag/v4.23.3),
whose notes feature #854 under Bug Fixes and name me as a new
contributor.

</details>

<details>
<summary>LinkedIn MCP plugin and tests</summary>

I added the opt-in Codex plugin in
[#863](https://github.com/stickerdaniel/linkedin-mcp-server/pull/863), released in
[v4.24.0](https://github.com/stickerdaniel/linkedin-mcp-server/releases/tag/v4.24.0),
whose release notes credit me. The plugin keeps its MCP package
pin synchronized with releases and can be enabled independently. In
[#865](https://github.com/stickerdaniel/linkedin-mcp-server/pull/865), I isolated
terminal and Python startup-hook tests from host settings without changing
production behavior. Both merged with all 14 checks on their final revisions
passing and closed their linked issues.

</details>

</details>

### Rust · Inside a checkout

[![04 · Inside the checkout. A stack of indexed cards.](assets/folio-checkout.webp)](https://github.com/jjoanna2-debug/test-project-tbd)

In [my Rust lab](https://github.com/jjoanna2-debug/test-project-tbd), the same repository check can produce a terminal report, JSON, or GitHub annotations. To read its findings locally:

```sh
cargo run --quiet --locked \
  --bin check_repo -- \
  --format text
```

<details>
<summary><strong>Repository tooling and diagnostics</strong></summary>

The scanner limits how far it traverses a checkout and how much data it reads. It flags credential patterns and GitHub Actions configuration problems. Use `--format json` for machine-readable findings or `--format github` for annotations.

The [repository’s pull requests](https://github.com/jjoanna2-debug/test-project-tbd/pulls?q=is%3Apr+author%3Ajjoanna2-debug) trace those checks from traversal through reporting. [Basic Checks passed on `4a1b9f0`](https://github.com/jjoanna2-debug/test-project-tbd/actions/runs/31983407142).

</details>

## Current upstream work

**IINA** · [Save playlist entries relative to the playlist](https://github.com/iina/iina/pull/6190) · [Check the plugin repository’s actual default branch](https://github.com/iina/iina/pull/6191)

**Transmission** · [Prevent shutdown hangs during UPnP gateway validation](https://github.com/transmission/transmission/pull/8984)

**Daytona** · [Document how to extend Sapat providers](https://github.com/daytona/content/pull/181)

<details>
<summary><strong>Closed bug reports</strong></summary>

**Proton Mail** · My [iOS regression report](https://github.com/ProtonMail/ios-mail/issues/109) and [routing request](https://github.com/ProtonMail/WebClients/issues/551) both closed as “not planned” on December 4, 2026.

**Codex** · I reported a [desktop setting that reset on startup](https://github.com/openai/codex/issues/34807) and a [completed security scan that wouldn’t close](https://github.com/openai/codex/issues/33994). Both reports closed as completed.

</details>

## Work with me

I work across Rust, Swift, TypeScript, and Python. I keep patches focused and test the behavior that led to the report. For security reviews, difficult bug fixes, CI improvements, maintenance, or technical writing, [get in touch on LinkedIn](https://us.linkedin.com/in/jeanclaudejoanna) or [sponsor my open-source work](https://github.com/sponsors/jjoanna2-debug).
