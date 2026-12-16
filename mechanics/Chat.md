# Chat
source: https://www.poe2wiki.net/wiki/Chat
last_edit: 2026-12-08T09:47:47Z
status: NOT edited since 1.0.0 (Dec 11, 2026), check patches/Version 1.0.0.md
categories: Interface

The Chat interface shows chat channels and messages from other players. It also shows character and quest dialogue and some system messages. There are some commands that can be typed into chat to do various things.

__TOC__

## Channels
There are several different channels of communication which appear in the chat window. Each of these can be toggled on and off by buttons at the top of the chat interface.
* Local: sent to everyone in your current area instance.
* # Global: has numbered channels.
* % Party: sent to everyone in your current party.
* @ Whisper: sent to a named character.
* $ Trade: has numbered channels.
* & Guild: sent to everyone in your current guild.

## Shortcut keys
* Ctrl+Alt+Click on an item to copy it into chat.
* Enter: Open chat interface.
* Ctrl+Enter: Open chat interface and set it to whisper your most recent whisper recipient.
* Shift+Enter: Open chat interface and set it to chat to Global. This will turn Global on if it is toggled off.
* Ctrl+Shift+Enter: Open chat interface and set of to chat in Party.

## Commands
Chat commands are commands that can be typed into the chat window. They are prefixed with a "/"

{| class="wikitable"
|+ Chat commands
|-
! /played !! displays how long you have played this character for
|-
| /age || displays how long ago you created this character
|-
| /remaining || displays the number of monsters remaining in the area
|-
| /deaths || displays how many deaths you have incurred
|-
| /ladder || shows the top ten characters on the current ladder
|-
| /destroy || destroys the item on your cursor (be careful!)
|-
| /whois || displays some information about a character by name
|-
| /itemlevel || displays the level of an item on your cursor
|-
| /bug || reports a bug and gives you the report reference number
|-
| /ignore || ignores an account by character name
|-
| /unignore || stops ignoring an account by character name
|-
| /clear_ignore_list || removes all accounts from your ignore list
|-
| /invite || invites someone to your party by name
|-
| /friend || adds a friend to your list by name
|-
| /autoreply [message] || Autoreply to whispers with a custom message.
|-
| /afk [message] || Autoreply to whispers that you are AFK. Performing any action, including chatting, will cancel AFK mode.
|-
| /dnd [message] || Autoreply to whispers that you are DND and ignore all incoming messages.
|-
| /global [X] || changes to global chat channel X.
|-
| /trade [X] || changes to trade chat channel X.
|-
| /hideout || warps you to your personal Hideout.
|-
| /guild || warps you to your Guild's Hideout.
|-
| /reset_XP || Resets your experience per hour calculation.
|-
| /save_hideout|| Saves the current Hideout layout to a file that can be later loaded or shared.
|-
| /itemfilter || allows you to specify a filter by name to instantly switch to using it
|-
| /kills || displays how many experience granting kills you have accrued
|-
| /leave || Leaves the current party
|-
| /ResetAtlas || Resets your Atlas when it is in a bricked state
|-
| /convertracereward || Converts race reward items into account bound microtransations
|-
| /reclaimjewels || Reclaims jewels that were socketed in removed jewel sockets.
|-
| /reclaimexpeditioninventories || Reclaims any items left in deprecated expedition inventories, like the Recombinator and Expedition Vendors.
|-
| /reclaimsocketboundtattooedrunes || Martial Artists can enter the chat command to reclaim Legacy Runes that have been Tattooed.
|}

## Version history
{{Version history table header}}
{{Version history table row|1.0.0|
* Aldur's Legacy Runes are now Socket-Bound. Because of this change, Legacy Runes can no longer be socketed in the Martial Artist Runic Meridian Tattoos. Martial Artists can enter the /reclaimsocketboundtattooedrunes chat command to reclaim Legacy Runes that have been Tattooed.
}}
{{Version history table row|0.5.0|
* You can use the '/reclaimexpeditioninventories' chat command to reclaim any items left in deprecated inventories, including those of the Recombinator and Expedition Vendors.
}}
{{Version history table row|0.2.0|
* 12 Jewel Sockets have been removed from the Passive Skill Tree. Existing characters with Jewels in these removed sockets can reclaim their Jewels to their main inventory using the new /reclaimjewels chat command.
}}
{{Version history table row|0.1.0f|
* (Hotfix 3) Fixed a bug where inherent Weapon Skills weren't showing when linked in chat or trade windows.
}}
{{Version history table row|0.1.1e|
* Enabled the "/convertracereward" chat command in Path of Exile 2 which can be used on Race Reward items to convert them to account-bound microtransactions.
}}
{{Version history table row|0.1.1c|
* Added the "/ResetAtlas" chat command which can only be used to reset your Atlas when it's in a bricked state (no available maps).
}}
{{Version history table row|0.1.0|
* Introduced to the game.
}}
{{Version history table end}}

{{Sister|poewiki}}
