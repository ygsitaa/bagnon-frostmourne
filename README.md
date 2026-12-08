# Bagnon 2.13.3 – enlarged backpack fix (WotLK 3.3.5a)

Fork of [Bagnon](https://github.com/tullamods/Bagnon) 2.13.3 fixing stale item slots on servers where the backpack is larger than 16 slots (tested against the +4 backpack bonus on Whitemane's *Frostmourne Rebuffed*).

## The bug

Backpack items were not refreshed after being used, moved or removed: the bag window had to be closed and reopened to show the real state.

Bagnon keeps a shadow copy of every slot and only notifies the UI about slots it knows. The backpack size was read **once**, at `PLAYER_LOGIN`, and never re-checked, unlike bags 1-4. If the size is not final at that moment (or grows afterwards), the missing slots are never registered and their updates are silently ignored.

## Changes

- `utility/itemEvents.lua`
  - `UpdateBagSizes()` now also re-checks the backpack (and the main bank while at the bank).
  - `UpdateItem()` self-heals: a slot that exists in game but is unknown to the shadow copy is registered instead of ignored.
- `components/itemFrame.lua`
  - `ITEM_SLOT_ADD` now refreshes the button if it already exists.
  - Nil-check in `Layout_BagBreak()` to avoid a Lua error when a slot is missing.

No other file is modified.

## Installation

Copy the folders into `Interface\AddOns`, replacing the existing ones, then `/reload`.
