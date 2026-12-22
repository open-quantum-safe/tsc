# 2026-12-22 - OQS status meeting - agenda

<span style="color: red;"> Tuesday December 22 at 10:00 AM </span> US Eastern Time / 4:00 PM Central European / 7:00 AM US Pacific Time on Zoom (https://pqca.org/calendar/)

## Agenda

1. Status updates & items seeking help

## OQS subprojects

1. OQS Technical Steering Committee
2. liboqs
3. OQS-OpenSSL 3 provider
4. OQS-OpenSSH
5. OQS-BoringSSL
6. oqs-demos
7. ci-containers
8. www.openquantumsafe.org
9. liboqs language wrappers: liboqs-C++, liboqs-Go, liboqs-Java, liboqs-js, liboqs-Python, liboqs-Rust


## Pre-meeting project reviews

See project dashboard at: https://openquantumsafe.org/dashboard.html

1. **[OQS Technical Steering Committee](https://github.com/open-quantum-safe/tsc)**


	- Issues with activity in the last 7 days: None.
	- Merges in the last 7 days:
		 - [PR 376](https://github.com/open-quantum-safe/tsc/pull/376): Add summary of OQS Status Meeting 15/12/2026
		 - [PR 375](https://github.com/open-quantum-safe/tsc/pull/375): Add agenda for OQS Status Meeting 15/12/2026
	- Open PRs: None


2. **[liboqs](https://github.com/open-quantum-safe/liboqs)**


	- Issues with activity in the last 7 days:
		 - [Issue 2780](https://github.com/open-quantum-safe/liboqs/issues/2780): Track and test Beyond Unforgability Feature claims for on-ramp signatures  `enhancement` `question`
		 - [Issue 2765](https://github.com/open-quantum-safe/liboqs/issues/2765): SLH-DSA SHA2: no optimised x86-64 path, about 3–4× slower than the removed SPHINCS+ AVX2 code
		 - [Issue 2758](https://github.com/open-quantum-safe/liboqs/issues/2758): Cross-implementation ML-DSA conformance corpus — invitation to use as a liboqs-side regression surface
		 - [Issue 2727](https://github.com/open-quantum-safe/liboqs/issues/2727): HQC v5.1 follow-up work
		 - [Issue 2723](https://github.com/open-quantum-safe/liboqs/issues/2723): `large-stack-usage` has no definition and does not match measured stack usage
		 - [Issue 2713](https://github.com/open-quantum-safe/liboqs/issues/2713): FAEST follow-up work
		 - [Issue 2712](https://github.com/open-quantum-safe/liboqs/issues/2712): FAEST SSE2 / AVX2+PCLMUL / NEON field implementations
		 - [Issue 2691](https://github.com/open-quantum-safe/liboqs/issues/2691): Triage  and analyze CT warnings
		 - [Issue 2609](https://github.com/open-quantum-safe/liboqs/issues/2609): SDitH: Verify `test\_constant\_time` suppressions
		 - [Issue 2605](https://github.com/open-quantum-safe/liboqs/issues/2605): Fix minimal-build filtering for STFL fuzz targets and LMS generated-header lookup
		 - [Issue 2602](https://github.com/open-quantum-safe/liboqs/issues/2602): Improve public-input fuzzing and CI coverage  `enhancement` `help wanted`
		 - [Issue 2583](https://github.com/open-quantum-safe/liboqs/issues/2583): CI family usage reports (automated)
		 - [Issue 2495](https://github.com/open-quantum-safe/liboqs/issues/2495): Make Wycheproof CI (network) failure resistant  `help wanted`
	- Merges in the last 7 days:
		 - [PR 2786](https://github.com/open-quantum-safe/liboqs/pull/2786): Bump the github-actions group with 4 updates  `dependencies` `github_actions`
		 - [PR 2785](https://github.com/open-quantum-safe/liboqs/pull/2785): Bump pytest-xdist from 3.8.0 to 3.9.0 in /.github/workflows in the pip group across 1 directory  `dependencies` `python`
		 - [PR 2781](https://github.com/open-quantum-safe/liboqs/pull/2781): Remove unused scripts/genkatdict.py
		 - [PR 2753](https://github.com/open-quantum-safe/liboqs/pull/2753): Update UOV to pqov/pqov@7409e03
		 - [PR 2748](https://github.com/open-quantum-safe/liboqs/pull/2748): SDitH: Verify AVX2 suppressions
		 - [PR 2665](https://github.com/open-quantum-safe/liboqs/pull/2665): Let ML-DSA Wycheproof verify vectors reach the library with wrong lengths
		 - [PR 2616](https://github.com/open-quantum-safe/liboqs/pull/2616): Add a fuzz harness for the signature verification path  `ready for merge`
		 - [PR 2604](https://github.com/open-quantum-safe/liboqs/pull/2604): feat: Improve fuzzing build logic and LMS header lookup (#2602)  `ready for merge`
	- Open PRs:
		 - [PR 2795](https://github.com/open-quantum-safe/liboqs/pull/2795): fix misaligned secret key read in frodokem crypto\_kem\_dec
		 - [PR 2794](https://github.com/open-quantum-safe/liboqs/pull/2794): Enable constant-time testing for SLH-DSA
		 - [PR 2793](https://github.com/open-quantum-safe/liboqs/pull/2793): Remove unused scripts genkatsha256.sh and format\_docs\_yaml.py
		 - [PR 2792](https://github.com/open-quantum-safe/liboqs/pull/2792): Optional AVX-512 kernels for ML-KEM-768, ML-KEM-1024, and ML-DSA-65
		 - [PR 2791](https://github.com/open-quantum-safe/liboqs/pull/2791): Fail closed when the XMSS secret-key lock tuple is partly set
		 - [PR 2790](https://github.com/open-quantum-safe/liboqs/pull/2790): tests: add deterministic seed-corpus generator for fuzz\_test\_sig\_verify
		 - [PR 2789](https://github.com/open-quantum-safe/liboqs/pull/2789): Fuzz the signature length in the stateful-signature harnesses
		 - [PR 2788](https://github.com/open-quantum-safe/liboqs/pull/2788): Hash whole blocks in the OpenSSL SHA-384 incremental API
		 - [PR 2787](https://github.com/open-quantum-safe/liboqs/pull/2787): Release the XMSS key lock when secret key serialization fails
		 - [PR 2783](https://github.com/open-quantum-safe/liboqs/pull/2783): feat: add build-time toggles for ML-DSA keypair, sign, and verify
		 - [PR 2782](https://github.com/open-quantum-safe/liboqs/pull/2782): Fix discarded IV in the ARMv8 AES CTR ivu64 entry points
		 - [PR 2778](https://github.com/open-quantum-safe/liboqs/pull/2778): Preserve nanosecond units in liboqs speed reports
		 - [PR 2774](https://github.com/open-quantum-safe/liboqs/pull/2774): BIKE: return OQS\_STATUS from the KEM entry points
		 - [PR 2772](https://github.com/open-quantum-safe/liboqs/pull/2772): Warn on unmatched OQS\_MINIMAL\_BUILD identifiers
		 - [PR 2767](https://github.com/open-quantum-safe/liboqs/pull/2767): CodeQL query to detect  memset calls
		 - [PR 2750](https://github.com/open-quantum-safe/liboqs/pull/2750): Open files as UTF-8 in the algorithm table generators
		 - [PR 2749](https://github.com/open-quantum-safe/liboqs/pull/2749): Add tests for scripts/update\_docs\_from\_yaml.py
		 - [PR 2747](https://github.com/open-quantum-safe/liboqs/pull/2747): Use git-clang-format in pre-commit githook
		 - [PR 2746](https://github.com/open-quantum-safe/liboqs/pull/2746): Add retry handling for Wycheproof network downloads
		 - [PR 2738](https://github.com/open-quantum-safe/liboqs/pull/2738): Support building with clang-cl on Windows
		 - [PR 2736](https://github.com/open-quantum-safe/liboqs/pull/2736): test: make Wycheproof CI resilient to network failures
		 - [PR 2735](https://github.com/open-quantum-safe/liboqs/pull/2735): Prepare workflows and a ruleset for a merge queue  `needs review`
		 - [PR 2730](https://github.com/open-quantum-safe/liboqs/pull/2730): Record the source revision in out-of-tree test builds
		 - [PR 2729](https://github.com/open-quantum-safe/liboqs/pull/2729): Fix pkg-config dependencies when OpenSSL is loaded with dlopen
		 - [PR 2728](https://github.com/open-quantum-safe/liboqs/pull/2728): Only fetch OpenSSL primitives selected at build time
		 - [PR 2726](https://github.com/open-quantum-safe/liboqs/pull/2726): fuzz: Extend signature verification coverage for context inputs
		 - [PR 2724](https://github.com/open-quantum-safe/liboqs/pull/2724): Add stack usage measurement tooling (stack painting) and document its use
		 - [PR 2720](https://github.com/open-quantum-safe/liboqs/pull/2720): Test consumers of relocated liboqs installations
		 - [PR 2719](https://github.com/open-quantum-safe/liboqs/pull/2719): Fuzz KEM encapsulation with mutated public keys
		 - [PR 2717](https://github.com/open-quantum-safe/liboqs/pull/2717): Fix unary minus C4146 error when using /sdl
		 - [PR 2710](https://github.com/open-quantum-safe/liboqs/pull/2710): Fuzz KEM encapsulation with mutated public keys
		 - [PR 2707](https://github.com/open-quantum-safe/liboqs/pull/2707): vectors\_sig: run sigVer\_ext for SLH-DSA in builds without ML-DSA
		 - [PR 2706](https://github.com/open-quantum-safe/liboqs/pull/2706): Run SLH-DSA ACVP vectors for SHA2-512/224 and SHA2-512/256 pre-hash
		 - [PR 2699](https://github.com/open-quantum-safe/liboqs/pull/2699): Apply Hardened Default Compiler Options
		 - [PR 2694](https://github.com/open-quantum-safe/liboqs/pull/2694): AES: replace C\_OR\_NI\_OR\_ARM macros with constant callback tables.
		 - [PR 2689](https://github.com/open-quantum-safe/liboqs/pull/2689): Amend to #2536: Fix SHA3 first-use dispatch race
		 - [PR 2685](https://github.com/open-quantum-safe/liboqs/pull/2685): fix(qruov): migrate importer to official integration upstream
		 - [PR 2680](https://github.com/open-quantum-safe/liboqs/pull/2680): CI: create issue for failed weekly tests
		 - [PR 2671](https://github.com/open-quantum-safe/liboqs/pull/2671): Document buffer requirements for OQS\_SIG\_STFL\_alg\_lms\_sign  `documentation`
		 - [PR 2666](https://github.com/open-quantum-safe/liboqs/pull/2666): CI: code coverage rework
		 - [PR 2625](https://github.com/open-quantum-safe/liboqs/pull/2625): SLH-DSA SHA2: ~4–5× sign/verify speedup
		 - [PR 2624](https://github.com/open-quantum-safe/liboqs/pull/2624): Add RISC-V RVV (rv64gcv) implementation for ML-KEM
		 - [PR 2620](https://github.com/open-quantum-safe/liboqs/pull/2620): xmss: fail closed on partial lock tuple (like LMS)
		 - [PR 2596](https://github.com/open-quantum-safe/liboqs/pull/2596): check signature length in xmssmt\_core\_sign\_open  `ready for merge`
		 - [PR 2565](https://github.com/open-quantum-safe/liboqs/pull/2565): scripts: map upstream Arm AES CPU flags
		 - [PR 2479](https://github.com/open-quantum-safe/liboqs/pull/2479): Add public API mutation testing CI  `help wanted`
		 - [PR 2476](https://github.com/open-quantum-safe/liboqs/pull/2476): feat(sig): add derandomized keypair generation for ML-DSA (OQS\_SIG\_keypair\_derand)
		 - [PR 2464](https://github.com/open-quantum-safe/liboqs/pull/2464): Adds ppc64le support & draft pull of new mlkem-native ppc64le backend


3. **[OQS-OpenSSL 3 provider](https://github.com/open-quantum-safe/oqs-provider)**


	- Issues with activity in the last 7 days:
		 - [Issue 898](https://github.com/open-quantum-safe/oqs-provider/issues/898): Document supported OpenSSL versions  `question`
		 - [Issue 897](https://github.com/open-quantum-safe/oqs-provider/issues/897): Investigate Windows failure
		 - [Issue 890](https://github.com/open-quantum-safe/oqs-provider/issues/890): Ensure release-test.sh works OK
		 - [Issue 867](https://github.com/open-quantum-safe/oqs-provider/issues/867): HQC-KEM TLS groups from draft-preussmattsson-tls-hqckem  `question`
		 - [Issue 490](https://github.com/open-quantum-safe/oqs-provider/issues/490): Add code coverage testing  `enhancement` `help wanted`
	- Merges in the last 7 days:
		 - [PR 893](https://github.com/open-quantum-safe/oqs-provider/pull/893): Fix release-test script
		 - [PR 891](https://github.com/open-quantum-safe/oqs-provider/pull/891): fix: reset all owned pointers in oqs\_sig\_dupctx() error paths
		 - [PR 886](https://github.com/open-quantum-safe/oqs-provider/pull/886): Fix uninitialized and dangling signature-buffer handling in the failure paths of test/oqs\_test\_signatures.c
	- Open PRs:
		 - [PR 901](https://github.com/open-quantum-safe/oqs-provider/pull/901): Fix various errors pertaining to TLS SIG on full release
		 - [PR 900](https://github.com/open-quantum-safe/oqs-provider/pull/900): Fix Windows CI failures
		 - [PR 899](https://github.com/open-quantum-safe/oqs-provider/pull/899): Add code coverage testing
		 - [PR 894](https://github.com/open-quantum-safe/oqs-provider/pull/894): Reject short classical lengths in EC hybrid KEM private keys
		 - [PR 889](https://github.com/open-quantum-safe/oqs-provider/pull/889): Fix UBSan function pointer type mismatch for key free callbacks
		 - [PR 870](https://github.com/open-quantum-safe/oqs-provider/pull/870): std alg deprecation notice (821) [skip ci]


4. **[OQS-OpenSSH](https://github.com/open-quantum-safe/openssh)**


	- Issues with activity in the last 7 days:
		 - [Issue 211](https://github.com/open-quantum-safe/openssh/issues/211): OQS-v10: kexgen.c fails with GCC 14: kex\_reset\_keys has no prototype in kex.h
		 - [Issue 210](https://github.com/open-quantum-safe/openssh/issues/210): OQS-v10: ssh-oqs.c fails with GCC 14: implicit declaration of sshkey\_clear\_pkey
	- Merges in the last 7 days:
		 - [PR 212](https://github.com/open-quantum-safe/openssh/pull/212): Fixes for sshkey\_clear\_pkey and kex\_reset\_keys
	- Open PRs:
		 - [PR 214](https://github.com/open-quantum-safe/openssh/pull/214): ci: reproduce MAYO-5 signing stack overflow at 1 MiB


5. **[OQS-BoringSSL](https://github.com/open-quantum-safe/boringssl)**


	- Issues with activity in the last 7 days: None.
	- Merges in the last 7 days: None.
	- Open PRs: None


6. **[oqs-demos](https://github.com/open-quantum-safe/oqs-demos)**


	- Issues with activity in the last 7 days: None.
	- Merges in the last 7 days: None.
	- Open PRs:
		 - [PR 412](https://github.com/open-quantum-safe/oqs-demos/pull/412): Nginx USAGE.md fixes
		 - [PR 411](https://github.com/open-quantum-safe/oqs-demos/pull/411): Revive OpenVPN demo
		 - [PR 410](https://github.com/open-quantum-safe/oqs-demos/pull/410): Revive Mosquitto demo with verified post-quantum TLS
		 - [PR 409](https://github.com/open-quantum-safe/oqs-demos/pull/409): Revive HAProxy demo with current OQS releases and verified TLS test
		 - [PR 407](https://github.com/open-quantum-safe/oqs-demos/pull/407): CI: report upstream integration failures
		 - [PR 402](https://github.com/open-quantum-safe/oqs-demos/pull/402): Update OQS Provider Tag
		 - [PR 397](https://github.com/open-quantum-safe/oqs-demos/pull/397): Update OQS dependencies and fix segmentation faults on Alpine
		 - [PR 380](https://github.com/open-quantum-safe/oqs-demos/pull/380): Add plotly digital signatures visualization demo


7. **[ci-containers](https://github.com/open-quantum-safe/ci-containers)**


	- Issues with activity in the last 7 days: None.
	- Merges in the last 7 days: None.
	- Open PRs:
		 - [PR 110](https://github.com/open-quantum-safe/ci-containers/pull/110): Add pre-build checks and drive CI from an images.yml manifest
		 - [PR 109](https://github.com/open-quantum-safe/ci-containers/pull/109): Add monthly container usage tracker
		 - [PR 107](https://github.com/open-quantum-safe/ci-containers/pull/107): ci: notify consumers when a new image is pushed


8. **[www.openquantumsafe.org](https://github.com/open-quantum-safe/www)**


	- Issues with activity in the last 7 days: None.
	- Merges in the last 7 days:
		 - [PR 353](https://github.com/open-quantum-safe/www/pull/353): Update post-quantum-crypto.md (correcting fips release numbers)
		 - [PR 352](https://github.com/open-quantum-safe/www/pull/352): Pin liboqs submodule to releases; check for new releases weekly
	- Open PRs: None


9. **[liboqs-C++](https://github.com/open-quantum-safe/liboqs-cpp)**


	- Issues with activity in the last 7 days: None.
	- Merges in the last 7 days: None.
	- Open PRs:
		 - [PR 31](https://github.com/open-quantum-safe/liboqs-cpp/pull/31): Prepare liboqs-cpp 0.17.0 release
		 - [PR 30](https://github.com/open-quantum-safe/liboqs-cpp/pull/30): Add GOVERNANCE file


10. **[liboqs-Go](https://github.com/open-quantum-safe/liboqs-go)**


	- Issues with activity in the last 7 days: None.
	- Merges in the last 7 days: None.
	- Open PRs: None


11. **[liboqs-Java](https://github.com/open-quantum-safe/liboqs-java)**


	- Issues with activity in the last 7 days: None.
	- Merges in the last 7 days: None.
	- Open PRs: None


12. **[liboqs-js](https://github.com/open-quantum-safe/liboqs-js)**


	- Issues with activity in the last 7 days: None.
	- Merges in the last 7 days:
		 - [PR 1](https://github.com/open-quantum-safe/liboqs-js/pull/1): Add GOVERNANCE file
	- Open PRs:
		 - [PR 3](https://github.com/open-quantum-safe/liboqs-js/pull/3): Wipe secret buffers before freeing them (`\_OQS\_MEM\_secure\_free`)


13. **[liboqs-Python](https://github.com/open-quantum-safe/liboqs-python)**


	- Issues with activity in the last 7 days:
		 - [Issue 179](https://github.com/open-quantum-safe/liboqs-python/issues/179): Proposal: Add algovoi-bubble as cryptography-based benchmark peer
	- Merges in the last 7 days:
		 - [PR 180](https://github.com/open-quantum-safe/liboqs-python/pull/180): Prefer an explicit OQS\_INSTALL\_PATH over system liboqs
		 - [PR 178](https://github.com/open-quantum-safe/liboqs-python/pull/178): Bump version to 0.17.1-dev
		 - [PR 177](https://github.com/open-quantum-safe/liboqs-python/pull/177): Wipe the old secret key when generating a new key pair
		 - [PR 176](https://github.com/open-quantum-safe/liboqs-python/pull/176): Bump pyasn1 from 0.6.4 to 0.6.5 in the pip group across 1 directory  `dependencies` `python`
	- Open PRs: None


14. **[liboqs-Rust](https://github.com/open-quantum-safe/liboqs-rust)**


	- Issues with activity in the last 7 days:
		 - [Issue 320](https://github.com/open-quantum-safe/liboqs-rust/issues/320): Release with liboqs 0.16.0: oqs 0.11.0 bundles liboqs 0.13.0, whose AVX2 ML-DSA verifier is non-conforming
	- Merges in the last 7 days:
		 - [PR 324](https://github.com/open-quantum-safe/liboqs-rust/pull/324): fix(sig): reject secret keys of the wrong length when signing
	- Open PRs:
		 - [PR 328](https://github.com/open-quantum-safe/liboqs-rust/pull/328): fix(oqs-sys): accept the final liboqs release when probing pkg-config
		 - [PR 327](https://github.com/open-quantum-safe/liboqs-rust/pull/327): docs(oqs): update crate README and add ML-KEM and ML-DSA examples
		 - [PR 318](https://github.com/open-quantum-safe/liboqs-rust/pull/318): fix: allow disabling the NTRU, MQOM and SNOVA algorithm families
		 - [PR 317](https://github.com/open-quantum-safe/liboqs-rust/pull/317): build(oqs-sys): add opt-in reproducible vendored builds
		 - [PR 316](https://github.com/open-quantum-safe/liboqs-rust/pull/316): fix: zeroize sensitive Rust-owned key material on drop
		 - [PR 303](https://github.com/open-quantum-safe/liboqs-rust/pull/303): chore(ci): bump the actions group across 1 directory with 2 updates  `dependencies` `github_actions`
		 - [PR 300](https://github.com/open-quantum-safe/liboqs-rust/pull/300): CI on Windows arm64
		 - [PR 298](https://github.com/open-quantum-safe/liboqs-rust/pull/298): fix: support compiling on Windows ARM64
		 - [PR 260](https://github.com/open-quantum-safe/liboqs-rust/pull/260): feat: Auto-allocate stack in runtime
