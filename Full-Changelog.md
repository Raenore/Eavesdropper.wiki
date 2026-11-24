# Changelog

All notable changes to this project will be documented in this file.  

## [0.8.0] - 2026-11-24  
Feature update adding Group Window sync, per-window colors, and a Hide When OOC option, alongside a German translation and smaller fixes.  
Preview on: [Bluesky](https://bsky.app/profile/dawnsong.me/post/3n2wu3oj2fk2a) | [Twitter](https://x.com/Raenore/status/2124658482620309768)

### Added
- Added **Sync with Party/Raid** to Group Windows, which keeps a window filled with your group members as they join, with a **Create Sync Group** shortcut (or /ed sync) to start one quickly ([#238](https://github.com/Raenore/Eavesdropper/pull/238)).
- Added an **Override Global Colors** option to Dedicated, Group and Mentions windows, so each can have its own background and title bar colors ([#237](https://github.com/Raenore/Eavesdropper/pull/237)).
- Added a **Hide When OOC** option that hides Eavesdropper while your RP status is Out of Character ([#236](https://github.com/Raenore/Eavesdropper/pull/236)).
- Added a **German translation**, thanks to [Zwixx](https://github.com/Zwixx) ([#219](https://github.com/Raenore/Eavesdropper/pull/219)).

### Changed
- The Settings window's close button now fits its border on Forever, thanks to [Peterodox](https://www.curseforge.com/members/peterodox/projects) ([#229](https://github.com/Raenore/Eavesdropper/pull/229)).

### Fixed
- Fixed emote and speech coloring being lost on Forever when using **Total RP 3** ([#231](https://github.com/Raenore/Eavesdropper/pull/231)).
- The **Total RP 3** toolbar button now works the same as the minimap button ([#233](https://github.com/Raenore/Eavesdropper/pull/233)).
- Fixed an empty Eavesdropper section appearing in the right-click menu when all its options are turned off ([#235](https://github.com/Raenore/Eavesdropper/pull/235)).
- Fixed names in system messages, such as players coming online, being changed incorrectly ([#228](https://github.com/Raenore/Eavesdropper/pull/228)).
- Fixed player names in emotes displaying incorrectly when using **Chattynator**, for RP names containing a hyphen ([#226](https://github.com/Raenore/Eavesdropper/pull/226)).
- Fixed a Lua error that could appear with **Total RP 3** for some players ([#223](https://github.com/Raenore/Eavesdropper/pull/223)).

## [0.7.1] - 2026-10-13  
Maintenance update fixing the French and Russian translations not loading.  

### Fixed
- Fixed the **French** and **Russian** translations not loading, so Eavesdropper shows in your game's language again ([#217](https://github.com/Raenore/Eavesdropper/pull/217)).  
  - More languages are welcome, see [GitHub](https://github.com/Raenore/Eavesdropper).  

## [0.7.0] - 2026-10-13  
Feature update adding early support for World of Warcraft: Forever with a matching look for its Settings, and a Mentions window that reopens after you log in.  
Preview on: [Bluesky](https://bsky.app/profile/dawnsong.me/post/3mxb2cait3s2k) | [Twitter](https://x.com/Raenore/status/2107680902641836086)

### Added
- Added **early support for Forever**, including its first and last character names ([#203](https://github.com/Raenore/Eavesdropper/pull/203)).
- On Forever, the Settings and pop-up windows now have a Forever-styled look, thanks to [Peterodox](https://www.curseforge.com/members/peterodox/projects) ([#202](https://github.com/Raenore/Eavesdropper/pull/202)).
- Added a **Title Bar Full Name** option to show full names in the title bar instead of just first names (on by default on Forever) ([#203](https://github.com/Raenore/Eavesdropper/pull/203)).
- Added `<oocfirstname>` and `<ooclastname>` tags to the **Keywords List** on Forever, to highlight your in-game first or last name ([#203](https://github.com/Raenore/Eavesdropper/pull/203)).

### Changed
- Importing a profile made on Retail into Forever (or the other way around) now offers to use this version's default settings where the two differ ([#203](https://github.com/Raenore/Eavesdropper/pull/203)).
- The **Mentions** window now remembers whether it was open on each character, so it comes back after you log in or reload ([#208](https://github.com/Raenore/Eavesdropper/pull/208)).
- Updated the **Russian translation** to cover the newer features, thanks to [Hubbotu](https://github.com/Hubbotu) ([#210](https://github.com/Raenore/Eavesdropper/pull/210)).
- Temporarily removed Eavesdropper's right-click menu options from some menus, such as the Friends list and Communities, to avoid menu tainting on Retail and Forever ([#213](https://github.com/Raenore/Eavesdropper/pull/213)).
- Updated the TOC for Patch 12.1.5.

### Fixed
- Fixed a Lua error when reloading or logging back in during combat/restrictions with **Apply to Main Chat** turned on ([#200](https://github.com/Raenore/Eavesdropper/pull/200)).
- Fixed a Lua error that could appear during combat/restrictions when other players' nameplates are shown ([#201](https://github.com/Raenore/Eavesdropper/pull/201)).

## [0.6.2] - 2026-09-12  
Feature update adding a Copy History option to every window, improving Main Chat formatting and NPC Dialogue speech bubbles, and fixing a History Size setting and a chat name-formatting issue.  
Preview on: [Bluesky](https://bsky.app/profile/dawnsong.me/post/3mv6xeu57fc2l) | [Twitter](https://x.com/Raenore/status/2098156070103359820)

### Added
- Added a **Copy History** option to every window's title-bar menu, which opens that window's chat history as selectable text you can copy out, with options for timestamp style and how names are shown ([#192](https://github.com/Raenore/Eavesdropper/pull/192)).
- Each changelog entry with a Bluesky and/or X (Twitter) preview post now shows a clickable icon that copies the link so you can open it in your browser ([#190](https://github.com/Raenore/Eavesdropper/pull/190)).

### Changed
- **Apply to Main Chat** now retroactively reformats emotes and rolls already on screen when you turn it on or change your name display settings, instead of only affecting new messages from then on ([#188](https://github.com/Raenore/Eavesdropper/pull/188)).
- **Format NPC Dialogue** now also shows your chosen name in NPC speech bubbles, not just the dialogue text in chat ([#189](https://github.com/Raenore/Eavesdropper/pull/189)).

### Fixed
- Main and Dedicated windows now correctly respect your **History Size** setting, instead of always keeping up to 300 messages regardless of it ([#193](https://github.com/Raenore/Eavesdropper/pull/193)).
- Fixed Blizzard emotes and rolls sometimes showing the wrong name when running alongside **Total RP 3: RP Name in Quest Text**, such as an emote's starting "You" changing to your character name ([#194](https://github.com/Raenore/Eavesdropper/pull/194)).

## [0.6.1] - 2026-09-05  
Maintenance update reworking hyperlink and click-through behavior in Eavesdropper windows, improving NPC target handling, and rolling in a handful of smaller fixes and performance tweaks.  
Preview on: [Bluesky](https://bsky.app/profile/dawnsong.me/post/3musf2etc7k2v) | [Twitter](https://x.com/Raenore/status/2096344142922096953)

### Added
- Hovering over an item, spell, or other hyperlink in any Eavesdropper window now shows its tooltip when **Enable Hyperlinks** is on, thanks to [Peterodox](https://www.curseforge.com/members/peterodox/projects) ([#179](https://github.com/Raenore/Eavesdropper/pull/179)).

### Changed
- The **Enable Mouse** setting is now called **Enable Hyperlinks** and only controls whether hyperlinks (items, URLs, etc.) are clickable. Eavesdropper windows now always let clicks and camera movement pass through to the game world, thanks to [Peterodox](https://www.curseforge.com/members/peterodox/projects) ([#179](https://github.com/Raenore/Eavesdropper/pull/179)).
- Mousing over, targeting, or focusing an NPC no longer clears the main window ([#182](https://github.com/Raenore/Eavesdropper/pull/182)).
- Further improved performance for timestamp updates and RP name changes, especially in busy Group Windows with many senders ([#178](https://github.com/Raenore/Eavesdropper/pull/178)).

### Fixed
- Fixed keyword highlighting sometimes breaking a nearby item or spell link in the same message ([#174](https://github.com/Raenore/Eavesdropper/pull/174)).
- Fixed a keyword token (like `<firstname>`) breaking if an RP name contained certain special characters ([#174](https://github.com/Raenore/Eavesdropper/pull/174)).
- Fixed duplicate messages appearing in your history when another chat addon resends a message it already showed you. With [Prat](https://www.curseforge.com/wow/addons/prat-3-0), this was most noticeable as roll messages showing up twice ([#176](https://github.com/Raenore/Eavesdropper/pull/176)).
- **Jump to Context** in Dedicated Windows no longer keeps extra chat history loaded after you've scrolled back to the bottom. It now returns to normal automatically ([#175](https://github.com/Raenore/Eavesdropper/pull/175)).
- Fixed the **New Message Indicator** sometimes staying lit in the main window after switching targets ([#181](https://github.com/Raenore/Eavesdropper/pull/181)).
- Fixed an emote target sometimes never updating to their RP name ([#178](https://github.com/Raenore/Eavesdropper/pull/178)).

## [0.6.0] - 2026-08-30  
Major feature update adding a Mentions History window, Import & Export, a Group Windows Player List, and a French translation, alongside wide-ranging performance and interface polish.

### Added
- Added a **Mentions History** window that lists every message aimed at you, whether a keyword hit or a Blizzard emote (e.g. /poke, /wave), across every channel, with its own filters and a new **Settings > Mentions** category ([#131](https://github.com/Raenore/Eavesdropper/pull/131)).  
  - Open it via /ed mentions, the minimap icon, your unit popup menu, or the new **Toggle Mentions** keybinding ([#154](https://github.com/Raenore/Eavesdropper/pull/154)).  
- Added **Import & Export** to move your setup (profile & global settings) in and out of the game as a shareable text string ([#119](https://github.com/Raenore/Eavesdropper/pull/119)).  
  - Export either your current profile or your global settings separately to a string, then import one back under a new name or overwrite an existing profile.
- Added a **Player List** to Group Windows' title-bar dropdown, including a quick way to add your current target ([#143](https://github.com/Raenore/Eavesdropper/pull/143)).  
- Added **quick Eavesdrop actions to the title-bar menu** of Main and Dedicated windows, so you can open a Dedicated Window or add someone to a Group Window right from the menu ([#157](https://github.com/Raenore/Eavesdropper/pull/157)).  
- Added a **Jump to Context** icon to Mentions and Group Windows, on by default for both, which opens (or focuses) that sender's Dedicated Window and scrolls straight to that message ([#131](https://github.com/Raenore/Eavesdropper/pull/131) and [#138](https://github.com/Raenore/Eavesdropper/pull/138)).  
- Dedicated, Group, and Mentions windows can each have their own **Name Display**, or just follow your profile's setting using the new **"Follow Profile Setting"** option ([#131](https://github.com/Raenore/Eavesdropper/pull/131) and [#133](https://github.com/Raenore/Eavesdropper/pull/133)).  
- Advanced Formatting can now use its own name format in Blizzard's chat window, via a new "Main Chat" section in its settings ([#115](https://github.com/Raenore/Eavesdropper/pull/115)).  
- Group Windows now have their own independent **History Size** setting (10–1000, default 100), instead of sharing the previous 300-message cap ([#127](https://github.com/Raenore/Eavesdropper/pull/127)).  
- The **main history window** now has a **New Message Indicator**, on by default under **Appearance > Display** ([#126](https://github.com/Raenore/Eavesdropper/pull/126)).  
- Every window now shows a small icon in its title bar and matching Settings category, plus cleaner close and resize buttons, thanks to [Peterodox](https://www.curseforge.com/members/peterodox/projects) ([#139](https://github.com/Raenore/Eavesdropper/pull/139) and [#143](https://github.com/Raenore/Eavesdropper/pull/143)).
- Windows now have a **slim scrollbar** that thickens on hover, thanks to [Peterodox](https://www.curseforge.com/members/peterodox/projects) ([#134](https://github.com/Raenore/Eavesdropper/pull/134)).  
- Added a **French (frFR) translation**, thanks to [Daen](https://bsky.app/profile/rake.dawnsong.me) ([#123](https://github.com/Raenore/Eavesdropper/pull/123)).  
  - More languages are welcome, see [GitHub](https://github.com/Raenore/Eavesdropper).  

### Changed
- **Dedicated and Group windows now save all their settings automatically**; the old "Save Windows"/"Save Groups" toggles are gone since this is no longer optional ([#133](https://github.com/Raenore/Eavesdropper/pull/133)).  
- Reworked the **Profiles** settings category around a single **Manage Profiles** dropdown holding all profile management in one place ([#119](https://github.com/Raenore/Eavesdropper/pull/119)).  
  - The **Default** profile can no longer be renamed or deleted, and you can now delete your active profile; its characters switch to Default automatically.  
- Improved performance across every window: timestamps, RP names, and Group Windows all update faster, especially with several windows open in busy RP areas ([#126](https://github.com/Raenore/Eavesdropper/pull/126) and [#127](https://github.com/Raenore/Eavesdropper/pull/127)).  
- **Player names are now clickable in every window** (Main, Dedicated, Group, and Mentions), including anyone mentioned in an emote, not just the sender: right-click opens the game's own context menu for that player ([#131](https://github.com/Raenore/Eavesdropper/pull/131), [#148](https://github.com/Raenore/Eavesdropper/pull/148), and [#155](https://github.com/Raenore/Eavesdropper/pull/155)).  
- **Shift-Right-Click** on the minimap icon now opens Mentions instead of the main window; **Shift-Left-Click** still toggles the main window as before ([#131](https://github.com/Raenore/Eavesdropper/pull/131)).  
- Updated the TOC for Patch 12.1 ([#122](https://github.com/Raenore/Eavesdropper/pull/122)).  

### Fixed
- Settings changes now apply instantly to open Dedicated and Group windows, no reopen or /reload needed ([#131](https://github.com/Raenore/Eavesdropper/pull/131)).  
- Fixed emotes sometimes losing their leading punctuation (like the "'s" in "'s hand trembles" or the "," in ", still smiling,") ([#142](https://github.com/Raenore/Eavesdropper/pull/142)).
- Timestamps and RP names in the **main history window** now keep updating while you are scrolled up, instead of freezing until you returned to the bottom ([#126](https://github.com/Raenore/Eavesdropper/pull/126)).  
- Emote targets in **Group Windows** now correctly use that window's own **Name Display** setting ([#116](https://github.com/Raenore/Eavesdropper/pull/116)).  
- The **Unit Popups** setting for Group Windows now works, so you can disable "Eavesdrop Group" from the unit menu ([#131](https://github.com/Raenore/Eavesdropper/pull/131)).  
- The **New Message Indicator** setting for Group Windows now actually disables the indicator when unchecked ([#126](https://github.com/Raenore/Eavesdropper/pull/126)).  
- Fixed NPC dialogue sometimes being renamed twice when both Eavesdropper and **Total RP 3: RP Name in Quest Text** were active ([#135](https://github.com/Raenore/Eavesdropper/pull/135)).  
- Dedicated Windows no longer offer a broken "Rename" option in their title-bar menu ([#131](https://github.com/Raenore/Eavesdropper/pull/131)).  
- Fixed rapid duplicate rolls (like quick re-rolls, or a toy that rolls twice) sometimes only showing the first roll ([#170](https://github.com/Raenore/Eavesdropper/pull/170)).  

## [0.5.1] - 2026-08-04 
Maintenance update switching the license to GNU GPLv3, improving Total RP 3 & MSP initialization during login, and fixing keyword token parsing across non-TRP3 RP addons.  

### Changed
- **Eavesdropper is now licensed under GNU GPLv3** instead of Apache 2.0 (as required by our relicensing process) ([#108](https://github.com/Raenore/Eavesdropper/pull/108)).  
  - The core change is that GPLv3 strictly disallows closed-source variants. It ensures the software remains completely free and open for users, while protecting the codebase from being locked behind proprietary walls.
  - Eavesdropper was made to be forever free and maintained by whoever might take over after me and to achieve that future forks or derivatives should be (legally) required to remain open-source forever.

### Fixed
- Resolved an error on login that could break the addon while [Total RP 3](https://www.curseforge.com/wow/addons/total-rp-3) was still loading, most noticeable on laggy realms or during heavy server load (like NA's Tournament of Ages / ToA) ([#110](https://github.com/Raenore/Eavesdropper/pull/110)).
  - Eavesdropper now waits for Total RP 3 to report that it has finished loading before reading any profile data, instead of assuming it is ready as soon as it is present.  
  - Your keyword tokens and RP name in quest text are also refreshed once Total RP 3 finishes loading, so they no longer stay blank for the rest of the session (or until keywords were changed).  
  - Special thanks to [LocalHaunt / Moth](#) for reporting this error and testing the accompanying fix.  
- Keyword tokens (`<firstname>`, `<lastname>`, `<class>`, `<race>`) and the RP name used in quest and NPC text now work for [MRP](https://www.curseforge.com/wow/addons/my-role-play), [XRP](https://www.curseforge.com/wow/addons/xrp) and other MSP addons, where they previously only worked with Total RP 3 ([#110](https://github.com/Raenore/Eavesdropper/pull/110)).  
- RP names of three or more words (e.g. "Pitlord Pete Odox") now fill in the first and last name correctly, and names of a single word now fill in the first name instead of being left blank ([#110](https://github.com/Raenore/Eavesdropper/pull/110)).  
- Resolved a potential error on non-English clients when reading an RP name through an MSP addon ([#110](https://github.com/Raenore/Eavesdropper/pull/110)).  

## [0.5.0] - 2026-06-30  
Significant update featuring a modernized Settings menu, initial keybindings support, expanded multi-message compatibility, and various interface fixes.  

### Added  
- Expanded multi-message support to include [EmoteScribe](https://www.curseforge.com/wow/addons/emotescribe) as the latest explicitly supported provider ([#78](https://github.com/Raenore/Eavesdropper/pull/78)).  
  - This ensures that long-form RP emotes split across multiple messages remain cohesive within your history window.  
- **Clickable commands** were introduced in the startup message and for /ed help ([#87](https://github.com/Raenore/Eavesdropper/pull/87)).  
- Added initial **Keybindings** support, which can be configured directly in Blizzard's **Options > Keybindings** menu. Current binds include:  
  - **Toggle Eavesdropper:** Opens or closes the main history window.  
  - **Toggle Settings:** Opens or closes the Eavesdropper configuration menu.  
  - **Eavesdrop On (Dedicated):** Opens a Dedicated Window for your current target or mouseover unit, respecting your configured targeting priority.  
- Expanded **"Eavesdrop Group"** right-click menu options to support **Battle.net friends** across the Social Panel and Communities tabs (available when they are actively logged into a WoW character).  
- Dedicated and Group Windows now persist their **position** and **size** across reloads and restarts ([#104](https://github.com/Raenore/Eavesdropper/pull/104)).  

### Changed
- Revamped the **Settings menu** with a new **sidebar navigation** and an "About" category featuring an in-game changelog, in collaboration with [Peterodox](https://www.curseforge.com/members/peterodox/projects) ([#69](https://github.com/Raenore/Eavesdropper/pull/69) and [#86](https://github.com/Raenore/Eavesdropper/pull/86)).  
  - Reorganized the interface by splitting options from the "General" tab into new, dedicated categories: **Appearance**, **Adv. Formatting**, **Dedicated**, and **Groups**.  
  - Added extra descriptions for various options and more clearly marked Global Settings to improve clarity.  
- Updated how the addon communicates with [Yapper](https://www.curseforge.com/wow/addons/yapper-post-splitter) to use their latest public API for handling split messages ([#75](https://github.com/Raenore/Eavesdropper/pull/75)).  
- The setting's label now greys out when disabled for better clarity ([#90](https://github.com/Raenore/Eavesdropper/pull/90)).  
- Toggling the **ElvUI skin** for the settings window now prompts for a reload confirmation instead of instantly forcing an unannounced UI reload.  
- Improved the unit popup **target menu options** ([#95](https://github.com/Raenore/Eavesdropper/pull/95)):  
  - The **"Eavesdrop On"** option will now dynamically disable itself if a Dedicated Window already exists for that target.  
  - Added informative **tooltips** to both the "Eavesdrop On" and "Eavesdrop Group" menu selections to clearly explain their functionality.  
- Improved the reliability of the **"Hide in Combat"** setting, ensuring windows hide and reveal correctly even for players experiencing high latency or poor connections ([#88](https://github.com/Raenore/Eavesdropper/pull/88)).  
- Updated the TOC for Patch 12.0.7.  

### Fixed
- Dedicated and Group Windows now maintain their own independent chat filters, based on the main window's filters on creation, and no longer share or overwrite each other's filter state ([#103](https://github.com/Raenore/Eavesdropper/pull/103)).  
- Chat history loaded into Dedicated and Group Windows is now filtered using that window's own filters, rather than the main window's ([#103](https://github.com/Raenore/Eavesdropper/pull/103)).  
- **Sound notifications**, **taskbar flash**, and the **new message indicator** on Dedicated and Group Windows are now suppressed for chat types that are filtered out on that window ([#103](https://github.com/Raenore/Eavesdropper/pull/103)).  
- Prevent Dedicated and Group Windows from scrolling down automatically when they are scrolled up, thanks to [Peterodox](https://www.curseforge.com/members/peterodox/projects) ([#101](https://github.com/Raenore/Eavesdropper/pull/101)).  
- Group Windows now correctly handle multi-part messages by using split markers, preventing player names from repeating unnecessarily on every line ([#76](https://github.com/Raenore/Eavesdropper/pull/76)).  
- Hyphenated RP names (e.g., Ivy-Rose) now display properly in emotes thanks to [Bitwise1057](https://github.com/Bitwise1057) ([#73](https://github.com/Raenore/Eavesdropper/pull/73) and [#74](https://github.com/Raenore/Eavesdropper/pull/74)).  
- When "Enable Mouse" is disabled, hyperlinks (e.g. items) no longer block camera movement or clicks, thanks to [Peterodox](https://www.curseforge.com/members/peterodox/projects) ([#68](https://github.com/Raenore/Eavesdropper/pull/68)).  

## [0.4.1] - 2026-04-04  
Minor patch introducing the ability to rename profiles and internal data optimizations.  

### Added
- You can now rename existing profiles in the profile switching dropdown by clicking the small gear icon when hovering over them ([#63](https://github.com/Raenore/Eavesdropper/pull/63)).  

### Fixed
- Optimized how data is stored locally, there should be no user-facing changes ([#64](https://github.com/Raenore/Eavesdropper/pull/64)).  
- Resolved a rare issue where a player's name color would fail to load if their character data wasn't already cached ([#67](https://github.com/Raenore/Eavesdropper/pull/67)).  

## [0.4.0] - 2026-03-28  
Significant feature update introducing Group Windows, session persistence for dedicated frames, and various quality-of-life UI improvements.  

### Added
- Added **Group Window** support to combine multiple specific players into a single shared Eavesdropper window ([#53](https://github.com/Raenore/Eavesdropper/pull/53)).  
  - Ideal for tracking small parties or specific "inner circles" in crowded RP hubs.  
  - Create or manage groups by right-clicking a unit's portrait or chat name and selecting "Eavesdrop Group".  
  - Includes a global setting (enabled by default) that remembers your Group Name, Player List, and Display Mode even after logging out or reloading.  
- Improved how **Dedicated Windows** are saved across sessions ([#55](https://github.com/Raenore/Eavesdropper/pull/55)).  
  - Includes a global setting (enabled by default) that automatically re-opens your active Dedicated Windows after a UI reload or game restart.  
- Added the **Beep** and **Poke** sounds from the Listener addon as new notification options with proper licensing ([#28](https://github.com/Raenore/Eavesdropper/pull/28) and [#61](https://github.com/Raenore/Eavesdropper/pull/61)).  
  - Special thanks to [Bitwise1057](https://github.com/Bitwise1057) for the initial implementation.  
- Added confirmation popups for profile actions to prevent accidental clicks ([#59](https://github.com/Raenore/Eavesdropper/pull/59) and [#60](https://github.com/Raenore/Eavesdropper/pull/60)).  
  - "New," "Copy From," "Reset," and "Delete" profile options now ask for confirmation before any changes are made.  
- The title bar button (which opens the window menu) now automatically resizes to fit its text.  
  - Whether it shows "Eavesdropper," a target name, or a group name, the button will grow or shrink to fit the name while keeping a clean minimum width.  

### Changed
- Improved window dragging by allowing you to move windows by clicking directly on the title text ([#54](https://github.com/Raenore/Eavesdropper/pull/54), by [Peterodox](https://www.curseforge.com/members/peterodox/projects)).  
  - You can now click and drag anywhere on the top bar to move any Eavesdropper window.  
- New Dedicated or Group windows now automatically appear in front of existing ones when opened ([#52](https://github.com/Raenore/Eavesdropper/pull/52)).  
  - This ensures that newly created windows are always on top and not hidden behind others.  

### Fixed
- Improved the title bar menu to prevent it from flickering or closing if you click the menu button while it is already open ([#56](https://github.com/Raenore/Eavesdropper/pull/56)).  
- Resolved a rare issue where "Format Quest Text" would fail for certain NPCs that had no actual dialogue to show ([#51](https://github.com/Raenore/Eavesdropper/pull/51)).  

## [0.3.0] - 2026-03-22  
Significant feature update introducing Dedicated Windows for unique targets, RP name integration with Dialogue UI, and localized Russian support.  

### Added
- Dedicated Window support for unique targets ([#26](https://github.com/Raenore/Eavesdropper/pull/26)).  
  - This feature can be toggled under the "Dedicated Windows" category.  
  - Open a unique window by right-clicking a unit's portrait or their name in chat and selecting "Eavesdrop On".  
  - Includes optional notification options (sounds and taskbar flashing) in the "Notifications" tab.  
  - New messages will trigger a yellow message indicator on the respective window to help track conversations (enabled by default, can be disabled in settings).  
- Eavesdropper can now replace your character's name with your RP name within quest text when using [Dialogue UI](https://www.curseforge.com/wow/addons/dialogueui) (special thanks to [Peterodox](https://www.curseforge.com/members/peterodox/projects) for his work on his side) ([#36](https://github.com/Raenore/Eavesdropper/pull/36) and [#44](https://github.com/Raenore/Eavesdropper/pull/44)).  
- Eavesdropper can now replace your character's name within NPC dialogue (Say, Emote, etc.) when a supported RP addon is used ([#42](https://github.com/Raenore/Eavesdropper/pull/42) and [#44](https://github.com/Raenore/Eavesdropper/pull/44)).  
  - Quest Text and NPC Dialogue features can be toggled under the "Advanced Formatting" category.  
  - Note: Chat bubbles will still show your original name, as they cannot be modified by addons.  
  - Includes three display modes:  
    - Full Name: Displays your complete RP name.  
    - First Name: Displays only the first part of your RP name.  
    - Original (OOC) Name: Reverts to your standard character name.  
- Eavesdropper window visibility is now saved per character rather than per session ([#25](https://github.com/Raenore/Eavesdropper/pull/25)).  
  - Allows the frame to be shown or hidden independently across different characters.  
  - The most recent visibility state is now remembered across logins and UI reloads.  
- Russian translation added thanks to [Hubbotu](https://github.com/Hubbotu) / ZamestoTV ([#32](https://github.com/Raenore/Eavesdropper/pull/32)).  

### Changed
- Standardized terminology across the addon; all instances now consistently use "Settings" instead of a mix of "Options" and "Settings".  
- Refined the keyword highlighting system to improve overall consistency and resolve rare occurrences of missed keywords ([#31](https://github.com/Raenore/Eavesdropper/pull/31)).  
- Implemented various improvements to the Keywords multi-line editbox ([#30](https://github.com/Raenore/Eavesdropper/pull/30)).  
  - Escaping or clicking out of the editbox will now properly sanitize and save your changes.  
  - Scrolling while hovering over the editbox (without focus) will now correctly scroll the Keywords tab itself.  
  - Improved the scrollbar logic to reveal more intuitively when the content exceeds the editbox height.  
  - Clicking anywhere within the editbox now properly focuses the text, removing the need to click specifically on existing text.  
- Total RP 3 NPC Speech Emotes once again support keyword color highlighting for users on TRP3 v3.3.3; for users on older versions, support remains limited to keyword notification sounds ([#40](https://github.com/Raenore/Eavesdropper/pull/40)).  

### Fixed
- Resolved another issue where TRP3 NPC Speech emotes (which typically begin with `| `) could appear invisible for certain users after using a standard Blizzard emote (e.g., /point, /wave) ([#40](https://github.com/Raenore/Eavesdropper/pull/40)).  
- Resolved an Eavesdropper conflict with RP addons in specific rare circumstances when using completely empty profiles ([#43](https://github.com/Raenore/Eavesdropper/pull/43)).  
- Resolved an issue where the Eavesdropper window would sometimes randomly hide when entering instances (dungeons, Trial of Style, etc.) ([#25](https://github.com/Raenore/Eavesdropper/pull/25)).  

## [0.2.4] - 2026-03-14  
Fourth minor patch, addressing a critical bug with TRP3's NPC Speech Emotes being invisible.  

### Fixed
- Resolved an issue where TRP3 NPC Speech Emotes (which typically begin with `| `) could appear invisible for certain users.  
  - Note: As a side effect of this fix, NPC Speech Emotes will only support keyword notification sounds; color highlighting is currently unsupported for these specific emotes.  

## [0.2.3] - 2026-03-09  
Third minor patch following the Midnight launch, resolving a few filter-related issues.  

### Fixed
- Resolved an issue where some users were unable to view or toggle all available filters ([#22](https://github.com/Raenore/Eavesdropper/pull/22)).  
- Resolved an issue where filters failed to update immediately upon switching profiles, previously requiring a UI reload or changing filters ([#23](https://github.com/Raenore/Eavesdropper/pull/23)).  

## [0.2.2] - 2026-03-07  
Second minor patch following the Midnight launch, resolving duplicate emotes when using the Prat chat addon.  

### Fixed
- Resolved an issue where duplicate emotes were being recorded in Eavesdropper history following a recent Prat update ([#19](https://github.com/Raenore/Eavesdropper/pull/19)).  

## [0.2.1] - 2026-03-05  
First minor patch following the Midnight launch, resolving some user-submitted bugs.  

### Fixed
- Resolved several issues regarding frame visibility in specific scenarios, such as "Hide In Combat" and "Hide When Empty" ([#16](https://github.com/Raenore/Eavesdropper/pull/16)).  
- Resolved an issue where some standard Blizzard emotes would incorrectly trigger a "targeted by emote" notification ([#18](https://github.com/Raenore/Eavesdropper/pull/18)).  

## [0.2.0] - 2026-03-02  
To start off the Midnight expansion, introducing Focus as a targeting option.  

### Added
- Settings now display your current priority in green within the Targeting category ([#12](https://github.com/Raenore/Eavesdropper/pull/12)).  
- Added the ability to use your Focus target for Eavesdropper's history!  
  - Focus can be set to: Override, Fallback, or Ignore.  
  - Override: Focus targets will always take priority over other targets.  
  - Fallback: Show focus only if there is no current target or mouseover.  
  - Ignore: Disregard the focus target entirely.  
- Added a new priority preset: Focus Only (ignores everything except your Focus target).  

### Fixed
- Resolved an issue where the scroll wheel failed to function when hovering near scrollbars on the Settings page ([#13](https://github.com/Raenore/Eavesdropper/pull/13)).  

## [0.1.5] - 2026-02-26  
Fifth minor patch for Eavesdropper, likely the final update before Midnight launch, barring any major issues. This patch addresses a specific visual bug with mouseover and target switching ("prioritize mouseover" specific).  

### Fixed
- Resolved a split-second text flicker that occurred when mousing over a new unit while having a prior target and then selecting them ([#11](https://github.com/Raenore/Eavesdropper/pull/11)).  

## [0.1.4] - 2026-02-25  
Fourth minor patch for Eavesdropper featuring a new way to identify global settings and resolving issues with specific options not toggling correctly.  

### Added
- Added an asterisk (*) to global settings and included information in tooltips to indicate settings that are not tied to specific profiles ([#10](https://github.com/Raenore/Eavesdropper/pull/10)).  

### Fixed
- Resolved an issue where certain settings failed to toggle on or off correctly ([#10](https://github.com/Raenore/Eavesdropper/pull/10)).  

## [0.1.3] - 2026-02-24  
Third minor patch for Eavesdropper featuring further bug fixes, primarily focusing on Secrets (which occur during combat, encounters, and PvP matches).  

### Fixed
- Resolved additional errors occurring within restricted environments, such as PvP, combat, and dungeons ([#9](https://github.com/Raenore/Eavesdropper/pull/9)).  

## [0.1.2] - 2026-02-24  
Second minor patch for Eavesdropper featuring bug fixes reported by the community via Discord and Bluesky.

### Fixed
- Fixed errors occurring within restricted environments, such as PvP, combat, and dungeons ([#6](https://github.com/Raenore/Eavesdropper/pull/6)).  
- Fixed "Hide When Empty" setting not applying correctly upon login or UI reload ([#8](https://github.com/Raenore/Eavesdropper/pull/8)).  
- Fixed occurrences of missing or invisible names in emotes and chat when the sender is from an opposing faction ([#7](https://github.com/Raenore/Eavesdropper/pull/7)).  

## [0.1.1] - 2026-02-23  
First minor patch for Eavesdropper after its initial release; includes minor improvements and clean-ups.  

### Added  
- Welcome message stating the current loaded profile and version (can be toggled) ([#2](https://github.com/Raenore/Eavesdropper/pull/2)).  
- Implemented `/ed help` to show all available commands ([#2](https://github.com/Raenore/Eavesdropper/pull/2)).  

### Fixed  
- Fixed an issue where minimap button positions and other settings failed to save in rare occurrences ([#5](https://github.com/Raenore/Eavesdropper/pull/5)).  
- Guarded against potential naming issues with certain NPC text and emotes ([#3](https://github.com/Raenore/Eavesdropper/pull/3)).  

## [0.1.0] - 2026-02-22  
Eavesdropper's initial release build, targeting Midnight Pre-Patch.  

### Added  
- Initial release.  

[unreleased]: https://github.com/Raenore/Eavesdropper/compare/0.8.0...HEAD
[0.8.0]: https://github.com/Raenore/Eavesdropper/compare/0.7.1...0.8.0
[0.7.1]: https://github.com/Raenore/Eavesdropper/compare/0.7.0...0.7.1
[0.7.0]: https://github.com/Raenore/Eavesdropper/compare/0.6.2...0.7.0
[0.6.2]: https://github.com/Raenore/Eavesdropper/compare/0.6.1...0.6.2
[0.6.1]: https://github.com/Raenore/Eavesdropper/compare/0.6.0...0.6.1
[0.6.0]: https://github.com/Raenore/Eavesdropper/compare/0.5.1...0.6.0
[0.5.1]: https://github.com/Raenore/Eavesdropper/compare/0.5.0...0.5.1
[0.5.0]: https://github.com/Raenore/Eavesdropper/compare/0.4.1...0.5.0
[0.4.1]: https://github.com/Raenore/Eavesdropper/compare/0.4.0...0.4.1
[0.4.0]: https://github.com/Raenore/Eavesdropper/compare/0.3.0...0.4.0
[0.3.0]: https://github.com/Raenore/Eavesdropper/compare/0.2.4...0.3.0
[0.2.4]: https://github.com/Raenore/Eavesdropper/compare/0.2.3...0.2.4
[0.2.3]: https://github.com/Raenore/Eavesdropper/compare/0.2.2...0.2.3
[0.2.2]: https://github.com/Raenore/Eavesdropper/compare/0.2.1...0.2.2
[0.2.1]: https://github.com/Raenore/Eavesdropper/compare/0.2.0...0.2.1
[0.2.0]: https://github.com/Raenore/Eavesdropper/compare/0.1.5...0.2.0
[0.1.5]: https://github.com/Raenore/Eavesdropper/compare/0.1.4...0.1.5
[0.1.4]: https://github.com/Raenore/Eavesdropper/compare/0.1.3...0.1.4
[0.1.3]: https://github.com/Raenore/Eavesdropper/compare/0.1.2...0.1.3
[0.1.2]: https://github.com/Raenore/Eavesdropper/compare/0.1.1...0.1.2
[0.1.1]: https://github.com/Raenore/Eavesdropper/compare/0.1.0...0.1.1
[0.1.0]: https://github.com/Raenore/Eavesdropper/releases/tag/0.1.0
