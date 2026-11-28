# Microsoft Store listing

Copy for the Partner Center submission, plus the checklist of what the submission needs. Keep this
file in sync with what is entered in Partner Center so a resubmission does not start from scratch.

## Product

- **Name:** RoboMouse (reserved in Partner Center; identity values live in the repository secrets
  `STORE_PACKAGE_NAME`, `STORE_PUBLISHER`, `STORE_PUBLISHER_DISPLAY`)
- **Store page:** https://apps.microsoft.com/detail/9N4HSV1HP9B0
- **Category:** Utilities & tools
- **Pricing:** Free
- **Privacy policy URL:** https://raw.githubusercontent.com/timothydodd/RoboMouse/main/docs/privacy.md
  (or the GitHub Pages address once enabled)
- **Support / website:** https://github.com/timothydodd/RoboMouse

## Description

Share one mouse and keyboard across your Windows PCs.

Put two or more computers side by side, move the mouse to the edge of the screen, and it carries on to the next PC — keyboard and all. There's nothing to plug in and no server to run. RoboMouse finds the other computers on your network and connects to them directly, encrypted end to end.

• Move between PCs like one desktop. Drag every monitor of every PC to where it sits on your desk, even with different sizes and scaling. The cursor crosses wherever two screens touch, and your own pointer speed, acceleration and keyboard layout apply on every machine.
• Easy pairing. A setup wizard walks you through the first connection with a generated pairing code.
• Private by design. Once paired, PCs recognise each other by their identity keys, and every connection is encrypted end to end. Nothing is sent to the internet, and there's no account.
• Shared clipboard. Copy text or an image on one PC and paste it on another. Choose which PCs share it.
• Copy files across. Copy files on one machine and paste them in Explorer on the other. They stream directly between the two, only when you paste.
• No accidental crossings. Optionally make the mouse push past the edge, keep corners free for Close and Start, need a double push or a held key, or stay put while a game or video is full screen.
• Hotkeys. Jump straight to any PC, lock the cursor to its screen, or bring it back if you get stuck.
• Lock together. Lock all your PCs at once, or have them follow the main PC's lock and screen saver.
• Sleep together. Other PCs can follow the main PC's display and sleep, and Wake-on-LAN wakes a sleeping PC when you push the mouse towards it.
• Wrap-around edges. Optionally, pushing through the far edge comes out on the other side.
• Stays out of the way. Runs from the system tray, and a hotkey turns sharing on or off.

RoboMouse is free and open source. It runs as a normal user and needs no special setup. Every PC must run the same version of RoboMouse.

## Short description

Share one mouse, keyboard, clipboard and files across your Windows PCs. Move to the edge of the screen and keep going — encrypted over your own network, with no server and no account. Free and open source.

## Product features

- Share one mouse and keyboard between PCs
- Move across screens by hitting the edge
- Arrange every monitor of every PC by dragging
- Shared clipboard for text and images
- Copy and paste files between machines
- Choose which PCs share the clipboard
- Setup wizard for pairing your first PC
- Encrypted, with each PC's identity verified
- No account, no server, no internet
- Guards against switching screens by accident
- Hotkeys to jump to a PC or lock the cursor
- Lock all PCs at once or follow the main PC's lock
- Wake-on-LAN and follow the main PC's sleep
- Runs quietly in the system tray

## What's new (1.3.2 submission; the Store went from 1.3.0 to 1.3.2)

• Wake-on-LAN now reaches a PC on another subnet, behind a router.
• New Licenses section on the About page, with RoboMouse's MIT license and the notices of the open-source components it includes. Both now ship with the app.

Coming from a version before 1.3? 1.3 uses a new, more secure connection. Update RoboMouse on every PC; older versions can't connect to it.

## Search terms

mouse sharing, keyboard sharing, kvm, synergy, mouse without borders, multiple computers, clipboard
sync, share mouse

## Screenshots

Generate with `dotnet run --project tools/RoboMouse.UiPreview -- --store docs/store/screenshots`
(the listing images are committed under `docs/store/screenshots/`).
Each is a 1920x1080 marketing frame: a gradient backdrop, a headline and the real window rendered
1:1 floating below it. Titles, subtitles and colours are in `tools/RoboMouse.UiPreview/StoreScreenshots.cs`.
Upload in this order:

1. `01-general.png` – settings, General page
2. `02-network.png` – pairing code, identity fingerprint and ports
3. `03-peers.png` – configured and discovered peers
4. `04-layout.png` – drag-to-arrange layout, one screen per monitor
5. `05-peer-setup.png` – add/edit peer dialog
6. `06-advanced.png` – crossing guards (push past the edge, corner dead zone, hotkeys)
7. `07-layout-dark.png` – dark theme

### Super hero art (16:9)

`store-hero-1920x1080.png` and `store-hero-3840x2160.png` in this folder, regenerated with
`dotnet run --project tools/RoboMouse.UiPreview -- --hero docs/store`. Upload the 16:9 image in the
Store listing's "Super hero" slot (it accepts 1920x1080 and 3840x2160). Also upload
`store-icon-300x300.png` as the Store logo.

## Age rating

IARC questionnaire: no user-generated content, no communication between users beyond the user's own
devices, no purchases, no location, no personal data collection. Expect "Everyone".

## Capabilities

The manifest declares `runFullTrust` (granted automatically for desktop apps), `internetClient` and
`privateNetworkClientServer`. No restricted capability needs a justification: the app runs as a
normal user, so there is no UAC prompt at launch and nothing to justify to the reviewer.

## Notes for certification testers

> RoboMouse shares a mouse and keyboard between two or more Windows PCs on the same local network, so full testing needs a second PC running RoboMouse. On a single PC it starts, opens the pairing wizard (or Settings), and then runs from the system tray. No account or sign-in is required. It makes no internet connections.

## Submission checklist

- [ ] Partner Center: name reserved, product identity copied into the three repository secrets
- [ ] Privacy policy URL reachable (the raw GitHub link above works without GitHub Pages)
- [ ] Screenshots regenerated after any UI change (`--store` mode of the preview tool)
- [ ] Package built by CI from a `v*` tag (unsigned; the Store signs it), downloaded from the
      `RoboMouse-msix` artifact of that run
- [ ] Version is `x.y.z.0` (the tag `v1.0.0` becomes `1.0.0.0`; the script enforces the trailing 0)
- [ ] Notes for certification pasted into the Submission options page
- [ ] Age rating questionnaire completed
- [ ] Listing text, search terms and "What's new" entered

## Sideload testing before submission

Run the **Build** workflow manually (Actions > Build > Run workflow) with "sign" on. The
`RoboMouse-msix` artifact then contains a `.msix` signed with a throwaway certificate and the
matching `.cer`. On the test PC, as administrator:

```powershell
Import-Certificate -FilePath .\RoboMouse-0.0.N.0-x64.cer -CertStoreLocation Cert:\LocalMachine\Root
Add-AppxPackage .\RoboMouse-0.0.N.0-x64.msix
```

Then check: the app appears in Start, starts from the tray, "Start with Windows" toggles the entry
under Settings > Apps > Startup, settings persist across restarts, and sharing works with a second
PC running any build.
