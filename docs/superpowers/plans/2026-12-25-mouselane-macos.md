# MouseLane for macOS · Implementation plan

This is the original plan for specification v0.3. The checkboxes reflect the planning stage. For the current app, see the [installation guide](../../installation.md).

> Work in order and check off each step once verified. When working with Superpowers, use `superpowers:executing-plans` or `superpowers:subagent-driven-development`.

**Goal**

Share one mouse and keyboard between two Macs on a local network using the same app on each Mac. Measure the added latency and provide a local recovery path.

**Architecture**

Keep routing, sessions, and transport separate from physical mouse and keyboard access. Test both ends of the connection with simulated input first. AppKit then connects those components to the menu bar, system permissions, and Core Graphics in one process per Mac.

**Technology**

Swift, Swift Package Manager, AppKit, Core Graphics, Network.framework, CryptoKit, and XCTest.

**References**

[Specification v0.3 and criteria G1–G12 and P1–P8](../specs/2026-12-25-mouselane-macos.md). The [logo and icons](../../brand/README.md) were available when this plan was written. App integration and testing on two Macs were still ahead.

## Shared constraints

- Initially target macOS 13 or later with one universal app for Apple silicon and Intel.
- Distribute one `MouseLane.app` in one DMG. Require no external server, extra runtime, or separate background service.
- Keep the mouse and keyboard on the same destination. Forward input only over the local network while the pointer is on B and both Macs have approved. Never store keystrokes or share images, audio, clipboard contents, or files.
- Use system controls and typography and follow macOS light and dark appearance. The original plan specified Indonesian text. The shipping app uses English.
- Require new consent for every session. Save only the selected side.
- Preserve local control on failure. Wait for both approvals before installing input filters or forwarding input.
- Switch automatically on all four sides without a button, delay, or extra push. Prepare the input path before the first crossing. While a key or button is down, keep the current destination until release and further outward movement.
- Evaluate P1–P8 on a Release build. Measure p95 and p99, maximum delay, and crossing time. Loopback results alone cannot establish smooth operation on two Macs.

## Review priorities

| Risk | Behavior to verify | Task |
| --- | --- | --- |
| Different Retina scales and display sizes | Entry preserves proportional height or width for the chosen side without bouncing back | 1 |
| Occasional stalls or frequent brief pauses | Measure the worst gap and frequency of missed frames, including under network load | 5, 8 |
| Typing immediately after crossing | Only the intended Mac receives the first key, including on return to A | 1, 4, 6, 8 |
| Disconnect with a control held | Release every virtual control exactly once and discard pending input | 3, 6, 8 |
| A backlog of movements around a click | Keep the click at the position where the button went down and release each button exactly once | 2, 6 |
| Late approval or data from an old session | Discard the message and keep the new session locked | 3, 4 |
| Two Macs with the same name | Select by endpoint and still require a code match | 4 |
| Connection loss during a drag | Both Macs recover independently, even if the closing message never arrives | 3, 6, 8 |

## Sequence and file layout

| Tasks | Result to evaluate | Criteria |
| --- | --- | --- |
| 1–2 | Simulated crossings and input queues without system access | G4–G6, G10–G11 |
| 3–4 | Two endpoints exchange approved test messages | G2–G3, G8–G9 |
| 5–6 | Internal app with menu bar and physical mouse and keyboard | G1–G12 |
| 7–8 | Universal package and two-Mac test report | P1–P8 |

Below, `Core/` means `Sources/MouseLaneCore/`, `App/` means `Sources/MouseLane/`, and `Tests/` means `Tests/MouseLaneCoreTests/`. One local library target contains testable logic. One app target produces the executable. Exclude test targets from the DMG.

---

## Task 1. Model crossings without physical devices

**New files** · `Package.swift`, `Core/PointerRoute.swift`, `Tests/PointerRouteTests.swift`.

**Contract** · `PointerRoute(local: CGRect, remote: CGSize, side: Side, adjacentDisplays: [CGRect])` accepts `step(_ sample: MouseSample) -> RouteAction`. Use global coordinates on A and coordinates relative to the main display on B. `RouteAction` distinguishes local input, entry, movement, and return.

- [ ] Create the library target and `testFirstCrossingOnEachSide` using a 1441 × 901 pt display on A and 1921 × 1081 pt on B. Start at the center of the selected edge and move 1 pt outward. Expect `.enter` on the first sample at the position shown below.

| `Side` | Exit edge on A | Entry point on B (x, y) | Return edge |
| --- | --- | --- | --- |
| `.left` | Left | (1919, 540) | Right |
| `.right` | Right | (1, 540) | Left |
| `.above` | Top | (960, 1079) | Bottom |
| `.below` | Bottom | (960, 1) | Top |

- [ ] Run `swift test --filter PointerRouteTests`. Confirm the first failure points to missing routing logic.
- [ ] After subtracting the screen origin, map the coordinate along the edge with `round(position / (sourceLength - 1) × (destinationLength - 1))`. Use y and height for left and right, x and width for top and bottom. Carry excess motion across the edge by at least 1 pt. Swap displays and reverse direction on return.
- [ ] Test all four returns, fast movement past the edge, negative screen origins, 1× to 2× scaling, invalid dimensions, the 24 pt zone at both ends, blocked edges, and dragging. Keep control in place for parallel movement, stops exactly on the boundary, and synthetic events. Verify `XCTAssertEqual(route.owner, .local)` after returning.
- [ ] Run `testHeldKeyBlocksBothDirections`. While a mouse button, key, or modifier is held, `step` keeps the current destination. The next outward movement after release switches both devices together.
- [ ] Rerun the tests. All G4–G5 scenarios must pass.
- [ ] Commit `feat: model pointer handoff between two displays`.

## Task 2. Preserve input order and bound the queue

**New files** · `Core/InputFrame.swift`, `Core/Outbox.swift`, `Tests/FrameTests.swift`.

**Contract** · `InputFrame.encode() -> Data` and `InputFrame.init(decoding: Data) throws` handle four Int32 values. `Outbox.offer(_ frame: InputFrame) throws` and `pop() -> InputFrame?` manage messages before encryption.

- [ ] Write `testFrameRoundTrip` with `XCTAssertEqual(frame.encode().count, 16)` and `XCTAssertEqual(try InputFrame(decoding: frame.encode()), frame)` for each message type, including negative scrolling.
- [ ] Write `testMoveClickMove`. Enqueue move 1, move 2, down, move 3, move 4, up. Expect move 2, down, move 4, up.
- [ ] Write `testKeyboardBoundaries`. Preserve `enter`, last move, Shift down, key down, repeat, key up, Shift up, last move, and `leave` in that order.
- [ ] Run `swift test --filter FrameTests` and confirm the behavior is missing.
- [ ] Define stable message IDs, network byte order, and value limits for each field. Reject unknown types and incorrect lengths. Combine only consecutive absolute moves before assigning message numbers.
- [ ] Verify that 10,000 consecutive moves leave one position. After 64 messages that cannot merge, verify `XCTAssertThrowsError(try queue.offer(nextClick))`. Trigger recovery on error so a click never loses just its press or its release.
- [ ] Run `swift test --filter FrameTests` until all tests pass.
- [ ] Commit `feat: bound mouse traffic while preserving button order`.

## Task 3. Consent, encryption, and timeouts

**New files** · `Core/Pairing.swift`, `Core/Session.swift`, `Tests/SessionTests.swift`.

**Contract** · `Pairing(role: Role)` produces a commitment and public key. `finish(peerKey: Data, commitment: Data) throws -> Channel` provides a code, `seal(_ frame: InputFrame) throws -> Data`, and `open(_ data: Data) throws -> InputFrame`. `Session.handle(_ event: SessionEvent, now: Duration) -> [Effect]` determines allowed actions. Use a monotonic clock that tests can replace with a simulated clock.

- [ ] Create two test peers. Check `XCTAssertEqual(a.code, b.code)`, `XCTAssertEqual(a.code.count, 6)`, and `XCTAssertEqual(record.count, 32)`. Test rejection of incorrect commitments, modified data, replays, reversed direction, and old session messages.
- [ ] Run `swift test --filter SessionTests` and confirm the consent path is missing.
- [ ] Implement the exchange and authentication from the specification with CryptoKit. Distinguish roles and directions in the derivation context. Require receipt of both commitments before revealing public keys. Disconnect on validation errors.
- [ ] Add `testConsentRequiredOnBothSides`. Verify `XCTAssertFalse(session.allowsInput)` after one approval, after rejection, and at 90 seconds if approval is incomplete. Require two different roles in the same session. Also test duplicate approval from one role.
- [ ] Reject keyboard data before approval, outside B’s control period, and from the wrong role. Test timing with a simulated clock. Ping every 500 ms. Ignore duplicate replies. After 2 seconds without a matching reply, emit one recovery effect. Cancel again and verify there is no second effect.
- [ ] Run `swift test --filter SessionTests`. Review authentication coverage, key lifetime, and session isolation before connecting real input.
- [ ] Commit `feat: gate encrypted sessions on consent from both Macs`.

## Task 4. Discover Macs and send input over the LAN

**New files** · `Core/Discovery.swift`, `Core/PeerLink.swift`, `Tests/PeerLinkTests.swift`.

**Contract** · `Discovery.start(_ role: Role)` and `stop()` manage Bonjour. `PeerLink.start(_ connection: NWConnection)`, `send(_ frame: InputFrame) throws`, and `cancel()` bind one connection to one session. Callbacks apply only to the session that created them.

- [ ] Write `testSameNameDifferentEndpoints` with `XCTAssertEqual(peers.count, 2)` for two endpoints with the same name. Test one endpoint disappearing and rejection of a second connection while pairing.
- [ ] Test the encrypted record reader with 7-, 25-, and 64-byte chunks. After all three, confirm `XCTAssertEqual(records.count, 3)`. A connection closing mid-record must end cleanly.
- [ ] Run `swift test --filter PeerLinkTests` and confirm missing transport causes the failure.
- [ ] Use `NWBrowser` and `NWListener` for `_mouselane._tcp` in `local.`, `acceptLocalOnly` on the receiver, and TCP `noDelay` at both ends. Stop advertising once connected. Serialize reads, encryption, and session changes off the UI thread.
- [ ] Send immediately when idle. Allow one in-flight send. Send the next message when the local operation completes without waiting for the peer to reply. Cancel on overflow or connection failure. In `testStaleCallback`, replace the session, invoke an old callback, and check `XCTAssertFalse(newSession.allowsInput)`.
- [ ] Run `testFirstMoveDoesNotWaitForTimer` with a frozen clock. The first send must happen immediately. Hold completion, send 1,000 positions, then release. Expect only the first and last positions. On the receiver, authenticate each record before combining consecutive positions within one read. Repeat the motion, click, and typing order tests from task 2.
- [ ] Run two loopback endpoints in `testApprovedLoopback`. Reject input before approval in one session. Start a new session, approve both ends, then send 1,000 press/release pairs each for mouse and keyboard in batches and check order. Record diagnostic RTT and peak queue length without capturing user input.
- [ ] Run `swift test --filter PeerLinkTests` and verify both endpoints close with no remaining timers.
- [ ] Commit `feat: discover a local Mac and carry authenticated events`.

## Task 5. Menu bar and macOS permissions

**New files** · `App/MouseLaneApp.swift`, `App/SetupWindow.swift`, `App/Permissions.swift`, `Core/SetupState.swift`, `Resources/Info.plist`, `Tests/SetupStateTests.swift`. Add the app target in `Package.swift`.

**Contract** · `SetupState.apply(_ action: SetupAction) -> [SetupEffect]` turns role selection, permissions, discovery, and consent into actions. `Permissions.check(_ role: Role) -> PermissionState` checks permissions without automatically opening dialogs.

- [ ] Create `testIdleByDefault`, `testDeniedAccess`, and `testNoPeerAfterTenSeconds`. Verify `XCTAssertFalse(state.isSharing)` at startup, local control on denial, and **Try Again** and **Cancel** after 10 seconds with no results.
- [ ] Run `swift test --filter SetupStateTests` to observe the initial failure.
- [ ] Build the role picker, Mac list, and code confirmation windows. Offer **Share Mouse and Keyboard** and **Receive Mouse and Keyboard**. Identify the other Mac and explain access to both devices on both screens before approval. In **Mac B Position**, center A and let users drag B to any of four sides. Also offer **Left**, **Right**, **Above**, and **Below**. Save the side and default to right. Test every option by drag and keyboard, including after relaunch.
- [ ] Run `testChangeSideWhileLocal`. While on A, apply a new side without reconnecting. While on B, ask the user to return to A first. Check that the old edge stops forwarding input.
- [ ] Show the destination Mac for mouse and keyboard, **Mac B Position**, **Disconnect**, and **Quit** in the menu bar. Use `LSUIElement`, `NSLocalNetworkUsageDescription`, and `NSBonjourServices` in the plist. Load both icons from `Resources/MenuBar/` once as 18 pt templates. Verify that `ConnectedTemplate` appears only after full consent, `DisconnectedTemplate` returns after recovery, and pointer crossings leave the icon unchanged.
- [ ] Check Accessibility and network access by role. Offer to open the relevant settings if access is denied. Test whether Input Monitoring is required before requesting extra access. Use simulated input until task 6.
- [ ] Run an early test on two Macs with simulated input for 60 seconds at 125 Hz, then 1,000 Hz. Record p50, p95, p99, and maximum for RTT, queue time, and processing at each end. Use per-process monotonic clocks and aggregate counters. Avoid subtracting raw timestamps from different Macs. Resolve backlogs before enabling physical input.
- [ ] Run `swift test --filter SetupStateTests`, `plutil -lint Resources/Info.plist`, and `swift build`. Check buttons, keyboard focus, light and dark modes, long names, and cancellation at every stage.
- [ ] Commit `feat: add the menu bar setup and permission flow`.

## Task 6. Physical input and local recovery

**New files** · `Core/InputControl.swift`, `App/InputTap.swift`, `App/InputOutput.swift`, `App/EmergencyStop.swift`, `Tests/InputControlTests.swift`. Connect them to `App/MouseLaneApp.swift`.

**Contract** · `InputControl.capture(_ sample: InputSample) -> InputDecision` uses the route from task 1. `apply(_ frame: InputFrame) throws` validates incoming events on B. `stop(reason: StopReason)` restores local input without waiting for the network.

- [ ] Use a simulated action recorder to test left, right, and middle clicks, double-clicks, dragging, and two-axis scrolling in lines and pixels. Verify `XCTAssertEqual(localClicks, 0)` while B receives input.
- [ ] Write `testKeyboardFollowsPointer`. Test the first key after crossing all four sides, repeats, Command–S, Shift-click, left and right modifiers, and returning to A. Expect one destination and no keyboard transmission while on A.
- [ ] Run `swift test --filter InputControlTests` to confirm the control path is missing.
- [ ] Register **Control–Option–G** locally on both Macs as the session activates. Cancel if registration fails. Enable mouse and keyboard filters on A only after both peers approve. Preserve virtual key codes, modifiers, and repeats on B. Handle the emergency shortcut before forwarding. Keep synchronous I/O out of the callback. While controlling B, hide A’s pointer and prevent local apps from receiving the same input.
- [ ] Apply the latest absolute position on B before each click. Track held virtual controls, use the correct button for drags, and ignore input outside the authorized control state. Restore A’s pointer on the return crossing. Keep the connection while both Macs consent.
- [ ] Use the same recovery path for disconnects, app termination, sleep, screen lock, permission revocation, display changes, protected input, and disabled filters. Release virtual controls, show A’s pointer, stop filters and timers, and discard queues and keys.
- [ ] Test each cause during a drag and while holding a key. For one held control, verify exactly one release. After two calls to `stop`, check `XCTAssertEqual(releases, 1)`, `XCTAssertTrue(cursorVisible)`, and `XCTAssertTrue(pending.isEmpty)`. Test shortcut registration failure before a session.
- [ ] Run `swift test` and `swift build -c release`. Both commands must succeed before physical mouse and keyboard testing.
- [ ] Commit `feat: route mouse input with fail-safe local recovery`.

## Task 7. Package one app

**New files** · `Scripts/package.sh`, `Scripts/check-package.sh`, `docs/installation.md`. Update `README.md` and `Resources/Info.plist`.

**Contract** · `Scripts/package.sh internal` produces `dist/MouseLane.app` and `dist/MouseLane-internal.dmg`. The `release` mode produces `dist/MouseLane.dmg` with a distribution identity. The image contains one app and an Applications link.

- [ ] Create a package check. In an empty directory, `Scripts/check-package.sh internal` must exit with a failure code and identify missing files.
- [ ] Build Release for arm64 and x86_64 targeting macOS 13. Combine the executables, copy the plist, and prepare the bundle for signing. Keep internal test and distribution output separate.
- [ ] Before signing, copy `Resources/MouseLane.icns` and all four PNGs from `Resources/MenuBar/` to `Contents/Resources/`. Set `CFBundleIconFile` to `MouseLane.icns`. Check ten representations with `iconutil` and verify the app icon and both menu states are legible in both themes. Exclude artwork from `docs/brand/`.
- [ ] Sign the bundle and create the DMG after copying all assets.
- [ ] Run `Scripts/package.sh internal` and `Scripts/check-package.sh internal`. Verify `lipo -archs dist/MouseLane.app/Contents/MacOS/MouseLane` lists both architectures, `codesign --verify --strict dist/MouseLane.app` succeeds, and `hdiutil verify dist/MouseLane-internal.dmg` succeeds.
- [ ] Measure the installed bundle with `du -sk dist/MouseLane.app`. P1 allows at most 10,240 KiB. Repeat on the final distribution package. Test copying to Applications and launching on two Macs without requiring users to run Terminal commands.
- [ ] Document installation, permissions, role selection, codes, placement, recovery, and removal. Flag features that have yet to pass testing.
- [ ] Commit `build: package a universal MouseLane app for both Macs`.

## Task 8. Verify on two Macs and assess distribution readiness

**New files** · `docs/testing/two-mac.md`, `docs/testing/results-v0.3.md`. Update `README.md` and the packaging scripts with distribution checks.

**Contract** · Record the build version, both Mac configurations, scenario, sample count, measured value, target, outcome, and a link to evidence safe to share. Use **untested** where measurements are missing.

- [ ] Write the G1–G12 and P1–P8 matrix before testing. Mark every row untested initially. Run `swift test -c release` and confirm all tests pass.
- [ ] Test offline installation and discovery, duplicate device names, isolated guest networks, denied and revoked permissions, rejected codes, and swapped roles. Repeat on all four sides with two different display scales. Check whether the Dock, menu bar, and Hot Corners interfere with top and bottom crossings.
- [ ] Measure P2 and P3 on each Mac. Use `vmmap -summary <pid>` for physical footprint and Instruments for average CPU over 5 idle minutes and 60 seconds of movement at 125 Hz. Record the 1,000 Hz load test separately.
- [ ] Measure P4 with a camera at 240 fps or higher. Take at least 1,000 samples each of motion, clicks, and typing per condition. Report p50, p95, p99, and maximum separately for direct input, Ethernet, stable Wi-Fi, and congested Wi-Fi. On the baseline network, differences from local input must be ≤ 1/120 second for p95 and ≤ 1/60 second for p99. Repeat if camera precision is insufficient.
- [ ] Run P5 with 100 round trips per side and 1,000 press/release pairs per device. Test the first key after crossing, local and remote shortcuts, and different layouts. Verify logs contain no typing history. For P6, disconnect the network 10 times mid-drag and 10 times with a modifier held. Record each Mac’s worst recovery time. Also test sleep, screen lock, shortcut conflicts, and monitor configuration changes.
- [ ] Run P7 for 10 minutes of continuous motion per condition. Record the maximum gap and fraction of B’s display frames with unchanged position. Fail on the baseline network if a gap exceeds 3 refresh intervals or the fraction rises more than 0.1 percentage points over a local mouse. Repeat under network load and check for stale movement or delayed clicks after session closure.
- [ ] Measure P8 from footage of both screens during P5. Separate 4 sides × 2 directions. Report p95 and maximum. Fail if any group’s p95 exceeds one refresh interval of the slower display plus 1/120 second. Also check the first crossing after 60 seconds without movement.
- [ ] For direct distribution, prepare Developer ID Application, Hardened Runtime, notarization, and a ticket stapled to the DMG. The `release` mode must stop if the distribution identity is unavailable. Keep credentials outside the repository.
- [ ] Run `Scripts/package.sh release`, `Scripts/check-package.sh release`, and `xcrun stapler validate dist/MouseLane.dmg`. On the copy installed from the DMG, run `spctl --assess --type execute --verbose /Applications/MouseLane.app`. Repeat the launch test on the second Mac. Mark the public release ready only once all criteria pass.
- [ ] Commit `test: document two-Mac acceptance results and distribution checks`.

## Decision points

After task 4, review session security. After task 5, review two-Mac network results before enabling physical input. If latency spikes, measure queue time, app processing time, and RTT separately. If TCP retransmission demonstrably delays movement, compare against a prototype using authenticated datagrams for positions only. Keep mouse buttons, keyboard input, and scrolling on the ordered path. Test the order of positions and clicks with late, lost, and out-of-order packets.

After task 8, report which network conditions meet all targets and document any limitations. If P4, P7, or P8 fails under baseline conditions, correct the issue and measure again before release. Every transport change must pass consent, click and typing accuracy, and recovery tests again.
