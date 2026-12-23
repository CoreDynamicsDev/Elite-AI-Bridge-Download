<p align="center">
  <img src="https://raw.githubusercontent.com/CoreDynamicsDev/Elite-AI-Bridge/main/branding/Elite_AI_Bridge_Icon.png" alt="Elite AI Bridge icon" width="128">
</p>

# Elite AI Bridge 2.0

**A free Windows companion app for Elite Dangerous.**

Elite AI Bridge puts live ship information and flight controls into a retro command-deck interface. Use its tools without AI, or optionally add a voice-controlled AI co-pilot using your own OpenAI API key.

![Elite AI Bridge 2.1.3: last update of 2026, see you in 2027](screenshots/release-2.1.3.jpg)

![Elite AI Bridge 2.1.2: backup market data](screenshots/release-2.1.2.jpg)

![Elite AI Bridge 2.1.1: bigger, easier to read text](screenshots/release-2.1.1.jpg)

![Elite AI Bridge 2.1.0: Any Screen](screenshots/release-2.1.0.jpg)

![Elite AI Bridge 2.0.8 Flight Deck](screenshots/flight-deck-2.0.8.jpg)

![The Patches page: supporter and achievement patches](screenshots/patches-2.0.8.jpg)

![The Missions page](screenshots/missions-2.0.8.jpg)

![The Trade page in Autumn](screenshots/trade-autumn-2.0.6.jpg)

![Holiday looks: Christmas, New Year, Valentine's Day, Lunar New Year, Halloween and Easter](screenshots/holidays-2.0.6.jpg)

![The Mining page](screenshots/mining-2.0.5.jpg)

*Screens shown use demo data.*

## Download

**[Get Elite AI Bridge from GitHub Releases](https://github.com/CoreDynamicsDev/Elite-AI-Bridge-Download/releases/latest)**

1. Open the latest release, expand **Assets**, and download the Windows installer (`.exe`).
2. Run the installer and follow its on-screen setup instructions.
3. Launch Elite AI Bridge and complete the first-run wizard.
4. Launch Elite Dangerous to connect live game information.

**Windows note:** The installer is not yet code-signed, so Windows may show an unknown-publisher or SmartScreen warning. Only obtain the installer from this official repository. Review the release's SHA-256 checksum to verify the file you downloaded.

For the in-game overlay, use Elite Dangerous in **Borderless** or **Windowed** mode. The overlay does not display in exclusive fullscreen mode.

## What's included in version 2.0

- **Flight Deck:** live ship, shields, hull, fuel, modules, cargo, event log, route jumps and one-click flight actions.
- **Combat:** target information, fighter and wing controls, and resource extraction site discovery for bounty hunting.
- **Trade:** route searches with landing pad and space-station filters, trade loops and a trip ledger.
- **Navigation:** live route progress, fuel stars and bookmarks.
- **Colonization:** construction progress, remaining deliveries and supply locations, with the kind of place and body, last-load amounts, and loads, trips and pace called out by voice. A NEXT STEP screen says what to buy and where, DELIVER hands over the whole hold, and the voice warns about cargo the site doesn't need.
- **Missions:** every active mission soonest first, what it needs, where and how far, with spoken warnings before one runs out.
- **Commander:** ranks, career statistics, session totals and additional commander statistics. The Debrief shows what you earn per hour.
- **Patches:** achievement patches you earn by flying, and supporter patches; wear one on the header.
- **Mining:** prospector verdicts and callouts, your haul and where to sell it, rings and hotspots near you, and surface mining in the Rhino with raw materials.
- **Engineering:** engineered modules on your ship and in storage, your engineers, and manufactured and encoded materials.
- **Any Screen:** the command deck on a tablet, phone or second PC on your home network, right in its web browser. Pair once with a code or QR code; off until you turn it on.
- **In-game overlay:** optional on-screen flight interface for borderless/windowed gameplay.
- **Ship voice:** locally generated callouts and spoken alerts, with two voice engines: Supertonic, and Kokoro with ten more voices (five women, five men, American and British).
- **Automation:** Dock, Launch, Clear and Jump, station services, and AUTO HONK, which scans each new system with your Discovery Scanner after a jump (off by default).
- **Vest and more:** bHaptics TactSuit vests on Setup > DEVICES: feel boosts, jumps, hits, docking and the game's own sound (off by default).
- **Easy to read:** bigger text on every page, sized for 1080p and smaller screens.
- **Setup wizard and guided tours:** first-run setup and explanations of each module.
- **Screen colours and holidays:** ten screen colours, and seasonal decorations through the year (off by default).
- **Optional AI co-pilot:** push-to-talk AI features using an API key you supply.

**Latest: 2.1.3, the last update of 2026.** Push to talk works with any keyboard key you set, the Colony page no longer freezes for a few seconds during the journal check, and Clear + Jump jumps when you're in supercruise or have just plotted a route. Thank you to everyone who flew, tested, reported and supported the Bridge this year. See you in 2027. 2.1.2 brought backup market data: when Ardent and EDData are down, Find Routes, Colony FIND SUPPLY and every other market search ask Spansh instead, and if every online service is down the Bridge answers from markets it has heard on EDDN. The saved market file now trims old prices, supporters get a 2027 badge, and the Trade page text is bigger. 2.1.1 brought bigger, easier to read text on every page, ten new ship voices, a Colony NEXT STEP screen with a DELIVER key and a wrong-cargo warning, AUTO HONK, bHaptics TactSuit vests on a new Setup > DEVICES page, and earnings per hour on the Debrief. 2.1.0 added ANY SCREEN, which puts the command deck on a tablet, phone or second PC on your home network. Colony hauling shows where you buy and which body it's on, warns when the last load is smaller than your hold, and calls out loads, trips and pace. Stop and Search callouts for Elite's Law and Disorder update, a fix for route plots freezing the deck keys, and bigger, readable tabs.

Version 2.0 introduces a redesigned interface and setup experience. See the [full changelog in the source repository](https://github.com/CoreDynamicsDev/Elite-AI-Bridge/blob/main/CHANGELOG.md).

## Optional AI co-pilot and privacy

The core Bridge works **without** an OpenAI API key. AI features require your own OpenAI API account and key; API usage may incur separate charges from OpenAI. Never post keys in screenshots, public issues or support files.

See [Privacy and API Keys](https://github.com/CoreDynamicsDev/Elite-AI-Bridge/blob/main/PRIVACY_AND_API_KEYS.md) and [Security](https://github.com/CoreDynamicsDev/Elite-AI-Bridge/blob/main/SECURITY.md) for details.

## Source code and support

- **[Full source code and build instructions](https://github.com/CoreDynamicsDev/Elite-AI-Bridge)**
- **[Report a bug or request a feature](https://github.com/CoreDynamicsDev/Elite-AI-Bridge/issues)**
- **[Support development on Ko-fi](https://ko-fi.com/eliteaibridge)**

If you encounter an issue, go to **Setup > Status** in the Bridge to create a support file. **Review the ZIP before sharing it publicly**: diagnostic files may include local paths, controller names, settings and game-state information.

## Disclaimer

Elite AI Bridge is an independent community-developed application. It is not affiliated with, sponsored by, approved by or endorsed by Frontier Developments plc or OpenAI. Elite Dangerous and related intellectual property belong to their respective owners. See the [license](https://github.com/CoreDynamicsDev/Elite-AI-Bridge/blob/main/LICENSE.txt) and [third-party notices](https://github.com/CoreDynamicsDev/Elite-AI-Bridge/blob/main/THIRD_PARTY_NOTICES.md).
