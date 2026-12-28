<div align="center">

# Norm Brandinger

**Telecom systems engineer**

SIP proxies, media relays, PBXs and the code that runs them. OpenSIPS, Kamailio, rtpengine, Asterisk, FreeSWITCH, etc.

<a href="https://github.com/OpenSIPS/opensips/pulls?q=is%3Apr+author%3ANormB+is%3Amerged"><img alt="OpenSIPS" src="https://img.shields.io/badge/OpenSIPS-1a5f7a?style=flat-square"></a>
<a href="https://github.com/kamailio/kamailio/pulls?q=is%3Apr+author%3ANormB+is%3Amerged"><img alt="Kamailio" src="https://img.shields.io/badge/Kamailio-2b6cb0?style=flat-square"></a>
<a href="https://github.com/signalwire/freeswitch/pulls?q=is%3Apr+author%3ANormB+is%3Amerged"><img alt="FreeSWITCH" src="https://img.shields.io/badge/FreeSWITCH-0b5f73?style=flat-square"></a>
<a href="https://github.com/asterisk/asterisk/issues?q=author%3ANormB"><img alt="Asterisk" src="https://img.shields.io/badge/Asterisk-c8412a?style=flat-square"></a>
<a href="https://github.com/sipwise/rtpengine/issues?q=author%3ANormB"><img alt="rtpengine" src="https://img.shields.io/badge/rtpengine-3c6e57?style=flat-square"></a>
<img alt="Rust" src="https://img.shields.io/badge/Rust-b7410e?style=flat-square&logo=rust&logoColor=white">
<img alt="C" src="https://img.shields.io/badge/C-4b5563?style=flat-square&logo=c&logoColor=white">

</div>

I build and debug the parts of telephony that carry actual calls: SIP proxies,
media relays, and the tooling around them. I have been contributing upstream
since 2006. Most of my work is on **OpenSIPS**,
**Kamailio**, **rtpengine**, **FreeSWITCH** and **Asterisk** — upstream where it belongs, and
in my own tools where nothing suitable existed.

I also run this stack in production, which is where most of the bugs come from: OpenSER
since 2006, then OpenSIPS and Kamailio, and FreeSWITCH since 2008.

- **20 years contributing upstream** (since 2006)
- **94 merged pull requests** across 11 upstream projects
- **39 upstream bug reports**, 7 of them crashes
- **84,000+ Open VSX downloads** of my two language servers
- **12 conference talks**, 2007–2026

---

### Building

| Project | What it is | |
|---|---|---|
| **[sipnab](https://github.com/NormB/sipnab)** · [sipnab.com](https://sipnab.com) | SIP & RTP capture, analysis and security warnings.<ul><li>**One binary, no database:** a terminal UI, text and JSON reports, a REST API and metrics</li><li>**Reads** live traffic, capture files and HEP, also TLS and SRTP when it is given the keys</li><li>**For agents:** an MCP server, over stdio or HTTPS</li><li>**vCon:** exports calls as IETF vCons, with names and numbers taken out on request</li><li>**TLS:** the post-quantum hybrid key exchange X25519MLKEM768 first by default, with an opt-in CNSA 2.0 profile (`--tls-profile cnsa2`)</li></ul> | [![stars](https://img.shields.io/github/stars/NormB/sipnab?style=flat-square&label=%E2%98%85&labelColor=1c1917&color=0b7285)](https://github.com/NormB/sipnab) [![release](https://img.shields.io/github/v/release/NormB/sipnab?style=flat-square&labelColor=1c1917&color=555)](https://github.com/NormB/sipnab/releases) |
| **[vcon-server](https://github.com/NormB/vcon-server)** · [vcon-server.com](https://vcon-server.com) | Stores IETF vCons encrypted at rest.<ul><li>**Encryption:** AES-256-GCM, a key per version wrapped by tenant and master keys</li><li>**Records:** tenants, retention, legal holds, and audit logs kept as hash trees with signed checkpoints</li><li>**TLS:** the post-quantum hybrid key exchange X25519MLKEM768 first by default, with an opt-in CNSA 2.0 profile (`tls.profile = "cnsa2"`)</li><li>**Standard:** writes vCons to draft-ietf-vcon-vcon-core-05 and checks each one against the draft it names, core-05 or core-04</li></ul> | [![stars](https://img.shields.io/github/stars/NormB/vcon-server?style=flat-square&label=%E2%98%85&labelColor=1c1917&color=0b7285)](https://github.com/NormB/vcon-server) [![release](https://img.shields.io/github/v/release/NormB/vcon-server?style=flat-square&label=release&labelColor=1c1917&color=555)](https://github.com/NormB/vcon-server/releases) |
| **[scitt-server](https://github.com/NormB/scitt-server)** · [scitt-server.com](https://scitt-server.com) | A tamper-evident log for signed statements, with receipts anyone can check offline. A SCITT transparency service ([RFC 9943](https://www.rfc-editor.org/rfc/rfc9943)) that anyone can host. **Not yet reviewed from outside.**<ul><li>**Three crates:** [`scitt`](https://crates.io/crates/scitt), the library; [`scitt-client`](https://crates.io/crates/scitt-client), which signs statements about files and checks the receipts; [`scitt-server`](https://crates.io/crates/scitt-server), one program with one SQLite file</li><li>**Post-quantum by default:** connections need ML-KEM (FIPS 203), and receipts, checkpoints and issuers' statements ML-DSA (FIPS 204); anything weaker has to be allowed by name</li><li>**Cryptography:** AWS-LC, or the system's OpenSSL</li><li>**Log:** signed checkpoints and public tiles in the C2SP formats, policy changes recorded in the log, and a check that notices an old backup</li><li>**Hashes only:** a statement that carries content is refused</li><li>**Not yet:** independent witnesses, so its users have to trust the operator</li></ul> | [![stars](https://img.shields.io/github/stars/NormB/scitt-server?style=flat-square&label=%E2%98%85&labelColor=1c1917&color=0b7285)](https://github.com/NormB/scitt-server) [![release](https://img.shields.io/crates/v/scitt-server?style=flat-square&label=release&labelColor=1c1917&color=555)](https://github.com/NormB/scitt-server/releases) |
| **[consent-server](https://github.com/NormB/consent-server)** · [consent-server.com](https://consent-server.com) | Before a conversation is recorded, shared or kept: may I? **Not yet reviewed from outside.**<ul><li>**The answer is yes only if** enough of the people in the call have agreed (all of them, or one where the law asks for no more and the operator has set it so), it was checked well enough who they are, and nobody has taken it back; in doubt it is no</li><li>**Who said yes:** [four levels](https://consent-server.com) of checking a caller, from a mere claim to STIR/SHAKEN, a code to a known contact and a checked identity; a voice never counts</li><li>**Public from the first day:** the design, the specification and the first code</li></ul> | [![stars](https://img.shields.io/github/stars/NormB/consent-server?style=flat-square&label=%E2%98%85&labelColor=1c1917&color=0b7285)](https://github.com/NormB/consent-server) [![release](https://img.shields.io/crates/v/consent-server?style=flat-square&label=release&labelColor=1c1917&color=555)](https://github.com/NormB/consent-server/releases) |
| **[opensips-lsp](https://github.com/NormB/opensips-lsp)** · [Open VSX](https://open-vsx.org/extension/NormB/opensips-lsp) | Language server for OpenSIPS routing scripts.<ul><li>Completion, diagnostics, go-to-definition, rename across every use, outline and folding</li><li>Proven against an OpenSIPS 4.0.2 tree and binary; the built-in catalogue also covers 3.6.9 and 3.5.9</li><li>Ships a tree-sitter grammar for Neovim, Helix and Zed, with corpus tests in CI</li></ul> | [![downloads](https://img.shields.io/open-vsx/dt/NormB/opensips-lsp?style=flat-square&label=downloads&labelColor=1c1917&color=0b7285)](https://open-vsx.org/extension/NormB/opensips-lsp) [![release](https://img.shields.io/github/v/release/NormB/opensips-lsp?style=flat-square&label=release&labelColor=1c1917&color=555)](https://github.com/NormB/opensips-lsp/releases) |
| **[kamailio-lsp](https://github.com/NormB/kamailio-lsp)** · [Open VSX](https://open-vsx.org/extension/NormB/kamailio-lsp) | The same, for Kamailio configuration files.<ul><li>Follows the `#!ifdef` preprocessor as Kamailio does</li><li>Proven against a Kamailio 6.1.5 tree and binary; the built-in module catalogue is also checked against 6.0.8 and 5.8.8</li></ul> | [![downloads](https://img.shields.io/open-vsx/dt/NormB/kamailio-lsp?style=flat-square&label=downloads&labelColor=1c1917&color=0b7285)](https://open-vsx.org/extension/NormB/kamailio-lsp) [![release](https://img.shields.io/github/v/release/NormB/kamailio-lsp?style=flat-square&label=release&labelColor=1c1917&color=555)](https://github.com/NormB/kamailio-lsp/releases) |
| **[vcon-datasets-core04](https://github.com/NormB/vcon-datasets-core04)** | Three public vcon-dev vCon datasets (16,799 containers) corrected to draft-ietf-vcon-vcon-core-04.<ul><li>Additive, rule-checked edits, reproducible, with the open items listed</li><li>**Before:** 0 passed the core-04 schema</li><li>**After:** all 8,503 Supreme Court and 4,527 of 8,181 IETF containers pass</li><li>Fixes offered upstream as three pull requests: [IETF](https://github.com/vcon-dev/ietf-meeting-vcons/pull/17) merged; [Supreme Court](https://github.com/vcon-dev/vcon-supreme-court-arguments/pull/2) and [Newport](https://github.com/vcon-dev/vcon-dataset-city-of-newport-ri/pull/2) open</li></ul> | |
| **[devstack-core](https://github.com/NormB/devstack-core)** | Local development infrastructure for Apple Silicon Macs, on Docker and Colima.<ul><li>**Code:** Forgejo</li><li>**Data:** PostgreSQL, MySQL, MongoDB, Redis Cluster</li><li>**Messaging and secrets:** RabbitMQ, Vault</li><li>**Monitoring:** Prometheus, Grafana, Loki</li></ul> | [![stars](https://img.shields.io/github/stars/NormB/devstack-core?style=flat-square&label=%E2%98%85&labelColor=1c1917&color=0b7285)](https://github.com/NormB/devstack-core) |
| **[voip-stack](https://github.com/NormB/voip-stack)** | Production-shaped OpenSIPS + Asterisk + rtpengine deployment. | [![stars](https://img.shields.io/github/stars/NormB/voip-stack?style=flat-square&label=%E2%98%85&labelColor=1c1917&color=0b7285)](https://github.com/NormB/voip-stack) |
| **[opensips-experiment](https://github.com/NormB/opensips-experiment)** | An OpenSIPS module written in Rust — the experiment behind the 2023 Summit talk. | |
| **[homebrew-tap](https://github.com/NormB/homebrew-tap)** | `brew install NormB/tap/sipnab` | |
| **[mod_mosquitto](https://github.com/freeswitch/mod_mosquitto)** | FreeSWITCH ↔ MQTT event handler. Lives upstream under the FreeSWITCH org. | [![stars](https://img.shields.io/github/stars/freeswitch/mod_mosquitto?style=flat-square&label=%E2%98%85&labelColor=1c1917&color=0b7285)](https://github.com/freeswitch/mod_mosquitto) |

**Merged upstream.** NATS support for OpenSIPS was merged on 20 November 2026 in
[OpenSIPS/opensips#4442](https://github.com/OpenSIPS/opensips/pull/4442): five community-contributed
modules under `modules-contrib/`:

- `nats`
- `event_nats`
- `cachedb_nats`
- `cachedb_nats_fts`
- `nats_consumer`

### Upstream

Two decades of features and fixes that landed in other people's projects, oldest first.

| When | What |
|---|---|
| 2006 | **[The OpenSIPS PostgreSQL driver](https://github.com/OpenSIPS/opensips/commit/2d80fcf1cfed82680a016fe723da03a303f73aff)**<ul><li>Rewrote `db_postgres` in the OpenSER days, adding connection pooling and fetch support</li><li>Third-ranked contributor to the module in OpenSIPS' own documentation: DevScore 58, 1,501 lines added, active Aug 2006 – Oct 2021 ([module docs](https://docs.opensips.org/manual/3-6/modules/db_postgres/))</li></ul> |
| 2008 | **[Keep-alive NOTIFY handling in FreeSWITCH](https://github.com/signalwire/freeswitch/commit/979e12246ee4905742fa90171f12283531deda40)** — `mod_sofia` now answers keep-alive NOTIFY requests with `200 OK`. Committed by Michael Jerris as SVN r7482 ("Thanks Norm"). |
| 2008–2009 | **[FreeRADIUS patches for CDRTool](https://github.com/AGProjects/cdrtool/tree/master/contrib/freeradius-brandinger)** — FreeRADIUS could not account for failed SIP sessions. Five patches adding acct type Failed (15) and MySQL stored-procedure support, carried in AG Projects' CDRTool as `contrib/freeradius-brandinger/` and referenced from its install guide. |
| 2020 | **[mod_mosquitto](https://github.com/freeswitch/mod_mosquitto)** — FreeSWITCH event handler bridging FreeSWITCH events to an MQTT broker. Written from scratch; now maintained upstream under the FreeSWITCH org. |
| 2021 | **[TLS for PostgreSQL in OpenSIPS](https://github.com/OpenSIPS/opensips/pull/2644)** — `db_postgres` `use_tls`, letting any OpenSIPS module reach Postgres over TLS via a `tls_mgm` client domain. |
| 2024 | Reported **[asterisk/asterisk#651](https://github.com/asterisk/asterisk/issues/651)** — MySQL 8.3 turned `qualify` into a reserved word, breaking Asterisk's alembic table scripts; fixed upstream. |
| 2024–2025 | **Networking enhancements across four OpenSIPS modules**<ul><li>[dispatcher `ping_sock` partition parameter](https://github.com/OpenSIPS/opensips/pull/3527)</li><li>[MySQL Unix-socket connections](https://github.com/OpenSIPS/opensips/pull/3565)</li><li>[Redis MOVED redirection](https://github.com/OpenSIPS/opensips/pull/3639)</li><li>[Per-socket rtpengine command routing](https://github.com/OpenSIPS/opensips/pull/3617)</li></ul> |
| 2026 | **Kamailio fixes**<ul><li>[tm transaction leak on drop](https://github.com/kamailio/kamailio/pull/4644)</li><li>[Dialog race in `link_dlg_profile`](https://github.com/kamailio/kamailio/pull/4591)</li><li>[Swapped comparison in core atomics](https://github.com/kamailio/kamailio/pull/4638)</li><li>[NULL deref in rtpengine DTMF handling](https://github.com/kamailio/kamailio/pull/4637)</li></ul> |
| 2026 | **[Ten merged into tfps](https://github.com/sippulse/tfps/pulls?q=is%3Apr+author%3ANormB+is%3Amerged)**, SipPulse's VoIP fraud prevention system, in Rust. Five fixes:<ul><li>[observe-only mode silently dropped its own verdicts](https://github.com/sippulse/tfps/pull/1)</li><li>[a schema upgrade deleted the `block_log` audit table](https://github.com/sippulse/tfps/pull/2)</li><li>[the APIBAN feed counted addresses the kernel never blocked](https://github.com/sippulse/tfps/pull/3)</li><li>[store writes discarded their own failures](https://github.com/sippulse/tfps/pull/4)</li><li>[`tfps_ctl ban` could block the host it defends](https://github.com/sippulse/tfps/pull/5)</li></ul>Five additions:<ul><li>[`tfps_ctl --json` on every subcommand](https://github.com/sippulse/tfps/pull/6): a machine-readable contract beside the human columns, so tools consume it without screen-scraping</li><li>[a record of who placed each manual ban and why, and of every manual unban](https://github.com/sippulse/tfps/pull/8)</li><li>[capture of outgoing frames, so a softswitch on the same host is seen answering](https://github.com/sippulse/tfps/pull/13)</li><li>[forwarding of SIP to a HEP v3 collector with `--hep-send`, off unless asked for](https://github.com/sippulse/tfps/pull/14)</li><li>[a report of what XDP drops: ring-buffer drop events, `drop_log` and `tfps_ctl dropped`](https://github.com/sippulse/tfps/pull/15)</li></ul> |
| 2026 | **[Per-key TTL in the NATS C client](https://github.com/nats-io/nats.c/pull/1000)**<ul><li>Brought `nats.c` KV to parity with nats.go's per-key TTL and limit markers</li><li>A [follow-up](https://github.com/nats-io/nats.c/pull/1001) preserves the create-path error through the marker-aware retry</li><li>Both shipped in [nats.c v3.14.0](https://github.com/nats-io/nats.c/releases/tag/v3.14.0)</li></ul> |
| 2026 | **[A reusable rtpengine task for SIPssert](https://github.com/OpenSIPS/SIPssert/pull/56)**, OpenSIPS' SIP testing framework — scenarios start an rtpengine media proxy as a first-class task, healthy once its ng control socket is bound, instead of an inline shell block. |
| 2026 | **[NATS for OpenSIPS](https://github.com/OpenSIPS/opensips/pull/4442)**, merged 20 November 2026. Five modules under `modules-contrib/`:<ul><li>`nats`: the NATS connection the others share</li><li>`event_nats`: a NATS transport for the Event Interface</li><li>`cachedb_nats`: CacheDB on JetStream key-value stores</li><li>`cachedb_nats_fts`: a secondary index for JSON documents stored through it</li><li>`nats_consumer`: OpenSIPS as a pull-mode JetStream consumer</li></ul>Since then:<ul><li>[A fix](https://github.com/OpenSIPS/opensips/pull/4510) for [#4501](https://github.com/OpenSIPS/opensips/issues/4501), where `cachedb_nats` stopped rtpengine loaded after it from forking its notification receiver</li><li>December, `nats`: [settable ping interval and pings out](https://github.com/OpenSIPS/opensips/pull/4553)</li><li>December, `event_nats`: [`core_subjects`](https://github.com/OpenSIPS/opensips/pull/4552)</li><li>December, `cachedb_nats`: [using the bucket a `cachedb_url` names](https://github.com/OpenSIPS/opensips/pull/4551), [read from the URL as written](https://github.com/OpenSIPS/opensips/pull/4562)</li></ul> |
| 2026 | **B2B media fixes in OpenSIPS**<ul><li>`rtp_relay` [no longer deletes a missing session when a B2B context ends](https://github.com/OpenSIPS/opensips/pull/4554)</li><li>`rtp_relay` no longer [uses the dialog API when `dialog` is not loaded](https://github.com/OpenSIPS/opensips/pull/4555)</li><li>`b2b_entities` [resets the current transaction when dropping a handled request](https://github.com/OpenSIPS/opensips/pull/4546)</li></ul> |

<details>
<summary><b>Merged pull request counts by project</b> — every number links to the search that produces it</summary>

| Project | Merged |
|---|---|
| [OpenSIPS/opensips](https://github.com/OpenSIPS/opensips/pulls?q=is%3Apr+author%3ANormB+is%3Amerged) | **63** |
| [sippulse/tfps](https://github.com/sippulse/tfps/pulls?q=is%3Apr+author%3ANormB+is%3Amerged) | **10** |
| [freeswitch/mod_mosquitto](https://github.com/freeswitch/mod_mosquitto/pulls?q=is%3Apr+author%3ANormB+is%3Amerged) | **5** |
| [kamailio/kamailio](https://github.com/kamailio/kamailio/pulls?q=is%3Apr+author%3ANormB+is%3Amerged) | **4** |
| [signalwire/freeswitch](https://github.com/signalwire/freeswitch/pulls?q=is%3Apr+author%3ANormB+is%3Amerged) | **4** |
| [nats-io/nats.c](https://github.com/nats-io/nats.c/pulls?q=is%3Apr+author%3ANormB+is%3Amerged) | **2** |
| [valkey-io/valkey-admin](https://github.com/valkey-io/valkey-admin/pulls?q=is%3Apr+author%3ANormB+is%3Amerged) | **1** |
| [signalwire/SignaLWire-ML-examples](https://github.com/signalwire/SignaLWire-ML-examples/pulls?q=is%3Apr+author%3ANormB+is%3Amerged) | **2** |
| [OpenSIPS/sipssert-opensips-tests](https://github.com/OpenSIPS/sipssert-opensips-tests/pulls?q=is%3Apr+author%3ANormB+is%3Amerged) | **1** |
| [OpenSIPS/SIPssert](https://github.com/OpenSIPS/SIPssert/pulls?q=is%3Apr+author%3ANormB+is%3Amerged) | **1** |
| [vcon-dev/ietf-meeting-vcons](https://github.com/vcon-dev/ietf-meeting-vcons/pulls?q=is%3Apr+author%3ANormB+is%3Amerged) | **1** |

**Plus 6 merged into employer forks** of projects listed above, kept separate because a fork
is not a distinct upstream project:

| Fork | Forked from | Merged |
|---|---|---|
| [Vocalocity/rtpcluster](https://github.com/Vocalocity/rtpcluster/pulls?q=is%3Apr+author%3ANormB+is%3Amerged) | [sippy/rtp_cluster](https://github.com/sippy/rtp_cluster) | **4** |
| [Vonage/h2o-opensips](https://github.com/Vonage/h2o-opensips/pulls?q=is%3Apr+author%3ANormB+is%3Amerged) | [OpenSIPS/opensips](https://github.com/OpenSIPS/opensips) | **2** |

</details>

By year: **9 merged in 2024 · 13 in 2025 · 56 in 2026** — the period of the AI-assisted development
described in the 2026 Summit talk. The method is not delegation: I hold the design
and the judgment, and use AI for the heavy lifting — correlating days of logs across dozens of
servers into diagnosable patterns, and building the analysis scripts that follow.

Counts hide the interesting part. The OpenSIPS work alone spans at least a dozen
modules — `cachedb_redis`, `dialog`, `tm`, `janus`, `rtpengine`, `rtp_relay`, `b2b_entities`,
`pua_dialoginfo`, `stir_shaken`, `sockets_mgm`, `dispatcher`, `event_rabbitmq`,
`cfgutils`, `tls_openssl` — and is mostly memory-safety and concurrency work. A sample:

- **Redis Cluster support for OpenSIPS**
  - hash-tag support ([#3815](https://github.com/OpenSIPS/opensips/pull/3815))
  - safer redirect parsing ([#3854](https://github.com/OpenSIPS/opensips/pull/3854))
  - dynamic topology management ([#3855](https://github.com/OpenSIPS/opensips/pull/3855))
  - Unix-socket transport with lazy connect ([#3856](https://github.com/OpenSIPS/opensips/pull/3856))
- **[WebSocket fragment reassembly in the Janus module](https://github.com/OpenSIPS/opensips/pull/3840)** — RFC 6455 §5.4; fragmented
  frames were previously rejected outright
- **[Use-after-free and race in dialog cluster replication](https://github.com/OpenSIPS/opensips/pull/3860)**, and a
  **[race in `sockets_mgm` receive_fd](https://github.com/OpenSIPS/opensips/pull/3820)** that spun the process on reload
- **[STIR/SHAKEN: strip RFC 4904 user parameters](https://github.com/OpenSIPS/opensips/pull/3906)** from telephone numbers
- **[A use-after-free / double free in `tls_openssl`](https://github.com/OpenSIPS/opensips/pull/4450)** that crashed
  OpenSIPS when `event_rabbitmq` reconnected to an `amqps://` broker
- **FreeSWITCH core**
  - [`switch_rtp` max-missed-packets handling](https://github.com/signalwire/freeswitch/pull/1167)
  - [XML generation](https://github.com/signalwire/freeswitch/pull/953)
  - [a mod_v8 compile warning](https://github.com/signalwire/freeswitch/pull/970)
  - [switch_core parameter docs](https://github.com/signalwire/freeswitch/pull/795)
- **[Password handling in valkey-admin](https://github.com/valkey-io/valkey-admin/pull/242)** —
  decrypt passthrough and double-encryption fixes
- **[SIP→WebRTC transcoding regression tests](https://github.com/OpenSIPS/sipssert-opensips-tests/pull/33)** —
  four sipssert scenarios pinning down `rtp_relay` issue
  [#3902](https://github.com/OpenSIPS/opensips/issues/3902), contributed to the project's own test suite

### Reported

Thirty-nine defects found while running this stack in production or building on it, and reported upstream,
with reproductions, plus one OpenSIPS feature request. Seven were crashes:

| Project | Reported | Notable |
|---|---|---|
| [OpenSIPS](https://github.com/OpenSIPS/opensips/issues?q=author%3ANormB+is%3Aissue) | 31 | <ul><li>[crash of the attendant on SIGTERM with an answered B2B call](https://github.com/OpenSIPS/opensips/issues/4598)</li><li>[memory corruption at startup from a long `mi_fifo` `reply_dir`](https://github.com/OpenSIPS/opensips/issues/4591)</li><li>[deadlock under load between `b2b_entities` and `b2b_logic`](https://github.com/OpenSIPS/opensips/issues/4600)</li><li>[segfault in `b2b_logic/bridging.c`](https://github.com/OpenSIPS/opensips/issues/3418)</li><li>[segfault during startup](https://github.com/OpenSIPS/opensips/issues/3359)</li><li>[crash when an rtpengine is down at startup](https://github.com/OpenSIPS/opensips/issues/3335)</li><li>[crash on an invalid TCP request](https://github.com/OpenSIPS/opensips/issues/950)</li></ul> |
| [OpenSIPS CLI](https://github.com/OpenSIPS/opensips-cli/issues?q=author%3ANormB+is%3Aissue) | 1 | [installation instructions for Python 3](https://github.com/OpenSIPS/opensips-cli/issues/122) |
| [HOMER](https://github.com/sipcapture/homer/issues?q=author%3ANormB+is%3Aissue) | 2 | PostgreSQL startup failures under docker-compose |
| [rtpengine](https://github.com/sipwise/rtpengine/issues?q=author%3ANormB+is%3Aissue) | 1 | [no response to `delete` after `play media`](https://github.com/sipwise/rtpengine/issues/1883) |
| [Asterisk](https://github.com/asterisk/asterisk/issues?q=author%3ANormB) | 1 | [MySQL 8.3 reserved word breaks the alembic table scripts](https://github.com/asterisk/asterisk/issues/651) |
| [wolfCLU](https://github.com/wolfSSL/wolfCLU/issues?q=author%3ANormB+is%3Aissue) | 4 | <ul><li>[double free in `wolfssl ca -config`](https://github.com/wolfSSL/wolfCLU/issues/308)</li><li>ML-DSA keys in [`ca`](https://github.com/wolfSSL/wolfCLU/issues/307), [`req`](https://github.com/wolfSSL/wolfCLU/issues/309) and [`subjectKeyIdentifier = hash`](https://github.com/wolfSSL/wolfCLU/issues/310)</li></ul> |

### Currently

- **sipnab**
  - **Protocols:** deepening coverage of SIP, SDP, RTP/RTCP, STUN/TURN and TLS/DTLS
  - **Agents:** the MCP server that exposes it to agents, now also served over HTTP beside the TUI
  - **vCon:** output to draft-ietf-vcon-vcon-core-05 (vCon 0.5.0) by default, core-04 on request; `--redact` writes core-05 redacted-string references, and `--vcon-fetch` reads stored vCons back
  - **Guides:** [step by step](https://sipnab.com), for running it beside OpenSIPS, Kamailio, Asterisk, FreeSWITCH, rtpengine, rtpproxy, Homer, Prometheus, fail2ban, a vCon server and TFPS, every step run on Debian 13 and Ubuntu 24.04
  - **Code quality:** a program that removes every lint suppression by redesigning the code it hid, and converts the tests to return their errors rather than panic
  - **TLS:** the post-quantum hybrid key exchange X25519MLKEM768 first by default, with an opt-in CNSA 2.0 profile
  - **0.6.3, released:** seven security repairs ([advisories](https://github.com/NormB/sipnab/security/advisories))
    - Limits for exported audio, TLS key logs and calls of MCP clients
    - A captured call cannot keep an alert command from starting
    - Releases are built and tested once: the round of a release takes about 40 minutes instead of hours
  - **0.6.2:** limits for hostile input
    - One datagram, stream or offer can no longer stop sipnab, fill its memory or keep it busy; a counter says what a limit dropped
    - A captured header can no longer choose the address that fail2ban bans; replace the installed filter
    - As fast as 0.6.1 (99.7 % in the nightly comparison), with four `unsafe` blocks fewer: 58 outside tests
  - **0.6.1:** `--redact` keeps only what is known to hold no identity
    - A security repair: files redacted by 0.5.130 to 0.6.0 can hold names, numbers and keys ([advisory](https://github.com/NormB/sipnab/security/advisories/GHSA-jq64-vf2r-hfcf))
    - Places of `unsafe` code outside tests fall from 133 to 61
    - A release runs each check once: about half the CI jobs of before
  - **0.6.0:** HTTPS everywhere, and post-quantum TLS and signatures
    - The REST API, MCP over HTTP, the metrics and the fleet center need HTTPS, and sipnab sends to `https://` only; `sipnab cert create` makes a certificate for a first try
    - One option refuses every TLS peer without a post-quantum key exchange; a listener serves an ML-DSA certificate beside a classical one
    - vCons and SCITT statements are signed and verified with ML-DSA (FIPS 204)
    - AI agents write files only when the operator allows it
  - **0.5.304:** a second security fix, and 23 faults of an audit repaired
    - A capture exported together with its TLS keys can no longer be read by other users of the machine ([advisory](https://github.com/NormB/sipnab/security/advisories/GHSA-3rpf-gxhm-qg73))
    - A run over files says when TLS records or many frames could not be read, and ends with an error if nothing else was found
    - The documentation was compared with the program, statement by statement
  - **0.5.303:** a security fix, and one vCon for each call
    - A command run as root no longer follows links in the service user's journal directory ([advisory](https://github.com/NormB/sipnab/security/advisories/GHSA-g2j2-4jgg-5j48))
    - Each call gets one vCon, a call that uses an old Call-ID again gets its own, and a stored one is never replaced by a poorer one
    - A fleet center reads its members' calls that it does not hold itself
  - **0.5.302:** a capture file you can rely on
    - Stopping right after a burst keeps every packet; before, the last ones were lost and the run still said "no drops"
    - "no drops" is said only when every packet up to the file is accounted for
    - The file is written within a tenth of a second on a quiet link, or packet by packet with `-U`
    - `SIGUSR1` and timed rotation no longer wait for a packet
  - **0.5.301:** a security fix, and a safer, easier to run fleet
    - A revocation file that is missing or damaged no longer leaves revoked REST and MCP tokens valid ([GHSA-qr23-rwf2-p458](https://github.com/NormB/sipnab/security/advisories/GHSA-qr23-rwf2-p458))
    - A center no longer removes call records it acknowledged to make room, and one member can no longer fill its disk
    - Tokens are checked before a request body is read, have an audience of their own, and can be bound to a client certificate
    - `sipnab fleet members`, `history` and `calls`; health, metrics and inventory for the center; alerts that can run a command
  - **0.5.300:** a fleet center follows a member's call to its other legs on other members; MOS no longer collapses to 1.0 at about 260 ms of one-way delay; a root `--uprobe-tls` run removes its probes after dropping privileges; the tracefs uprobe backend reports each TLS write once
  - **0.5.299:** a view of a media relay's sessions (caller and callee, what changed since the last ask, a per-engine query budget), and fleet rollups across many sipnab instances
- **vcon-server**
  - **Built and tested:** the store, the HTTP API, tenants and their keys, retention and the purge sweep, legal holds, the audit logs, the command line, key rotation and `check`, with S3 and Parquet storage
  - **TLS:** the post-quantum hybrid key exchange X25519MLKEM768 first by default, with an opt-in CNSA 2.0 profile
  - **0.7.5, released:** clearer answers, and fair turns for every tenant
    - A tenant with many requests no longer holds up the vCons of others
    - A client that does not reach the server says why: the certificate, the name or the port
    - A refusal says what to change, such as the scope a key lacks
  - **0.7.4:** six security repairs ([advisories](https://github.com/NormB/vcon-server/security/advisories))
    - Uploads and stored vCons share one bound on memory, with room kept for every tenant
    - The memory that a vCon's JSON takes is worked out before it is parsed
    - PostgreSQL: a key rotation beside a running server, and the removal of a tenant, lose nothing
  - **0.7.3:** eight security repairs ([advisories](https://github.com/NormB/vcon-server/security/advisories))
    - Limits on what one vCon, one signature list or one page may cost
    - Lists and searches ask for consent as a read does, where a tenant requires it
  - **0.7.2:** the client ready to run, and less unsafe code
    - `vcon-client` comes as an archive and a Debian package for x86_64 and aarch64
    - One setting refuses a vCon without a signature; `vcon-server jwk` prints the public keys to trust
    - Places of `unsafe` code fall from 92 to 55, each with its reason on the security page
  - **0.7.1:** post-quantum TLS that can be made mandatory
    - One setting refuses every TLS peer without an ML-KEM key exchange, on the server and in the client
    - A listener serves an ML-DSA-65 certificate beside a classical one, and `cert create` makes both
    - An error in a configuration file names the line, the column and the key
  - **0.7.0:** sealed backups and post-quantum signatures
    - A backup can be sealed to custodians whose keys the server never has, and checked without a private key
    - Signed vCons and the audit log's checkpoints can use ML-DSA (FIPS 204); one setting refuses the older algorithms
    - `libvcon`, a C library that builds and checks vCons, as Debian packages and archives
    - Tools that write are off for AI agents unless the operator names them
  - **0.6.6:** a client, and only approved cryptography if you want it
    - [`vcon-client`](https://crates.io/crates/vcon-client) stores, reads, lists, checks and compares vCons from another machine
    - The TLS profile `approved` offers only algorithms that a NIST standard approves; the server can also be built on the system's OpenSSL
    - `cert create` makes a certificate for a first try or a private network
  - **0.6.5:** backups you can restore
    - With the root key in OpenBao or Vault, `backup` left out a file it needed (0.6.2 to 0.6.4); it is copied now, and `backup` opens the copy before it reports success
    - A tenant at its quota can erase a party's data
    - Stored files are spread over 256 directories, for very large tenants
  - **0.6.4:** a security fix
    - An OpenSSL configuration on the host can no longer make the server load a library that a local user planted ([GHSA-jxgg-3956-vcp9](https://github.com/NormB/vcon-server/security/advisories/GHSA-jxgg-3956-vcp9))
    - The bundled OpenSSL is 4.0.4, a supported branch
  - **0.6.3:** large tenants stay responsive
    - A purge sweep no longer stops a large tenant's requests
    - A request waits at most 30 seconds for its tenant's catalog, then is answered 503 with a time to retry
    - A directory that takes no more files is named as such: 507 `directory-full`, with the ways out
    - The log names the job that held a catalog for a second or longer
  - **0.6.2:** follows draft-ietf-vcon-vcon-core-05 completely; can keep the root key in the transit engine of OpenBao or HashiCorp Vault; checks an audit log end to end with `audit verify`; reports several servers at once with `fleet inventory`; warns 31 days before a key expires
  - **In preview:** an optional PostgreSQL catalog, on PostgreSQL 18 only; `catalog move` moves a data directory's catalogs into it and back
- **scitt-server**
  - **Started on 22 December 2026,** with a written [specification](https://scitt-server.com/specification/) of numbered, testable rules
  - **0.2.2, released:** a security repair ([advisories](https://github.com/NormB/scitt-server/security/advisories)), and programs to download for x86_64 and aarch64
  - **Guides:** [from the first file to a service of your own](https://scitt-server.com/docs/getting-started/), rewritten for readers who are new to the subject
  - **0.2.0:** the library, the client and the server, post-quantum by default; HTTPS only by default, and receipts that wait for a quorum of witnesses
  - **Tested against other projects:** scitt-cose, the transparency-dev Merkle proofs, the examples of RFC 9964, and receipts of Microsoft's scitt-ccf-ledger
  - **Next:** independent witnesses, then sipnab and vcon-server as its first users
- **consent-server**
  - **Started on 23 December 2026,** the fourth beside sipnab, vcon-server and scitt-server, with a public [design and specification](https://consent-server.com/docs/)
  - **0.3.3 on crates.io:** ways in which a no could be lost, from a third review ([advisories](https://github.com/NormB/consent-server/security/advisories))
    - What is said on a line is kept for the line and for the person, whatever name the line gets or loses later
    - Each repair was taken out alone, and its test failed
  - **0.3.2:** seven more repairs from a second review
    - A dispute about a call, and a call with more people than the server can list, stay a no
    - A deleted call stays deleted after a restore; checked with 2,367 random restores
  - **0.3.1:** eight security repairs ([advisories](https://github.com/NormB/consent-server/security/advisories))
  - **0.3.0:** consent for more than the recording
    - A transcript is never easier to get than the recording it comes from
    - Call data (who called whom, when, how long) has a purpose of its own; what stays after a no rests on a basis the operator has written down
    - Deletion removes the data of a call, age limits end it by itself, and a hold keeps what a dispute needs
  - **0.2:** the server, a client, and a gate that lets rtpengine record only while the answer is yes
  - **Checking who said yes:** a code spoken in the call and a word sent to a known contact must both come back
  - **Signed caller numbers (STIR/SHAKEN):** verified against a test authority of its own, not yet on a carrier's line
- **opensips-lsp / kamailio-lsp** — bringing real editor tooling to SIP routing scripts, which have never had any
  - **October-to-December releases** (now 0.28.11 / 0.22.9): scanning linear in document size; requests answered while a config check runs; outline, folding and selection by structure; `$(...)` variables read the way the real parsers do
  - Proven against OpenSIPS 4.0.2 and Kamailio 6.1.5
  - kamailio-lsp resolves includes in the order Kamailio opens them
  - Built-in hovers now link each module parameter and function to its upstream documentation page
- **vCon**
  - Testing sipnab's vCon schema validator against the public vcon-dev datasets, and correcting those datasets to core-04 ([vcon-datasets-core04](https://github.com/NormB/vcon-datasets-core04))
  - The corrections offered back upstream, fake-vcons included ([#3](https://github.com/vcon-dev/fake-vcons/pull/3))
  - Encrypted vCons per core-05 offered to vcon-dev's server in [vcon-dev/vcon-server#250](https://github.com/vcon-dev/vcon-server/pull/250), open
  - [An open issue](https://github.com/ietf-wg-vcon/draft-ietf-vcon-vcon-core/issues/40) on the core draft, where `content_hash` cannot be computed for a recording referenced by a streaming-service page
  - Two open pull requests on the core draft: [tighter JOSE verification](https://github.com/ietf-wg-vcon/draft-ietf-vcon-vcon-core/pull/46) and [redaction references anywhere in a string](https://github.com/ietf-wg-vcon/draft-ietf-vcon-vcon-core/pull/47)
- **OpenSIPS NATS modules**
  - Five `modules-contrib` modules, merged upstream on 20 November 2026 in [#4442](https://github.com/OpenSIPS/opensips/pull/4442)
  - A follow-up fix in [#4510](https://github.com/OpenSIPS/opensips/pull/4510), and further fixes and settings merged in December
- **OpenSIPS upstream**
  - Reproducing and fixing memory-safety and concurrency bugs (use-after-free, races, leaks) across the dialog, tm, Redis and media modules
  - Writing regression tests so they stay fixed, including in OpenSIPS' own SIPssert test framework
- **devstack-core** — a complete local development environment that runs entirely on an Apple Silicon Mac

### Talks

Speaking on SIP and real-time media since 2007, mostly at the OpenSIPS Summit
and ClueCon.

| Year | Talk | Venue |
|---|---|---|
| 2026 | OpenSIPS Development with an AI Apprentice: Core Patches, Redis Clustering, and a Rust Module — [recording](https://www.youtube.com/watch?v=1m9vrvvI9fY&t=10626s) | OpenSIPS Summit, Bucharest |
| 2025 | Networking Enhancements to the Dispatcher, MySQL, Redis & rtpengine modules — [slides](https://www.opensips.org/events/Summit-2025Amsterdam/assets/presentations/OpenSIPS_Summit_2025_Norman_Brandinger_Networking_Enhacements_for_3_6.pdf) | OpenSIPS Summit, Amsterdam |
| 2024 | Foundations of building a highly available OpenSIPS / rtpengine system — [slides](https://opensips.org/events/Summit-2024Valencia/assets/presentations/OpenSIPS_Summit_2024_Norman_Brandinger_Highly_Available_OpenSIPS_RTPEengine_System.pdf) | OpenSIPS Summit, Valencia |
| 2023 | An experimental module written in Rust — [slides](https://www.opensips.org/events/Summit-2023Houston/assets/presentations/OpenSIPS_Summit_2023_Norman_Brandinger_An_experimental_module_written_in_Rust.pdf) | OpenSIPS Summit, Houston |
| 2021 | How OpenSIPS solved a tricky SIPREC problem — [recording](https://www.youtube.com/watch?v=JZ1hFDWlcFs&t=7642s) · [slides](talks/2021-siprec/slides.md) · [writeup](talks/2021-siprec/article.md) | OpenSIPS Summit, Distributed |
| 2020 | [mod_mosquitto](https://github.com/freeswitch/mod_mosquitto) — building a FreeSWITCH event_handler module — [slides](talks/2020-cluecon/how-to-build-a-freeswitch-event-handler-module.pdf) · [notes](talks/2020-cluecon/) | ClueCon |


<details>
<summary><b>Earlier talks, 2007–2018</b></summary>

| Year | Talk | Venue |
|---|---|---|
| 2018 | Mid-registrar and registration redirection — [slides](https://opensips.org/events/Summit-2018Amsterdam/assets/presentations/OpenSIPS%20Summit%202018%20-%20Norman%20Brandinger%20-%20Using%20the%20mid_registrar%20module%20along%20with%20registration%20redirection.pdf) | OpenSIPS Summit, Amsterdam |
| 2017 | [OpenSIPS & Vonage - a great call](https://www.opensips.org/events/Summit-2017Amsterdam.html) | OpenSIPS Summit, Amsterdam |
| 2014 | Advanced SIP routing with FreeSWITCH modules — [slides](talks/2014-cluecon/advanced-sip-routing-with-freeswitch-modules.pdf) · [notes](talks/2014-cluecon/) | ClueCon |
| 2014 | Advanced SIP routing with OpenSIPS modules — [slides (archived)](https://web.archive.org/web/20220625223436/https://opensips.org/pub/events/2014-08-04_OpenSIPS-Summit_Chicago/Norman_Brandinger-OpenSIPS_Summit_2014-Advanced_SIP_Routing_with_OpenSIPS_modules.pdf) | OpenSIPS Summit, Chicago |
| 2013 | High availability with OpenSIPS — [slides (archived)](https://web.archive.org/web/20240706010824/https://opensips.org/pub/events/2013-08-05_OpenSIPS-Summit_Chicago/Norman_Brandinger-HA_with_OpenSIPS.pdf) | OpenSIPS Summit, Chicago |
| 2007 | OpenSER and GOES — BOF session — [slides](talks/2007-von/bof-nbrandinger-openser_and_goes.pdf) · [notes](talks/2007-von/) | VON, Boston |

</details>

Technical reviewer for **FreeSWITCH 1.2** (Packt Publishing, second edition, May 2013, ISBN 978-1-78216-100-4).

Member of the **OpenSIPS Foundation**, listed on its [member page](https://www.opensips.org/Community/Foundation-Members) (last updated December 2014).

### Tech & focus

```
SIP stacks     OpenSIPS · Kamailio · Asterisk · FreeSWITCH
Media          rtpengine · RTP/RTCP · SRTP · SDP · codecs
Languages      Rust · C · Shell · Python
Data & bus     Valkey/Redis · PostgreSQL · MongoDB · RabbitMQ · NATS
Ops            Docker · Prometheus · Grafana · HAProxy · libpcap
Testing        SIPp · tcpdump/pcap analysis · fault reproduction
```


### Contact

[sipnab.com](https://sipnab.com) · [n.brandinger@gmail.com](mailto:n.brandinger@gmail.com) · [linkedin.com/in/nbrandinger](https://www.linkedin.com/in/nbrandinger/)

For anything about a specific project, an issue on that repository reaches me fastest.
