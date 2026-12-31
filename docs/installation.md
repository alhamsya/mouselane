<a id="memasang-mouselane-di-dua-mac"></a>

# Install MouseLane on two Macs

[Download MouseLane 0.4.50](https://github.com/alhamsya/mouselane/releases/download/v0.4.50/MouseLane-v0.4.50-universal.dmg) · [All releases](https://github.com/alhamsya/mouselane/releases)

Both Macs need macOS 13 or later and access to the same local network over Wi-Fi or Ethernet. Use the same universal DMG on both Macs. It supports Apple silicon (`arm64`) and Intel (`x86_64`). MouseLane uses English. System settings and dialogs follow your macOS language.

Automated tests cover Apple silicon and the Intel version under Rosetta on Apple silicon. Network performance, permissions across macOS versions, and input on two physical Macs still need testing.

> [!IMPORTANT]
> **Gatekeeper may block MouseLane 0.4.50.** The in-app updater follows the release marked Latest on GitHub. Apple has not notarized 0.4.50, and Gatekeeper rejected it during our checks. Keep a backup of your working app. To stay on your current version, turn off **Automatically Install Updates** in **MouseLane → Settings…**.

<a id="verifikasi-unduhan"></a>

## Verify the download

This package has a local ad hoc signature. Apple has not verified the developer through Developer ID or notarized the app. MouseLane can forward keystrokes and control another Mac. Use it only if you trust the source and the other Mac.

1. Download the [DMG](https://github.com/alhamsya/mouselane/releases/download/v0.4.50/MouseLane-v0.4.50-universal.dmg) and [SHA-256 checksum](https://github.com/alhamsya/mouselane/releases/download/v0.4.50/MouseLane-v0.4.50-universal.dmg.sha256) from **alhamsya** on GitHub. Save both in Downloads with their original names.
2. Open Terminal and run the following command.

   ```sh
   cd ~/Downloads && shasum -a 256 -c MouseLane-v0.4.50-universal.dmg.sha256
   ```

3. The result should end in **OK**. If verification fails, stop the installation. A matching checksum confirms that the file matches the published release. It cannot establish that the app is safe.

<a id="memasang-dan-membuka"></a>

## Install and open the app

1. If you’re updating, choose **Disconnect**, then **Quit MouseLane**. Back up your working app before replacing it. Your saved Mac B position carries over. Download the DMG on both Macs or transfer the verified file over AirDrop or USB.
2. On each Mac, open **MouseLane-v0.4.50-universal.dmg** and drag **MouseLane** to **Applications**. Choose **Replace** if prompted. Eject the disk image and open MouseLane from **Applications**. Look for **0.4.50** in the window title or choose **About MouseLane** from the app menu or menu bar icon.
3. If macOS cannot verify the developer, read [Apple’s security guidance](https://support.apple.com/en-us/102445). Only if you trust the source and understand the risks, use **System Settings → Privacy & Security → Open Anyway** for MouseLane if available. Keep Gatekeeper enabled. If macOS reports that the app is damaged or malicious, stop the installation.
4. Keep a local trackpad or mouse available on each Mac and start with blank documents. Press **Control–Option–G** to disconnect immediately.

<a id="memeriksa-versi"></a>

## Check the version

Open **Finder → Applications → MouseLane**. Check that the window title shows **0.4.50**. With the window active, click **MouseLane** next to the Apple menu and choose **About MouseLane**. The same command is available from the MouseLane menu bar icon.

If the title only says **MouseLane** and the About command is missing, you may be running an older copy. Choose **Quit MouseLane** or press **⌘Q**, eject the disk image, and reopen MouseLane directly from **Applications**. To check the file version before opening it, select the app in Finder and press **⌘I**.

<a id="menyambungkan"></a>

## Connect the Macs

1. Choose **Receive Mouse and Keyboard** on Mac B. On Mac A, the Mac with the mouse and keyboard, choose **Share Mouse and Keyboard**.
2. Allow **Accessibility** so MouseLane can control input. On Mac A, allow **Input Monitoring** if requested. Return to MouseLane for an automatic permission check. Choose **Check Again** if the prompt remains open. If access is already enabled, [check which copy is running](#if-permissions-are-already-enabled). Allow **Local Network** for discovery. MouseLane requires no screen recording access. See [Apple’s guide to input monitoring](https://support.apple.com/en-us/guide/mac-help/mchl4cedafb6/mac).
3. On Mac A, set **Mac B Position** by dragging B or choosing **Left**, **Right**, **Above**, or **Below**. Under **Connection**, [choose a network path](#choose-cable-or-wi-fi), then select Mac B by name. If it’s missing, check the connection, local network access, and whether guest Wi-Fi isolates devices. Choose **Try Again**.
4. Check the other Mac’s name and compare the six-digit codes on both screens. The Macs exchange display names over an encrypted connection. A matching name alone cannot confirm identity. Choose **Codes Match** on both Macs only if both codes match and you agree to share input. Choose **Decline** if unsure.
5. Open a test document on each Mac. Move the pointer on A across the middle of your chosen edge. The keyboard follows. Make sure the document on B is active before typing. Cross the opposite edge to return. Windows and clipboards stay separate.

<a id="jika-izin-sudah-aktif"></a>

## If permissions are already enabled

If **Accessibility** or **Input Monitoring** is on but MouseLane still asks for access, check which copy is running on that Mac.

1. If the permission screen offers **Show This Copy in Finder**, use it to locate the app. Choose **Quit MouseLane**. Make sure 0.4.50 is in **Applications**, eject the installer, then open the app from **Applications**.
2. Select the Mac’s role again and return to MouseLane after checking permissions. If the prompt remains, click **Check Again**.
3. If MouseLane still asks for the same permission, quit the app. In **System Settings → Privacy & Security**, open the requested permission. If available, use **−** to remove the old MouseLane entry and **+** to add the verified copy from **Applications**. Turn on the permission yourself, then reopen MouseLane.

<a id="jika-mac-a-punya-beberapa-monitor"></a>

## Use multiple displays on Mac A

MouseLane reads the display arrangement from macOS. In **Mac B Position**, **Mac A** marks the built-in display when active. MouseLane numbers external displays from left to right, then top to bottom for displays with the same left edge. The white stripe marks the main display. Mirrored displays count once.

![Mac A, Monitor 1, Monitor 2, and Mac B arranged from left to right](brand/Displays.png)

- For **Mac A → Monitor 1 → Monitor 2 → Mac B**, choose **Right** and **Automatic · Monitor 2**. Cross the middle of Monitor 2’s right edge to reach B. Cross B’s left edge to return to Monitor 2. Aim at least 24 points away from either corner. When you move diagonally back to Monitor 2, MouseLane checks where your path crossed the edge before reaching a corner.
- Drag the green **Mac B** tile to a free outer edge and release it when the destination lights up. You can also choose **Above**, then **Monitor 1**, to put B above Monitor 1.
- If you see **Another display uses this edge**, [check the running version](#check-the-version). If discovery times out, make sure B has selected **Receive Mouse and Keyboard**, then click **Try Again** on A.
- Three local displays in a row give you eight positions for B. Choose the far left, far right, or the top or bottom of any display. Dropping B between two local displays returns it to its previous position.
- To change placement during a session, bring the pointer back to A and choose **Mac B Position…** from the menu bar. If you connect, remove, or rearrange a display in macOS during a session, reconnect and check the map.

When control moves to B, MouseLane asks macOS to hold and hide A’s pointer. When control returns to A, B’s pointer stays hidden until the next movement. B’s local trackpad remains available. If both pointers move together, press **Control–Option–G**, verify both Macs are running 0.4.50, and note which side and monitor you used. Avoid typing sensitive information during tests.

<a id="membuka-pengaturan"></a>

## Open settings

Choose **MouseLane → Settings…** or press **⌘,** while MouseLane is active. You can also choose **Settings…** from the menu bar icon. The panel shows the installed version and saves each change on this Mac.

| Setting | Default | What happens |
| --- | --- | --- |
| Automatically Check for Updates | On | MouseLane checks GitHub Releases for a stable version once a day while the app is running. |
| Automatically Download Updates | On | When pairing and sharing are off, MouseLane downloads and verifies a single update package. If a session starts, the background download stops and MouseLane tries again after you disconnect. |
| Automatically Install Updates | Off | MouseLane waits until pairing and sharing have ended and both Settings and the update window are closed. It then installs a verified update and restarts in the background. |

Turning off automatic checks also turns off automatic downloads and installation. Turning off downloads clears the cached package and disables automatic installation. To allow automatic restarts again, enable all three options.

Choose **Check for Updates…** to check manually, even with automatic checks off. If **Update Available** appears, select it to read the release notes. Choose **Later** to postpone automatic installation of that version for 24 hours. To install now, end the session or cancel pairing on this Mac, then choose **Update Now**. MouseLane checks the package signature and app version before replacing the app. macOS may ask for approval again.

Updates come from GitHub Releases. Starting with 0.4.41, MouseLane checks whether macOS will allow the new app to run before replacing the installed copy. If macOS blocks the update, keep the working version and check the release notes. MouseLane checks the version locally and does not send your input, session logs or pairing information to GitHub. You can still share input on a local network without internet access.

To return to the connection window, click **MouseLane** in the Dock or choose **Open MouseLane…** from the menu bar icon. **⌘W** closes the active window and keeps a connected session running. Use **Disconnect** to end the session or **⌘Q** to quit the app.

<a id="buka-saat-masuk-launch-at-login"></a>

## Launch at Login

This setting applies to each macOS account on each Mac. It starts off disabled.

1. Open MouseLane from **Applications**, click the pointer icon in the menu bar, and choose **Launch at Login**. A checkmark means macOS has enabled it.
2. If **Allow in Login Items…** appears, select it to open System Settings and allow MouseLane. Reopen the MouseLane menu to check the status.
3. The next time you log in, MouseLane waits in the Dock and menu bar. Click the Dock icon or choose **Open MouseLane…** to start a session. Both Macs still need to select roles, compare codes, and approve the session.
4. To disable it, choose **Launch at Login** again or remove MouseLane from Login Items in System Settings.

MouseLane uses [macOS login items](https://developer.apple.com/documentation/servicemanagement/smappservice/mainapp) to open the same app. It installs no helper program.

<a id="saat-kabel-dan-wi-fi-sama-sama-terhubung"></a>

## Choose cable or Wi-Fi

On Mac A, choose **Share Mouse and Keyboard**. Under **Connection**, choose a mode before selecting Mac B.

- **Automatic** prefers the wired path when the same receiver appears on both cable and Wi-Fi.
- **Cable** limits discovery and connections to networks macOS recognizes as Ethernet. The cable must provide a network connection between the Macs. A charging-only cable cannot carry this traffic.
- **Wi-Fi** limits discovery and connections to Wi-Fi.

MouseLane saves the selection. If Mac B is missing, check the selected path or try **Automatic**. To switch modes during a session, choose **Disconnect** and reconnect.

<a id="memeriksa-sambungan"></a>

## Check the connection

Click the MouseLane menu bar icon. The first line shows session status. Choose **Check Connection…** to check again. The button is also available in the welcome window and while sharing.

- **No Mac connected** means there’s no active session. From the welcome window, the check looks for receivers for up to three seconds using your saved mode. If it finds Mac B, choose **Share Mouse and Keyboard** on Mac A to start pairing.
- **Waiting for Mac A** means B is ready to receive a request. When **Pairing in progress** or **Waiting for approval** appears, compare the codes on both screens before approving.
- **Connected to** shows the other Mac’s name. During a session, the check waits for a fresh reply and displays **Cable** or **Wi-Fi** when the path is known. **ms round trip** measures the time for a message to travel there and back. It excludes the time it takes to display pointer movement.
- If you see **No reply**, make sure both Macs are awake and check the network. Choose **Check Again**. Reconnect if the session has ended.

Choose **Done** to close the results and keep the session running. To investigate delays, [inspect latency logs](#inspect-latency-logs) on each Mac.

<a id="jika-kedua-mac-menggunakan-tailscale"></a>

## Use Tailscale on both Macs

You can leave Tailscale on if the Macs can reach each other over local Wi-Fi or Ethernet. MouseLane discovers `_mouselane._tcp.local.` through [Bonjour](https://support.apple.com/en-us/101889) and restricts the receiver to the [local network](https://developer.apple.com/documentation/network/nwparameters/acceptlocalonly). Joining the same tailnet alone is insufficient. MouseLane does not support manual Tailscale IP connections or automatic relay fallback if Wi-Fi drops.

If Mac B is missing on Mac A, try these steps.

1. Confirm B has selected **Receive Mouse and Keyboard**, both Macs have **Local Network** access, and guest Wi-Fi allows devices to reach each other.
2. On each Mac using an **Exit Node**, check **Allow Local Network Access** in the Tailscale menu. Exit nodes restrict LAN access by default. Enable this option only on trusted networks and where permitted. Follow [Tailscale’s macOS guide](https://tailscale.com/docs/features/exit-nodes/use?tab=macos). Skip this step if you use no exit node.
3. Choose **Try Again** on A. If the session ends when the network path changes, compare the new codes on both Macs. Keep your organization’s VPN policies in place.

MouseLane ends the session when the connection fails. If the connection silently stalls, MouseLane ends the session after about two seconds without a heartbeat reply. The receiver attempts to release any held virtual controls. Press **Control–Option–G** to stop immediately.

<a id="saat-bekerja"></a>

## During a session

- The menu bar icon indicates connection status. Open the menu to see the other Mac or change **Mac B Position…** while the pointer is on A.
- Release any held key or mouse button before crossing the edge. MouseLane reserves screen corners and edges already in use by local displays.
- MouseLane forwards left, right, and middle mouse buttons. Side buttons work on A and are ignored while the pointer is on B.
- If keyboard layouts differ, the destination Mac’s layout determines the characters. Testing excludes macOS protected input, the login screen, media keys, and Touch ID.
- Press **Control–Option–G** on either Mac or choose **Disconnect** in the menu bar to end the session. Use a local trackpad if necessary. If permissions change, either Mac sleeps, or the connection drops, reconnect when both Macs are ready. Each session needs fresh approval.
- If the emergency shortcut cannot register, check for shortcut conflicts in System Settings before trying again. If MouseLane cannot detect permissions you granted, [check the running copy](#if-permissions-are-already-enabled).

<a id="memeriksa-latensi"></a>

## Inspect latency logs

1. Use MouseLane 0.4.50 on both Macs to get logs from both sides. Once the session is approved and ready, each Mac saves a summary every five seconds.
2. When you notice a delay, note the time and choose **MouseLane → Show Latency Log in Finder** on each Mac. During an active session, this also saves the latest measurements. Each Mac stores its own file at `~/Library/Logs/MouseLane/latency.jsonl`.
3. Compare records with nearby `utc` timestamps. A records the age of input when received (`eventAge`) and how long it waited to send (`relayWait`). B records the time to hand input to macOS (`post`). Both Macs record message round-trip times (`heartbeat`) and TCP statistics when available.

On Mac A, compare `returnInterval` and `returnBacklog` after returning from B. The first measures the time between the crossing report and the next fresh movement. The second measures how long that movement waited for processing. A pause in hand movement can increase the first value. Neither measures when the cursor becomes visible on the display.

To inspect UDP pointer delivery, compare consecutive records while the pointer moves on Mac B. Under `motionUDP`, an increase in `queuedSent` on A means it tried to send a queued position. An increase in `queuedEarly` on B means it used the position before the TCP copy arrived. Zero is normal when queues are clear. These counters accumulate from the start of the session. Clicks, scrolling, and keystrokes still use TCP.

Round-trip time covers both directions. Measuring how long it takes the pointer to appear on Mac B requires observing the screen. A single spike cannot identify the cause of a delay.

<a id="privasi-dan-penyimpanan"></a>

### Privacy and retention

Each Mac keeps its own logs. MouseLane never uploads them. The summaries exclude typed content, key codes, pointer coordinates, device names, network addresses, and pairing codes.

Each Mac removes records after 24 hours from both the active file and `latency.previous.jsonl`, even after a session ends. If the Mac sleeps or the app quits, cleanup resumes on wake or relaunch. The 1 MiB limit per file and single backup can cause earlier deletion. Copies you save elsewhere remain there.

<a id="menghapus-aplikasi"></a>

## Uninstall MouseLane

End the session and turn off **Launch at Login** if enabled. Choose **Quit MouseLane**, move the app from Applications to the Trash, and revoke access in **System Settings → Privacy & Security** on both Macs. Each Mac retains its placement and update preferences. To remove a downloaded update package first, turn off **Automatically Download Updates** before quitting. To remove the logs, also delete `latency.jsonl` and `latency.previous.jsonl` from `~/Library/Logs/MouseLane/` on each Mac.
