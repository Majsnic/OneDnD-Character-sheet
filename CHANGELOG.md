# Changelog

All notable changes to One DnD Character Sheet. Newest first.

## 1.15.0 – 2026-12-28

### Changed
- **The homebrew feat form is English-only.** It no longer asks for a Czech name, prerequisite, ability score increase or description (reported on Discord). The note it creates is a plain English feat note.
  - New feats go into English category folders (*General Feats*, *Fighting Style Feats*, *Epic Boons*, *Origin Feats*). A feat library that already has the older bilingual folders keeps using them, and existing bilingual feat notes still work.
  - Settings hints and placeholders that showed Czech folder names now use English examples.

### Fixed
- **Official character sheet PDF export works on iPhone and iPad** ([#13](https://github.com/Majsnic/OneDnD-Character-sheet/issues/13), reported by @camro234). It failed with "Can't find variable: Buffer" because it used a desktop-only function; it now builds the PDF the same way the Deloaf export does. The PDF made on desktop is byte for byte the same as before.

## 1.14.0 – 2026-12-24

### Added
- **Bonus to every ability check** (Stone of Good Luck): added to every skill, the passive senses and initiative.
  - Items: Add Item has an *All ability checks* field next to *All saving throws* (`check_bonus` on the item note), counted while the item is equipped (and attuned, if it needs it).
  - Homebrew features: *Add a bonus to a stat* has a new target, *All ability checks*, lasting while the feature does.
  - The Stone of Good Luck is recognised by name (+1 to ability checks and saving throws), so existing notes need no change. D&D Beyond items bring `check_bonus` along, and Refresh doesn't count it twice.

## 1.13.1 – 2026-12-21

A security update. Please update, especially if you import characters from zips other people share, or import from D&D Beyond.

### Security
- **Character zip import can no longer write outside its folders** (path traversal, reported privately by [@jtcarrasco](https://github.com/jtcarrasco)). File names, folders and the data folder id from a zip are cleaned: no `..`, no folders where a single name belongs, never the vault's `.obsidian` folder. Only notes and pictures are written, and every path is checked to stay inside its folder before anything is written.
- **Imported notes can't bring in code.** Every code block and piece of inline code in a zip's notes (character note, data notes, items, spells) comes in as plain text. That covers Dataview JS, Meta Bind JS, JS Engine, Templater and any other plugin. Only the sheet's own blocks stay: its trackers, its tab buttons (always replaced by the plugin's own copy), its inline fields, and Obsidian's core Bases / search blocks. The import window says which notes had code turned into text. A character exported from this plugin imports unchanged.
- **D&D Beyond text can no longer create code blocks** in notes or on the sheet (reported by [@jtcarrasco](https://github.com/jtcarrasco)). Backticks in descriptions, traits, notes and names become apostrophes and runs of `~~~` are cut to `~~`, so homebrew text can't run as Dataview JS, Meta Bind JS or similar.
- **Safer handling of HTML from D&D Beyond and of spell text sent to Atlas** (GitHub code scanning). Tags are removed until none are left, entities are decoded in one pass, and `<` / `>` stay encoded, so text can't turn into a tag in a note. Party names are written as properly escaped YAML, and the hidden data folder's CSS rule uses the browser's own escaping.

## 1.13.0 – 2026-12-16
### Added
- **Import from D&D Beyond writes notes for what your vault doesn't have.** Spells, items and companion creatures with no note in the vault are listed before the import (one checkbox per group: spells, magic items, weapons/armor/gear, creatures), and a note is written for each, filled in from D&D Beyond, then linked on the sheet:
  - **Spells** in the same format as the plugin's spell notes (level, school, casting time, range, components, duration, attack/save, damage, upcast, full text), filed in the subfolder for their level. A 2024 summon spell's creature (Summon Dragon, Animate Objects...) is kept inside the spell note as a `statblock` block.
  - **Items** with the item schema filled in (damage, properties, mastery, range, armor class, attunement, magic bonus, AC bonus, other bonuses, cost, weight), so Equip computes them right away. Filed by rarity.
  - **Creatures** (familiars, companions, wild shapes) as statblock notes, and added to the sheet's Creatures tab.
  - Notes go into the Spell / Item / Monster library folders from Settings. When one isn't set, into the folder that already holds most of your spell / item / creature notes (spells into its level subfolders, items into rarity subfolders); a "D&D Beyond" folder only when the vault has none yet. The dialog shows where each group goes. Notes are tagged `DnD-Beyond` (homebrew ones also `Homebrew`) with their book as `source`.
- **Refresh from D&D Beyond** offers the same notes ("New notes in your vault" group) and links them: new spells, new items, items already on the sheet without a note, and creatures.
- **Export PDF: choose the sheet.** Export PDF now opens a large window with both sheets side by side, already filled in with your character (scroll through every page); click the one you want. Left: the official Wizards of the Coast sheet (as before). Right: the **deloaf character sheet** (sheets.deloaf.ca), filled in from the sheet:
  - Abilities, saves, skills (half circle = proficient, full circle = expertise, with the bonus they add), training, senses, actions / bonus actions / reactions, spellcasting and slot totals, physicality (grapple DC, carry, jumps), AC, max HP, hit dice, initiative, features, equipment, inventory, attuned items and coins.
  - **Spells & Abilities** lists every spell by level with casting time, Concentration / Ritual, range, attack or save DC, and the Somatic / Verbal / Material circles; limited-use abilities (Channel Divinity...) follow.
  - Characters with many spells, items or features get the **extended 3-page version** automatically: page 2 holds features (with their text) and inventory, page 3 has 96 spell rows in two columns.
  - The session box (current HP, conditions, concentration), death saves, Heroic Inspiration and used slots stay empty for play, and every field stays editable.
  - Saved as "<Name> - Character Sheet (deloaf).pdf" next to the character note.
- **PDF exports list upcast spells** like the Spells tab's ↑ rows: a spell with upscale text also appears at each higher level the character has slots for, as "Name (upcast)" with the effect for that level (e.g. Guiding Bolt (upcast) 5d6 Radiant at 2nd level). On the official sheet a full level keeps its own spells and drops upcast lines first.
- **Items can add to saving throws** (Cloak of Protection, Ring of Protection): Add Item has a *Saving Throw Bonus* field, stored as `save_bonus` on the item note. While the item is equipped (and attuned, if it requires attunement) the bonus is on all six saving throws; unequip it and it comes off. Items imported from D&D Beyond get it automatically (before, it landed in "other bonuses" and did nothing). For an item note you already have, add `save_bonus: 1` to its properties.
- **Progress box for D&D Beyond import and refresh.** A box in the corner shows each step (fetching, writing notes with a bar and "12 / 40", updating abilities, spells, inventory...), so a big character no longer looks frozen. The refresh window closes as soon as you click Apply.
- **Advantage and Disadvantage on skills**: a green **A** or red **D** next to the skill's bonus, like D&D Beyond's sheet (hover it for the reason, e.g. "on checks made to hide"). It comes from D&D Beyond on import and refresh, from a new *Adv* checkbox in Update Character Sheet, and Stealth shows **D** while equipped armor gives Disadvantage on Stealth.
- **Refresh from D&D Beyond updates current HP, temporary HP and Heroic Inspiration** too (each listed as a change you can untick).
- **Skill totals match D&D Beyond.** Import and refresh now add what D&D Beyond adds: bonuses to a skill or to all / one ability's checks (Gloves of Thievery, Stone of Good Luck), Jack of All Trades' half proficiency, and bonuses to passive Perception / Investigation / Insight. An item's bonus only counts while it's equipped (and attuned, if it needs it). Refresh offers a skill's new total when it differs (e.g. "Sleight of Hand: +10 → +15").
- **Drink a potion: temporary effects.** Potions and other consumables get a **Drink** / **Use** button in the inventory. It uses one up and starts an **Active Effect** on the Conditions tab: a Potion of Frost Giant Strength makes STR 23 (and everything built on it) until you end it with ✕ or rest. An hour or less ends on a Short Rest, everything on a Long Rest. Ending it gives back exactly the old score. Works for any item with `set_scores` ("your score becomes N"), ability bonuses, a save or AC bonus, or temporary HP (Potion of Heroism); the SRD potions are recognised by name, so existing notes need no change. Refresh from D&D Beyond leaves a running effect on top.
- **"Your score becomes N" items** (Amulet of Health, Gauntlets of Ogre Power, Headband of Intellect, Belts of Giant Strength) work when equipped (and attuned). Add Item has an *Ability Score Becomes* row and a *When Used* section (temporary HP, duration, consumable), and D&D Beyond items bring `set_scores` along.
- **Portrait: "From vault..."** next to Browse picks an image already in the vault (works on phones too).
### Changed
- **Skill marks are drawn crisply** in the text color: empty ring = not proficient, filled dot = proficient, filled dot inside a ring = expertise, like D&D Beyond (before, expertise was a red font symbol that some fonts drew badly).
### Fixed
- **D&D Beyond ability scores were too low for some characters.** Items that set a score (Amulet of Health: CON 19, Gauntlets of Ogre Power) now count while equipped and attuned, and an Ability Score Improvement taken as +1/+1 or +2 now adds to the abilities picked on D&D Beyond. An unused potion (Potion of Giant Strength) no longer counts. Max HP follows the corrected CON.
- **Spells no longer show twice when the vault has two notes with the same name** (e.g. your compendium plus another plugin's SRD spell pack). The second copy showed as an extra, often empty row on the Spells tab. Each spell now uses one note: a link with a folder uses that note; otherwise the note in your Spell library folder (Settings), else in the folder that holds most of your spell notes, else the note in this sheet's format. Applies to the Spells tab, combat summary, actions, Atlas card and both PDF exports. Removing a spell also works for links that include a folder.
- **"+ your spellcasting modifier" is replaced with the number** in every common wording ("+ your spellcasting modifier", "+ spellcasting ability modifier", "plus your spellcasting ability modifier", "+ spellcasting mod"); before, only "+ your spellcasting ability modifier" was. After dice the bonus joins them ("3d6 Fire + your spellcasting modifier" → "3d6+5 Fire"), so the dice roller rolls it too, and upcast rows keep it ("4d6+5 Fire"). Spells tab, cantrip attacks in Actions, Atlas card and PDF exports.
- **Picking a portrait from inside the vault no longer makes a copy of it** in the attachments folder. Newer Obsidian versions stopped telling plugins where a picked file is on disk, so every pick was copied; the plugin now asks Electron for the location the new way, and also recognises the same picture (same name and content) anywhere in the vault.
- Import matches spell and item notes loosely (case, spaces and punctuation ignored, "Leather" → "Leather Armor"), so "Enlarge/Reduce" finds your "Enlarge-Reduce" note instead of being reported as missing.
- D&D Beyond "custom items" (typed in on the character) are imported as inventory rows.

## 1.12.1 – 2026-12-10
### Changed
- **Atlas VTT card: spells show only their short line** (casting time · range · hit / DC · effect), like the sheet's Spells tab, instead of the whole spell note. The full text can be turned back on in Settings → Atlas VTT → **Spell descriptions on the Atlas card**, for players who see the card through Atlas Online.
- **Atlas VTT card: feature names are coloured.** The bold-italic names of features, traits and actions use the accent colour (like spell names), so they don't get lost in long text. Only our character cards change; other Atlas statblocks look the same.
### Fixed
- With spell descriptions on, spell notes from other compendiums no longer bring their header lines onto the Atlas card ("*Evocation Cantrip (Bard, Cleric…)*", "**Casting Time:** Action", Range, Components, Duration).

## 1.12.0 – 2026-12-09
### Added
- **Show any feature on the Actions tab.** Features tab → Edit Features has a new **Show on Actions tab** choice for each feature: Automatic, Action, Bonus Action, Reaction, Other, or Don't show. A feature with uses, homebrew ones included, then gets a row with its Uses boxes in that section, like Channel Divinity, and ticking either one updates both. Saving Edit Features updates the Actions tab right away. Automatic keeps the plugin's own rule (Rage, Second Wind, Channel Divinity…); Don't show hides even those.
### Fixed
- Saving **Edit Features** no longer drops data stored on a feature that the window doesn't show.
- **Edit Features** shows each feature in its own framed box, so it's clear which settings belong to which feature.
- The ability score boxes show the modifier centred between the ability name and the score.
- On a phone, the Actions tab's attack table puts the name on its own line with Range / Hit-DC / Damage underneath (like the Spells tab), so the column headers no longer overlap.
- **Unarmed Strike** card lists its three options like D&D Beyond (*Damage*, *Grapple*, *Shove*), with your own damage and Grapple / Shove save DC filled in (Monks: Martial Arts die, and the better of Strength or Dexterity for the DC).
- Cleared the Obsidian community page's CSS warnings: no `!important`, `:has()` or multi-column properties left in `styles.css`. The look is unchanged.

## 1.11.9 – 2026-12-08
### Fixed
- **Spell pickers listed spells twice and offered other classes' spells** (Create Character, Update Character Sheet, Level Up). Spell notes from other compendiums named by slug (`mage-armor`, `absorb-elements-xge-converted`) didn't match the plugin's class lists, so they were offered to every class, and they appeared next to the plugin's own note of the same spell. Now:
  - each spell shows once by its real name ("Mage Armor"); when a vault has two notes of the same spell, the plugin-style note is used;
  - the class check uses that real name; for spells the plugin doesn't know, it reads the classes from the note itself (a `classes` property, `spell/class/...` tags, or the "Level 1 Abjuration (Druid, Ranger, …)" line).

## 1.11.8 – 2026-12-08
### Fixed
- **Spells from other spell compendiums landed under Cantrips** (Atlas VTT character card, Spells tab, Create / Level Up wizards). The sheet only read the level from the `Spell level` property used by its own spell notes, so notes from SRD 5.2.1 vaults or other importers counted as level 0. It now also reads:
  - `level`, `spell_level` and similar properties, including values like "1st" or "Cantrip";
  - level tags such as `spell/level/1` or `cantrip`;
  - the note's own "Level 1 Enchantment" / "Evocation Cantrip" / "1st-level evocation" line, when nothing else says the level.
- Spell notes tagged `#spell` (lower case) or `#spell/...` are recognised as spells too.
- The Atlas spell line also reads `casting_time` / `range` style properties, so those spells show their casting time and range instead of dashes.
- **AC from rings, cloaks and other non-armor items** (#10). Items like a Ring or Cloak of Protection added nothing to AC, and every AC recalculation (equipping or attuning anything) wiped a bonus typed in by hand. Items now take an `ac_bonus` (and `ac_bonus_no_armor: true` for Bracers of Defense-style "no armor, no shield" items). It counts while the item is equipped, and attuned if it requires attunement. An `armor_class_bonus` already typed onto such an item works too. The homebrew item creator has a new **AC Bonus** section for these.
### Added
- **More than one mechanic per homebrew feature** (#9). The mechanic editor (homebrew classes, subclasses, species and features) has **+ Add another mechanic**, so one feature can give +1 STR *and* +1 CHA, or +1 STR and +1 Athletics. Bonuses to the same stat add up and resistances merge. A feature keeps one Choice, one Limited-use resource and one Granted action. Features saved by older versions keep working unchanged.
- **+ Add Class Features** in Update Character Sheet → Features (#8). Puts back class and subclass features that were removed by accident, up to your current level in each class, and skips anything already on the list.
- **Edit the built-in classes** (#8). Settings → Homebrew Content → **Built-in Classes** lists the plugin's own classes with an **Edit** button. It saves your own copy of that class: change, add or remove features, rewrite descriptions, and give features mechanics (a mechanic you add replaces the built-in one for that feature). Create Character, Level Up and + Add Class Features use your copy, and characters keep what they already have. **Reset to default** brings the original back.

## 1.11.7 – 2026-12-07
### Added
- **Refresh from D&D Beyond.** Pulls the character's latest version from D&D Beyond and shows what changed before anything is written:
  - level, class, subclass, species, background, Armor Class and max HP;
  - ability scores, saving throw and skill proficiencies (Expertise included), languages, special senses and armor / weapon / tool training;
  - new features, spells, items, coins and resistances, plus quantity and equipped changes.

  Tick what to take and click **Apply**. Anything that would *remove* something from the sheet (a spell, an item, a language) starts unticked, because the sheet may hold things D&D Beyond doesn't know about. Current HP moves only by the change in max HP; spent uses and slots, conditions, notes and backstory are never touched.
  - Characters imported from D&D Beyond refresh straight away. Others ask once for their D&D Beyond link; the character must be set to Public there.
  - Spells with no spell note in the vault are listed but not added.
### Changed
- **Character menu.** The Overview card's Export / Update Character Sheet / Level Up buttons are now one **☰** button in the same spot, bottom left of the card. It opens a menu with Update Character Sheet, Level Up, Export and Refresh from D&D Beyond (a dropdown on desktop, a bottom sheet on a phone).

## 1.11.6 – 2026-12-07
### Added
- **Counters for class resources** (#7). These features now get Uses boxes on the Features tab, and the number follows the level in that class:
  - **Rage** (Barbarian): 2 / 3 / 4 / 5 / 6 at levels 1 / 3 / 6 / 12 / 17. It also has a row in the Actions tab's Bonus Actions, like Lay on Hands.
  - **Channel Divinity**: Cleric 2 / 3 / 4 at levels 2 / 6 / 18, Paladin 2 / 3 at levels 3 / 11. It also has an Actions-tab row.
  - **Wild Shape** (Druid): 2 / 3 / 4 at levels 2 / 6 / 17, with a Bonus Action row.
  - **Focus Points** (Monk's Focus) and **Sorcery Points** (Font of Magic): a −/+ pool equal to your Monk / Sorcerer level. Focus Points come back on a Short Rest.
  - **Indomitable** (1 / 2 / 3 at Fighter 9 / 13 / 17), **Arcane Recovery** and **Natural Recovery** (once per Long Rest).
- **One use back on a Short Rest.** Rage, Channel Divinity, Wild Shape and Second Wind regain one expended use on a Short Rest and all of them on a Long Rest, as in the 2024 rules. A **+1 Short** badge marks them.
### Changed
- **Second Wind** follows the 2024 Fighter table (2 / 3 / 4 at levels 1 / 4 / 10), and **Action Surge** goes to 2 at Fighter 17 by itself.
- For a multiclass character, these counters use the level in that class, not the total level.
- Level-up reminders like *Channel Divinity (2 uses)*, *Indomitable (3 uses)* and *Action Surge (2 uses)* no longer get a second counter. The main feature's counter already goes up.
### Notes
- Existing characters get the counters the next time their sheet loads. Spent uses stay spent. If you set a feature's Max Uses to **Fixed number**, your number is kept.
- In Atlas VTT these counters refill on a Long Rest. Their text says "1 back on a Short Rest", because Atlas' Short rest button can only refill a counter completely.

## 1.11.5 – 2026-12-04
### Added
- **Expertise checkbox for skills** (#5). Update Character Sheet and Create Character have an **Exp** box next to each skill's **Prof** box. Ticking it doubles the proficiency bonus for that skill, and for its passive sense (Passive Perception etc.). Ticking Exp also ticks Prof; unticking Prof clears Exp.
- **"Equal to Proficiency Bonus"** as a bonus amount for the homebrew **Add a bonus to a stat** mechanic (#5), next to *an ability modifier* and *a flat number*. It grows with your level.
- **Ability score bonuses that last only while their source does** (#6).
  - **Items:** an item note can carry `ability_bonuses: { str: 2 }`. The Homebrew Item wizard has a new *Ability Score Bonuses* row for it. The bonus is added while the item is equipped (and attuned, if it requires attunement), and taken off when it's unequipped.
  - **Features:** a homebrew feature's *bonus to an Ability Score* now lasts only while the character has the feature. Remove the feature and the score goes back.
  - When a modifier changes, the saving throw, skills, passive senses and Initiative of that ability change with it. Any other bonuses they already had are kept.
### Fixed
- Saving Update Character Sheet no longer drops a skill's Expertise or other extra marks.
### Notes
- Ability bonuses that older versions added permanently through a homebrew feature are counted as already applied, so they're not added twice. If the feature is later removed, the bonus comes off.

## 1.11.4 – 2026-12-02
### Fixed
- **Dragonborn:** the Draconic Ancestry dropdown shows each colour's damage type (*Black (Acid)*, *Red (Fire)*…). Before, it only appeared as a hover tooltip.
- **Fighting Style: Defense** now adds +1 AC automatically while wearing armor. It's picked up from any Fighting Style choice, or from a feature or feat named *Defense*.
- **+1 / +2 / +3 Shields** (and any item note with *item_category: Shield* but no *armor_category*) can now be equipped, and their AC bonus counts.
### Changed
- **Spell descriptions on the Atlas card.** Each spell on a character's Atlas statblock now carries its full description under its line, so players looking at the card through Atlas Online (who can't open vault notes) can read what it does.

## 1.11.3 – 2026-12-01
### Added
- **Hero weapons work with Combat+ for Atlas VTT.** Each weapon and attack in a character's Atlas statblock now starts with the standard statblock sentence, e.g. *"Melee Attack Roll: +6, reach 5 ft. Hit: 1d8 + 3 Slashing damage."* Combat+ reads attacks from this wording, so heroes' weapons get its **Attack** button (roll, swing or arrow animation, damage window), like monsters' attacks do.
  - Ranged weapons (bows, crossbows, slings…) get *Ranged Attack Roll … range 80/320 ft.*; thrown melee weapons (daggers, handaxes…) get *Melee or Ranged*; versatile weapons list the two-handed damage as well.
  - Only weapons and attacks are changed. Spells were already picked up from their spell notes, and the character sheet itself looks the same as before.

## 1.11.2 – 2026-12-01
### Changed
- **One "Export" button.** The Overview's *Export PDF* button is now **Export**, and it asks how you want to export the character sheet:
  - **PDF**: for printing your character sheet on paper.
  - **ZIP**: to export your character sheet into another Obsidian vault.
- **The Overview card fills its box.** The portrait now stretches to the bottom of the card instead of leaving an empty strip. It's cropped, not squashed. The Export / Update Character Sheet / Level Up buttons sit at the bottom, level with the portrait.
### Fixed
- **Create Character wizard:** the *Import character (.zip)* row is centered, with a 10px gap to the tab buttons. Before, the button touched the tabs.

## 1.11.1 – 2026-12-01
### Changed
- **The portrait goes along with a ZIP export**, unless it's still the default placeholder. On import, the sheet is pointed at the image's new location, so the portrait shows right away.
- **Export window hint** under the Items / Spells checkboxes: *"Use only if the character has items or spells that are not in the vault of the receiver."*
### Fixed
- The export window's **Character** list showed story notes (notes with a Character Tracker) as if they were characters. Now it lists real characters only.

## 1.11.0 – 2026-12-01
### Added
- **Export / import a character as a .zip**, to move a sheet between vaults.
  - The export holds the character note, its data folder and its images. Optionally it also holds the item notes from its inventory and the spell notes from its spell list.
  - Importing files everything into the folders set in the plugin's settings and fixes the links.
  - Ways in: the *Export character (zip)* command, Settings → *Export and import characters*, and an *Import character (.zip)* button in the Create Character wizard.
- **Homebrew class features.** The Add / Edit Homebrew Class window has a **Class Features** section: each feature has the level it's gained, a name, a description and an optional mechanic. Level Up and Create Character offer them like a built-in class's features.
- **Homebrew spell notes.** Homebrew Content → Spells → *+ Create Homebrew Spell Note* creates a real spell note. It's filed by level under the new *Spell library folder* setting.
- **Uses equal to an ability modifier** for homebrew mechanics (Limited-use resource, and limited "Grants an action"). For example, Flash of Genius = INT modifier, minimum 1.
### Changed
- **Atlas VTT spells match the sheet's Spells tab:**
  - "+ spellcasting ability modifier" in a spell's effect becomes the real number;
  - spells with an upcast also appear at each higher slot level, with the effect worked out for that level;
  - casting times are short (1A / 1BA / 1R).

## 1.10.1 – 2026-11-20
### Added
- **Max Uses that follow your character.** A feature's Max Uses can now be:
  - a fixed number;
  - Proficiency Bonus;
  - an ability modifier (minimum 1);
  - character level;
  - level × N.

  The number updates by itself when you level up or change ability scores, even a score edited by hand. If the feature also has an Actions-tab row, that row updates too.
- Automatic rules for **Lucky** (PB, Long Rest), **Bardic Inspiration** (CHA modifier; Short Rest from Bard 5), **Favored Enemy**, **Breath Weapon**, **Healing Hands** (PB) and **Lay on Hands** (level × 5). The d8 / d10 / d12 Bardic Inspiration upgrades don't get their own uses.
- A **"= PB"** / **"= CHA mod"** badge next to a feature's uses shows which rule it follows.
### Notes
- Existing characters switch to these rules the next time the sheet loads. Spent uses stay spent. Choosing **Fixed number** keeps your own value, and it's never changed automatically.
- Homebrew features with a Proficiency Bonus or level rule now keep updating after you level up.

## 1.10.0 – 2026-11-18
### Added
- **Compact character card**: the same compact layout characters have as Atlas VTT tokens, drawn by this plugin, so it works without Atlas and on mobile.
  - It shows a header line, AC / Initiative / Speed / HP, ability scores with saves, and Actions, Spells, Skills, Features, Inventory, Defenses and Background tabs.
  - Spell slots, limited uses, death saves and Heroic Inspiration are clickable and update the sheet.
  - Use it anywhere with a ` ```onednd-compact``` ` block (put `[[Character Name]]` inside, or leave it empty in the character's own note).
  - Roll for Initiative shows it in its side pane when you click a player character, if Atlas VTT isn't on.

## 1.9.1 – 2026-11-18
### Fixed
- **Wood Elf walking speed is 35 ft.** It's applied in Create Character, Update Character Sheet and Level Up, never twice, and switching to another lineage takes it back off. (#1)
- **Background ability bonuses apply in Manual mode.** Before, they only did with Standard Array or Point Buy. This covers built-in and homebrew backgrounds, and changing picks adjusts the scores instead of stacking. (#2)
- **Narrow note panes** (e.g. 125% display scaling with a sidebar open). (#3)
  - Skill names and saving-throw labels no longer get cut off or split mid-word.
  - Character Details moves below Skills when there's no room.
  - Button rows wrap onto a new line.
  - The Overview portrait no longer covers the Export PDF button.

## 1.9.0 – 2026-11-11
### Added
- **Atlas VTT support.** Every character gets an Atlas statblock, `<Name> (Atlas).md`, kept in sync with the sheet.
  - It uses a compact one-column template with tabs: Actions, Spells, Skills, Features, Inventory, Defenses, Background.
  - Spell slots, uses, death saves and Inspiration ticked in Atlas update the sheet.
- **Unused character data cleanup.** A command and a Settings button find data folders no character uses any more and move them to `_Deleted` (nothing is deleted).
### Fixed
- Deleting a character sheet now removes its data folder more reliably.

## Earlier versions
See the [GitHub releases](https://github.com/Majsnic/OneDnD-Character-sheet/releases).
