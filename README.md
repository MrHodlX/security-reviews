# Security reviews of open-source Bitcoin software

By MrHodl ([@MrHodl](https://x.com/MrHodl) on X). Every finding named below
is public or fixed; reports still under embargo are counted, not named.
Paid reviews: [mrhodlx.github.io](https://mrhodlx.github.io/).

## What I do

I review open-source Bitcoin software: wallets, signers, PSBT tools and
servers. The work is done by AI models. Several read each codebase
independently and raise claims. Before anything is reported, every claim is
checked against the code, the relevant BIP or the project's own test vectors,
and traced through the code paths. The reviews read the code; nothing is
built or run, and the reports say so. Most of what the models raise does not
survive that checking, and that filtering is what maintainers get: fewer,
real findings. I look hardest at what other reviews skip: crafted inputs
(files, QR codes, PSBTs) that lie about themselves, and code that should fail
closed but does not. I report privately first, through each project's
security policy, and never test live systems.

## How findings are checked

As of November 2026:

- Several open-weight models review the code, each on its own. Every claim is
  then cross-checked by models that did not make it.
- Every claim that goes into a report is then traced through the source with a
  frontier model. Anything rated medium or above is read a second time,
  independently, by a model that is released only to vetted security
  researchers.
- Models do the reading at every step. Model output alone is never a finding:
  a claim is reported only after that tracing. Each report says how it was
  made, and every report goes out under my name.

## Public credits

Public credit from the projects themselves, newest first. Each line links to the project's own record.

- **Swift Bitcoin**, December 2026: one high-severity [advisory](https://github.com/swift-bitcoin/swift-bitcoin/security/advisories/GHSA-rp3f-p4vj-76xc) published with credit; its six main findings are fixed in [0.1.11](https://github.com/swift-bitcoin/swift-bitcoin/releases/tag/0.1.11).
- **ZEUS**, October to December 2026: credited in the [v13.2.4 release thread](https://x.com/ZeusLN/status/2115791922774348183) and the [v13.2.5](https://github.com/ZeusLN/zeus/releases/tag/v13.2.5) and [v13.2.6](https://github.com/ZeusLN/zeus/releases/tag/v13.2.6) release notes.
- **Phoenix**, December 2026: ACINQ thanked me in the [Android v2.9.0 release notes](https://github.com/ACINQ/phoenix/releases/tag/android-v2.9.0) and credited me in nine of its commits.
- **Core Lightning**, December 2026: thanked by name for private security reports in the [v26.12](https://github.com/ElementsProject/lightning/releases/tag/v26.12) and [v26.06.11](https://github.com/ElementsProject/lightning/releases/tag/v26.06.11) release notes.
- **Electrum**, December 2026: listed among the security reporters in the [4.9.0 release notes](https://github.com/spesmilo/electrum/blob/4.9.0/RELEASE-NOTES).
- **BTCPay Server**, December 2026: thanked by name among the security reporters in the [v2.5.0 release notes](https://github.com/btcpayserver/btcpayserver/releases/tag/v2.5.0).
- **lightning-kmp**, December 2026: ACINQ thanked me in the [v1.14.0 release notes](https://github.com/ACINQ/lightning-kmp/releases/tag/v1.14.0) and credited me in seven of its commits.
- **ord**, December 2026: Casey Rodarmor credited me in a [post on X](https://x.com/rodarmor/status/2130525886567137682) for reporting the issue fixed in [ord#4583](https://github.com/ordinals/ord/pull/4583).
- **Stratum V2 reference implementation**, December 2026: plebhash credited me in [stratum#2542](https://github.com/stratum-mining/stratum/pull/2542#issuecomment-7534811594) for a private report that made a share-replay fix a priority, and in [stratum#2543](https://github.com/stratum-mining/stratum/pull/2543#issuecomment-7535174202) for getting a reported panic prioritized.
- **MMGen Wallet**, December 2026: the [v17.1.0 release notes](https://github.com/mmgen/mmgen-wallet/releases/tag/v17.1.0) credit me and my AI agents for finding the security bugs fixed in that release and the one before it.
- **rbitcoin**, November and December 2026: three [advisories](https://github.com/rbitcoin-org/rbitcoin/security/advisories) published with credit, and five findings recorded with credit in its [external findings](https://github.com/rbitcoin-org/rbitcoin/tree/master/docs/external_findings).
- **P2Pool v2**, November 2026: four [advisories](https://github.com/p2poolv2/p2poolv2/security/advisories) published with credit.
- **Second (Bark)**, November 2026: credited by name in the [changelog](https://github.com/ark-bitcoin/bark/commit/0730abbb77317007fc0744e268d5688e9e8c7805).
- **ArkPool**, November 2026: PiHiker thanked me for the gateway review and its responsible disclosure in a [post on X](https://x.com/PiHiker/status/2123482341091729678).
- **Haller**, November 2026: credited at the [Haller-1 launch](https://x.com/pizza_bitcoiner/status/2124554873848861029).
- **Faraday**, October 2026: credited in the [v0.1.8 release notes](https://github.com/bitcoinpasada/faraday/releases/tag/v0.1.8) and three published [advisories](https://github.com/bitcoinpasada/faraday/security/advisories).

## Public results

**Faraday** (bitcoinpasada/faraday), October 2026
- Three published security advisories, all fixed in v0.1.8:
  - [GHSA-7h4m-p8qx-pxrf](https://github.com/bitcoinpasada/faraday/security/advisories/GHSA-7h4m-p8qx-pxrf) (critical): five critical/high findings, including FROST nonce handling and the multisig change check.
  - [GHSA-w52w-c7x4-8pw5](https://github.com/bitcoinpasada/faraday/security/advisories/GHSA-w52w-c7x4-8pw5) (high): secret QR frames not wiped.
  - [GHSA-vxpw-8g7c-8qmr](https://github.com/bitcoinpasada/faraday/security/advisories/GHSA-vxpw-8g7c-8qmr) (high): finalized inputs bypassed the unverified-amount guard.
- Two public audits of later commits (issues #4 and #5), 81 medium/low findings (some overlap between the two). The maintainer's own verdicts: 56 fixed, 9 by design, 8 did not hold, 8 moot (code removed).

**VoidForge** ([random21m/voidforge](https://gitlab.com/random21m/voidforge) on GitLab; on GitHub until November 2026), October and November 2026
- GHSA-8xcw-qx5p-8rmr: the release workflow could attest a tampered build. Confirmed and fixed the same day (1.8.1); the maintainer rated it medium. The advisory page went offline when the project left GitHub; the project's [SECURITY.md](https://gitlab.com/random21m/voidforge/-/blob/main/SECURITY.md) lists the report under its security acknowledgements.
- A second report (November 2026, medium): after the inputs were edited, DOWNLOAD could save an old seed with the new rolls, and the old fingerprint and address could stay on screen. Fixed in v1.26.1 and v1.29.1 ("Stale results" in the project's [README](https://gitlab.com/random21m/voidforge/-/blob/main/README.md)). The GitHub release notes that credited the report went offline with the move.

**Sparrow** (sparrowwallet/sparrow), October 2026
- A private report with one medium and four low findings. Craig Raw confirmed
  the medium (adding an account to a multisig wallet with mixed seed and
  watch-only keystores could leave the wallet decrypted for the session) and
  fixed it within two days; the fix shipped in
  [2.5.6](https://github.com/sparrowwallet/sparrow/releases/tag/2.5.6). Of the
  rest, one was already fixed before the reviewed commit (my miss), and
  three were left as informational or by design.

**Foxy** (getfoxy), November 2026
- Reviewed at the Foxy team's request. Both advisories were published on 3 November 2026 with patched versions:
  - [GHSA-38xx-q9p3-2f57](https://github.com/getfoxy/iOS/security/advisories/GHSA-38xx-q9p3-2f57) (critical, iOS wallet): a failed install-marker write could make the next launch treat it as a reinstall and delete the seed. Fixed in Build 23.
  - GHSA-vppf-jq63-hwx9 (medium, ecash card applet): the Schnorr signing nonce stayed in persistent key storage after signing. Fixed in card 1.25. The advisory page went offline when the card repository was removed from GitHub in November 2026.

**ZEUS** (Lightning wallet), October 2026
- A private code and security review. ZEUS credited it publicly in its
  [v13.2.4 release thread](https://x.com/ZeusLN/status/2115791922774348183) on 29 October 2026 ("code and security scans",
  @MrHodl).

**BIPs** (bitcoin/bips), November 2026
- [bitcoin/bips#2345](https://github.com/bitcoin/bips/pull/2345): one of
  BIP-373's test vectors repeated another case, so the x-only output
  participant keys case was never really tested. The fix replaced it with the
  vector Bitcoin Core already uses. Merged by jonatack; Ava Chow (achow101),
  the author of BIP-373, gave a post-merge ACK: "This matches the vector for
  this case in Bitcoin Core."

**rbitcoin** (rbitcoin-org/rbitcoin, a Bitcoin full node in Rust), November 2026
- A private report on 10 November 2026: one connected peer could grow a
  node's outbound queue without limit, because compact-filter replies and
  pongs were not counted against the per-peer send budget. The maintainer
  recorded five findings from it, each rated medium and fixed, in the
  project's [external findings](https://github.com/rbitcoin-org/rbitcoin/tree/master/docs/external_findings)
  (109 to 113), and credited the review in the changelog.
- Three private advisories from 10 to 15 November 2026, published on
  1 December 2026 with credit and fixed in v0.10.0:
  - [GHSA-5487-9h9g-gq6c](https://github.com/rbitcoin-org/rbitcoin/security/advisories/GHSA-5487-9h9g-gq6c)
    (medium): with the scripthash index on, an Esplora or Electrum client
    could force full scripthash work that the `--max-sh-creates` limit did
    not cover.
  - [GHSA-rw87-69v7-x264](https://github.com/rbitcoin-org/rbitcoin/security/advisories/GHSA-rw87-69v7-x264)
    (medium): an unauthenticated peer could make the node rebuild the tip
    block once per item of a repeated `getdata`.
  - [GHSA-683w-x9wv-rm24](https://github.com/rbitcoin-org/rbitcoin/security/advisories/GHSA-683w-x9wv-rm24)
    (low): the send-budget report above.
- A public review of [pull request #1501](https://github.com/rbitcoin-org/rbitcoin/pull/1501)
  on 13 November 2026, a change to how the store records spent outputs. Of
  four points, three were fixed within about an hour, among them a schema
  version bump so that an older build refuses the new format instead of
  misreading it. The fourth was declined with reasons.
- A code contribution, [pull request #1629](https://github.com/rbitcoin-org/rbitcoin/pull/1629),
  merged by the maintainer on 14 November 2026: the RPC server's "at max
  connections" log line is now written at most once a second, so a flood of
  connections past the cap no longer adds one line each.

**P2Pool v2** (p2poolv2/p2poolv2, a decentralized mining pool sharechain, running on testnet), November 2026
- Five private advisories on 15 November 2026. Four were published on
  30 November 2026 with fixes, with credit:
  - [GHSA-3wcf-88wr-f7c4](https://github.com/p2poolv2/p2poolv2/security/advisories/GHSA-3wcf-88wr-f7c4)
    (high): a share with a donation or fee above 10,000 basis points aborted
    every node that validated it, and a share finder could take up to 100% of
    its block. Shares now cap donation and fee at 2% each and in sum
    (eaaefb2, #842).
  - [GHSA-rghp-xpr6-wf8g](https://github.com/p2poolv2/p2poolv2/security/advisories/GHSA-rghp-xpr6-wf8g)
    (high): a share dated far in the future was stored before the time rule
    ran, and its descendants needed only the easiest pool target. Header
    timestamps are now checked on arrival (#807).
  - [GHSA-78w3-x227-xp6x](https://github.com/p2poolv2/p2poolv2/security/advisories/GHSA-78w3-x227-xp6x)
    (high): share-store issues, including header responses that could leave
    out the chain block and stall a new node's sync. That part is fixed by
    p2p protocol 1.1.0 in v0.19.0, which I re-checked on 1 December.
  - [GHSA-4w3h-p5c6-vmcj](https://github.com/p2poolv2/p2poolv2/security/advisories/GHSA-4w3h-p5c6-vmcj)
    (low, testnet only): a miner could send a longer extranonce2 and replace
    the coinbase outputs it was mining. The length check landed on 15 November
    (4860ec1); a coinbase size fix is due in the next release.
  - The fifth stays private until it is fixed.

**p2pool-lab** (EthnTuttle/p2pool-lab, a testnet lab for rbitcoin and P2Pool with a miner dashboard), November 2026
- A private report on 18 November 2026 with three low-severity hardening
  notes: status polls followed HTTP redirects, one wrongly typed field from a
  miner stopped every miner's collection cycle, and the device MAC check
  passed when the MAC was missing. The maintainer reproduced all three and
  fixed them the same day in
  [74513cf](https://github.com/EthnTuttle/p2pool-lab/commit/74513cf4b1a06de3d815852aadce3ce0eb135107),
  with regression tests.

**ArkPool gateway** (arkpool/arkpool-gateway on GitLab, the open-source home gateway that connects Bitaxe miners to ArkPool over Tor), November 2026
- A private report on 18 November 2026 with six low-severity hardening
  notes: two LAN addresses could hold every mining slot, a slow client could
  hold the status server, one slow miner stalled the telemetry cycle, a Tor
  route that dropped streams kept being chosen, an optional pin of each miner
  to its payout username, and a documentation line on collector credentials.
  The team fixed all six within about an hour, among them
  [ffa31d85](https://gitlab.com/arkpool/arkpool-gateway/-/commit/ffa31d852faada613ae87a9ef67648d3a2d07db6) (slots),
  [8ee72f11](https://gitlab.com/arkpool/arkpool-gateway/-/commit/8ee72f11f2a478d97cb49a970088f073fa5891ed) (status server) and
  [e8984bd1](https://gitlab.com/arkpool/arkpool-gateway/-/commit/e8984bd14d71e3caafd83a5cd8c0d9835e5d94df) (username pins), recorded in
  [80b0abc0](https://gitlab.com/arkpool/arkpool-gateway/-/commit/80b0abc0087fdf92216ea46bbe9cac3ba2946a4e), and thanked me publicly.

**ckpool** (ckolivas/ckpool on Bitbucket, the pool software behind solo.ckpool.org), November 2026
- A private report on 17 November 2026 to Con Kolivas: five findings rated
  medium, plus lower-severity notes. Within two days he fixed four of the five
  mediums and two of the notes. I re-checked the fixes on 19 November: a solved
  block is now resubmitted to every configured bitcoind instead of being
  dropped when the node is unreachable, the connector keeps accepting miners
  through file-descriptor or memory errors, solo usernames that are not
  addresses no longer pile up, and an SV2 custom-job block solve is checked
  even with the upstream down (commits 227c156, 72aff21, bce5fc5, a78c5cc).
  The remaining item stays private until it is fixed.

**Bark** (ark-bitcoin/bark, Second's Ark wallet and server), November 2026
- A private report on 13 November 2026 to Second's security team: two
  findings rated high and four rated medium, plus lower-severity notes. They
  confirmed it, fixed both highs and two of the mediums within a week, and
  credit the report by name in their
  [changelog](https://github.com/ark-bitcoin/bark/commit/0730abbb77317007fc0744e268d5688e9e8c7805).
  I re-checked the fixes on 19
  November: new round VTXOs must now be locked by the wallet's own unlock
  hash, the new VTXOs are stored before forfeits are sent, an unanswered
  Lightning payment attempt waits for xpay's own retry window, and repeated
  HTLC-receive VTXOs are rejected (commits c5798125, abf74aac, 241ac71f,
  a2259083). The remaining items stay private until they are fixed.

**BitBoxApp** (BitBoxSwiss/bitbox-wallet-app), November 2026
- A private report on 18 November 2026, sent PGP-encrypted to Shift Crypto's
  security team. They confirmed it, had already been tracking it internally,
  and classify it as hardening (no bounty). Listed here as "reported,
  acknowledged, tracked as hardening" with their permission; no technical
  details until they ship a change.

**Haller** (haller-project/haller and haller-project/seedsigner-haller, a
handwriting reader that loads a SeedSigner seed from a photo of the written
words, and its training pipeline), November 2026
- A review before release, in two rounds, posted as issues on the
  then-private repositories:
  [haller#1](https://github.com/haller-project/haller/issues/1) and
  [seedsigner-haller#1](https://github.com/haller-project/seedsigner-haller/issues/1).
- Findings: the reader offered "Done" too easily on confidently read
  words; the fingerprint check could compare up to six candidate seeds per
  photo, double its stated false-verification bound; weight files were not
  checked against their published hashes when loaded; the training pipeline
  ran unpinned remote model code. All fixed before the public Haller-1
  release (commits d831e58, ff70ec0, 182c141, bdb11a5, ad31d4c), and both
  issues are closed.

**Electrum** (spesmilo/electrum), November 2026
- A private report, one medium (GHSA-mmj2-rcqv-xfrw): one revoked channel
  state with an output worth less than the sweep fee stopped watchtower sync
  for every channel until a restart. Electrum chose to remove the watchtower
  rather than fix it ([#11317](https://github.com/spesmilo/electrum/pull/11317)),
  since it was "broken anyway" (ThomasV). Listed with the maintainer's OK.

**ord** (ordinals/ord, the indexer and explorer for sats, inscriptions and runes), November and December 2026
- A private report on 24 November 2026, rated medium (availability): when ord
  checked a rune etching for a commitment to the rune name, it fetched the
  commit transaction from Bitcoin Core once per matching data push, so one
  transaction could make the indexer repeat the same lookup many times. Casey
  Rodarmor fixed it in [ord#4583](https://github.com/ordinals/ord/pull/4583)
  (at most one fetch per input), shipped it in
  [0.29.2](https://github.com/ordinals/ord/releases/tag/0.29.2), and credited
  the report in a [post on X](https://x.com/rodarmor/status/2130525886567137682).
  A second, low-severity note stays private.

**lightning-kmp** (ACINQ/lightning-kmp, the Lightning engine behind Phoenix), December 2026
- A private report. ACINQ shipped seven fixes from it in
  [v1.14.0](https://github.com/ACINQ/lightning-kmp/releases/tag/v1.14.0)
  and thanked me in the release notes:
  [#902](https://github.com/ACINQ/lightning-kmp/pull/902) validate the
  funding fee of HTLCs added with fee credit,
  [#903](https://github.com/ACINQ/lightning-kmp/pull/903) document trust in
  the peer when restoring from peer storage,
  [#907](https://github.com/ACINQ/lightning-kmp/pull/907) don't wait for
  recommended feerates when receiving a payment,
  [#912](https://github.com/ACINQ/lightning-kmp/pull/912) validate updated
  remote closing scripts,
  [#913](https://github.com/ACINQ/lightning-kmp/pull/913) reject mutual
  close transactions with a far-future lock time,
  [#914](https://github.com/ACINQ/lightning-kmp/pull/914) reject amountless
  invoice requests for offers in another currency, and
  [#915](https://github.com/ACINQ/lightning-kmp/pull/915) disconnect on
  messages before init. Listed with ACINQ's OK.

**electrs**: four ordinary bugs filed as public issues (not security issues under its policy).

## Private reports (counted, not named)

<!-- counts:start (generated by update-security-reviews.py; edit its data file, not this block) -->
- As of 29 December 2026, 51 other open-source Bitcoin projects had
  received private reports (October to December 2026), from critical signing and
  seed-loss paths to low-severity hardening.
<!-- counts:end -->
- One project declined two findings as outside its trust model.
- The rest are in triage or have not replied. They will be named here once
  each project publishes or the embargo ends.

## Accuracy

Of the 81 public Faraday audit findings, about 7 in 10 led to a fix and 1 in
10 did not hold. The maintainer also triaged 91 lower-confidence items I
flagged separately: 55 led to fixes and 30 did not hold. I publish these
numbers because a review is only useful if its findings are real.

Checking costs findings, and I accept that. In one November audit the
models' cross-checks agreed on 86 findings, one of them rated critical; read
against the source, the critical did not hold and went out as a low-severity
note.

## EntropyLab

[EntropyLab](https://github.com/OogaBoogaX/entropylab), the offline Bitcoin
key tool I lead, gets a multi-model review and a red-team pass on every
change. Changes that handle keys get further independent reviews. Unlike the
reviews of other projects, work on EntropyLab includes running it: the test
suite, mutation runs, and a harness that captures what secrets a browser
leaves in memory. The rounds and the fixes they produced are logged in
[entropylab-red-team.md](entropylab-red-team.md). EntropyLab's pull requests
are public and name the models that worked on each one.

## How to know a report is from me

My reports come from these accounts:

- email: [misterhodl21@proton.me](mailto:misterhodl21@proton.me), signed MrHodl (reports sent before 16 November 2026 came from entropylab-security@proton.me);
- GitHub: [MrHodlX](https://github.com/MrHodlX), through a project's private vulnerability reporting;
- X: [@MrHodl](https://x.com/MrHodl), which will confirm any report on request.

Every report I send names the commit reviewed and links each finding to a file and line. It never:

- includes exploit code, crafted files or anything to run;
- asks you to move funds, share a seed phrase or keys, install software, or open a link to run something;
- comes with a request for payment. A bounty, if a project offers one, is its own choice, made after the fix.

If a message claims to be from me and any of this doesn't match, don't act on it. Ask [@MrHodl](https://x.com/MrHodl) on X to confirm.

## Support the public work

The reports I send to open-source Bitcoin projects, the patches and the public write-ups are free. If they helped you, you can send a donation. It is a gift: it buys no review, no priority and no say in any finding.

- **Bitcoin, Silent Payments:** `sp1qqdppfuqj5d6xshhj2dzwunvz73gv583upf2yc0leyl0r6fw48r8x7qcgdwtdzmz25ysywz3sy3f6pgpmhpknj34p9tgpz5jptuzukgkdxyx2wn4v`
  Each payment lands on its own address. Few wallets can pay this yet; if yours can't, use the address below.
- **Bitcoin, on-chain:** `bc1qx7mz8r3sn005qczf2p40wzw09cqn3weylc3g58`
  This address is public, so payments to it can be linked. It changes after it is used. The wallet link and QR code on [mrhodlx.github.io](https://mrhodlx.github.io/#support) carry a Payjoin request; a wallet without Payjoin pays this address normally.
- **Lightning, via Primal:** `mrhodl@primal.net`
- **Monero:** `83A4T6Q5RptNCgVjKGWVXxWcZbLkqfpbx8ryWmvMgGv1XktYDq5VbgqR8egNx13x1eP7dDo24i7B4A1DBRokBGmRT37oEJj`

Before you send, check the full address in your wallet against both this page and the site. If they differ, send nothing and tell me (see Contact).

## Contact

To ask for a review, or about one of mine, email [misterhodl21@proton.me](mailto:misterhodl21@proton.me) or message mrhodl.1952 on [Signal](https://signal.me/#eu/TDoFVpNILKkCUvzndeku5ASssFN6LdaypDAljWSfMndT-S1Jm2BOeqnT5Z_FWred).
