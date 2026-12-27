# Agent guide: adopt six Blood CLIs in one scoped developer replay
**Private draft; not a public release or permission to install, replace, publish, or touch a customer's system.**

## 1. Use case and readiness gate
A read-only file-discovery → literal search → bounded plain source preview → JSONL filtering → count/report workflow on Linux x86-64. Reuse these exact already-qualified tools only in the explicit fixture scope; keep the existing tools and defaults. Start with a sanitized synthetic copy, no customer credentials, private files, production data, network, or host writes. Require approved isolation, ordinary nonprivileged execution, read-only input mounts, new per-run scratch and immutable original fixtures. If any prerequisite is missing, HOLD and request the exact approval or fixture. Do not auto-update: Blood is early pre-alpha and has no pre-1.0 backwards compatibility; official release notes warn unaudited cryptography/TLS against production use. None is needed here. The guide doesn't establish general security or production readiness.

## 2. Pin executables and licenses
Historical qualification source: upstream Blood v0.0.22, commit `0d07ddcf89721ce27cff19f8a346029fc0f28937`, [license at that commit](https://github.com/anomalyco/blood/blob/0d07ddcf89721ce27cff19f8a346029fc0f28937/LICENSE), [upstream project](https://github.com/anomalyco/blood), [compiler changelog and caveats](https://blood-lang.org/changelog). For four released tools the tag is a reference, **not proven exact source of that release binary**. Locally built tools use Blood 0.0.22 (#22a8a91f). Historical executable bytes confirmed by SHA-256; no implication a future build or current stable endpoint gives those bytes. Require explicitly approved pinned artifacts, validate original signatures/checksums where provided, retain copyright/permission and applicable Unicode/third-party notices, inspect redistribution permissions; never claim Ironlane wrote the upstream tools. No installation or new downloads are included in this guide.

| Qualified executable (historical version) | Incumbent | SHA-256 |
|---|---|---|
| bfd 0.1.5 (release) | fd 10.5.2 | `ccb60ab2ea5c08152271e248ef01ee695f53947dcbbdb705983e55c0066b1b86` |
| bgrep 0.1.9 (release) | rg 16.0.0 | `6136bd55dc6ff473388241ff0c4adbd2a6dc852f89e6a38fc9e0ce95c330359c` |
| bbat 0.1.0 (source @ 0d07ddc) | bat 0.27.0 | `cb85fce834fd7ec64cc5f6f9890f344a0928dc870b9f7bb65aa3ddfb2e9ba03f` |
| bjq 0.1.2 (release) | jq 1.8.2 | `5ffff90491ce96e8aaef9d7fb53c1aa35faae28c56c1b9dbdc2c4ea9ea8125b4` |
| bwc 0.1.0 (source @ 0d07ddc) | GNU wc 9.12 | `af80702da60916360b3310ea21598b4f5a25908cacd68ca87a0dc36932c9fdee` |
| bsort 0.1.1 (release) | GNU sort 9.12 | `73b8102ffcd702661d3eebc79a693413b6a03107aee09ac205e3f178df64d596` |

The release receipts verified MIT root license and Unicode notices; historical archive SHA-256: bfd `24678737810d733349fb859d10bc9365d0c903a0b89f4a674df3fc1b7a86306d`; bgrep `329abdc0d96467cb97d56cbfdc4f8c64dff051c97ae284deccbf1e81ac6d37fb`; bjq `8757312032b4f1be78102a0773683cab7369937d70bacd451622c1c1d7fa939e`; bsort `a7ebaa8d7158f4424a433a32fb476e6655ec387166b2e219910bdbd9e125b66a`. The historical stable JSON manifest URLs used were `https://anoma.ly/release/{bfd,bgrep,bjq,bsort}/cli/stable.json` (individual names, not a literal URL); mutable endpoints do not establish the old binary. Use the upstream source repository for provenance, not a latest-version install shortcut. bbat and bwc had no known stable release manifest at qualification; local source build receipts preserved. A later independent bwc rebuild differed by 384 bytes from original for unresolved reasons; bbat reproduced byte-identically. Do not silently treat these as the same binary.

## 3. Reproduce the frozen fixture, not a customer's production filesystem
Exact historical synthetic inputs: 100 files in `large/`, 1,000 literal search markers, 36,000 JSONL rows. Require the exact approved fixture bundle; it is **not publicly distributed by this draft**. Canonical source tree inventory digest (GNU sha256sum records of `large/*.blood` recursively, paths NUL-enumerated and sorted `LC_ALL=C`, hashed as a byte stream): `cb59af1458aeefad3c8a4c07ad58230711cbc6b88701731259bc19ddca7a73ae`; JSONL SHA-256 `ec00ce7fbc0b3c1840b43793c88335c8526764d0d17a50755bad4204f13ac888`. Don't reconstruct fixtures by guessing their generating formula. Later bundle release requires deliberate license and redistribution review.

Observed recipe, not newly executed. In a disposable no-network sandbox mount the actual fixture tree at `/tree` and JSONL at `/data/large.jsonl` read-only, approved candidate binaries at `/blood` read-only, and unique isolated `/tmp` per run, **never the shared host `/tmp`**. Use explicit binary paths for both variants and C locale. These are the actual recorded command flags:

| Operation | Incumbent → Blood counterpart; same arguments |
|---|---|
| Discover | `fd` → `bfd`: `--color never -e blood -0 . large` |
| Canonicalize traversal | `sort` → `bsort`: `-z /tmp/files.raw` |
| Search | `rg` → `bgrep`: `--color never --sort path -n -F TARGET_MARKER large` |
| Plain preview | `bat` → `bbat`: `--paging never --color never --decorations never --style plain --line-range 1:6 large/d00/case000.blood` |
| Filter | `jq` → `bjq`: `-M -c 'select(.status>=400)\|{id,ms}' /data/large.jsonl` (literal pipe, no backslash when executing quoted expression) |
| Count | `wc` → `bwc`: `-l`, reading each result on stdin; canonical NUL-path list converted with retained GNU tr (`'\0' '\n'`) |

Store each stage as `files.raw`, `files`, `matches`, `preview`, `filtered`; compare the four canonical outputs byte-for-byte with the incumbent. Report `files\t100`, `matches\t1000`, `filtered\t5143`, six exact preview lines and GNU SHA-256 records for `/tmp/files`, `/tmp/matches`, `/tmp/preview`, `/tmp/filtered`. Retain GNU `sha256sum`, `tr`, `cat`, Bash and GNU time. Don't replace the verification oracle. Full original report digest `cf28d3c48f9573ed10b264519c444de07edaa87831325b1e977793a8b0b7c693`. Per-output expected hashes:

- files `3c9c3ac3c45f6a0ea7e2a00099ca9aef209e700c79d3c044d4543b7ddff6581e`
- matches `68513c2448d4f90ddf06953ef3d1d9ff95a4a963d74a8f3c98d0b0ed6b003345`
- preview `da339d9241e4b20b7cd5ba667965193df24a1023dcc00e22d2bdbf403f367f67`
- filtered `14658e1d08035bf2add47613f14cd77500db6e51c7ce9467551fc960e695ee47`

Rebase only scratch output path prefixes to `/tmp/` when comparing full report with the original receipt; the independent replay did exactly that. All data and intermediate bytes remain literal. Preserve stdout/stderr/exit codes even if differing, no invented retries or silent normalization. Snapshot source integrity, verify exact flags, resource bounds, no write effects and return/timeout status before timing. Input snapshot checks cannot disprove a reversed transient write: isolation is a requirement, not inferred from hashes. If sandbox setup fails, stop, do not weaken the guard. Never claim a new benchmark from this guide.

## 4. Evidence and adoption decision
The actual historical 15 paired repetitions alternated order; the same report and four canonical output hashes matched each time. Median whole-sequence elapsed **33.623ms incumbent / 9.496ms Blood = 3.54×**, absolute median difference **24.127ms**, wrapper-reported median max RSS 67,312 / 9,384 KiB (7.17× ratio, 57,928 KiB difference). Wall timer includes process launches, capture and GNU time; sample is short warm/host-specific, not cold cache. Maximum observed child/wrapper RSS is not summed concurrent or unique memory, neither workstation load nor energy. The historical harness ran in 0.66s. The separately recorded independent comparison reproduced all four intermediate bytes/full normalized report; within that later run, incumbent/original/rebuilt candidate medians 38.623/12.276/12.674ms (candidate 3.05× incumbent but 3.2% slower than original Blood). No growth-from-rebuild claim; shared release binaries are reused. Independent suite 203/209 scoped normalized cases but only 182/209 exact stdout+stderr+status over broader tools; individual gaps remain. A second sandbox network-isolation attempt failed NETLINK_ROUTE in the independent review, so the result relied on its existing sandbox and is *not* independent general security evidence.

| Tool | Narrow qualification evidence and limits |
|---|---|
| bfd | 21/21 scoped NUL multiset; traversal order itself not promised. No exec, destructive/follow traversal, owner/date flags. |
| bgrep | 25/25 covered rg behavior +6 fixed/thread/etc checks with documented normalization. Large regex latency 1.53× but higher RSS; independent CPU increase too. Not GNU grep or all flags. |
| bbat | 19/22 CLI cases, 257 native and 4 selected VM. ANSI stripping/tab expansion/invalid byte display differ; no interactive/pager/raw copy substitution. |
| bjq | 24/24 tested projections +4 fixed oracles. Larger projection 6.06× with increased RSS; no blanket jq arithmetic/args/diagnostics or financial exact-numerics claim. |
| bwc | 40/40 output/status, 93/93 native only after restoring /bin/ln sandbox prerequisite; 60 VM passes and 33 refusals. Small counts can lose; locale/flags vary; not all GNU wc parity. |
| bsort | 21/21 in C locale +2 fixed oracles. Do not use in-place -o, unknown flags, other locales or random ordering; small may lose. |

Pilot approval checklist: exact buyer-confirmed existing read-only workflow/environment and known-good incumbent; fixtures/auth/licensing, output/diagnostic/exit contract, resource and correctness limits; paired synthetic then sanitized representative replay with same versions, input, locale and environment, stable independent oracle. Record all failures, randomize/alternate run order, include wall/CPU/RSS/error denominators and absolute savings. If one unsupported/error behavior, mismatch, unsafe access, unverified dependency or negligible net benefit (incl review/support costs), HOLD and keep incumbent. A synthetic reduction of ~24ms/run is not a demonstrated customer labor, energy or cash saving. No global aliases, shell/PATH precedence changes, desktop defaults, financial/security/backup scripts or blanket replacement. Paid integration only after funded separately approved scope, review/rollback: explicit invocation in a versioned wrapper or disjoint candidate path, existing commands intact, restore original invocation on mismatch or rollback; only unlink a candidate-specific symlink if explicitly authorized and target identity confirmed. No automatic installation or broad removal.

Source receipt digests for later evidence review (not private paths): original receipt `ee5c3ba289ed3c3a11626a28284e170bb384aec5e9c790166d0e0adf6953bae3`; recipe `9d27b208e8977f125eaccb98badf39c101dd6f617f4e35024467ed2b482f9387`; paired harness `1a76c3adefc4743dd5cc22396f21016896a631cc4effd63f4caf3bcdc03e5511`; raw results `7665d450cd4de9daa834a173d59fe1e687d002cdee4bd55578af15c1b593a02e`; later independent review `149e39ce8166102382e4dc6cea04afe978e387e4f22361494d0d353b5779a615`. **No new downloads, tests, installs, or live client-system work performed.**
