# 2026-12-15 - OQS status meeting - agenda

<span style="color: red;"> Tuesday December 15 at 12:30 PM </span> US Eastern Time / 6:30 PM Central European / 9:30 AM US Pacific Time on Zoom (https://pqca.org/calendar/)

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
		 - [PR 374](https://github.com/open-quantum-safe/tsc/pull/374): [vote] Add Rodrigo to Security Managers list
		 - [PR 373](https://github.com/open-quantum-safe/tsc/pull/373): Change Andrew Younkers' username
		 - [PR 372](https://github.com/open-quantum-safe/tsc/pull/372): Revoke access for xuganyu96
	- Open PRs: None


2. **[liboqs](https://github.com/open-quantum-safe/liboqs)**


	- Issues with activity in the last 7 days:
		 - [Issue 2775](https://github.com/open-quantum-safe/liboqs/issues/2775): SDitH L1 (portable path): strict-aliasing UB breaks sign/verify under gcc LTO (AUR default) and crashes verify at MinSizeRel
		 - [Issue 2763](https://github.com/open-quantum-safe/liboqs/issues/2763): BIKE: function pointer return-type mismatch (int vs OQS\_STATUS) triggers Clang -fsanitize=function UBSan
		 - [Issue 2758](https://github.com/open-quantum-safe/liboqs/issues/2758): Cross-implementation ML-DSA conformance corpus — invitation to use as a liboqs-side regression surface
		 - [Issue 2737](https://github.com/open-quantum-safe/liboqs/issues/2737): 0.17.0 Release
		 - [Issue 2727](https://github.com/open-quantum-safe/liboqs/issues/2727): HQC v5.1 follow-up work
		 - [Issue 2723](https://github.com/open-quantum-safe/liboqs/issues/2723): `large-stack-usage` has no definition and does not match measured stack usage
		 - [Issue 2669](https://github.com/open-quantum-safe/liboqs/issues/2669): Add `docs/algorithms` datasheets to doxygen
		 - [Issue 2632](https://github.com/open-quantum-safe/liboqs/issues/2632): [0.16.0] `ninja run-tests` cannot pass, due to style issues?
		 - [Issue 2615](https://github.com/open-quantum-safe/liboqs/issues/2615): OQS\_MINIMAL\_BUILD does not narrow within stateful signature families
		 - [Issue 2583](https://github.com/open-quantum-safe/liboqs/issues/2583): CI family usage reports (automated)
		 - [Issue 2143](https://github.com/open-quantum-safe/liboqs/issues/2143): Missing support for parameter sets that use SHA256/192 hashes from draft-fluhrer-lms-more-parm-sets  `help wanted`
		 - [Issue 2048](https://github.com/open-quantum-safe/liboqs/issues/2048): Make CBOM actually document dependencies  `enhancement` `documentation`
		 - [Issue 1408](https://github.com/open-quantum-safe/liboqs/issues/1408): Test all scripts  `help wanted` `good first issue`
	- Merges in the last 7 days:
		 - [PR 2777](https://github.com/open-quantum-safe/liboqs/pull/2777): ct\_test.sh: map algorithm names to OQS\_MINIMAL\_BUILD keys
		 - [PR 2773](https://github.com/open-quantum-safe/liboqs/pull/2773): Remove @xuganyu96 from CODEOWNERS
		 - [PR 2771](https://github.com/open-quantum-safe/liboqs/pull/2771): Update @xuganyu96 maintainer status
		 - [PR 2770](https://github.com/open-quantum-safe/liboqs/pull/2770): 0.17.0 full release
		 - [PR 2768](https://github.com/open-quantum-safe/liboqs/pull/2768): Cherry-pick d6f82b (#2757)
		 - [PR 2766](https://github.com/open-quantum-safe/liboqs/pull/2766): CBOM: record upstream libraries as dependencies of each implementation
		 - [PR 2759](https://github.com/open-quantum-safe/liboqs/pull/2759): liboqs 0.17.0 full release
		 - [PR 2757](https://github.com/open-quantum-safe/liboqs/pull/2757): Update the alg list in OQS\_ALGS\_ENABLED
		 - [PR 2744](https://github.com/open-quantum-safe/liboqs/pull/2744): Update mldsa-native to v2.1.0
		 - [PR 2743](https://github.com/open-quantum-safe/liboqs/pull/2743): Update mlkem-native to v2.1.0
		 - [PR 2741](https://github.com/open-quantum-safe/liboqs/pull/2741): Render algorithm datasheets as Doxygen pages
		 - [PR 2681](https://github.com/open-quantum-safe/liboqs/pull/2681): Add CI timing report workflow
	- Open PRs:
		 - [PR 2778](https://github.com/open-quantum-safe/liboqs/pull/2778): Preserve nanosecond units in liboqs speed reports
		 - [PR 2774](https://github.com/open-quantum-safe/liboqs/pull/2774): BIKE: return OQS\_STATUS from the KEM entry points
		 - [PR 2772](https://github.com/open-quantum-safe/liboqs/pull/2772): Warn on unmatched OQS\_MINIMAL\_BUILD identifiers
		 - [PR 2767](https://github.com/open-quantum-safe/liboqs/pull/2767): CodeQL query to detect  memset calls
		 - [PR 2753](https://github.com/open-quantum-safe/liboqs/pull/2753): Update UOV to pqov/pqov@7409e03
		 - [PR 2750](https://github.com/open-quantum-safe/liboqs/pull/2750): Open files as UTF-8 in the algorithm table generators
		 - [PR 2749](https://github.com/open-quantum-safe/liboqs/pull/2749): Add tests for scripts/update\_docs\_from\_yaml.py
		 - [PR 2748](https://github.com/open-quantum-safe/liboqs/pull/2748): SDitH: Verify AVX2 suppressions
		 - [PR 2747](https://github.com/open-quantum-safe/liboqs/pull/2747): Use git-clang-format in pre-commit githook
		 - [PR 2746](https://github.com/open-quantum-safe/liboqs/pull/2746): Add retry handling for Wycheproof network downloads
		 - [PR 2738](https://github.com/open-quantum-safe/liboqs/pull/2738): Support building with clang-cl on Windows
		 - [PR 2736](https://github.com/open-quantum-safe/liboqs/pull/2736): test: make Wycheproof CI resilient to network failures
		 - [PR 2735](https://github.com/open-quantum-safe/liboqs/pull/2735): Prepare workflows and a ruleset for a merge queue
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
		 - [PR 2565](https://github.com/open-quantum-safe/liboqs/pull/2565): scripts: map upstream Arm AES CPU flags
		 - [PR 2479](https://github.com/open-quantum-safe/liboqs/pull/2479): Add public API mutation testing CI  `help wanted`
		 - [PR 2476](https://github.com/open-quantum-safe/liboqs/pull/2476): feat(sig): add derandomized keypair generation for ML-DSA (OQS\_SIG\_keypair\_derand)
		 - [PR 2464](https://github.com/open-quantum-safe/liboqs/pull/2464): Adds ppc64le support & draft pull of new mlkem-native ppc64le backend


3. **[OQS-OpenSSL 3 provider](https://github.com/open-quantum-safe/oqs-provider)**


	- Issues with activity in the last 7 days:
		 - [Issue 895](https://github.com/open-quantum-safe/oqs-provider/issues/895): Build failure with liboqs 0.17.0  `bug`
		 - [Issue 890](https://github.com/open-quantum-safe/oqs-provider/issues/890): Ensure release-test.sh works OK
		 - [Issue 888](https://github.com/open-quantum-safe/oqs-provider/issues/888): `oqs-provider` Missing Encoders Issue
		 - [Issue 867](https://github.com/open-quantum-safe/oqs-provider/issues/867): HQC-KEM TLS groups from draft-preussmattsson-tls-hqckem  `question`
		 - [Issue 847](https://github.com/open-quantum-safe/oqs-provider/issues/847): Split out support for hybrid algorithms  `question`
	- Merges in the last 7 days:
		 - [PR 896](https://github.com/open-quantum-safe/oqs-provider/pull/896): re-introduce release pinning note [skip ci]
		 - [PR 892](https://github.com/open-quantum-safe/oqs-provider/pull/892): add hybrid algorithm disablement logic
		 - [PR 885](https://github.com/open-quantum-safe/oqs-provider/pull/885): De-duplicate the test\_sig\_kem\_pair definitions in scripts/test\_tls\_full.py so the first half of the KEM TLS interop matrix actually runs
		 - [PR 866](https://github.com/open-quantum-safe/oqs-provider/pull/866): Enforce buffer capacity checks in hybrid KEM encapsulation and decapsulation
		 - [PR 861](https://github.com/open-quantum-safe/oqs-provider/pull/861): Clear private key copies before freeing them
	- Open PRs:
		 - [PR 894](https://github.com/open-quantum-safe/oqs-provider/pull/894): Reject short classical lengths in EC hybrid KEM private keys
		 - [PR 893](https://github.com/open-quantum-safe/oqs-provider/pull/893): Fix release-test script
		 - [PR 891](https://github.com/open-quantum-safe/oqs-provider/pull/891): fix: reset all owned pointers in oqs\_sig\_dupctx() error paths
		 - [PR 889](https://github.com/open-quantum-safe/oqs-provider/pull/889): Fix UBSan function pointer type mismatch for key free callbacks
		 - [PR 886](https://github.com/open-quantum-safe/oqs-provider/pull/886): Fix uninitialized and dangling signature-buffer handling in the failure paths of test/oqs\_test\_signatures.c
		 - [PR 870](https://github.com/open-quantum-safe/oqs-provider/pull/870): std alg deprecation notice (821) [skip ci]
		 - [PR 855](https://github.com/open-quantum-safe/oqs-provider/pull/855): User-level hybrid algorithm disablement


4. **[OQS-OpenSSH](https://github.com/open-quantum-safe/openssh)**


	- Issues with activity in the last 7 days:
		 - [Issue 211](https://github.com/open-quantum-safe/openssh/issues/211): OQS-v10: kexgen.c fails with GCC 14: kex\_reset\_keys has no prototype in kex.h
		 - [Issue 210](https://github.com/open-quantum-safe/openssh/issues/210): OQS-v10: ssh-oqs.c fails with GCC 14: implicit declaration of sshkey\_clear\_pkey
		 - [Issue 202](https://github.com/open-quantum-safe/openssh/issues/202): Add crypto library backing info to ssh -Q output  `enhancement`
	- Merges in the last 7 days:
		 - [PR 213](https://github.com/open-quantum-safe/openssh/pull/213): Bugs should *not* be reported to upstream OpenSSH.
	- Open PRs:
		 - [PR 212](https://github.com/open-quantum-safe/openssh/pull/212): Fixes for sshkey\_clear\_pkey and kex\_reset\_keys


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
		 - [PR 350](https://github.com/open-quantum-safe/www/pull/350): Language wrapper releases December 12 2026
		 - [PR 349](https://github.com/open-quantum-safe/www/pull/349): Update for liboqs 0.17.0 release
	- Open PRs:
		 - [PR 351](https://github.com/open-quantum-safe/www/pull/351): Bump \_includes/liboqs from `53cad90` to `5a1a854`  `dependencies` `submodules`


9. **[liboqs-C++](https://github.com/open-quantum-safe/liboqs-cpp)**


	- Issues with activity in the last 7 days: None.
	- Merges in the last 7 days: None.
	- Open PRs:
		 - [PR 31](https://github.com/open-quantum-safe/liboqs-cpp/pull/31): Prepare liboqs-cpp 0.17.0 release
		 - [PR 30](https://github.com/open-quantum-safe/liboqs-cpp/pull/30): Add GOVERNANCE file


10. **[liboqs-Go](https://github.com/open-quantum-safe/liboqs-go)**


	- Issues with activity in the last 7 days: None.
	- Merges in the last 7 days:
		 - [PR 62](https://github.com/open-quantum-safe/liboqs-go/pull/62): Prepare release 0.17.0
	- Open PRs: None


11. **[liboqs-Java](https://github.com/open-quantum-safe/liboqs-java)**


	- Issues with activity in the last 7 days: None.
	- Merges in the last 7 days:
		 - [PR 46](https://github.com/open-quantum-safe/liboqs-java/pull/46): Update RELEASE.md, pom.xml and README.md for the 0.4.0 release
		 - [PR 45](https://github.com/open-quantum-safe/liboqs-java/pull/45): Support derandomized encapsulation and stateful signature verification (land #43 and #44)
		 - [PR 44](https://github.com/open-quantum-safe/liboqs-java/pull/44): Add stateful signature verification (XMSS, LMS)
		 - [PR 43](https://github.com/open-quantum-safe/liboqs-java/pull/43): Support derandomized encapsulation and check buffer lengths in native KEM code
		 - [PR 42](https://github.com/open-quantum-safe/liboqs-java/pull/42): Expose liboqs version, signature properties and context support; call OQS\_init
	- Open PRs: None


12. **[liboqs-js](https://github.com/open-quantum-safe/liboqs-js)**


	- Issues with activity in the last 7 days: None.
	- Merges in the last 7 days: None.
	- Open PRs:
		 - [PR 3](https://github.com/open-quantum-safe/liboqs-js/pull/3): Wipe secret buffers before freeing them (`\_OQS\_MEM\_secure\_free`)
		 - [PR 1](https://github.com/open-quantum-safe/liboqs-js/pull/1): Add GOVERNANCE file


13. **[liboqs-Python](https://github.com/open-quantum-safe/liboqs-python)**


	- Issues with activity in the last 7 days:
		 - [Issue 179](https://github.com/open-quantum-safe/liboqs-python/issues/179): Proposal: Add algovoi-bubble as cryptography-based benchmark peer
	- Merges in the last 7 days:
		 - [PR 175](https://github.com/open-quantum-safe/liboqs-python/pull/175): Show the message of MechanismNotSupportedError and MechanismNotEnabledError
		 - [PR 174](https://github.com/open-quantum-safe/liboqs-python/pull/174): Prepare 0.17.0 release
		 - [PR 173](https://github.com/open-quantum-safe/liboqs-python/pull/173): fix: make the documented Docker unit test command usable
		 - [PR 171](https://github.com/open-quantum-safe/liboqs-python/pull/171): Search lib64 when loading liboqs after installing it automatically
	- Open PRs:
		 - [PR 178](https://github.com/open-quantum-safe/liboqs-python/pull/178): Bump version to 0.17.1-dev
		 - [PR 177](https://github.com/open-quantum-safe/liboqs-python/pull/177): Wipe the old secret key when generating a new key pair
		 - [PR 176](https://github.com/open-quantum-safe/liboqs-python/pull/176): Bump pyasn1 from 0.6.4 to 0.6.5 in the pip group across 1 directory  `dependencies` `python`


14. **[liboqs-Rust](https://github.com/open-quantum-safe/liboqs-rust)**


	- Issues with activity in the last 7 days:
		 - [Issue 326](https://github.com/open-quantum-safe/liboqs-rust/issues/326): docs(oqs): update crate README and add ML-KEM and ML-DSA examples
		 - [Issue 323](https://github.com/open-quantum-safe/liboqs-rust/issues/323): Notes on a few repo layout, codegen, and crate-docs gaps
		 - [Issue 320](https://github.com/open-quantum-safe/liboqs-rust/issues/320): Release with liboqs 0.16.0: oqs 0.11.0 bundles liboqs 0.13.0, whose AVX2 ML-DSA verifier is non-conforming
	- Merges in the last 7 days:
		 - [PR 322](https://github.com/open-quantum-safe/liboqs-rust/pull/322): docs: add security policy aligned with OQS vulnerability response process
	- Open PRs:
		 - [PR 327](https://github.com/open-quantum-safe/liboqs-rust/pull/327): docs(oqs): update crate README and add ML-KEM and ML-DSA examples
		 - [PR 324](https://github.com/open-quantum-safe/liboqs-rust/pull/324): fix(sig): reject secret keys of the wrong length when signing
		 - [PR 318](https://github.com/open-quantum-safe/liboqs-rust/pull/318): fix: allow disabling the NTRU, MQOM and SNOVA algorithm families
		 - [PR 317](https://github.com/open-quantum-safe/liboqs-rust/pull/317): build(oqs-sys): add opt-in reproducible vendored builds
		 - [PR 316](https://github.com/open-quantum-safe/liboqs-rust/pull/316): fix: zeroize sensitive Rust-owned key material on drop
		 - [PR 303](https://github.com/open-quantum-safe/liboqs-rust/pull/303): chore(ci): bump the actions group across 1 directory with 2 updates  `dependencies` `github_actions`
		 - [PR 300](https://github.com/open-quantum-safe/liboqs-rust/pull/300): CI on Windows arm64
		 - [PR 298](https://github.com/open-quantum-safe/liboqs-rust/pull/298): fix: support compiling on Windows ARM64
		 - [PR 260](https://github.com/open-quantum-safe/liboqs-rust/pull/260): feat: Auto-allocate stack in runtime
