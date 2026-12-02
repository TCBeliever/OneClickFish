# Changelog

## 0.1.0 (2026-10-09)

- One key casts Fishing; while the bobber is the soft target the same key loots it. The soft-target interact settings are on only while the line is out and put back afterwards, also at login after a crash or a reload mid-cast.
- A fishing pole from your bags is equipped before the cast, and a fishing hat if one is picked (what was worn before is put back when fishing mode goes off); the catch is looted at once; a chime when the line lands.
- A lure picked from the bags: what is left of it on the HUD, the cast button amber when the pole wants one, and optionally applied by the button before a cast.
- Music and ambience lowered while the line is out, sound effects optionally boosted; levels in the settings.
- Session HUD: casts, catches, catches per hour, value, gold per hour, time, the catches of the session under them (count, value, hover for the item), the channel draining along the bottom, and a Reset button. Prices from Auctionator or TSM, else the vendor. Gone after five minutes without a cast (adjustable), a new session after thirty.
- A cast button on screen wearing the equipped pole, showing its key, with its tooltip: left click casts or loots, right click opens the settings. A minimap button with the Fishing profession's icon: left click switches fishing mode on or off, right click opens the settings.
- Settings window in three tabs (Fishing, HUD, General) with a key capture and a note on where prices come from; `/ocfish`, `/ocfish on|off`, `/ocfish reset`, `/ocfish restore`; the addon compartment and the game's AddOns list.
- `OneClickFish.GetStats()` and `OneClickFish.RegisterCallback(fn)` for other addons.
- Locales: enUS, zhTW.

## 0.2.1 (2026-10-10)

- Sound kept in the background while the line is out (the game's own *Sound in Background*, switched on for the cast and put back after), so the splash is heard from another window. On by default; a check box under *Sound while the line is out*.
- The three sound switches no longer depend on each other: *Louder sound effects* works with *Lower music and ambience* off.
- HUD: each number has its own label. The first row is Casts, Catches and Catch/hr side by side, the rate row Gold/hr and Time, laid out like tab stops with a fixed gap; a value's slot only widens, so ticking numbers do not shift the labels after them. In zhTW the HUD's terms stay English (Casts, Catches, Catch/hr, Est. value, Gold/hr); the lure stays Chinese.
- The lure list is skill lures only: the fish-named lures from Dragonflight on (Scalebelly Mackerel Lure and the like, 誘餌) are a buff on the player, not an enchant on the pole, so the pole read as bare and one was used before every cast. Writhing Wiggleworm (Midnight), the old lures and the hats stay.
- HUD: the rows of pairs share a grid. Each label sits at its column's stop with its value right behind it, and the last pair of a row hugs the right edge, so every row ends flush there; the stops spread over the box's width. The box widens for the numbers rather than cut them; only a catch's name is cut. Time is Time in zhTW as well.
- The lure is put on by the button only when the pole has none at all. One that is on, another kind or one about to run out, is never replaced, and a second press right after applying one no longer applies another.

## 0.2.2 (2026-10-10)

- Shift + left click on the cast button switches fishing mode off, as the minimap button does. The key's click now comes in as a button of its own, so a Shift in the key (SHIFT-F) is not taken for it.

## 0.2.3 (2026-10-10)

- HUD: the catches are listed worth the most first (the value of the catch, then its count), ten to a page, up to fifty kinds; the mouse wheel turns the page, a page number under the list says where you are. Before, the list stopped at eight kinds, most caught first, and a dear catch could fall off it.

## 0.2.4 (2026-10-12)

- The cast button can be resized: *Button size* on the HUD tab (50% to 250% of the game's action buttons). A size asked for in combat is applied when combat ends.

## 0.3.0 (2026-10-13)

- Lures: two wrong item IDs put right, Worm Supreme (118391, was 124674, a Darkmoon doughnut) and Sharpened Fish Hook (34861, was 34832, a lager), and Feathered Lure (62673) added; the list runs by item ID, newest first.
- The `OneClickFish` global with `GetStats` and `RegisterCallback` for other addons is gone.
- Fishing is known by the spells Retail casts: the old ranks from before Mists of Pandaria and Fishing Journal (271990, not a cast) are off the list.
- THIRD_PARTY_NOTICES.md: what is adapted from EasyFishing, with its MIT License in full.

## 0.3.1 (2026-10-13)

- At login, a word in chat when BetterFishing or EasyFishing is on as well: they switch the same interact and sound settings for the cast, and with two of them putting back each other's values the settings could stay on after fishing.

## 0.3.2 (2026-10-14)

- Patch 12.1.5: the toc lists 120105 as well as 120100.

## 0.3.3 (2026-10-14)

- A Lua error before the cast with a fishing hat picked (Core.lua:342, *attempt to call a nil value*): the game no longer has the old global `GetItemCount`, so the hat, the head piece put back after, and the lure applied by the button now count items with `C_Item.GetItemCount`.
- Also in this upload, the two versions not uploaded on their own: patch 12.1.5 (the toc lists 120105 as well as 120100), and from 0.3.1, at login a word in chat when BetterFishing or EasyFishing is on as well, since the two put back each other's interact and sound settings and they could stay on after fishing.

## 0.4.0 (2026-11-01)

- The settings window is laid out like SmartVoidcore's: a tab strip (Fishing, HUD, General), the tab's pages on the left (Fishing mode, Casting, Sound, Lure and hat; Cast button, Session HUD; Appearance, Prices), the page on the right under its title and a line of explanation.
- Two themes, picked under General > Appearance: Tide (blue) and Obsidian (black-gold). They colour the HUD as well; amber, green and red mean the same in both. The window's size is set there too (130% as before).
- Switches read Off left of the track and On right of it, the side in force lit; the line under a switch says what Off does and lines up with its label. The longer explanations moved from tooltips to the page they belong to.
- Music, ambience, the cast button's size, the HUD's size and the window's size are sliders, the title above with the value at its right; the minutes before the HUD hides are typed in (1 to 30).
- zhTW wording shorter and plainer throughout the window; the English smoothed as well.

## 0.4.1 (2026-11-04)

- The HUD's background can be made see-through: *Background opacity* on HUD > Session HUD, 0% (none) to 100% (solid), 80% as before.
- The line around the HUD can be switched off there too: *Show the HUD border*.
- The settings window is a little taller (470, was 440), so the Session HUD page fits with the two of them.

## 0.4.2 (2026-11-04)

- The line under the Session HUD page title says only what the HUD does not show: counting starts with the first cast, and after 30 minutes without a cast the next one starts a new session. It no longer lists the numbers the HUD shows beside it, and zhTW writes the 30 as digits.

## 0.4.3 (2026-11-04)

- The settings read like other addons' settings: a switch says what it does in its label, and anything more is in its tooltip. The line under each switch saying what Off does is gone; the ones that told something (the key still casts with the button hidden, the session is still counted with the HUD hidden, /ocfish opens the settings without the minimap button) are tooltips now.
- Only three pages keep a line under their title, each a rule for the whole page: Sound (applied while the line is out), Lure and hat (pick the ones to use) and Prices (market price with an auction addon, else vendor). The rest of what those lines said moved to the control it concerns: the auto-lure press in its tooltip, the hat in the hat row's tooltip, the 30-minute reset in the Reset session button's tooltip.
- Labels: *Auto loot* (the game's own name), *Chime on cast*, *List catches*, *Size*, *Background*, *Show border*, *Lock positions*. zhTW: resetting the count is 歸零 everywhere (the HUD's button, the settings, chat).
- The cast button's tooltip says why it is coloured (green: ready to loot; amber: no lure on the pole), drops the line describing itself, and leaves out "Drag: move" while positions are locked; the HUD's tooltip likewise. The minimap and HUD tooltips have one action per line.
- Chat: shorter lines for no key set, a key taken from another action, /ocfish restore, and another fishing addon on as well.
- The settings window is back to 440 tall.

## 0.4.4 (2026-11-04)

- The lure and hat icons on the settings page are framed the way the game frames icons, as CombatKit's are: a thin black line round each, with a faint light line just inside, so an icon with a dark ground keeps its edge on the dark page. They no longer sit in a coloured box.
- The one picked has a ring in the accent colour; the one under the mouse has a dimmer ring, so the picked one still stands out. The X (none) is an empty black slot.

## 0.4.5 (2026-11-04)

- *Apply before casting* is greyed out while no lure is picked (the X), since it has nothing to put on then. It keeps its setting.
- Each lure shows how many are in the bags, in the corner as the bags do.
- The lure picked stays in the row when the last one is used, grey with a red 0, so the page still shows which one is set. Before, it dropped off the row and nothing looked picked, though the setting still pointed at it and the cast button turned amber. A hat picked but no longer with you stays the same way, grey.

## 0.4.6 (2026-11-11)

- Simplified Chinese (简体中文): the whole addon, picked under General > Appearance > Language or followed from a zhCN game. The mainland client's words where they differ from zhTW (设置, 窗口, 商人, 边框); the HUD's numbers keep their English names as in zhTW.
- Also in this upload, the versions not uploaded on their own since 0.4.0: the HUD's background opacity and a switch for its border (0.4.1); settings worded like other addons', a label for what a switch does and anything more in its tooltip (0.4.2, 0.4.3); lure and hat icons framed as the game frames icons, the picked one ringed in the accent colour (0.4.4); lure counts in the corner, the picked lure kept in the row grey with a red 0 when used up, and *Apply before casting* greyed while no lure is picked (0.4.5).

## 0.4.7 (2026-11-12)

- Session HUD page: *Reset after* sets how many minutes without a cast start a new session (30 by default, 2 to 120).
- A session also ends when you change zones (as soon as the zone changes, not at the next cast) and when you log out or switch characters. A /reload keeps it. A loading screen that has not told the zone yet does not count as a change.
- Copy: shorter tooltips. *Reset after* says a zone change or a logout resets too, and the Reset session button has no tooltip any more. *Chime on cast* says it plays when the bobber lands, not when a fish bites. *Auto loot*: fishing only. The key's tooltip no longer says it does nothing in combat (it keeps doing what it did last). *Keep sound in the background* has no tooltip (it said what the label says). The page holding the cast button and the minimap button is *Buttons* (按鈕). zhTW says 商人 for the vendor, as the game does. enUS: *Equip a pole automatically*; chat says "Can't change that in combat."

## 0.4.8 (2026-12-02)

- Patch 12.1.7: the toc lists 120107 as well, so the game no longer shows the addon as out of date.
