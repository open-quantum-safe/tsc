# 2026-12-01 - OQS status meeting - agenda

<span style="color: red;"> Tuesday December 01 at 12:30 PM </span> US Eastern Time / 6:30 PM Central European / 9:30 AM US Pacific Time on Zoom (https://pqca.org/calendar/)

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
		 - [PR 369](https://github.com/open-quantum-safe/tsc/pull/369): Add minutes for TSC meeting 2026-11-24
		 - [PR 368](https://github.com/open-quantum-safe/tsc/pull/368): Add agenda for TSC Meeting 24/11/2026
		 - [PR 367](https://github.com/open-quantum-safe/tsc/pull/367): Add Owen Waldron to OQS teams
	- Open PRs: None


2. **[liboqs](https://github.com/open-quantum-safe/liboqs)**


	- Issues with activity in the last 7 days:
		 - [Issue 2737](https://github.com/open-quantum-safe/liboqs/issues/2737): 0.17.0 Release
		 - [Issue 2733](https://github.com/open-quantum-safe/liboqs/issues/2733): Proposal: QNX 8.0 x86\_64 (qcc) as a Tier 3 platform
		 - [Issue 2697](https://github.com/open-quantum-safe/liboqs/issues/2697): libjade upstream repo change
		 - [Issue 2678](https://github.com/open-quantum-safe/liboqs/issues/2678): Review upstream maintenance status
		 - [Issue 2670](https://github.com/open-quantum-safe/liboqs/issues/2670): Update HQC to 2026-10-12 version
		 - [Issue 2662](https://github.com/open-quantum-safe/liboqs/issues/2662): Restrict admins overruling push limitations
		 - [Issue 2583](https://github.com/open-quantum-safe/liboqs/issues/2583): CI family usage reports (automated)
		 - [Issue 2495](https://github.com/open-quantum-safe/liboqs/issues/2495): Make Wycheproof CI (network) failure resistant  `help wanted`
		 - [Issue 2481](https://github.com/open-quantum-safe/liboqs/issues/2481): Add x86-optimized HQC  `enhancement`
		 - [Issue 1408](https://github.com/open-quantum-safe/liboqs/issues/1408): Test all scripts  `help wanted` `good first issue`
	- Merges in the last 7 days:
		 - [PR 2745](https://github.com/open-quantum-safe/liboqs/pull/2745): 0.17 release housekeeping chores
		 - [PR 2732](https://github.com/open-quantum-safe/liboqs/pull/2732): Add valgrind CT false positives for FAEST
		 - [PR 2722](https://github.com/open-quantum-safe/liboqs/pull/2722): Include new batch declarations of support
		 - [PR 2716](https://github.com/open-quantum-safe/liboqs/pull/2716): Fix weekly `ct-test` memsan job errors
		 - [PR 2714](https://github.com/open-quantum-safe/liboqs/pull/2714): Remove libjade support
		 - [PR 2711](https://github.com/open-quantum-safe/liboqs/pull/2711): New upstream import of SQIsign, reduces number of imported files.
		 - [PR 2692](https://github.com/open-quantum-safe/liboqs/pull/2692): Update HQC to v5.1.0  `enhancement`
		 - [PR 2649](https://github.com/open-quantum-safe/liboqs/pull/2649): Switch astyle to clang-format for code formatting
	- Open PRs:
		 - [PR 2750](https://github.com/open-quantum-safe/liboqs/pull/2750): Open files as UTF-8 in the algorithm table generators
		 - [PR 2749](https://github.com/open-quantum-safe/liboqs/pull/2749): Add tests for scripts/update\_docs\_from\_yaml.py
		 - [PR 2748](https://github.com/open-quantum-safe/liboqs/pull/2748): SDitH: Verify AVX2 suppressions
		 - [PR 2747](https://github.com/open-quantum-safe/liboqs/pull/2747): Use git-clang-format in pre-commit githook
		 - [PR 2746](https://github.com/open-quantum-safe/liboqs/pull/2746): Add retry handling for Wycheproof network downloads
		 - [PR 2744](https://github.com/open-quantum-safe/liboqs/pull/2744): Update mldsa-native to v2.1.0
		 - [PR 2743](https://github.com/open-quantum-safe/liboqs/pull/2743): Update mlkem-native to v2.1.0
		 - [PR 2741](https://github.com/open-quantum-safe/liboqs/pull/2741): Render algorithm datasheets as Doxygen pages
		 - [PR 2740](https://github.com/open-quantum-safe/liboqs/pull/2740): Bump the github-actions group with 4 updates  `dependencies` `github_actions`
		 - [PR 2739](https://github.com/open-quantum-safe/liboqs/pull/2739): Bump the pip group across 2 directories with 1 update  `dependencies` `python`
		 - [PR 2738](https://github.com/open-quantum-safe/liboqs/pull/2738): Support building with clang-cl on Windows
		 - [PR 2736](https://github.com/open-quantum-safe/liboqs/pull/2736): test: make Wycheproof CI resilient to network failures
		 - [PR 2735](https://github.com/open-quantum-safe/liboqs/pull/2735): Prepare workflows and a ruleset for a merge queue
		 - [PR 2734](https://github.com/open-quantum-safe/liboqs/pull/2734): Update rulesets directory to match the live rulesets
		 - [PR 2730](https://github.com/open-quantum-safe/liboqs/pull/2730): Record the source revision in out-of-tree test builds
		 - [PR 2729](https://github.com/open-quantum-safe/liboqs/pull/2729): Fix pkg-config dependencies when OpenSSL is loaded with dlopen
		 - [PR 2728](https://github.com/open-quantum-safe/liboqs/pull/2728): Only fetch OpenSSL primitives selected at build time
		 - [PR 2726](https://github.com/open-quantum-safe/liboqs/pull/2726): fuzz: Extend signature verification coverage for context inputs
		 - [PR 2724](https://github.com/open-quantum-safe/liboqs/pull/2724): Add stack usage measurement tooling (stack painting) and document its use
		 - [PR 2720](https://github.com/open-quantum-safe/liboqs/pull/2720): Test consumers of relocated liboqs installations
		 - [PR 2719](https://github.com/open-quantum-safe/liboqs/pull/2719): Fuzz KEM encapsulation with mutated public keys
		 - [PR 2718](https://github.com/open-quantum-safe/liboqs/pull/2718): Make Wycheproof vector downloads resilient
		 - [PR 2717](https://github.com/open-quantum-safe/liboqs/pull/2717): Fix unary minus C4146 error when using /sdl
		 - [PR 2710](https://github.com/open-quantum-safe/liboqs/pull/2710): Fuzz KEM encapsulation with mutated public keys
		 - [PR 2707](https://github.com/open-quantum-safe/liboqs/pull/2707): vectors\_sig: run sigVer\_ext for SLH-DSA in builds without ML-DSA
		 - [PR 2706](https://github.com/open-quantum-safe/liboqs/pull/2706): Run SLH-DSA ACVP vectors for SHA2-512/224 and SHA2-512/256 pre-hash
		 - [PR 2699](https://github.com/open-quantum-safe/liboqs/pull/2699): Apply Hardened Default Compiler Options
		 - [PR 2694](https://github.com/open-quantum-safe/liboqs/pull/2694): Refactor OQS\_*\_set\_callbacks instead of C\_OR\_NI\_OR\_ARM macros
		 - [PR 2689](https://github.com/open-quantum-safe/liboqs/pull/2689): Amend to #2536: Fix SHA3 first-use dispatch race
		 - [PR 2685](https://github.com/open-quantum-safe/liboqs/pull/2685): fix(qruov): migrate importer to official integration upstream
		 - [PR 2681](https://github.com/open-quantum-safe/liboqs/pull/2681): Add CI timing report workflow
		 - [PR 2680](https://github.com/open-quantum-safe/liboqs/pull/2680): CI: create issue for failed weekly tests
		 - [PR 2671](https://github.com/open-quantum-safe/liboqs/pull/2671): Document buffer requirements for OQS\_SIG\_STFL\_alg\_lms\_sign  `documentation`
		 - [PR 2666](https://github.com/open-quantum-safe/liboqs/pull/2666): CI: code coverage rework
		 - [PR 2665](https://github.com/open-quantum-safe/liboqs/pull/2665): Let ML-DSA Wycheproof verify vectors reach the library with wrong lengths
		 - [PR 2625](https://github.com/open-quantum-safe/liboqs/pull/2625): SLH-DSA SHA2: ~4–5× sign/verify speedup
		 - [PR 2624](https://github.com/open-quantum-safe/liboqs/pull/2624): Add RISC-V RVV (rv64gcv) implementation for ML-KEM
		 - [PR 2620](https://github.com/open-quantum-safe/liboqs/pull/2620): xmss: fail closed on partial lock tuple (like LMS)
		 - [PR 2616](https://github.com/open-quantum-safe/liboqs/pull/2616): Add a fuzz harness for the signature verification path
		 - [PR 2604](https://github.com/open-quantum-safe/liboqs/pull/2604): feat: Improve fuzzing build logic and LMS header lookup (#2602)
		 - [PR 2596](https://github.com/open-quantum-safe/liboqs/pull/2596): check signature length in xmssmt\_core\_sign\_open
		 - [PR 2591](https://github.com/open-quantum-safe/liboqs/pull/2591): Add tests for scripts/parse\_liboqs\_speed.py
		 - [PR 2565](https://github.com/open-quantum-safe/liboqs/pull/2565): scripts: map upstream Arm AES CPU flags
		 - [PR 2539](https://github.com/open-quantum-safe/liboqs/pull/2539): Vary the signature length in the stateful-signature fuzz harnesses
		 - [PR 2536](https://github.com/open-quantum-safe/liboqs/pull/2536): Fix SHA3 first-use dispatch race
		 - [PR 2479](https://github.com/open-quantum-safe/liboqs/pull/2479): Add public API mutation testing CI  `help wanted`
		 - [PR 2476](https://github.com/open-quantum-safe/liboqs/pull/2476): feat(sig): add derandomized keypair generation for ML-DSA (OQS\_SIG\_keypair\_derand)
		 - [PR 2464](https://github.com/open-quantum-safe/liboqs/pull/2464): Adds ppc64le support & draft pull of new mlkem-native ppc64le backend


3. **[OQS-OpenSSL 3 provider](https://github.com/open-quantum-safe/oqs-provider)**


	- Issues with activity in the last 7 days:
		 - [Issue 882](https://github.com/open-quantum-safe/oqs-provider/issues/882): HQC update
		 - [Issue 804](https://github.com/open-quantum-safe/oqs-provider/issues/804): Build deprecation warnings OpenSSL 4.1.0  `bug` `good first issue`
	- Merges in the last 7 days:
		 - [PR 884](https://github.com/open-quantum-safe/oqs-provider/pull/884): update HQC code points and update RELEASE text
		 - [PR 819](https://github.com/open-quantum-safe/oqs-provider/pull/819): fix: use OpenSSL 4.1 ASN.1 APIs
	- Open PRs:
		 - [PR 870](https://github.com/open-quantum-safe/oqs-provider/pull/870): std alg deprecation notice (821) [skip ci]
		 - [PR 866](https://github.com/open-quantum-safe/oqs-provider/pull/866): Enforce buffer capacity checks in hybrid KEM encapsulation and decapsulation
		 - [PR 861](https://github.com/open-quantum-safe/oqs-provider/pull/861): Clear private key copies before freeing them
		 - [PR 855](https://github.com/open-quantum-safe/oqs-provider/pull/855): User-level hybrid algorithm disablement


4. **[OQS-OpenSSH](https://github.com/open-quantum-safe/openssh)**


	- Issues with activity in the last 7 days: None.
	- Merges in the last 7 days: None.
	- Open PRs: None


5. **[OQS-BoringSSL](https://github.com/open-quantum-safe/boringssl)**


	- Issues with activity in the last 7 days: None.
	- Merges in the last 7 days: None.
	- Open PRs: None


6. **[oqs-demos](https://github.com/open-quantum-safe/oqs-demos)**


	- Issues with activity in the last 7 days:
		 - [Issue 408](https://github.com/open-quantum-safe/oqs-demos/issues/408): Coordinate revival of unmaintained demos
	- Merges in the last 7 days: None.
	- Open PRs:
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
	- Merges in the last 7 days: None.
	- Open PRs:
		 - [PR 348](https://github.com/open-quantum-safe/www/pull/348): Add Polaris ID to external users


9. **[liboqs-C++](https://github.com/open-quantum-safe/liboqs-cpp)**


	- Issues with activity in the last 7 days: None.
	- Merges in the last 7 days: None.
	- Open PRs:
		 - [PR 30](https://github.com/open-quantum-safe/liboqs-cpp/pull/30): Add GOVERNANCE file


10. **[liboqs-Go](https://github.com/open-quantum-safe/liboqs-go)**


	- Issues with activity in the last 7 days: None.
	- Merges in the last 7 days: None.
	- Open PRs:
		 - [PR 57](https://github.com/open-quantum-safe/liboqs-go/pull/57): Add GOVERNANCE.md file


11. **[liboqs-Java](https://github.com/open-quantum-safe/liboqs-java)**


	- Issues with activity in the last 7 days: None.
	- Merges in the last 7 days: None.
	- Open PRs: None


12. **[liboqs-js](https://github.com/open-quantum-safe/liboqs-js)**


	- Issues with activity in the last 7 days: None.
	- Merges in the last 7 days: None.
	- Open PRs:
		 - [PR 1](https://github.com/open-quantum-safe/liboqs-js/pull/1): Add GOVERNANCE file


13. **[liboqs-Python](https://github.com/open-quantum-safe/liboqs-python)**


	- Issues with activity in the last 7 days: None.
	- Merges in the last 7 days: None.
	- Open PRs:
		 - [PR 164](https://github.com/open-quantum-safe/liboqs-python/pull/164): Add GOVERNANCE file


14. **[liboqs-Rust](https://github.com/open-quantum-safe/liboqs-rust)**


	- Issues with activity in the last 7 days:
		 - [Issue 323](https://github.com/open-quantum-safe/liboqs-rust/issues/323): Notes on a few repo layout, codegen, and crate-docs gaps
		 - [Issue 320](https://github.com/open-quantum-safe/liboqs-rust/issues/320): Release with liboqs 0.16.0: oqs 0.11.0 bundles liboqs 0.13.0, whose AVX2 ML-DSA verifier is non-conforming
	- Merges in the last 7 days: None.
	- Open PRs:
		 - [PR 322](https://github.com/open-quantum-safe/liboqs-rust/pull/322): docs: add security policy aligned with OQS vulnerability response process
		 - [PR 321](https://github.com/open-quantum-safe/liboqs-rust/pull/321): test: add ML-DSA Wycheproof verification regressions
		 - [PR 318](https://github.com/open-quantum-safe/liboqs-rust/pull/318): fix: allow disabling the NTRU, MQOM and SNOVA algorithm families
		 - [PR 317](https://github.com/open-quantum-safe/liboqs-rust/pull/317): build(oqs-sys): add opt-in reproducible vendored builds
		 - [PR 316](https://github.com/open-quantum-safe/liboqs-rust/pull/316): fix: zeroize sensitive Rust-owned key material on drop
		 - [PR 303](https://github.com/open-quantum-safe/liboqs-rust/pull/303): chore(ci): bump the actions group across 1 directory with 2 updates  `dependencies` `github_actions`
		 - [PR 300](https://github.com/open-quantum-safe/liboqs-rust/pull/300): CI on Windows arm64
		 - [PR 298](https://github.com/open-quantum-safe/liboqs-rust/pull/298): fix: support compiling on Windows ARM64
		 - [PR 260](https://github.com/open-quantum-safe/liboqs-rust/pull/260): feat: Auto-allocate stack in runtime
