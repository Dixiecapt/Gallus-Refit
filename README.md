<img src="icon.png" width="160" alt="Gallus Refit">

# The Gallus Refit: a Long Haul Cruising Smack (1.6.4)

*Gallus Hold Fix 1.6.3 + Gallus Refit Support Patch 1.0.1 by Skeptic043*

*Red Yeti Shipwright*

**1.6.4 (16 Dec 2026): Skeptic043's support patch is now part of the refit.**
Skeptic043 sailed the Gallus long enough to file off her rough edges, and
offered his fixes to everyone. They come as a second small plugin beside the
refit, **Gallus Refit Support Patch**:

- the mahogany cubbies, shelves, chart desk, dash shelf, stern locker door
  and the deck house's dash panels take small items set down on them;
- climbing the side ladders from the water puts you on deck, not inside the
  deck house;
- the after companionway step is a ramp you can walk up without slipping into
  the crack;
- a little more rudder power for a firmer helm;
- the bow splash is quieter on deck, and quieter still below or asleep (no
  more roaring in a hammock forward);
- wider treads on the stern ladder;
- the calm launch runs only when she is first put in the water, never again
  under way (belt and braces on top of 1.6.3's fix);
- the deck house lids and gangway rest once they finish moving, and the
  generated teak and name-plaque pictures use less memory.

One switch was added to his patch (F1, *Gallus Refit Support Patch*, Logs):
*Hide Gallus Refit info lines*, off by default, so a log sent with a bug
report still shows what the refit built.

**If you are still on 1.6.1 or 1.6.2 and your Gallus keeps stopping dead every
few minutes under sail, this release (or 1.6.3) fixes it.**

**1.6.3 (14 Oct 2026):** she no longer stops dead under sail. Every 512 m
you sail, the game moves the whole world back to keep you near its centre;
the refit's launch safety took that for a fresh load and held her in heavy
water for 8 seconds, so she dropped from full speed to nothing and built up
again. Now it ignores the world's re-centring and never slows a ship that
is already under way. It still calms her when a save or the shipyard puts
her in the water. Thanks to the player who sent the report and the logs.

**1.6.2 (12 Oct 2026):** the bilge pump stands forward of the stern rail, so
the Topgallant Rail no longer hides it, and its crank is a little larger.

**1.6.1 (11 Oct 2026):** a guard for a first-day report of barrels and crates
vanishing when picked up. If it still happens to you, unticking *easy cargo
placing* in the game's Settings (General) should stop it; please send your
BepInEx `LogOutput.log`, which now names what caused it.

The Old Chronian mod's Gallus, a 13 m fishing smack with a bare hold, refitted
to live aboard: a fifth larger every way, a framed and ballasted hold you can
walk and crouch through, floors, a cabin under a deck house, a chart desk, a
berth, a stern pit by the tiller, a deck laid in teak, rails, ratlines, a
bowsprit net, ten liveries and three finishes. Everything is bought at the
shipyard, one piece at a time, with the ship's own parts. Nothing in the Old
Chronian mod itself is changed.

**This is an add-on. You need the original mod first.** The Gallus and the
whole Old Chronian fleet are the work of **Aquilartz**, the original modder.
His **Old Chronian** ship mod must be installed before this one: without it
there is no Gallus to refit. **Old Chronian Fixes** is needed as well. This
refit is made with his permission.

The illustrated brochure, `Gallus_Refit_Brochure.html`, is in this
package: open it in any browser.

## Requirements

- Sailwind, BepInEx 5 (installed by Thunderstore Mod Manager / r2modman)
- The **Old Chronian** ship mod by **Aquilartz** (the Gallus herself). It is
  a Discord mod, not on Thunderstore, so a mod manager cannot fetch it:
  install it by hand FIRST. This add-on does nothing without it.
- **Old Chronian Fixes** (Discord, with Old Chronian). Her bilge pump is the
  Caelanor's pump from that mod, cut down to her size; install it by hand
  too. Only the pump needs it: without it everything else still works, and
  the shipyard list shows "Bilge Pump: needs Old Chronian Fixes" in its
  place.

That is all it needs. It works with or without the Old Chronian Refit and
Dangerous Waters.

Optional:

- **Configuration Manager** (F1) to change settings in the game.

It runs beside NANDFixes and NANDTweaks. (NANDFixes 1.4.3's shipyard text wrap
could hang on long part names; this plugin guards it.)

## Install

Unzip into `BepInEx\plugins\`. You should get:

    BepInEx\plugins\GallusHoldFix\GallusHoldFix.dll
    BepInEx\plugins\GallusHoldFix\GallusTextures\         (45 pictures)
    BepInEx\plugins\GallusHoldFix\OldChronianReadable\    (the Gallus, readable)
    BepInEx\plugins\GallusRefitSupportPatch\GallusRefitSupportPatch.dll   (Skeptic043's fixes)

If you already have Skeptic043's support patch (1.0.0) from Discord, you can
delete it: BepInEx loads only the newer one.

Any folder under `plugins` will do, as long as the two folders stay beside
the DLL. Start the game. The settings file
`BepInEx\config\com.dixiecapt.sailwind.gallusholdfix.cfg` is written on the
first run.

## The Gallus, made readable

This plugin fits everything by measuring the Gallus's own hull, deck and
rigging, and the Old Chronian ship file as handed out keeps that out of
reach. So the package carries the Gallus again, identical but for that one
flag, in `OldChronianReadable\`. On the first start the plugin backs up the
stock `gallus` file in the Old Chronian folder as `gallus.orig.bak` and puts
the readable one in its place. It touches only the stock file it recognises,
says what it did in the log, and can be switched off (F1, Advanced settings,
"Swap in the readable Gallus"). She looks and sails exactly as before. If you
already have the Old Chronian Refit or Dangerous Waters, they have done the
same and nothing more happens. To undo it, delete `gallus` and rename
`gallus.orig.bak` back to `gallus`.

## What changes as soon as she loads

- **Her size.** 1.20 longer, 1.236 beamier, 1.20 deeper: about 16 m on deck
  and 4.6 m in the beam. Her weight and buoyancy follow. (Settings, Size,
  "Enlarge the Gallus" turns it off.)
- **Her hold.** You can walk forward from the foot of the aft ladder. Frames
  under every deck beam, a keelson, stone ballast, a bilge. Loft ladders at
  both hatches that stow themselves under the lid.
- **Crouching.** Aboard her your body is a man's height, so you use the
  game's crouch key to go under the deck, and you stand again by yourself
  where there is room.
- **Small things.** 100 m of anchor rope; no rain splashes inside the hull;
  her mast hammocks lifted clear of the rail.

## What you can buy, and where

Take her into any shipyard and look under **Other**. Prices are in that
port's own coin.

| Part | Option | Price / fitting | Weight |
|---|---|---|---|
| Cargo Hatch | Tented Skylight (as built) | 0 | 0 |
| | Barred Butterfly Hatches | 120 / 40 | 30 |
| | Raised Hatch, Grating and Canvas | 90 / 30 | 35 |
| | Deck House Hatch | 150 / 50 | 40 |
| | Deck House and Companionway | 260 / 80 | 90 |
| | Deck House and Companionway, Portholes | 210 / 70 | 95 |
| Platforms | Cargo Benches | 30 / 15 | 40 |
| | Cargo Beds (a cargo platform aft to starboard, a berth forward to larboard, caddy-corner) | 40 / 20 | 60 |
| | Forward Cargo Bed Only (the berth) | 35 / 18 | 50 |
| | Aft Cargo Bed Only (the platform) | 35 / 18 | 50 |
| | Raised Aft-Cabin Deck | 45 / 20 | 70 |
| | Aft-Cabin Deck, Bare Forepeak | 45 / 20 | 55 |
| | Fully Raised Deck | 50 / 25 | 80 |
| | Aft-Cabin Deck with Berth | 60 / 24 | 68 |
| Interior Bulkheads | Cockpit Bulkhead and Ladder (needs an aft-cabin deck) | 80 / 25 | 45 |
| Chart Desk | Chart Desk (needs the bulkhead); the dash shelf comes with it under a deck house | 40 / 10 | 14 |
| Built-in Shelves | Cubbies (needs an aft-cabin or fully raised deck) | 45 / 12 | 30 |
| | Shelves | 30 / 10 | 22 |
| | Cubbies and Shelves | 70 / 20 | 52 |
| Deck Lockers | Deck Locker, Butterfly Hatches | 60 / 15 | 20 |
| | Large Deck Locker, Removable Hatches (with the stern seat) | 80 / 20 | 28 |
| Deck Rail | Safety Rail | 90 / 30 | 25 |
| | Topgallant Rail | 140 / 45 | 60 |
| Ratlines | Ratlines on the Shrouds | 50 / 20 | 6 |
| Bowsprit Netting | Larboard Bowsprit Netting | 60 / 20 | 5 |
| Name Plaque | Name on the Nose, or Name on the Stern | 20 / 10 | 1 |
| Bilge Pump | the pump from Old Chronian Fixes, by her tiller; its own price | | |

**Wood and Paint** (fitting 15 each): Cedar with Oak and Fir 40; Oak and Fir
50; Tarred Black with White Trim and Cedar 40; Tarred Cedar with Red Trim and
Fir 45; White Paint with Black Trim and Cedar 45; Weathered White and Black
35; Weathered Oak and Fir 40; White Stuff on Cedar and Teak 75; Oak and Teak
85; Weathered Oak and Teak 70. The three teak liveries have the laid teak deck
and flush fore and aft hatches.

**Protective Coat**: None; Linseed Oil and Wax (satin) 30 / 10; Spar Marine
Varnish (gloss) 60 / 20.

Every part can be set back to None or "as built".

## Working her fittings

- Lids, leaves, hatches, ladders and covers: click them.
- Anything you can put things down on opens by its **iron ring** or **brass
  knob** instead, so the game still lets you set things on it: the cabin
  floor's storage hatch (rings), the chart desk, the dash shelf and the stern
  locker's door (knobs).
- **Chart desk**: click it to bring it down; click the knob for the port leaf;
  click the knob again for the two aft leaves (0.82 x 0.66 m). Once more
  folds it all away. It remembers how you left it.
- **Gangway ladder** in the cockpit's doorway: click it and it stands up as
  the door.
- **Canvas** on the raised hatch: click the roll to batten down over a shut
  grating; click the cover to take it off.
- **Large deck locker**: click a cover to lift both off; click the board at
  the pit's forward edge to lay them back.
- **Ratlines**: look at a rung and click to climb.

## Settings (F1)

The Configuration Manager shows the settings most players touch:

- **Name**: her name, the font (any font installed on your computer), the
  paint, bold, letter height.
- **Fittings**: chart desk height; flush teak hatches on or off; stone
  ballast and how many rows; hammock lift and stretch; the pump's size and
  place; the bowsprit net's reach; anchor rope length; rain splashes in the
  hold.
- **Crouch**: crouching on or off, standing height, crouched height, eye
  height when crouched.
- **Finish**: deck sheen, inside sheen, waterline height.
- **Size**: enlarge the Gallus.

Tick **Advanced settings** in the Configuration Manager for the rest (the
size factors, which parts the shipyard offers, frame spacing and so on).
Most of those take effect when she next loads.

One caution: the switches that end "at the shipyard" decide which parts the
yard offers. Set them before you buy anything. The game remembers what you
bought by each part's place in the list, and switching Platforms or the
liveries off later moves every part after them.

## Adding it to a save, and taking it out

Safe to add to a save that already has a Gallus: she loads as built, at her
new size, and the new parts are simply there to buy. If you take the plugin
out again she goes back to how Old Chronian built her; things you had put on
its floors and shelves will be where the floor used to be, so empty her
first.

## Reporting bugs

Send `BepInEx\LogOutput.log` from the session, with what you were doing. The
plugin writes a line for everything it builds, and the answer is nearly
always in there. Discord: the Sailwind modding channels.

## Credits and licence

**The Gallus and the Old Chronian ships are by Aquilartz, the original
modder.** This is an add-on to his Old Chronian mod, made with his
permission; nothing of his is changed, his mod is needed first, and the one
file of his carried here is his Gallus made readable (see above).

**The Gallus Refit Support Patch is by Skeptic043**, who gave it to the refit
freely; its one change here (the log switch) is marked in its source.

The refit is by Dixiecapt (Red Yeti Shipwright), with Claude (Anthropic)
drafting the code to his direction. The pump is Old Chronian Fixes' Caelanor
pump; it is not bundled and stays its author's.

The Gallus Refit (c) 2026 Dixiecapt. Free to download and play. Seek
permission to alter. You may share the link; you may not repackage, sell, or
re-upload the plugin. Ko-fi: ko-fi.com/dixiecapt
