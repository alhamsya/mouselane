# MouseLane for macOS

**Draft specification v0.3 · December 26, 2026 · Original proposal, before implementation**

For the current app, see the [installation guide](../../installation.md).

One mouse and keyboard control two Macs. When the pointer crosses a screen edge, the keyboard follows immediately. Each Mac runs its own apps and draws its own screen.

## Decisions for review

| User need | First version proposal |
| --- | --- |
| One app, easy to install | Ship one `MouseLane.app` in a single DMG. Copy it to Applications on each Mac. Choose a role when opening the app. |
| Very low resource use | Build a Swift and AppKit menu bar app with no separate background service, extra runtime, or external server. Measure CPU, memory, and release size per Mac. |
| Mac only | Initially target macOS 13 or later, with one universal app for Apple silicon and Intel. |
| Both Macs on the same network | Find the other Mac automatically through Bonjour over Wi-Fi or Ethernet. Require no manual IP address, internet access, or account. |
| Placement like Displays settings | Put B to the left, right, above, or below A. The pointer crosses the facing edges automatically and can return immediately. |
| Keyboard follows pointer | Switch both devices together. Send keystrokes and shortcuts straight to the active app on the destination Mac. |
| Lowest practical latency | Forward input without extra waits. Measure motion, clicks, and typing separately against devices connected directly to the destination Mac. |

The first version requires all four positions and automatic switching for both devices. The macOS minimum, technology choices, and performance targets are proposals. No measurements were available at the time of this draft. The network, operating system, input devices, and displays all affect latency.

## Everyday use

**Mac A** shares its mouse and keyboard. Both the MacBook’s built-in keyboard and an external keyboard should work. **Mac B** receives input from A while the shared pointer is on B. To swap roles, end the session and select roles again.

1. Choose **Receive Mouse and Keyboard** on B and **Share Mouse and Keyboard** on A. Explain the permissions each role requires.
2. On A, select B by name. Set **Mac B Position** to **Left**, **Right**, **Above**, or **Below**. Default to the right if there is no saved choice.
3. On both screens, show the other Mac’s name, the direction of control, and the request for mouse and keyboard access. Choose **Codes Match** on each Mac only if the six digits match and you want to grant access. Choose **Decline** on a mismatch. Generate a fresh code for every session.
4. Move the pointer across the chosen edge. If B is above A, cross A’s top edge to type on B. Cross B’s bottom edge to type on A again.
5. Choose **Disconnect** in the menu bar or press **Control–Option–G** on either Mac to end the session. A’s mouse and keyboard return to local use.

If B does not appear within 10 seconds, explain how to check B’s role, local network permissions, and guest network isolation. Keep **Try Again** and **Cancel** visible. Even Macs on the same Wi-Fi network may be unable to reach each other.

## Placement and crossing

![Four positions for Mac B relative to Mac A](../../brand/Placement.svg)

Keep A in the center of the preview. Let users drag B to any of the four sides or choose a side with a labeled, keyboard-accessible control. Update the preview to show the connected edges. Windows, desktops, and processes stay separate on each Mac.

| B’s position | Exit A | Enter B | Coordinate to preserve |
| --- | --- | --- | --- |
| Left | Left | Right | Relative height (y) |
| Right | Right | Left | Relative height (y) |
| Above | Top | Bottom | Relative width (x) |
| Below | Bottom | Top | Relative width (x) |

Reverse the same mapping on the way back. Use points in Core Graphics coordinates with the origin at the top left of the main display. While the pointer is on A, allow placement changes from the menu without pairing again. If the pointer is on B, return to A before switching sides to avoid interrupting a drag.

## Keyboard follows the pointer

The mouse and keyboard always share a destination. Crossing preserves window focus. If a document is already active on B, you can type and press ⌘S immediately. Click another window to select it as usual. Returning to A resumes work in A’s active app.

| Action | Expected behavior |
| --- | --- |
| Type immediately after crossing | The first key reaches the destination exactly once, without an extra click or confirmation. |
| Reach the edge while holding Shift, Command, Option, Control, a regular key, or a mouse button | Keep both devices on the original Mac until all keys and buttons are up. Continue moving outward to cross. Releasing a control alone keeps the pointer in place. |
| Type while moving the mouse on B | Preserve the order of presses, repeats, releases, and clicks. Shift-click affects B alone. |
| Copy and paste with ⌘C and ⌘V on B | Both commands use B’s clipboard. Clipboard contents stay on B. |
| Press Control–Option–G | The Mac where the shortcut was pressed ends the session locally. The shortcut never reaches apps on B. |

Use the destination Mac’s active keyboard layout and input source. A physical key may produce different characters on Macs with different layouts. Test letters, numbers, punctuation, navigation, held keys, and app shortcuts in the first version. Media keys, brightness controls, Touch ID, and special shortcuts handled by macOS fall outside the guarantee.

## First version scope

- Support one sender and one receiver per session. Use one active display per Mac as the primary test configuration. With multiple displays, leave shared local edges to macOS. Disable crossing on blocked sides and explain why. Use the main display on each Mac.
- Support movement, left, right, and middle clicks, double-clicks, dragging within one Mac, and vertical and horizontal scrolling. Ordinary trackpad movement and clicks follow the same path when macOS reports them as mouse events.
- Exclude clipboard, file, and audio sharing, screen recording, multitouch gestures, and internet access. Login screens, locked screens, and protected macOS input are out of scope.
- Require fresh approval after a restart, screen lock, or network loss. Save only the selected side. Each session needs new consent.

## Acceptance tests

| ID | Event | Expected result |
| --- | --- | --- |
| G1 | The app opens or the user has yet to select a role | The menu bar is available. The network stays idle. Mouse and keyboard remain local. |
| G2 | B is ready to receive and A searches | A lists B. Identify choices by Bonjour endpoint so duplicate names never cause automatic selection. B rejects a second connection during a session. |
| G3 | Only one Mac approves, a code is rejected, or time expires | Forward no input. On rejection or after 90 seconds without both approvals, close the session and discard keys. |
| G4 | First movement across the active edge | Switch on that event without a timer, shortcut, click, or extra push. Keep the current destination when movement ends exactly on the boundary, runs parallel to the edge, points inward, or occurs while any key or mouse button is held. Reserve 24 pt at each end for macOS Hot Corners. |
| G5 | Crossing between displays of different sizes | Follow the axis in the placement table. Carry excess movement into the destination by at least 1 pt. Clamp to the destination and ignore synthetic repositioning events to prevent an immediate bounce back. |
| G6 | B has control | Each action affects only B. Preserve click counts, held controls, scroll direction, and units. During a drag, wait for release before crossing. |
| G7 | Permission denied, shortcut unavailable, or input filter installation fails | Show recovery steps and retain local control. Start a session only if there is a working exit path. |
| G8 | Disconnect, app quit, lock, sleep, permission revocation, or display layout change | End the session immediately on detection. Restore A’s pointer and release all virtual controls the session holds on B, including during a drag or key repeat. Discard pending events. |
| G9 | Connection silently stalls | Each Mac restores local control independently within 2.5 seconds of the last response, even without a closing message from its peer. |
| G10 | First keystroke after entering B or returning to A | Switch mouse and keyboard together on all four sides. Only the active app on the destination receives the key. Send no keyboard messages while the pointer is on A. |
| G11 | Shortcuts, key repeats, or crossing with a control held | Complete each press and release on the same Mac. Avoid duplicate repeats. Keep Control–Option–G local and release all virtual controls. |
| G12 | Protected input, loss of permission, or input outside B’s control period | Reject the input. Stop on detection of protection or failure and restore both devices. Never forward input after the session or retain typing history. |

```mermaid
stateDiagram-v2
    [*] --> Local
    Local --> Discovery: Choose a role
    Discovery --> Verification: Select a Mac
    Verification --> Ready: Both Macs approve
    Ready --> ControllingB: Cross A's edge
    ControllingB --> Ready: Return across B's edge
    Discovery --> Local: Cancel
    Verification --> Local: Decline or expire
    Ready --> Local: Disconnect or failure
    ControllingB --> Local: Disconnect or failure
```

**Ready** means the connection is active and both devices still control A. Only **ControllingB** allows B to apply input from A. Once back on A, the user can cross again without comparing codes during the same session.

## Proposed technical design

Build the app in Swift with AppKit and an `NSStatusItem`. Show the active Mac, **Mac B Position**, **Disconnect**, and **Quit** in the menu. Use the [MouseLane icons](../../brand/README.md) for the connection state. Keep each step in a small window with one decision. This draft originally proposed Indonesian text. The shipping app uses English. Use system controls and typography, follow macOS light and dark appearance, and label roles and states in text so they remain clear without color. Avoid looping animations and UI updates for every pointer movement.

### Permissions

Explain Accessibility before asking for it. Request local network access after role selection. Declare `NSLocalNetworkUsageDescription` and `NSBonjourServices`. Check whether the sender needs [Input Monitoring](https://support.apple.com/en-us/guide/mac-help/mchl4cedafb6/mac) and explain access to both devices before requesting it. Respect [Secure Event Input](https://developer.apple.com/library/archive/technotes/tn2150/_index.html) on both Macs. Never bypass it or assume every password field is detectable. Avoid requesting screen recording permission. See [Apple’s local network privacy guidance](https://developer.apple.com/documentation/technotes/tn3179-understanding-local-network-privacy) and [CGEvent documentation](https://developer.apple.com/documentation/coregraphics/cgevent).

### Discovery and transport

The receiver advertises `_mouselane._tcp` in the `local.` domain. The sender uses `NWBrowser`. Restrict `NWListener` to local links with [acceptLocalOnly](https://developer.apple.com/documentation/network/nwparameters/acceptlocalonly). Stop browsing after selection and stop advertising when the session begins. Use device names for selection and codes for verification.

Use one persistent TCP connection through Network.framework. Enable [`noDelay`](https://developer.apple.com/documentation/network/nwprotocoltcp/options/nodelay) to disable Nagle’s algorithm. Packet loss can still delay TCP data. Compare a stable LAN and congested Wi-Fi before deciding whether motion needs a separate path.

Prepare the connection, session keys, display dimensions, and coordinate mapping before crossing. Process mouse and keyboard events independently of the UI thread. Send every key and the first movement immediately without waiting for a timer, the next frame, or an acknowledgment per event. Keep blocking network operations, log writes, and display scans out of the input callback. When B receives several positions together, apply the latest position in each consecutive run before the next click, key, or scroll. Skip intermediate positions in that run.

### Approval and privacy

The prototype uses [CryptoKit](https://developer.apple.com/documentation/cryptokit/sharedsecret) with a fresh X25519 key pair per session. Both sides exchange SHA-256 commitments covering the mouse and keyboard protocol version, role, and public key, then reveal and verify them. Use HKDF-SHA256 with session context to separate directional keys and the comparison code. Compare the six digits derived locally on each Mac. Never use the code as an encryption key or send it as approval.

Encrypt and authenticate each message after key exchange, including approvals, using AES-GCM. Each direction uses its own sequence counter as a unique nonce per key. Reject unknown versions, malformed messages, replays, and input before mutual consent. Limit a session to one peer and remove keys from app state on shutdown. Keep input history, codes, and keys out of logs. Review the protocol before enabling real control. Encryption alone cannot establish that pairing is secure.

### Mouse and keyboard events

After mutual approval, process events through a [CGEvent tap](https://developer.apple.com/documentation/coregraphics/cgeventtapoptions/defaulttap) on A. Apply events on B with [CGEvent.post](https://developer.apple.com/documentation/coregraphics/cgevent/post%28tap%3A%29). The sender calculates absolute positions on B’s display in points. While B has control, hide A’s pointer and keep clicks from reaching A. Restore the pointer when control returns to A, including when macOS disables the tap.

Send [virtual key codes](https://developer.apple.com/documentation/coregraphics/cgkeycode), press or release state, modifiers, and [repeat flags](https://developer.apple.com/documentation/coregraphics/cgeventfield/keyboardeventautorepeat) only in **ControllingB**. Never read app text or clipboard contents. While on A, pass events through locally. Keep only transient state for held controls to avoid switching in the middle of a shortcut. Exclude key codes, message contents, and keystroke sequences from logs and diagnostics.

Use one ordered stream for both devices. Send `enter` before the first input on B and `leave` after the last. Reject messages sent in the wrong direction or outside that interval. On shutdown, release virtual controls owned by the session and discard the remaining queue without replaying it on A. B’s physical keyboard stays local to B.

### Data flow

For the prototype, use encrypted 32-byte TCP records excluding network headers. Four 32-bit integers in network byte order carry the message type and three values. The authentication tag takes 16 bytes. The receiver buffers fragments until a record is complete and handles multiple records arriving together.

| Message | Data | Rule |
| --- | --- | --- |
| `approve` | Display dimensions and role | Exactly one per peer. Validate before enabling input. |
| `enter`, `move`, `leave` | Absolute position when applicable | While a send is in flight, replace only consecutive `move` messages with the latest position. |
| `down`, `up` | Button and click count | Apply at the last position. Preserve order and keep each message separate. |
| `keyDown`, `keyUp`, `modifier` | Key code, modifier state, and repeat or press flag | Preserve order. Keep keys, repeats, and moves on either side of a key event separate. |
| `lines`, `pixels` | Signed vertical and horizontal deltas | Preserve units and direction. |
| `ping`, `pong` | Request number | Send a request every 500 ms during a session. Only a matching reply updates the last response time. |

Limit the app queue to 64 pending messages. End the session safely if the queue remains full after combining moves or if there is no valid reply for 2 seconds. Stop timers when disconnected. Make recovery safe to run repeatedly.

## Performance targets and verification

These are **initial targets per Mac**. Measure a Release build with settings closed. Record the Mac model, macOS version, refresh rate, mouse and keyboard types, polling rate, network, and build version. Report results separately for each Mac.

| ID | Metric | Target and method |
| --- | --- | --- |
| P1 | Installed size | Universal `MouseLane.app` ≤ 10 MiB without debug symbols. Measure the signed bundle. |
| P2 | Memory | Physical footprint ≤ 50 MiB after 5 connected, idle minutes. Also record peak usage. |
| P3 | CPU | Average ≤ 0.5% of one core over 5 connected, idle minutes and ≤ 5% over 60 seconds of movement at 125 Hz. Repeat at 1,000 Hz under load. |
| P4 | Added visible delay | Against a directly connected device, p95 difference ≤ 1/120 second (≈ 8.3 ms) and p99 difference ≤ 1/60 second (≈ 16.7 ms). Measure motion, clicks, and typing separately. |
| P5 | Accuracy | For 100 round trips per side and 1,000 press/release pairs each for mouse and keyboard, allow no lost, duplicate, misdirected, or stuck inputs. |
| P6 | Recovery | Disconnect 10 times mid-drag and 10 times while holding a modifier. Both Macs must recover unaided within 2.5 seconds every time. |
| P7 | Stutter | During 10 minutes of continuous movement on B, the fraction of frames with unchanged position may rise by at most 0.1 percentage points over a local mouse. No gap may exceed 3 refresh intervals on B, or 50 ms at 60 Hz and 25 ms at 120 Hz. |
| P8 | Screen crossing | For each side and direction, p95 crossing gap ≤ one refresh interval of the slower display plus 1/120 second. At 60 Hz on the slower display, the target is 25 ms. |

### Measurements on two Macs

Test stable Ethernet and Wi-Fi separately. Use a p95 network RTT of ≤ 5 ms for baseline tests. Test congested Wi-Fi separately and report it as a distinct group. Network round-trip time excludes mouse polling and display refresh.

1. **Movement, clicks, and typing (P4)**. Film the input device and B’s screen together with an external camera at 240 fps or higher. Keep the display, mouse, keyboard, refresh rate, and polling rate constant. Measure from the start of physical movement to the first visible change in position. For clicks and test keystrokes, use identical visual indicators on B and time each physical press until its indicator changes.
2. **Distributions**. Collect at least 1,000 nonpersonal test samples per action for each condition, including the direct baseline on B. Calculate p50, p95, p99, and maximum. Subtract direct p95 from p95 through A and repeat for p99. These differences compare distributions. Individual actions may have longer delays. Compare values before rounding. A 240 fps camera resolves about 4.17 ms per frame. Repeat with a faster camera if results approach a limit.
3. **Continuous motion (P7)**. Move the mouse along a repeating path inside the screen fast enough to change position every refresh. Use a fixed refresh rate. Count display intervals in which the pointer remains in place despite continuous motion and divide by the total number of display intervals observed. Count display refreshes independently of camera frames. Compare with a local run at the same speed along the same path. Also report the worst gap. Together, these measures expose frequent short pauses.
4. **Screen edges (P8)**. Film both screens together. Measure from the last position change on the source to the first on the destination. Use P5’s 100 round trips per side. Report p95 and maximum separately for each direction. Repeat after 60 seconds of inactivity and report the first movement delay separately.

If a baseline target fails, identify the slow stage and repeat after correction. Keep the worst samples and separate results by connection type. Single-Mac tests and simulations alone cannot establish P4–P8.

## Release criteria

This proposal considers the first version ready to distribute once G1–G12 and P1–P8 are verified, consent and recovery have been reviewed, and installation from the DMG has been tested on two Macs. Test offline with no developer tools on the receiving Mac. List untested models and macOS versions separately.

Label local development packages **internal test**. The planned direct distribution uses Developer ID Application, Hardened Runtime, and Apple notarization. Follow [Apple’s distribution guide](https://developer.apple.com/documentation/security/notarizing-macos-software-before-distribution/). Release requires the appropriate certificate and notarization access. Keep Gatekeeper enabled.
