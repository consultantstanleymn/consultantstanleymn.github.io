# nomac: a CLI that lets AI agents test iOS apps on Linux

Author: Stanley Sujith Nelavala. Published 2026-12-03. Canonical: https://stanley-n.com/nomac-cli/ Code: https://github.com/consultantstanleymn/nomac-ios-sim (folder nomac/)
Summary: nomac is a small Rust CLI over the x86Sim iOS simulator on Linux. JSON output, fixed exit codes, safe retries, a build command with an SDK 27 check, a flow runner with junit output, and an MCP mode.

## Facts

- Version 0.3.1 (updated 2026-12-07). Tested with x86Sim 0.12.0; also works with 0.11.0 and 0.8.x. Language Rust, about 620 KB. Licence MIT.
- Install: `cargo install nomac` (crates.io), or the binary and checksum on https://github.com/consultantstanleymn/nomac-ios-sim/releases/tag/v0.3.1.
- Exit codes: 0 ok, 1 assertion, 2 usage, 3 device busy, 4 timeout, 5 setup.
- x86Sim 0.11.0, 10 runs per flow, MacBook Pro 2015, iPhone 15 Pro, iOS 27.2: 8 of 9 flows 10/10; the locale flow 7/10. Cold start (nomac up) 87 s with an AOT image, 268 s on 0.8.1.
- Earlier, on 0.8.1: a 5-step flow passed 20 of 20, median 13.8 s.
- look, status, expect 0.2 to 0.4 s on an idle machine; tap about 1 s.
- `look` for a 13-element screen: 1.5 KB, against 4.3 KB from snapshot --json.
- 69 tests (31 unit, 38 integration against a fake x86sim). MCP mode has 9 tools.

## Commands

    nomac up | down | status | doctor | settle
    nomac run BUNDLE_OR_APP [--start]
    nomac look [--all] [--hints]
    nomac do tap "Sign in" --verify
    nomac expect "Welcome" --timeout 20
    nomac shot out.png
    nomac build DIR [--entitlements FILE]
    nomac test FLOW --junit out.xml
    nomac sdk APP
    nomac mcp

## Design

- look keeps ref, role, label, value and the tap point; it drops keys, the status bar and long hints; it returns rev (a screen hash) and changed.
- do is safe to repeat: after a timeout it compares the screen signature. Changed means the action landed. Unchanged means one retry.
- Errors have a code and a hint. A stopped phone gives device_off and the hint to run nomac up. nomac up refuses to start with less than 4.5 GB free.
- build works on a throwaway copy: UIScene, ML Kit exclusion, pods, build, sign, then reads the header (sdk27 true only when the binary records SDK 27). Nine known failures are matched from the log.

## Upstream

x86Sim issue 171: all three requests are done and the issue is closed. Pull request 173 (schema and rev in the snapshot JSON) was merged the same day; the maintainer tested it on a real iPhone 17 Pro, iOS 27.2, and fixed a Fedora libopus build problem. The compact mode shipped in the team's own pull requests 174 and 175 (they hoist the most common app, pid, window and layer; home screen JSON 3,758 to 2,507 bytes), so my pull request 176 was closed as superseded. nomac uses x86Sim's rev when a build sends one and hashes the screen itself for older builds. nomac 0.2.0 asks for the compact form and falls back to the full JSON on builds that refuse it.

## Limits

ML Kit runs with `nomac build --mlkit link` on x86Sim 0.12.0 (barcode and text recognition, one run each; on 0.11.0 any call stopped the app, x86sim issue 216, fixed in 0.12.0). The linker still crashes without a flag (llvm issue 249535). No camera; microphone not working or not tested (see docs/RESULTS.md in the repo). Tested on one laptop; the 0.12.0 retest used nomac 0.2.0, then the 0.3.x binary ran the doctor, both sample builds, the keychain flows and F2, F5, F8 (single runs). Apple's licence limits its SDK to Apple-branded macOS; nomac ships no Apple files and each user is responsible. A phone needs 4 to 5 GB free. Apple's SDK and runtime are not redistributed.
