# nomac: a CLI that lets AI agents test iOS apps on Linux

Author: Stanley Sujith Nelavala. Published 2026-12-03. Canonical: https://stanley-n.com/nomac-cli/ Code: https://github.com/consultantstanleymn/nomac-ios-sim (folder nomac/)
Summary: nomac is a small Rust CLI over the x86Sim iOS simulator on Linux. JSON output, fixed exit codes, safe retries, a build command with an SDK 27 check, a flow runner with junit output, and an MCP mode.

## Facts

- Language Rust, one dependency, about 540 KB. Licence MIT.
- Exit codes: 0 ok, 1 assertion, 2 usage, 3 device busy, 4 timeout, 5 setup.
- 5-step flow: 20 of 20 passed, median 13.8 s (13.4 to 15.6 s), MacBook Pro 2015, iPhone 15 Pro, iOS 27.2.
- look, status, expect 0.2 to 0.4 s on an idle machine; tap about 1 s.
- `look` for a 13-element screen: 1.5 KB, against 4.3 KB from snapshot --json.
- 27 tests (13 unit, 14 integration against a fake x86sim).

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

x86Sim issue 171: all three requests are done and the issue is closed. Pull request 173 (schema and rev in the snapshot JSON) was merged the same day; the maintainer tested it on a real iPhone 17 Pro, iOS 27.2, and fixed a Fedora libopus build problem. The compact mode shipped in the team's own pull requests 174 and 175 (they hoist the most common app, pid, window and layer; home screen JSON 3,758 to 2,507 bytes), so my pull request 176 was closed as superseded. nomac uses x86Sim's rev when a build sends one and hashes the screen itself for older builds. The x86Sim 0.8.1 on this laptop predates these changes.

## Limits

No microphone, camera or ML Kit. x86Sim 0.8.1 is young. A phone needs 4 to 5 GB free. Apple's SDK and runtime are not redistributed.
