# Changelog - [git-statuses](https://github.com/bircni/git-statuses)

All notable changes to this project will be documented in this file. See [conventional commits](https://www.conventionalcommits.org/) for commit guidelines.

## [1.1.0](https://github.com/bircni/git-statuses/compare/1.0.0..1.1.0) - 2026-12-15

### Features

- **(cli)** add --stashed filter to show repositories with stashes ([#63](https://github.com/bircni/git-statuses/issues/63)) - ([e417fcc](https://github.com/bircni/git-statuses/commit/e417fccccd18027acc6a1a758dbdeec6f6e24a52)) - bircni

## [1.0.0](https://github.com/bircni/git-statuses/compare/0.8.2..1.0.0) - 2026-10-18

### Bug Fixes

- **(gitinfo)** [**breaking**] resolve the upstream the same way for both columns ([#57](https://github.com/bircni/git-statuses/issues/57)) - ([f1b8e08](https://github.com/bircni/git-statuses/commit/f1b8e08a7e247af55a5d0f3dbcbe2ae4f302d6fd)) - bircni
- **(util)** [**breaking**] send diagnostics to stderr so stdout carries only the report - ([0550bc1](https://github.com/bircni/git-statuses/commit/0550bc14e19fb5d8ee5b4ff29b69e138d9156976)) - bircni
-  [**breaking**]correct several reported values and make the test suite hermetic - ([298f0a7](https://github.com/bircni/git-statuses/commit/298f0a7fedabd813fbcdd5b1f20741ed2809e836)) - bircni

### Continuous Integration

- Potential fix for code scanning alert no. 11: Workflow does not contain permissions ([#59](https://github.com/bircni/git-statuses/issues/59)) - ([7a01fd8](https://github.com/bircni/git-statuses/commit/7a01fd82def69c7af289459cbc96d66fb62e2ab2)) - bircni
- lower the coverage gate to 90% - ([e328e03](https://github.com/bircni/git-statuses/commit/e328e03b3e91915b9519804150c2edbc7b7e8614)) - bircni
- pin third-party actions and restrict workflow permissions - ([2b4f289](https://github.com/bircni/git-statuses/commit/2b4f2894906b361b172e271f2b241dc933d96828)) - bircni

### Documentation

- **(readme)** document Homebrew and refresh the usage and output sections - ([c5a1a06](https://github.com/bircni/git-statuses/commit/c5a1a067352ac7ead13117076a6208216a89ffdd)) - bircni

### Features

- **(cli)** [**breaking**] exit non-zero when repositories could not be processed - ([76d4288](https://github.com/bircni/git-statuses/commit/76d4288dbaee1ff05ec3b6560929b64cb145c9e6)) - bircni
- **(release)** publish a Homebrew formula to bircni/homebrew-tap - ([77a647c](https://github.com/bircni/git-statuses/commit/77a647cc216e279a1a089eb13aa89a8e216e7eb1)) - bircni

### Miscellaneous Chores

- **(deps)** update dependencies to latest ([#55](https://github.com/bircni/git-statuses/issues/55)) - ([9a32d4e](https://github.com/bircni/git-statuses/commit/9a32d4e486bd0f9ad781b19631862debeb16a520)) - bircni
- **(deps)** [**breaking**] update dependencies and require the latest stable Rust - ([41e9a7d](https://github.com/bircni/git-statuses/commit/41e9a7db5eb9d1c3724f2aeb96c1e39eb29653a5)) - bircni

### Refactoring

- **(gitinfo)** rename fetch_origin and drop unused Deserialize derives - ([f7d8b47](https://github.com/bircni/git-statuses/commit/f7d8b47364a1b26a0cbf6190178848e92aa8e466)) - bircni
- **(scan)** move repository discovery out of the cli module ([#58](https://github.com/bircni/git-statuses/issues/58)) - ([7cd5af3](https://github.com/bircni/git-statuses/commit/7cd5af3791096e9f71770508fbdd335c7cd51fc8)) - bircni
- remove redundant per-repository work and make output testable ([#56](https://github.com/bircni/git-statuses/issues/56)) - ([a4052bb](https://github.com/bircni/git-statuses/commit/a4052bb1a0c5af96028581de47cecf8501a3b251)) - bircni

## [0.8.2](https://github.com/bircni/git-statuses/compare/0.8.1..0.8.2) - 2026-07-14

### Bug Fixes

- **(cli)** return a deterministic order from find_repositories - ([3187810](https://github.com/bircni/git-statuses/commit/3187810e342213679b7b4e66685a296ede021cdf)) - bircni
- **(cli)** treat every negative depth as unlimited - ([6a490df](https://github.com/bircni/git-statuses/commit/6a490dfc73dd5b37856827dcc59d2d00bb9f7efe)) - bircni
- **(cli)** prune git directories from the scan instead of substring matching - ([575a100](https://github.com/bircni/git-statuses/commit/575a10044fe1f305cd4d75467f4b4a04a636dbfb)) - bircni
- **(gitinfo)** make fetch and fast-forward best-effort and report post-merge state - ([11e0b28](https://github.com/bircni/git-statuses/commit/11e0b28b6df7004b9e98947c9122d379889bd5c8)) - bircni
- **(gitinfo)** parse the repository name out of the remote URL correctly - ([7823fc5](https://github.com/bircni/git-statuses/commit/7823fc5a271be71711adb6f26219f2b7bc785031)) - bircni
- **(gitinfo)** show the directory name when the scan root is the repository itself - ([4d9b0b8](https://github.com/bircni/git-statuses/commit/4d9b0b8b5903247b5e0e8c4de2de0f14edfeb446)) - bircni
- **(gitinfo)** count typechanged files as changes - ([5235a7f](https://github.com/bircni/git-statuses/commit/5235a7fb99220c11b4434ccf433c0124f672bf76)) - bircni
- **(printer)** apply --non-clean to the JSON output as well - ([352c538](https://github.com/bircni/git-statuses/commit/352c538bc99902d8e87ef883df2b522535a01843)) - bircni

### Continuous Integration

- ship a native arm64 macOS binary ([#53](https://github.com/bircni/git-statuses/issues/53)) - ([01f8e4a](https://github.com/bircni/git-statuses/commit/01f8e4aafa1d0e71916470eddd87e1df276b373e)) - bircni

### Tests

- cover the entry point and raise the coverage gate to 95% - ([1d384c7](https://github.com/bircni/git-statuses/commit/1d384c7515f8bee3b8704b880487a2696daf129d)) - bircni

### Build

- **(deps)** update dependencies ([#52](https://github.com/bircni/git-statuses/issues/52)) - ([e10fefe](https://github.com/bircni/git-statuses/commit/e10fefe02f1806971b03b67b73c54010b86e52c3)) - bircni

## [0.8.1](https://github.com/bircni/git-statuses/compare/0.8.0..0.8.1) - 2026-04-11

### Tests

- Add GitHub Actions workflow for coverage and enhance test cases - ([a6d31f8](https://github.com/bircni/git-statuses/commit/a6d31f82688ac91b2850aab65094b213fef792fd)) - Nicolas

### Build

- **(deps)** update dependencies - ([c2a9cc5](https://github.com/bircni/git-statuses/commit/c2a9cc59decb2b6bff82851dd3f9eaf5950792eb)) - Nicolas

## [0.8.0](https://github.com/bircni/git-statuses/compare/0.7.0..0.8.0) - 2025-12-31

### Features

- **(worktree)** Enhance Git worktree detection and representation in the CLI - ([421f0b3](https://github.com/bircni/git-statuses/commit/421f0b3c510643c0e38225caa1c58cef18618389)) - Nicolas
- Add fast-forward functionality ([#45](https://github.com/bircni/git-statuses/issues/45)) - ([2d12939](https://github.com/bircni/git-statuses/commit/2d12939814935e7db50014b89c74b83721863193)) - Alexandre Veyrenc
- Remove interactive mode - ([059a9c6](https://github.com/bircni/git-statuses/commit/059a9c635010f39c66b3b883dbe6754256a51d22)) - Nicolas

### Build

- **(deps)** Update dependencies - ([35853cf](https://github.com/bircni/git-statuses/commit/35853cfa2c813384fa6201b980d6504e64157f4c)) - Nicolas

## [0.7.0](https://github.com/bircni/git-statuses/compare/0.6.2..0.7.0) - 2025-11-15

### Features

- enhance remote handling by using different remote names and adding tests for remote URL retrieval - ([8b79dc4](https://github.com/bircni/git-statuses/commit/8b79dc4cb506fcaa3d0d2a77a9c73041c2a442a9)) - Nicolas

### Tests

- Add Smoketest with time measurement - ([a3b5419](https://github.com/bircni/git-statuses/commit/a3b54196d054ebb14cd55a165fca4ba252419a73)) - Nicolas

### Build

- **(deps)** update dependencies - ([5fdae40](https://github.com/bircni/git-statuses/commit/5fdae40a7245a86e93fe2c129870c9619685def3)) - Nicolas

## [0.6.2](https://github.com/bircni/git-statuses/compare/0.6.1..0.6.2) - 2025-10-03

### Bug Fixes

- display relative repo path instead of repo name - ([df1bae7](https://github.com/bircni/git-statuses/commit/df1bae753fd0361ec4ff49ea23257e7bb623572b)) - casperklein

## [0.6.1](https://github.com/bircni/git-statuses/compare/0.6.0..0.6.1) - 2025-09-02

### Bug Fixes

- improve branch name retrieval logic for detached HEAD case to display N/A instead - ([a513503](https://github.com/bircni/git-statuses/commit/a513503ab7a5ae551db377007d692a7d3c5718bc)) - Nicolas

### Continuous Integration

- update cargo-shear action and add cargo-deny action - ([70b6556](https://github.com/bircni/git-statuses/commit/70b65566e6c33de3aeefd554cf9b3b1c3012e664)) - Nicolas
- create separate publish_checks workflow - ([dcc75a3](https://github.com/bircni/git-statuses/commit/dcc75a39fce70c7edfe690331f901d0901b02bd7)) - Nicolas

### Documentation

- add download badge - ([b511ab4](https://github.com/bircni/git-statuses/commit/b511ab4a8e2d1fb3487a91813ec8a7524a1c126c)) - Nicolas

## [0.6.0](https://github.com/bircni/git-statuses/compare/0.5.1..0.6.0) - 2025-08-31

### Bug Fixes

- **(tests)** simplify repository initialization and file operations - ([ada455e](https://github.com/bircni/git-statuses/commit/ada455e68033b192eb3410a0f6bdad3356e76bd7)) - Nicolas

### Features

- add json output - ([880c116](https://github.com/bircni/git-statuses/commit/880c116c9b16a66d672fa00a0279dde8eeca666d)) - Nicolas

### Build

- **(deps)** update clap - ([b1c9238](https://github.com/bircni/git-statuses/commit/b1c9238be49fd2390119fa27d80793de307f7bab)) - Nicolas

## [0.5.1](https://github.com/bircni/git-statuses/compare/0.5.0..0.5.1) - 2025-07-21

### Bug Fixes

- remove unused crates - ([7a0831d](https://github.com/bircni/git-statuses/commit/7a0831d1f90131a68cbc23264b4cff33b1e804b4)) - Nicolas

### Documentation

- update README documentation - ([ebfa500](https://github.com/bircni/git-statuses/commit/ebfa5008495b82cfa28805334f18895dba1bf780)) - Nicolas

### Features

- **(interactive)** add an interactive mode for repos ([#30](https://github.com/bircni/git-statuses/issues/30)) - ([4713543](https://github.com/bircni/git-statuses/commit/47135430888ba26f54cf11c4056cb642b9830346)) - Nicolas

### Tests

- fix errors - ([b5e97b5](https://github.com/bircni/git-statuses/commit/b5e97b5a50b5c0a038c37b95e50eb743a801e23f)) - Nicolas

## [0.5.0](https://github.com/bircni/git-statuses/compare/0.4.1..0.5.0) - 2025-07-14

### Features

- add Unpushed Status - ([b0171ac](https://github.com/bircni/git-statuses/commit/b0171ac715b26b30a3069cc482d4d18bf551c8df)) - Nicolas
- Implement stash detection and local-only branch indicators - ([8ae2655](https://github.com/bircni/git-statuses/commit/8ae2655edda39cad056747790af22907be79b56c)) - Nicolas

### Tests

- Add comprehensive test coverage for critical paths and edge cases - ([c9bc0ea](https://github.com/bircni/git-statuses/commit/c9bc0eae4ca42176041f84d0900aabc6a462e3a6)) - Nicolas

## [0.4.1](https://github.com/bircni/git-statuses/compare/0.4.0..0.4.1) - 2025-07-10

### Features

- add the ability to generate shell completions - ([c370b5e](https://github.com/bircni/git-statuses/commit/c370b5e0c5fd2696aaa84fa3b6a9e8d5ef6a0995)) - Fotis Gimian
- add option to only show non clean repositories - ([9c989c0](https://github.com/bircni/git-statuses/commit/9c989c0b8b3b94549339b5256cdc28d7b6b8f50a)) - Nicolas
- add option to generate a report directly from a repository - ([a8406c3](https://github.com/bircni/git-statuses/commit/a8406c3acebd45aad8d42244495175dfd00cfa97)) - Nicolas
- add option to show the path to the repository - ([3993a7e](https://github.com/bircni/git-statuses/commit/3993a7eb7d5d549a94d32efe60c81a4cc05cf81e)) - Nicolas

## [0.4.0](https://github.com/bircni/git-statuses/compare/0.3.1..0.4.0) - 2025-07-08

### Documentation

- update README with new command-line options and improve example image - ([66ad81a](https://github.com/bircni/git-statuses/commit/66ad81a737652b95a2fad6095a57cecf3501d7d8)) - Nicolas

### Features

- add the ability to use a condensed layout ([#10](https://github.com/bircni/git-statuses/issues/10)) - ([1c626ca](https://github.com/bircni/git-statuses/commit/1c626ca0b423b45ffbe6db05df4fb630f1f3d843)) - Nicolas
- add subdir option to CLI and RepoInfo, enhance repository path handling - ([ffaa6fb](https://github.com/bircni/git-statuses/commit/ffaa6fbbfdff468a11c49c5c5ff0aba9f7f67d27)) - Nicolas
- implement RepoStatus handling, enhance repository status display - ([9de728d](https://github.com/bircni/git-statuses/commit/9de728d99d2f0fc76d115d0a632d9e2bdf27239b)) - Nicolas

### Tests

- set git config ([#8](https://github.com/bircni/git-statuses/issues/8)) - ([e0b03ca](https://github.com/bircni/git-statuses/commit/e0b03ca9677759b803970280c8840a44da0df8d8)) - Guilhem Saurel
- enhance gitinfo tests for invalid HEAD and add printer tests - ([ae99e66](https://github.com/bircni/git-statuses/commit/ae99e66846752dcf7f28a71b13e360bd6d2e57d1)) - Nicolas

## [0.3.1](https://github.com/bircni/git-statuses/compare/0.3.0..0.3.1) - 2025-07-06

### Bug Fixes

- depth is not a bool ([#5](https://github.com/bircni/git-statuses/issues/5)) - ([63f8d96](https://github.com/bircni/git-statuses/commit/63f8d9625feab551de4f7baf3e327b06f79b219f)) - Guilhem Saurel

### Documentation

- update minimal rust version in README ([#6](https://github.com/bircni/git-statuses/issues/6)) - ([0789d45](https://github.com/bircni/git-statuses/commit/0789d450554b7d5f30a38033f0b3a1640a68929d)) - Guilhem Saurel

## [0.3.0](https://github.com/bircni/git-statuses/compare/0.2.1..0.3.0) - 2025-07-05

### Bug Fixes

- fetch option to not destroy the whole process on failure - ([fe2c166](https://github.com/bircni/git-statuses/commit/fe2c166f74ccdb20bae0f8e146750017bcfe7f30)) - Nicolas
- update summary function to include failed repositories count - ([16a7f1e](https://github.com/bircni/git-statuses/commit/16a7f1ef8d7c4649154b1fbc78b094d60c57e307)) - Nicolas

### Documentation

- enhance documentation for RepoInfo constructor and utility functions - ([ae9f440](https://github.com/bircni/git-statuses/commit/ae9f44095dca59531abfa9bdc4257236acc026d9)) - Nicolas

### Features

- add a legend to explain the styles & enhance the printing output styling - ([5e1036d](https://github.com/bircni/git-statuses/commit/5e1036dd306066fad8ac5ab863ba01994935a985)) - Nicolas

## [0.2.1](https://github.com/bircni/git-statuses/compare/0.2.0..0.2.1) - 2025-07-05

### Bug Fixes

- repository url was set to a wrong repo - ([68a02da](https://github.com/bircni/git-statuses/commit/68a02da391d0edc42fcd81eaca3204c137b03cc3)) - Nicolas
- README example image - ([a5d4da9](https://github.com/bircni/git-statuses/commit/a5d4da9c41842d81a232abe94ce99c6d4bb8a745)) - Nicolas

## [0.2.0](https://github.com/bircni/git-statuses/compare/0.1.0..0.2.0) - 2025-07-05

### Bug Fixes

- update fetch_origin documentation to English - ([6dffc1c](https://github.com/bircni/git-statuses/commit/6dffc1c7e1829a7d68ea527ea89915f34ad421d9)) - Nicolas

### Documentation

- add image as example - ([2368975](https://github.com/bircni/git-statuses/commit/2368975b09f133c18299b09137e21147c709f2c2)) - Nicolas

### Features

- add fetch option to CLI - ([ab89ee2](https://github.com/bircni/git-statuses/commit/ab89ee2247483002cbf137cca5f3c94835fa6941)) - Nicolas

### Linting

- collapse if let Statements (Rust > 1.88) - ([8bc32d1](https://github.com/bircni/git-statuses/commit/8bc32d1bd47d2a9e48f1408a9137213bae925912)) - Nicolas

### Tests

- update test-files to match new cli options - ([1e31aed](https://github.com/bircni/git-statuses/commit/1e31aed7984ab8a2a9118138d6a1511e060e1e30)) - Nicolas

### Build

- enable correct deployments - ([462c9ae](https://github.com/bircni/git-statuses/commit/462c9ae71c957b72ec276a45a0f84cb653c7b047)) - Nicolas

## [0.1.0](https://github.com/bircni/git-statuses/compare/0.0.1..0.1.0) - 2025-07-04

### Features

- enhancements - ([c780e10](https://github.com/bircni/git-statuses/commit/c780e1031ef1c0f577f46a2f2470e1e91e0412ca)) - Nicolas

## [0.0.1] - 2025-07-04
