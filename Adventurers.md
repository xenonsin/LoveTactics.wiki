<!-- GENERATED from data/ by `. wiki-gen` (tools/wiki_gen.lua). Edit the blueprint, not this page. Adventurers: models/adventurers.lua + data/encounters/encounter_party_*.lua. -->

# Adventurers

Rival parties of people, met on **every floor** of the rift and kept apart here from the circles' own creatures. **24 parties** made of **45 bodies**, one for every class.

- **Written in classes.** Each body's race is rolled when its party is fielded: half the time a people that leans to the class, otherwise any of the 8 playable peoples. Most bulwarks are dwarves; you will meet a goblin one.
- **The floor gates the class.** A party first appears on the floor its deepest class opens on (one class level is one floor), and never leaves after that. It grows instead: **3** bodies on floors 1–2, **4** on 3–5, **5** on 6–9 and **6** from floor 10.
- **A fifth of the ordinary fights.** Parties take 20% of a floor's ordinary draws between them. Every class open on a floor stands in some party there.
- **Drops come off the class shelves.** A body of an earned class pays its own shelf half the time and its parents' the other half.
- **Race items.** Some pairings carry an item only that people may equip — the one equip gate in the game. Your own company can carry them too, on a body of the right people.

## Race leanings

| People | Leans to |
| --- | --- |
| Human | [Knight](#knight), [Priest](#priest), [Mage](#mage), [Exorcist](#exorcist), [Crusader](#crusader), [Inquisitor](#inquisitor), [Paladin](#paladin), [Theurge](#theurge) |
| Dwarf | [Bulwark](#bulwark), [Sentinel](#sentinel), [Mammonite](#mammonite), [Artificer](#artificer), [Vanguard](#vanguard), [Warbrewer](#warbrewer) |
| Elf | [Hunter](#hunter), [Mage](#mage), [Elementalist](#elementalist), [Druid](#druid), [Duelist](#duelist), [Spellbreaker](#spellbreaker), [Theurge](#theurge) |
| Goblin | [Rogue](#rogue), [Thief](#thief), [Bombardier](#bombardier), [Poisoner](#poisoner), [Saboteur](#saboteur) |
| Kobold | [Alchemist](#alchemist), [Beastmaster](#beastmaster), [Trapper](#trapper), [Poacher](#poacher), [Skirmisher](#skirmisher), [Summoner](#summoner) |
| Naga | [Shaman](#shaman), [Herbalist](#herbalist), [Plague Knight](#plague-knight), [Apothecary](#apothecary) |
| Oni | [Monk](#monk), [Assassin](#assassin), [Ninja](#ninja), [Battlemage](#battlemage) |
| Orc | [Fighter](#fighter), [Barbarian](#barbarian), [Warlord](#warlord), [Champion](#champion), [Necromancer](#necromancer), [Totemist](#totemist), [Warden](#warden) |

## Race items

| People | Class | Item |
| --- | --- | --- |
| Human | [Alchemist](#alchemist) | [Well Stocked](Items-Alchemist#utility_well_stocked) |
| Human | [Knight](#knight) | [Sworn Shield](Items-Knight#utility_sworn_shield) |
| Dwarf | [Bulwark](#bulwark) | [Mountain's Root](Items-Bulwark#utility_mountains_root) |
| Dwarf | [Mammonite](#mammonite) | [Hoardkeeper](Items-Mammonite#utility_hoardkeeper) |
| Elf | [Duelist](#duelist) | [Perfect Form](Items-Duelist#utility_perfect_form) |
| Elf | [Hunter](#hunter) | [Flawless Shot](Items-Hunter#utility_flawless_shot) |
| Goblin | [Saboteur](#saboteur) | [Never Alone](Items-Saboteur#utility_never_alone) |
| Goblin | [Thief](#thief) | [Grudge Purse](Items-Thief#utility_grudge_purse) |
| Kobold | [Beastmaster](#beastmaster) | [Dragon-Kin](Items-Beastmaster#utility_dragon_kin) |
| Kobold | [Trapper](#trapper) | [Many Hands](Items-Trapper#utility_many_hands) |
| Naga | [Apothecary](#apothecary) | [Shed Skin](Items-Apothecary#utility_shed_skin) |
| Naga | [Plague Knight](#plague-knight) | [Constrict](Items-Plague-Knight#utility_constrict) |
| Oni | [Assassin](#assassin) | [Red Mark](Items-Assassin#utility_red_mark) |
| Oni | [Monk](#monk) | [Horned Fist](Items-Monk#utility_horned_fist) |
| Orc | [Barbarian](#barbarian) | [Blood Tally](Items-Barbarian#utility_blood_tally) |
| Orc | [Warlord](#warlord) | [Trophy Banner](Items-Warlord#utility_trophy_banner) |

## Field Dressing

`encounter_party_dressing` · opens on [floor 1](The-Rift#floor-1--gluttony) · an ordinary fight · up to 6 bodies

The Priest heals the Fighter and wards his tile, so he can trade blows he would lose alone. The Hunter picks at whoever is trading with him. Deeper, a Barbarian takes the front and a Crusader heals himself on every kill.

**How you beat it** — The front line is the bait. Reach past it to the priest; without the heals it can't hold.

| Floors | Bodies | Who stands in it |
| :--: | :--: | --- |
| 1–2 | 3 | [Priest](#priest), [Fighter](#fighter), [Hunter](#hunter) |
| 3–5 | 4 | [Priest](#priest), [Fighter](#fighter), [Hunter](#hunter), [Knight](#knight) |
| 6–9 | 5 | [Priest](#priest), [Fighter](#fighter), [Hunter](#hunter), [Knight](#knight), [Barbarian](#barbarian) |
| 10–15 | 6 | [Priest](#priest), [Fighter](#fighter), [Hunter](#hunter), [Knight](#knight), [Barbarian](#barbarian), [Crusader](#crusader) |

**Pays from** — [Priest](Items-Priest) · [Fighter](Items-Fighter) · [Hunter](Items-Hunter) · [Knight](Items-Knight) · [Barbarian](Items-Barbarian) · [Crusader](Items-Crusader)

## Fire and Steel

`encounter_party_fire` · opens on [floor 1](The-Rift#floor-1--gluttony) · an ordinary fight · up to 6 bodies

The Mage lays burning ground; the Alchemist throws a Fire Bomb into it and drinks an elixir that raises the Fighter's blow. The Fighter sweeps the front and pays health to swing. Deeper, a Bombardier adds craters and a Battlemage casts fire with every swing.

**How you beat it** — Stay off the burning tiles and let the fighter come to you: every swing costs him. Kill the mage before the ground spreads.

| Floors | Bodies | Who stands in it |
| :--: | :--: | --- |
| 1–2 | 3 | [Fighter](#fighter), [Alchemist](#alchemist), [Mage](#mage) |
| 3–5 | 4 | [Fighter](#fighter), [Alchemist](#alchemist), [Mage](#mage), [Hunter](#hunter) |
| 6–11 | 5 | [Fighter](#fighter), [Alchemist](#alchemist), [Mage](#mage), [Hunter](#hunter), [Bombardier](#bombardier) |
| 12–15 | 6 | [Fighter](#fighter), [Alchemist](#alchemist), [Mage](#mage), [Hunter](#hunter), [Bombardier](#bombardier), [Battlemage](#battlemage) |

**Pays from** — [Fighter](Items-Fighter) · [Alchemist](Items-Alchemist) · [Mage](Items-Mage) · [Hunter](Items-Hunter) · [Bombardier](Items-Bombardier) · [Battlemage](Items-Battlemage)

## Hold and Loose

`encounter_party_hold` · opens on [floor 1](The-Rift#floor-1--gluttony) · an ordinary fight · up to 6 bodies

The Knight taunts and Halts the body it reaches, so it stands still. The Hunter marks and cripples the held body from range. The Rogue's conditional strike lands its multiple on a body that can't step away. Deeper, an Assassin finishes the held body and a Poacher Roots the next one.

**How you beat it** — Don't take the fight where the knight puts you: go round it to the hunter, who is fragile and doing the real damage.

| Floors | Bodies | Who stands in it |
| :--: | :--: | --- |
| 1–2 | 3 | [Knight](#knight), [Hunter](#hunter), [Rogue](#rogue) |
| 3–5 | 4 | [Knight](#knight), [Hunter](#hunter), [Rogue](#rogue), [Fighter](#fighter) |
| 6–9 | 5 | [Knight](#knight), [Hunter](#hunter), [Rogue](#rogue), [Fighter](#fighter), [Assassin](#assassin) |
| 10–15 | 6 | [Knight](#knight), [Hunter](#hunter), [Rogue](#rogue), [Fighter](#fighter), [Assassin](#assassin), [Poacher](#poacher) |

**Pays from** — [Knight](Items-Knight) · [Hunter](Items-Hunter) · [Rogue](Items-Rogue) · [Fighter](Items-Fighter) · [Assassin](Items-Assassin) · [Poacher](Items-Poacher)

## Banner and Beast

`encounter_party_banner` · opens on [floor 3](The-Rift#floor-3--lust) · an ordinary fight · up to 6 bodies

The Warlord plants banners whose auras stack. The Beastmaster's bonded beast and the Fighter fight inside the field and hit far harder there. Deeper, a Druid in wolf shape and a Monk join the pack inside the field.

**How you beat it** — Fight them outside the banner's field, or break the banner first. Pulled off the field, the beasts are ordinary.

| Floors | Bodies | Who stands in it |
| :--: | :--: | --- |
| 3–5 | 4 | [Warlord](#warlord), [Beastmaster](#beastmaster), [Fighter](#fighter), [Hunter](#hunter) |
| 6–9 | 5 | [Warlord](#warlord), [Beastmaster](#beastmaster), [Fighter](#fighter), [Hunter](#hunter), [Druid](#druid) |
| 10–15 | 6 | [Warlord](#warlord), [Beastmaster](#beastmaster), [Fighter](#fighter), [Hunter](#hunter), [Druid](#druid), [Monk](#monk) |

**Pays from** — [Warlord](Items-Warlord) · [Beastmaster](Items-Beastmaster) · [Fighter](Items-Fighter) · [Hunter](Items-Hunter) · [Druid](Items-Druid) · [Monk](Items-Monk)

## Into the Fire

`encounter_party_intofire` · opens on [floor 3](The-Rift#floor-3--lust) · an ordinary fight · up to 6 bodies

The Bombardier leaves a burning crater with every bomb. The Bulwark pushes you into one and Halts you there. The next bomb sets off any bomb near it. The Hunter finishes what the blasts leave. On floor 14 a Saboteur hides charges among the craters.

**How you beat it** — Never stand between the bulwark and a crater. Kill the bombardier first and the bulwark's push only moves you.

| Floors | Bodies | Who stands in it |
| :--: | :--: | --- |
| 3–5 | 4 | [Bulwark](#bulwark), [Bombardier](#bombardier), [Hunter](#hunter), [Mage](#mage) |
| 6–13 | 5 | [Bulwark](#bulwark), [Bombardier](#bombardier), [Hunter](#hunter), [Mage](#mage), [Fighter](#fighter) |
| 14–15 | 6 | [Bulwark](#bulwark), [Bombardier](#bombardier), [Hunter](#hunter), [Mage](#mage), [Fighter](#fighter), [Saboteur](#saboteur) |

**Pays from** — [Bulwark](Items-Bulwark) · [Bombardier](Items-Bombardier) · [Hunter](Items-Hunter) · [Mage](Items-Mage) · [Fighter](Items-Fighter) · [Saboteur](Items-Saboteur)

## Stripped Bare

`encounter_party_stripped` · opens on [floor 3](The-Rift#floor-3--lust) · an ordinary fight · up to 6 bodies

The Thief's blow takes a buff off you and gives it to him. The Exorcist's rites strip what's left, clear your wards and banish your summons. The Knight holds the line while they work. On floor 13 a Spellbreaker Silences whoever tries to put the buffs back.

**How you beat it** — Don't open with buffs; they'll be stolen or stripped. Fight plain, and kill the thief before he wears your own boons.

| Floors | Bodies | Who stands in it |
| :--: | :--: | --- |
| 3–5 | 4 | [Exorcist](#exorcist), [Thief](#thief), [Knight](#knight), [Rogue](#rogue) |
| 6–12 | 5 | [Exorcist](#exorcist), [Thief](#thief), [Knight](#knight), [Rogue](#rogue), [Hunter](#hunter) |
| 13–15 | 6 | [Exorcist](#exorcist), [Thief](#thief), [Knight](#knight), [Rogue](#rogue), [Spellbreaker](#spellbreaker), [Hunter](#hunter) |

**Pays from** — [Exorcist](Items-Exorcist) · [Thief](Items-Thief) · [Knight](Items-Knight) · [Rogue](Items-Rogue) · [Spellbreaker](Items-Spellbreaker) · [Hunter](Items-Hunter)

## The Sigil Choir

`encounter_party_sigil` · opens on [floor 3](The-Rift#floor-3--lust) · an ordinary fight · up to 6 bodies

The Elementalist lays sigils that reshape any spell cast beside them. The Mage casts from a sigil and the spell comes out twinned or farther. The Priest heals from one, so the heal lands twice. Deeper, a Knight holds the front, a Summoner calls through the sigils, and on floor 15 a Theurge grows her spell on one.

**How you beat it** — Kill the elementalist, or step onto a sigil yourself so they can't use it. Without the sigils they are ordinary casters.

| Floors | Bodies | Who stands in it |
| :--: | :--: | --- |
| 3–6 | 4 | [Elementalist](#elementalist), [Mage](#mage), [Priest](#priest), [Knight](#knight) |
| 7–14 | 5 | [Elementalist](#elementalist), [Mage](#mage), [Priest](#priest), [Knight](#knight), [Summoner](#summoner) |
| 15 | 6 | [Elementalist](#elementalist), [Mage](#mage), [Priest](#priest), [Knight](#knight), [Summoner](#summoner), [Theurge](#theurge) |

**Pays from** — [Elementalist](Items-Elementalist) · [Mage](Items-Mage) · [Priest](Items-Priest) · [Knight](Items-Knight) · [Summoner](Items-Summoner) · [Theurge](Items-Theurge)

## Raise the Fallen

`encounter_party_fallen` · opens on [floor 5](The-Rift#floor-5--greed) · an ordinary fight · up to 6 bodies

The Druid takes bear shape and holds the front. The Monk banks chi and spends it all on one heavy blow. Any body that falls, yours included, the Necromancer raises to fight on their side, or bursts where it lies. On floor 9 a Plague Knight poisons the bodies before they fall.

**How you beat it** — Don't let anyone go down near the necromancer, and kill him early. Burst him before the monk's bank fills.

| Floors | Bodies | Who stands in it |
| :--: | :--: | --- |
| 5 | 4 | [Necromancer](#necromancer), [Monk](#monk), [Druid](#druid), [Knight](#knight) |
| 6–8 | 5 | [Necromancer](#necromancer), [Monk](#monk), [Druid](#druid), [Knight](#knight), [Fighter](#fighter) |
| 9 | 5 | [Necromancer](#necromancer), [Monk](#monk), [Druid](#druid), [Knight](#knight), [Plague Knight](#plague-knight) |
| 10–15 | 6 | [Necromancer](#necromancer), [Monk](#monk), [Druid](#druid), [Knight](#knight), [Plague Knight](#plague-knight), [Fighter](#fighter) |

**Pays from** — [Necromancer](Items-Necromancer) · [Monk](Items-Monk) · [Druid](Items-Druid) · [Knight](Items-Knight) · [Plague Knight](Items-Plague-Knight) · [Fighter](Items-Fighter)

## The Contract

`encounter_party_contract` · opens on [floor 5](The-Rift#floor-5--greed) · an ordinary fight · up to 6 bodies

The Poisoner's coated blade and the Hunter's marks wear one of yours down. When a body drops under half, the Assassin blinks to it, finishes it for certain, and blinks back. Deeper, a Rogue and a Thief add bleeding and theft, and an Inquisitor names the target.

**How you beat it** — Keep your wounded topped up or out of reach. The assassin only acts on a wounded body, so nobody under half means he stands idle.

| Floors | Bodies | Who stands in it |
| :--: | :--: | --- |
| 5 | 4 | [Assassin](#assassin), [Poisoner](#poisoner), [Hunter](#hunter), [Rogue](#rogue) |
| 6–9 | 5 | [Assassin](#assassin), [Poisoner](#poisoner), [Hunter](#hunter), [Rogue](#rogue), [Thief](#thief) |
| 10–15 | 6 | [Assassin](#assassin), [Poisoner](#poisoner), [Hunter](#hunter), [Rogue](#rogue), [Thief](#thief), [Inquisitor](#inquisitor) |

**Pays from** — [Assassin](Items-Assassin) · [Poisoner](Items-Poisoner) · [Hunter](Items-Hunter) · [Rogue](Items-Rogue) · [Thief](Items-Thief) · [Inquisitor](Items-Inquisitor)

## The Last Stand

`encounter_party_laststand` · opens on [floor 5](The-Rift#floor-5--greed) · an ordinary fight · up to 6 bodies

The Barbarian hits harder the more hurt he is. The Sentinel stands beside him and takes every blow meant for him, so he can sit at low health without dying. The Alchemist raises his damage with elixirs. From floor 6 a Crusader's kills heal him and a Warlord's banner stands over them.

**How you beat it** — Kill the sentinel first, or push the barbarian off him. A wounded barbarian with nobody covering him dies in one blow.

| Floors | Bodies | Who stands in it |
| :--: | :--: | --- |
| 5 | 4 | [Barbarian](#barbarian), [Sentinel](#sentinel), [Alchemist](#alchemist), [Warlord](#warlord) |
| 6–9 | 5 | [Barbarian](#barbarian), [Sentinel](#sentinel), [Alchemist](#alchemist), [Crusader](#crusader), [Warlord](#warlord) |
| 10–15 | 6 | [Barbarian](#barbarian), [Sentinel](#sentinel), [Alchemist](#alchemist), [Crusader](#crusader), [Warlord](#warlord), [Fighter](#fighter) |

**Pays from** — [Barbarian](Items-Barbarian) · [Sentinel](Items-Sentinel) · [Alchemist](Items-Alchemist) · [Crusader](Items-Crusader) · [Warlord](Items-Warlord) · [Fighter](Items-Fighter)

## Snare Line

`encounter_party_snare` · opens on [floor 7](The-Rift#floor-7--wrath) · an ordinary fight · up to 6 bodies

The Trapper lays traps on the approach before you get there. The Bulwark pushes you onto them. The Hunter shoots what's caught. From floor 8 a Poacher hits Rooted bodies far harder, and from floor 10 an Artificer's turrets cover the trapped lane.

**How you beat it** — Walk the board slowly and read the traps, or kill the bulwark first so nothing pushes you into them.

| Floors | Bodies | Who stands in it |
| :--: | :--: | --- |
| 7 | 4 | [Trapper](#trapper), [Bulwark](#bulwark), [Hunter](#hunter), [Barbarian](#barbarian) |
| 8–9 | 5 | [Trapper](#trapper), [Bulwark](#bulwark), [Hunter](#hunter), [Poacher](#poacher), [Barbarian](#barbarian) |
| 10–15 | 6 | [Trapper](#trapper), [Bulwark](#bulwark), [Hunter](#hunter), [Poacher](#poacher), [Artificer](#artificer), [Barbarian](#barbarian) |

**Pays from** — [Trapper](Items-Trapper) · [Bulwark](Items-Bulwark) · [Hunter](Items-Hunter) · [Poacher](Items-Poacher) · [Artificer](Items-Artificer) · [Barbarian](Items-Barbarian)

## The Collectors

`encounter_party_collectors` · opens on [floor 7](The-Rift#floor-7--wrath) · an ordinary fight · up to 6 bodies

The Thief steals off you; the Mammonite banks coin on every blow and spends it on damage, tempo and his own survival. The Sentinel covers the mammonite while the purse fills. Deeper, a Rogue steals too and a Bulwark pushes you away from the purse.

**How you beat it** — Kill the mammonite before he banks enough to spend, and kill the thief to stop feeding him.

| Floors | Bodies | Who stands in it |
| :--: | :--: | --- |
| 7–9 | 5 | [Mammonite](#mammonite), [Thief](#thief), [Sentinel](#sentinel), [Rogue](#rogue), [Bulwark](#bulwark) |
| 10–15 | 6 | [Mammonite](#mammonite), [Thief](#thief), [Sentinel](#sentinel), [Rogue](#rogue), [Bulwark](#bulwark), [Warlord](#warlord) |

**Pays from** — [Mammonite](Items-Mammonite) · [Thief](Items-Thief) · [Sentinel](Items-Sentinel) · [Rogue](Items-Rogue) · [Bulwark](Items-Bulwark) · [Warlord](Items-Warlord)

## The Summoning

`encounter_party_summoning` · opens on [floor 7](The-Rift#floor-7--wrath) · an ordinary fight · up to 6 bodies

The Summoner banks mana and fields elementals. The Warlord's banners make them hit harder. The Elementalist's sigils reshape the summoning spell. Deeper, a Shaman's spirits fight beside the elementals and on floor 13 a Totemist's field cancels your spells.

**How you beat it** — Kill the summoner and the elementals stop coming. Fight off the banner, and bring an exorcist to Banish them.

| Floors | Bodies | Who stands in it |
| :--: | :--: | --- |
| 7–8 | 4 | [Summoner](#summoner), [Warlord](#warlord), [Elementalist](#elementalist), [Knight](#knight) |
| 9–12 | 5 | [Summoner](#summoner), [Warlord](#warlord), [Elementalist](#elementalist), [Shaman](#shaman), [Knight](#knight) |
| 13–15 | 6 | [Summoner](#summoner), [Warlord](#warlord), [Elementalist](#elementalist), [Shaman](#shaman), [Knight](#knight), [Totemist](#totemist) |

**Pays from** — [Summoner](Items-Summoner) · [Warlord](Items-Warlord) · [Elementalist](Items-Elementalist) · [Shaman](Items-Shaman) · [Knight](Items-Knight) · [Totemist](Items-Totemist)

## The Bait

`encounter_party_bait` · opens on [floor 8](The-Rift#floor-8--wrath) · an ordinary fight · up to 6 bodies

The Champion's Provoke pulls your attacks onto him, and he strikes back at everyone who bites. The Apothecary keeps him standing with doses. The Hunter shoots whoever took the bait. From floor 9 a Shaman's spirits fight around him.

**How you beat it** — Ignore the taunt where you can and kill the apothecary first. The champion is built to be attacked; he isn't built to win on his own.

| Floors | Bodies | Who stands in it |
| :--: | :--: | --- |
| 8 | 5 | [Champion](#champion), [Apothecary](#apothecary), [Hunter](#hunter), [Monk](#monk), [Summoner](#summoner) |
| 9 | 5 | [Champion](#champion), [Apothecary](#apothecary), [Hunter](#hunter), [Shaman](#shaman), [Monk](#monk) |
| 10–15 | 6 | [Champion](#champion), [Apothecary](#apothecary), [Hunter](#hunter), [Shaman](#shaman), [Monk](#monk), [Summoner](#summoner) |

**Pays from** — [Champion](Items-Champion) · [Apothecary](Items-Apothecary) · [Hunter](Items-Hunter) · [Shaman](Items-Shaman) · [Monk](Items-Monk) · [Summoner](Items-Summoner)

## The Contagion

`encounter_party_contagion` · opens on [floor 9](The-Rift#floor-9--sloth) · an ordinary fight · up to 6 bodies

The Plague Knight poisons whoever stands next to him, and the Poisoner's coatings stack more. Whatever falls poisoned, the Necromancer bursts where it lies, poisoning the bodies around it. On floor 12 a Herbalist harvests the poison into brews.

**How you beat it** — Don't trade in melee with the plague knight, and don't let a poisoned body fall near your others. Cure or Cleanse before the bodies drop.

| Floors | Bodies | Who stands in it |
| :--: | :--: | --- |
| 9–11 | 5 | [Plague Knight](#plague-knight), [Poisoner](#poisoner), [Necromancer](#necromancer), [Alchemist](#alchemist), [Fighter](#fighter) |
| 12–15 | 6 | [Plague Knight](#plague-knight), [Poisoner](#poisoner), [Necromancer](#necromancer), [Alchemist](#alchemist), [Fighter](#fighter), [Herbalist](#herbalist) |

**Pays from** — [Plague Knight](Items-Plague-Knight) · [Poisoner](Items-Poisoner) · [Necromancer](Items-Necromancer) · [Alchemist](Items-Alchemist) · [Fighter](Items-Fighter) · [Herbalist](Items-Herbalist)

## The Purge

`encounter_party_purge` · opens on [floor 9](The-Rift#floor-9--sloth) · an ordinary fight · up to 6 bodies

The Inquisitor's Mark of Heresy strips one of yours of every blessing. The Crusader's holy blows heal him on a kill. The Assassin finishes the marked body when it drops under half. Deeper, an Exorcist strips the rest, a Duelist locks onto the marked one and a Paladin shields the line.

**How you beat it** — When one of yours is marked, pull them back. Kill the inquisitor and there's nothing to pile onto.

| Floors | Bodies | Who stands in it |
| :--: | :--: | --- |
| 9 | 4 | [Inquisitor](#inquisitor), [Crusader](#crusader), [Assassin](#assassin), [Exorcist](#exorcist) |
| 10 | 5 | [Inquisitor](#inquisitor), [Crusader](#crusader), [Assassin](#assassin), [Exorcist](#exorcist), [Duelist](#duelist) |
| 11–15 | 6 | [Inquisitor](#inquisitor), [Crusader](#crusader), [Assassin](#assassin), [Exorcist](#exorcist), [Duelist](#duelist), [Paladin](#paladin) |

**Pays from** — [Inquisitor](Items-Inquisitor) · [Crusader](Items-Crusader) · [Assassin](Items-Assassin) · [Exorcist](Items-Exorcist) · [Duelist](Items-Duelist) · [Paladin](Items-Paladin)

## The Killing Ground

`encounter_party_killing` · opens on [floor 10](The-Rift#floor-10--sloth) · an ordinary fight · up to 6 bodies

The Artificer sets turrets that cover a trapped lane. The Trapper fills it. The Knight taunts and Halts you inside it. Grows with a Hunter, a Bulwark to push you in, and a Poacher for whatever is Rooted.

**How you beat it** — Don't take the lane. Come round the side, and break the turrets before you engage.

| Floors | Bodies | Who stands in it |
| :--: | :--: | --- |
| 10–15 | 6 | [Artificer](#artificer), [Trapper](#trapper), [Knight](#knight), [Hunter](#hunter), [Bulwark](#bulwark), [Poacher](#poacher) |

**Pays from** — [Artificer](Items-Artificer) · [Trapper](Items-Trapper) · [Knight](Items-Knight) · [Hunter](Items-Hunter) · [Bulwark](Items-Bulwark) · [Poacher](Items-Poacher)

## Hit and Gone

`encounter_party_hitgone` · opens on [floor 11](The-Rift#floor-11--envy) · an ordinary fight · up to 6 bodies

The Skirmisher moves after every strike and never ends a turn where it swung. The Ninja blinks out of reach and leaves a clone to take the blow. The Hunter marks a body for both. Grows with an Assassin, a Thief and an Inquisitor.

**How you beat it** — Use what doesn't miss: area spells, hazards and blasts. Kill the hunter, who stands still.

| Floors | Bodies | Who stands in it |
| :--: | :--: | --- |
| 11–15 | 6 | [Ninja](#ninja), [Skirmisher](#skirmisher), [Hunter](#hunter), [Assassin](#assassin), [Thief](#thief), [Inquisitor](#inquisitor) |

**Pays from** — [Ninja](Items-Ninja) · [Skirmisher](Items-Skirmisher) · [Hunter](Items-Hunter) · [Assassin](Items-Assassin) · [Thief](Items-Thief) · [Inquisitor](Items-Inquisitor)

## Green Hands

`encounter_party_green` · opens on [floor 12](The-Rift#floor-12--envy) · an ordinary fight · up to 6 bodies

The Bombardier covers the board in craters. The Herbalist harvests those hazards into brews mid-fight, a poison for you or a cure for them. The Alchemist throws what she brews. Grows with a Poisoner, a Plague Knight and a Necromancer.

**How you beat it** — Kill the herbalist before she harvests, or fight on clean ground away from the craters.

| Floors | Bodies | Who stands in it |
| :--: | :--: | --- |
| 12–15 | 6 | [Herbalist](#herbalist), [Bombardier](#bombardier), [Alchemist](#alchemist), [Poisoner](#poisoner), [Plague Knight](#plague-knight), [Necromancer](#necromancer) |

**Pays from** — [Herbalist](Items-Herbalist) · [Bombardier](Items-Bombardier) · [Alchemist](Items-Alchemist) · [Poisoner](Items-Poisoner) · [Plague Knight](Items-Plague-Knight) · [Necromancer](Items-Necromancer)

## Open the Line

`encounter_party_openline` · opens on [floor 12](The-Rift#floor-12--envy) · an ordinary fight · up to 6 bodies

The Vanguard's knockback strips guard and armour from your front body. The Duelist locks onto it and grows stronger each turn the two stay locked. The Barbarian walks through the gap. Grows with a Champion, a Warlord and on floor 15 a Warbrewer.

**How you beat it** — Rotate who stands at the front so the duelist's lock resets. Kill the vanguard and your armour stays on.

| Floors | Bodies | Who stands in it |
| :--: | :--: | --- |
| 12–14 | 5 | [Vanguard](#vanguard), [Duelist](#duelist), [Barbarian](#barbarian), [Champion](#champion), [Warlord](#warlord) |
| 15 | 6 | [Vanguard](#vanguard), [Duelist](#duelist), [Barbarian](#barbarian), [Champion](#champion), [Warlord](#warlord), [Warbrewer](#warbrewer) |

**Pays from** — [Vanguard](Items-Vanguard) · [Duelist](Items-Duelist) · [Barbarian](Items-Barbarian) · [Champion](Items-Champion) · [Warlord](Items-Warlord) · [Warbrewer](Items-Warbrewer)

## The Shieldwall

`encounter_party_shieldwall` · opens on [floor 12](The-Rift#floor-12--envy) · an ordinary fight · up to 6 bodies

The Paladin's aura cuts the damage taken by every ally beside him. The Battlemage strikes and casts in one action from inside it, and the Crusader heals on every kill. From floor 12 a Vanguard strips your armour, from 13 a Spellbreaker Silences your caster, and on 15 a Theurge channels inside the aura.

**How you beat it** — Pull them apart: a body stepped off the paladin's aura takes full damage. Keep your casters back from the spellbreaker.

| Floors | Bodies | Who stands in it |
| :--: | :--: | --- |
| 12 | 4 | [Paladin](#paladin), [Battlemage](#battlemage), [Crusader](#crusader), [Vanguard](#vanguard) |
| 13–14 | 5 | [Paladin](#paladin), [Battlemage](#battlemage), [Crusader](#crusader), [Spellbreaker](#spellbreaker), [Vanguard](#vanguard) |
| 15 | 6 | [Paladin](#paladin), [Battlemage](#battlemage), [Crusader](#crusader), [Spellbreaker](#spellbreaker), [Vanguard](#vanguard), [Theurge](#theurge) |

**Pays from** — [Paladin](Items-Paladin) · [Battlemage](Items-Battlemage) · [Crusader](Items-Crusader) · [Spellbreaker](Items-Spellbreaker) · [Vanguard](Items-Vanguard) · [Theurge](Items-Theurge)

## The Fuse

`encounter_party_fuse` · opens on [floor 14](The-Rift#floor-14--pride) · an ordinary fight · up to 6 bodies

The Saboteur plants charges you can't see and sets them off when you're standing on one. The Bombardier's blasts set off any charge nearby. The Artificer's turrets keep you from crossing quickly. Grows with a Bulwark to push you onto the charges, a Trapper and a Hunter.

**How you beat it** — Kill the saboteur before he picks his moment, and keep your bodies spread so one blast takes one of them.

| Floors | Bodies | Who stands in it |
| :--: | :--: | --- |
| 14–15 | 6 | [Saboteur](#saboteur), [Bombardier](#bombardier), [Artificer](#artificer), [Bulwark](#bulwark), [Trapper](#trapper), [Hunter](#hunter) |

**Pays from** — [Saboteur](Items-Saboteur) · [Bombardier](Items-Bombardier) · [Artificer](Items-Artificer) · [Bulwark](Items-Bulwark) · [Trapper](Items-Trapper) · [Hunter](Items-Hunter)

## Bottom of the Cup

`encounter_party_cup` · opens on [floor 15](The-Rift#floor-15--the-hollow-crown) · an ordinary fight · up to 6 bodies

The Warbrewer drinks a draught mid-swing at no cost to his action. The Vanguard strips your armour ahead of him. The Monk banks chi off the openings and spends it on one heavy blow. Fielded at six: a Barbarian, a Champion and a Warlord.

**How you beat it** — Kill the warbrewer before the draughts stack. Keep your armoured body away from the vanguard.

| Floors | Bodies | Who stands in it |
| :--: | :--: | --- |
| 15 | 6 | [Warbrewer](#warbrewer), [Vanguard](#vanguard), [Monk](#monk), [Barbarian](#barbarian), [Champion](#champion), [Warlord](#warlord) |

**Pays from** — [Warbrewer](Items-Warbrewer) · [Vanguard](Items-Vanguard) · [Monk](Items-Monk) · [Barbarian](Items-Barbarian) · [Champion](Items-Champion) · [Warlord](Items-Warlord)

## The Long Invocation

`encounter_party_invocation` · opens on [floor 15](The-Rift#floor-15--the-hollow-crown) · an ordinary fight · up to 6 bodies

The Theurge channels a holy spell that grows every turn she holds it. The Warden marks a line around her and Roots whoever crosses it. The Totemist's totem heals the party and cancels spells cast into its field. Fielded at six: a Spellbreaker, a Sentinel and a Barbarian.

**How you beat it** — Cross the line once and accept the Root, or break the totem first so your spells reach her. Every turn you wait, her spell is bigger.

| Floors | Bodies | Who stands in it |
| :--: | :--: | --- |
| 15 | 6 | [Theurge](#theurge), [Totemist](#totemist), [Warden](#warden), [Spellbreaker](#spellbreaker), [Sentinel](#sentinel), [Barbarian](#barbarian) |

**Pays from** — [Theurge](Items-Theurge) · [Totemist](Items-Totemist) · [Warden](Items-Warden) · [Spellbreaker](Items-Spellbreaker) · [Sentinel](Items-Sentinel) · [Barbarian](Items-Barbarian)

Each body's stats are printed as its usual people. Stat columns: **HP** health · **MP** mana · **Stam** stamina · **Regen** stamina regen · **Dmg** damage · **MDmg** magic damage · **Def** defense · **MDef** magic defense · **Mov** movement · **Spd** speed · **Skl** skill · **Lck** luck.

## Alchemist

`character_adv_alchemist` · tier 1 · skirmish posture · [Alchemist](Items-Alchemist) shelf · walks from [floor 1](The-Rift#floor-1--gluttony)

| HP | MP | Stam | Regen | Dmg | MDmg | Def | MDef | Mov | Spd | Skl | Lck |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 22 | 45 | 14 | 1 | 6 | 12 | 3 | 6 | 5 | 5 | 7 | 3 |

| | |
|---|---|
| **Usually** | Kobold — half the time; any people otherwise |
| **Carries** | [Apothecary's Lancet](Items-Alchemist#weapon_apothecarys_lancet) *(opens with)* · [Fire Bomb](Items-Alchemist#consumable_fire_bomb) · [Elixir of the Giant](Items-Alchemist#consumable_elixir_of_the_giant) · [Leather Armor](Items-Rogue#armor_leather_armor) · [Elixir of Heroism](Items-Alchemist#consumable_elixir_of_heroism) · [Healing Potion](Items-Alchemist#consumable_healing_potion) |
| **Signature** | [Apothecary's Lancet](Items-Alchemist#weapon_apothecarys_lancet) · [Fire Bomb](Items-Alchemist#consumable_fire_bomb) |
| **Race item** | as human: [Well Stocked](Items-Alchemist#utility_well_stocked) |
| **Drops from** | [Alchemist](Items-Alchemist) 100% |
| **Stands in** | [Fire and Steel](#fire-and-steel) · [The Last Stand](#the-last-stand) · [The Contagion](#the-contagion) · [Green Hands](#green-hands) |

## Fighter

`character_adv_fighter` · tier 1 · aggressive posture · [Fighter](Items-Fighter) shelf · walks from [floor 1](The-Rift#floor-1--gluttony)

| HP | MP | Stam | Regen | Dmg | MDmg | Def | MDef | Mov | Spd | Skl | Lck |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 30 | 5 | 25 | 2 | 11 | 3 | 5 | 3 | 4 | 3 | 5 | 3 |

| | |
|---|---|
| **Usually** | Orc — half the time; any people otherwise |
| **Carries** | [Iron Axe](Items-Fighter#weapon_iron_axe) *(opens with)* · [Clear Out](Items-Fighter#ability_clear_out) · [Rend](Items-Fighter#ability_rend) · [The Reckless Cuirass](Items-Fighter#armor_reckless_cuirass) · [Healing Potion](Items-Alchemist#consumable_healing_potion) |
| **Signature** | [Iron Axe](Items-Fighter#weapon_iron_axe) · [Rend](Items-Fighter#ability_rend) |
| **Drops from** | [Fighter](Items-Fighter) 100% |
| **Stands in** | [Field Dressing](#field-dressing) · [Fire and Steel](#fire-and-steel) · [Hold and Loose](#hold-and-loose) · [Banner and Beast](#banner-and-beast) · [Into the Fire](#into-the-fire) · [Raise the Fallen](#raise-the-fallen) · [The Last Stand](#the-last-stand) · [The Contagion](#the-contagion) |

## Hunter

`character_adv_hunter` · tier 1 · skirmish posture · [Hunter](Items-Hunter) shelf · walks from [floor 1](The-Rift#floor-1--gluttony)

| HP | MP | Stam | Regen | Dmg | MDmg | Def | MDef | Mov | Spd | Skl | Lck |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 22 | 15 | 23 | 2 | 10 | 3 | 2 | 3 | 4 | 5 | 10 | 4 |

| | |
|---|---|
| **Usually** | Elf — half the time; any people otherwise |
| **Carries** | [Mark Target](Items-Hunter#ability_mark_target) · [Iron Bow](Items-Hunter#weapon_iron_bow) *(opens with)* · [Called Shot](Items-Hunter#ability_called_shot) · [Leather Armor](Items-Rogue#armor_leather_armor) · [Hobbling Shot](Items-Hunter#ability_hobbling_shot) · [Healing Potion](Items-Alchemist#consumable_healing_potion) |
| **Signature** | [Iron Bow](Items-Hunter#weapon_iron_bow) · [Mark Target](Items-Hunter#ability_mark_target) |
| **Race item** | as elf: [Flawless Shot](Items-Hunter#utility_flawless_shot) |
| **Drops from** | [Hunter](Items-Hunter) 100% |
| **Stands in** | [Field Dressing](#field-dressing) · [Fire and Steel](#fire-and-steel) · [Hold and Loose](#hold-and-loose) · [Banner and Beast](#banner-and-beast) · [Into the Fire](#into-the-fire) · [Stripped Bare](#stripped-bare) · [The Contract](#the-contract) · [Snare Line](#snare-line) · [The Bait](#the-bait) · [The Killing Ground](#the-killing-ground) · [Hit and Gone](#hit-and-gone) · [The Fuse](#the-fuse) |

## Knight

`character_adv_knight` · tier 1 · defensive posture · [Knight](Items-Knight) shelf · walks from [floor 1](The-Rift#floor-1--gluttony)

| HP | MP | Stam | Regen | Dmg | MDmg | Def | MDef | Mov | Spd | Skl | Lck |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 30 | 15 | 18 | 2 | 8 | 4 | 6 | 4 | 4 | 3 | 3 | 2 |

| | |
|---|---|
| **Usually** | Human — half the time; any people otherwise |
| **Carries** | [Mailpiercer](Items-Knight#weapon_mailpiercer) *(opens with)* · [Provoke](Items-Champion#ability_provoke) · [Buckler](Items-Knight#armor_buckler) · [Chainmail](Items-Knight#armor_chainmail) · [Healing Potion](Items-Alchemist#consumable_healing_potion) |
| **Signature** | [Mailpiercer](Items-Knight#weapon_mailpiercer) · [Provoke](Items-Champion#ability_provoke) |
| **Race item** | as human: [Sworn Shield](Items-Knight#utility_sworn_shield) |
| **Drops from** | [Knight](Items-Knight) 100% |
| **Stands in** | [Field Dressing](#field-dressing) · [Hold and Loose](#hold-and-loose) · [Stripped Bare](#stripped-bare) · [The Sigil Choir](#the-sigil-choir) · [Raise the Fallen](#raise-the-fallen) · [The Summoning](#the-summoning) · [The Killing Ground](#the-killing-ground) |

## Mage

`character_adv_mage` · tier 1 · skirmish posture · [Mage](Items-Mage) shelf · walks from [floor 1](The-Rift#floor-1--gluttony)

| HP | MP | Stam | Regen | Dmg | MDmg | Def | MDef | Mov | Spd | Skl | Lck |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 20 | 80 | 10 | 1 | 5 | 18 | 2 | 8 | 4 | 3 | 6 | 4 |

| | |
|---|---|
| **Usually** | Human, Elf — half the time; any people otherwise |
| **Carries** | [Emberwand](Items-Mage#weapon_emberwand) *(opens with)* · [Fireball](Items-Mage#ability_fireball) · [Fire Bolt](Items-Mage#ability_fire_bolt) · [Silk Robes](Items-Mage#armor_silk_robes) · [Mana Potion](Items-Alchemist#consumable_mana_potion) · [Healing Potion](Items-Alchemist#consumable_healing_potion) |
| **Signature** | [Emberwand](Items-Mage#weapon_emberwand) · [Fireball](Items-Mage#ability_fireball) |
| **Drops from** | [Mage](Items-Mage) 100% |
| **Stands in** | [Fire and Steel](#fire-and-steel) · [Into the Fire](#into-the-fire) · [The Sigil Choir](#the-sigil-choir) |

## Priest

`character_adv_priest` · tier 1 · support posture · [Priest](Items-Priest) shelf · walks from [floor 1](The-Rift#floor-1--gluttony)

| HP | MP | Stam | Regen | Dmg | MDmg | Def | MDef | Mov | Spd | Skl | Lck |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 22 | 70 | 10 | 1 | 5 | 12 | 3 | 7 | 4 | 3 | 3 | 6 |

| | |
|---|---|
| **Usually** | Human — half the time; any people otherwise |
| **Carries** | [Censer](Items-Priest#weapon_censer) *(opens with)* · [Heal](Items-Priest#ability_heal) · [Sanctuary](Items-Priest#ability_sanctuary) · [Silk Robes](Items-Mage#armor_silk_robes) · [Healing Potion](Items-Alchemist#consumable_healing_potion) |
| **Signature** | [Censer](Items-Priest#weapon_censer) · [Heal](Items-Priest#ability_heal) |
| **Drops from** | [Priest](Items-Priest) 100% |
| **Stands in** | [Field Dressing](#field-dressing) · [The Sigil Choir](#the-sigil-choir) |

## Rogue

`character_adv_rogue` · tier 1 · skirmish posture · [Rogue](Items-Rogue) shelf · walks from [floor 1](The-Rift#floor-1--gluttony)

| HP | MP | Stam | Regen | Dmg | MDmg | Def | MDef | Mov | Spd | Skl | Lck |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 24 | 8 | 22 | 2 | 10 | 3 | 3 | 3 | 4 | 6 | 8 | 7 |

| | |
|---|---|
| **Usually** | Goblin — half the time; any people otherwise |
| **Carries** | [Iron Dagger](Items-Rogue#weapon_iron_dagger) *(opens with)* · [Exploit Weakness](Items-Rogue#ability_exploit) · [Shadow Step](Items-Rogue#ability_shadow_step) · [Leather Armor](Items-Rogue#armor_leather_armor) · [Drain Mana](Items-Rogue#ability_drain_mana) · [Ball Bearings](Items-Rogue#consumable_ball_bearings) · [Healing Potion](Items-Alchemist#consumable_healing_potion) |
| **Signature** | [Iron Dagger](Items-Rogue#weapon_iron_dagger) · [Exploit Weakness](Items-Rogue#ability_exploit) |
| **Drops from** | [Rogue](Items-Rogue) 100% |
| **Stands in** | [Hold and Loose](#hold-and-loose) · [Stripped Bare](#stripped-bare) · [The Contract](#the-contract) · [The Collectors](#the-collectors) |

## Beastmaster

`character_adv_beastmaster` · tier 2 · skirmish posture · [Beastmaster](Items-Beastmaster) shelf · walks from [floor 3](The-Rift#floor-3--lust)

| HP | MP | Stam | Regen | Dmg | MDmg | Def | MDef | Mov | Spd | Skl | Lck |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 56 | 15 | 23 | 2 | 14 | 3 | 5 | 5 | 5 | 6 | 8 | 4 |

| | |
|---|---|
| **Usually** | Kobold — half the time; any people otherwise |
| **Carries** | [Iron Longbow](Items-Hunter#weapon_iron_longbow) *(opens with)* · [Summon Wolf](Items-Beastmaster#ability_summon_wolf) · [Companion Whistle](Items-Beastmaster#utility_companion_whistle) · [Beastlord's Bond](Items-Beastmaster#utility_beastlords_bond) · [Hunting Horn](Items-Beastmaster#utility_hunting_horn) · [Leather Armor](Items-Rogue#armor_leather_armor) · [Healing Potion](Items-Alchemist#consumable_healing_potion) |
| **Signature** | [Iron Longbow](Items-Hunter#weapon_iron_longbow) · [Summon Wolf](Items-Beastmaster#ability_summon_wolf) |
| **Race item** | as kobold: [Dragon-Kin](Items-Beastmaster#utility_dragon_kin) |
| **Drops from** | [Beastmaster](Items-Beastmaster) 50% · [Hunter](Items-Hunter) 50% |
| **Stands in** | [Banner and Beast](#banner-and-beast) |

## Bombardier

`character_adv_bombardier` · tier 2 · skirmish posture · [Bombardier](Items-Bombardier) shelf · walks from [floor 3](The-Rift#floor-3--lust)

| HP | MP | Stam | Regen | Dmg | MDmg | Def | MDef | Mov | Spd | Skl | Lck |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 54 | 45 | 16 | 1 | 8 | 12 | 5 | 8 | 4 | 5 | 8 | 3 |

| | |
|---|---|
| **Usually** | Goblin — half the time; any people otherwise |
| **Carries** | [Vitriol Wand](Items-Alchemist#weapon_vitriol_wand) *(opens with)* · [Powder Keg](Items-Bombardier#ability_powder_keg) · [Blast Charge](Items-Bombardier#ability_blast_charge) · [Flask of Liquid Fire](Items-Alchemist#consumable_flask_of_liquid_fire) · [Lightning Bomb](Items-Bombardier#consumable_lightning_bomb) · [The Climbing Flame](Items-Bombardier#utility_the_climbing_flame) · [Healing Potion](Items-Alchemist#consumable_healing_potion) |
| **Signature** | [Vitriol Wand](Items-Alchemist#weapon_vitriol_wand) · [Blast Charge](Items-Bombardier#ability_blast_charge) |
| **Drops from** | [Alchemist](Items-Alchemist) 50% · [Bombardier](Items-Bombardier) 50% |
| **Stands in** | [Fire and Steel](#fire-and-steel) · [Into the Fire](#into-the-fire) · [Green Hands](#green-hands) · [The Fuse](#the-fuse) |

## Bulwark

`character_adv_bulwark` · tier 2 · defensive posture · [Bulwark](Items-Bulwark) shelf · walks from [floor 3](The-Rift#floor-3--lust)

| HP | MP | Stam | Regen | Dmg | MDmg | Def | MDef | Mov | Spd | Skl | Lck |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 64 | 15 | 20 | 2 | 13 | 4 | 10 | 6 | 3 | 3 | 3 | 2 |

| | |
|---|---|
| **Usually** | Dwarf — half the time; any people otherwise |
| **Carries** | [Iron Mace](Items-Knight#weapon_iron_mace) *(opens with)* · [Push](Items-Bulwark#ability_push) · [Stand Down](Items-Bulwark#ability_stand_down) · [The Halting Rank](Items-Bulwark#armor_halting_rank) · [Pull](Items-Bulwark#ability_pull) · [The Unheld](Items-Bulwark#utility_the_unheld) · [Healing Potion](Items-Alchemist#consumable_healing_potion) |
| **Signature** | [Iron Mace](Items-Knight#weapon_iron_mace) · [Push](Items-Bulwark#ability_push) |
| **Race item** | as dwarf: [Mountain's Root](Items-Bulwark#utility_mountains_root) |
| **Drops from** | [Bulwark](Items-Bulwark) 50% · [Knight](Items-Knight) 50% |
| **Stands in** | [Into the Fire](#into-the-fire) · [Snare Line](#snare-line) · [The Collectors](#the-collectors) · [The Killing Ground](#the-killing-ground) · [The Fuse](#the-fuse) |

## Elementalist

`character_adv_elementalist` · tier 2 · skirmish posture · [Elementalist](Items-Elementalist) shelf · walks from [floor 3](The-Rift#floor-3--lust)

| HP | MP | Stam | Regen | Dmg | MDmg | Def | MDef | Mov | Spd | Skl | Lck |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 44 | 80 | 10 | 1 | 5 | 18 | 4 | 13 | 4 | 3 | 8 | 4 |

| | |
|---|---|
| **Usually** | Elf — half the time; any people otherwise |
| **Carries** | [Distant Sigil](Items-Elementalist#utility_distant_sigil) · [Blizzard](Items-Elementalist#ability_blizzard) · [Twinned Sigil](Items-Elementalist#utility_twinned_sigil) · [Staff of the Graven Circle](Items-Mage#weapon_graven_circle_staff) *(opens with)* · [Graven Circle](Items-Elementalist#ability_graven_circle) · [Silk Robes](Items-Mage#armor_silk_robes) · [Healing Potion](Items-Alchemist#consumable_healing_potion) |
| **Signature** | [Staff of the Graven Circle](Items-Mage#weapon_graven_circle_staff) · [Graven Circle](Items-Elementalist#ability_graven_circle) |
| **Drops from** | [Elementalist](Items-Elementalist) 50% · [Mage](Items-Mage) 50% |
| **Stands in** | [The Sigil Choir](#the-sigil-choir) · [The Summoning](#the-summoning) |

## Exorcist

`character_adv_exorcist` · tier 2 · skirmish posture · [Exorcist](Items-Exorcist) shelf · walks from [floor 3](The-Rift#floor-3--lust)

| HP | MP | Stam | Regen | Dmg | MDmg | Def | MDef | Mov | Spd | Skl | Lck |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 54 | 70 | 12 | 1 | 5 | 12 | 6 | 13 | 4 | 3 | 3 | 6 |

| | |
|---|---|
| **Usually** | Human — half the time; any people otherwise |
| **Carries** | [Censer](Items-Priest#weapon_censer) *(opens with)* · [Banish](Items-Exorcist#ability_banish) · [Silence](Items-Exorcist#ability_silence) · [Dispel Illusions](Items-Exorcist#ability_dispel_illusions) · [Cleansing Ward](Items-Exorcist#utility_cleansing_ward) · [Silk Robes](Items-Mage#armor_silk_robes) · [Healing Potion](Items-Alchemist#consumable_healing_potion) |
| **Signature** | [Censer](Items-Priest#weapon_censer) · [Banish](Items-Exorcist#ability_banish) |
| **Drops from** | [Exorcist](Items-Exorcist) 50% · [Priest](Items-Priest) 50% |
| **Stands in** | [Stripped Bare](#stripped-bare) · [The Purge](#the-purge) |

## Thief

`character_adv_thief` · tier 2 · skirmish posture · [Thief](Items-Thief) shelf · walks from [floor 3](The-Rift#floor-3--lust)

| HP | MP | Stam | Regen | Dmg | MDmg | Def | MDef | Mov | Spd | Skl | Lck |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 55 | 8 | 24 | 2 | 15 | 3 | 5 | 5 | 4 | 6 | 8 | 8 |

| | |
|---|---|
| **Usually** | Goblin — half the time; any people otherwise |
| **Carries** | [Cutpurse Knife](Items-Rogue#weapon_cutpurse_knife) *(opens with)* · [Pickpocket](Items-Thief#ability_pickpocket) · [Sap](Items-Thief#ability_sap) · [Shakedown](Items-Thief#ability_shakedown) · [Cutpurse's Tally](Items-Thief#utility_cutpurse_tally) · [Leather Armor](Items-Rogue#armor_leather_armor) · [Healing Potion](Items-Alchemist#consumable_healing_potion) |
| **Signature** | [Cutpurse Knife](Items-Rogue#weapon_cutpurse_knife) · [Pickpocket](Items-Thief#ability_pickpocket) |
| **Race item** | as goblin: [Grudge Purse](Items-Thief#utility_grudge_purse) |
| **Drops from** | [Rogue](Items-Rogue) 50% · [Thief](Items-Thief) 50% |
| **Stands in** | [Stripped Bare](#stripped-bare) · [The Contract](#the-contract) · [The Collectors](#the-collectors) · [Hit and Gone](#hit-and-gone) |

## Warlord

`character_adv_warlord` · tier 2 · aggressive posture · [Warlord](Items-Warlord) shelf · walks from [floor 3](The-Rift#floor-3--lust)

| HP | MP | Stam | Regen | Dmg | MDmg | Def | MDef | Mov | Spd | Skl | Lck |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 68 | 5 | 25 | 2 | 17 | 3 | 10 | 6 | 4 | 3 | 6 | 3 |

| | |
|---|---|
| **Usually** | Orc — half the time; any people otherwise |
| **Carries** | [Iron Hammer](Items-Fighter#weapon_iron_hammer) *(opens with)* · [Rally Banner](Items-Warlord#ability_rally_banner) · [Muster Banner](Items-Warlord#ability_muster_banner) · [Rally Coat](Items-Warlord#armor_rally_coat) · [War Drums](Items-Warlord#consumable_war_drums) · [Closed Ranks](Items-Warlord#utility_closed_ranks) · [Healing Potion](Items-Alchemist#consumable_healing_potion) |
| **Signature** | [Iron Hammer](Items-Fighter#weapon_iron_hammer) · [Rally Banner](Items-Warlord#ability_rally_banner) |
| **Race item** | as orc: [Trophy Banner](Items-Warlord#utility_trophy_banner) |
| **Drops from** | [Fighter](Items-Fighter) 50% · [Warlord](Items-Warlord) 50% |
| **Stands in** | [Banner and Beast](#banner-and-beast) · [The Last Stand](#the-last-stand) · [The Collectors](#the-collectors) · [The Summoning](#the-summoning) · [Open the Line](#open-the-line) · [Bottom of the Cup](#bottom-of-the-cup) |

## Assassin

`character_adv_assassin` · tier 2 · skirmish posture · [Assassin](Items-Assassin) shelf · walks from [floor 5](The-Rift#floor-5--greed)

| HP | MP | Stam | Regen | Dmg | MDmg | Def | MDef | Mov | Spd | Skl | Lck |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 56 | 8 | 24 | 2 | 17 | 3 | 6 | 5 | 4 | 6 | 9 | 7 |

| | |
|---|---|
| **Usually** | Oni — half the time; any people otherwise |
| **Carries** | [Iron Dagger](Items-Rogue#weapon_iron_dagger) *(opens with)* · [Coup de Grace](Items-Assassin#ability_coup_de_grace) · [Shadow Strike](Items-Assassin#ability_shadow_strike) · [Shadow Step](Items-Rogue#ability_shadow_step) · [Leather Armor](Items-Rogue#armor_leather_armor) · [Healing Potion](Items-Alchemist#consumable_healing_potion) |
| **Signature** | [Iron Dagger](Items-Rogue#weapon_iron_dagger) · [Coup de Grace](Items-Assassin#ability_coup_de_grace) |
| **Race item** | as oni: [Red Mark](Items-Assassin#utility_red_mark) |
| **Drops from** | [Assassin](Items-Assassin) 50% · [Rogue](Items-Rogue) 50% |
| **Stands in** | [Hold and Loose](#hold-and-loose) · [The Contract](#the-contract) · [The Purge](#the-purge) · [Hit and Gone](#hit-and-gone) |

## Barbarian

`character_adv_barbarian` · tier 2 · aggressive posture · [Barbarian](Items-Barbarian) shelf · walks from [floor 5](The-Rift#floor-5--greed)

| HP | MP | Stam | Regen | Dmg | MDmg | Def | MDef | Mov | Spd | Skl | Lck |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 76 | 5 | 26 | 2 | 20 | 3 | 9 | 5 | 4 | 3 | 5 | 3 |

| | |
|---|---|
| **Usually** | Orc — half the time; any people otherwise |
| **Carries** | [Iron Axe](Items-Fighter#weapon_iron_axe) *(opens with)* · [Desperate Strike](Items-Barbarian#ability_desperate_strike) · [Fury](Items-Barbarian#ability_fury) · [Reckless Stance](Items-Barbarian#ability_reckless_stance) · [Butcher's Tally](Items-Barbarian#utility_butchers_tally) · [Leather Armor](Items-Rogue#armor_leather_armor) |
| **Signature** | [Iron Axe](Items-Fighter#weapon_iron_axe) · [Fury](Items-Barbarian#ability_fury) |
| **Race item** | as orc: [Blood Tally](Items-Barbarian#utility_blood_tally) |
| **Drops from** | [Barbarian](Items-Barbarian) 50% · [Fighter](Items-Fighter) 50% |
| **Stands in** | [Field Dressing](#field-dressing) · [The Last Stand](#the-last-stand) · [Snare Line](#snare-line) · [Open the Line](#open-the-line) · [Bottom of the Cup](#bottom-of-the-cup) · [The Long Invocation](#the-long-invocation) |

## Druid

`character_adv_druid` · tier 2 · aggressive posture · [Druid](Items-Druid) shelf · walks from [floor 5](The-Rift#floor-5--greed)

| HP | MP | Stam | Regen | Dmg | MDmg | Def | MDef | Mov | Spd | Skl | Lck |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 60 | 15 | 23 | 2 | 16 | 3 | 6 | 5 | 4 | 4 | 10 | 4 |

| | |
|---|---|
| **Usually** | Elf — half the time; any people otherwise |
| **Carries** | [Iron Bow](Items-Hunter#weapon_iron_bow) *(opens with)* · [Wild Shape: Bear](Items-Druid#ability_wild_shape_bear) · [Thorn Whip](Items-Druid#ability_thorn_whip) · [Stalker's Pelt](Items-Druid#armor_stalkers_pelt) · [Healing Potion](Items-Alchemist#consumable_healing_potion) |
| **Signature** | [Iron Bow](Items-Hunter#weapon_iron_bow) · [Wild Shape: Bear](Items-Druid#ability_wild_shape_bear) |
| **Drops from** | [Druid](Items-Druid) 50% · [Hunter](Items-Hunter) 50% |
| **Stands in** | [Banner and Beast](#banner-and-beast) · [Raise the Fallen](#raise-the-fallen) |

## Monk

`character_adv_monk` · tier 2 · aggressive posture · [Monk](Items-Monk) shelf · walks from [floor 5](The-Rift#floor-5--greed)

| HP | MP | Stam | Regen | Dmg | MDmg | Def | MDef | Mov | Spd | Skl | Lck |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 62 | 70 | 18 | 2 | 13 | 12 | 7 | 11 | 4 | 5 | 6 | 6 |

| | |
|---|---|
| **Usually** | Oni — half the time; any people otherwise |
| **Carries** | [Iron Fist](Items-Monk#utility_iron_fist) · [Swift Fist](Items-Monk#utility_swift_fist) · [Asura Strike](Items-Monk#ability_asura_strike) · [Flurry](Items-Monk#ability_flurry) · [Leather Armor](Items-Rogue#armor_leather_armor) · [Healing Potion](Items-Alchemist#consumable_healing_potion) |
| **Signature** | [Iron Fist](Items-Monk#utility_iron_fist) · [Asura Strike](Items-Monk#ability_asura_strike) |
| **Race item** | as oni: [Horned Fist](Items-Monk#utility_horned_fist) |
| **Drops from** | [Monk](Items-Monk) 50% · [Priest](Items-Priest) 50% |
| **Stands in** | [Banner and Beast](#banner-and-beast) · [Raise the Fallen](#raise-the-fallen) · [The Bait](#the-bait) · [Bottom of the Cup](#bottom-of-the-cup) |

## Necromancer

`character_adv_necromancer` · tier 2 · skirmish posture · [Necromancer](Items-Necromancer) shelf · walks from [floor 5](The-Rift#floor-5--greed)

| HP | MP | Stam | Regen | Dmg | MDmg | Def | MDef | Mov | Spd | Skl | Lck |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 46 | 80 | 10 | 1 | 6 | 18 | 5 | 12 | 4 | 3 | 6 | 4 |

| | |
|---|---|
| **Usually** | Orc — half the time; any people otherwise |
| **Carries** | [The Unreturning](Items-Necromancer#weapon_the_unreturning) *(opens with)* · [Raise Dead](Items-Necromancer#ability_raise_dead) · [Corpse Burst](Items-Necromancer#ability_corpse_burst) · [Charnel Reliquary](Items-Necromancer#utility_charnel_reliquary) · [Silk Robes](Items-Mage#armor_silk_robes) · [Healing Potion](Items-Alchemist#consumable_healing_potion) |
| **Signature** | [The Unreturning](Items-Necromancer#weapon_the_unreturning) · [Raise Dead](Items-Necromancer#ability_raise_dead) |
| **Drops from** | [Mage](Items-Mage) 50% · [Necromancer](Items-Necromancer) 50% |
| **Stands in** | [Raise the Fallen](#raise-the-fallen) · [The Contagion](#the-contagion) · [Green Hands](#green-hands) |

## Poisoner

`character_adv_poisoner` · tier 2 · aggressive posture · [Poisoner](Items-Poisoner) shelf · walks from [floor 5](The-Rift#floor-5--greed)

| HP | MP | Stam | Regen | Dmg | MDmg | Def | MDef | Mov | Spd | Skl | Lck |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 54 | 45 | 16 | 1 | 10 | 12 | 6 | 9 | 4 | 5 | 7 | 3 |

| | |
|---|---|
| **Usually** | Goblin — half the time; any people otherwise |
| **Carries** | [Apothecary's Lancet](Items-Alchemist#weapon_apothecarys_lancet) *(opens with)* · [Envenom](Items-Poisoner#consumable_envenom) · [Leather Armor](Items-Rogue#armor_leather_armor) · [Crawler Mucus](Items-Poisoner#consumable_crawler_mucus) · [Spiteful Ichor](Items-Poisoner#utility_spiteful_ichor) · [Healing Potion](Items-Alchemist#consumable_healing_potion) |
| **Signature** | [Apothecary's Lancet](Items-Alchemist#weapon_apothecarys_lancet) · [Envenom](Items-Poisoner#consumable_envenom) |
| **Drops from** | [Alchemist](Items-Alchemist) 50% · [Poisoner](Items-Poisoner) 50% |
| **Stands in** | [The Contract](#the-contract) · [The Contagion](#the-contagion) · [Green Hands](#green-hands) |

## Sentinel

`character_adv_sentinel` · tier 2 · support posture · [Sentinel](Items-Sentinel) shelf · walks from [floor 5](The-Rift#floor-5--greed)

| HP | MP | Stam | Regen | Dmg | MDmg | Def | MDef | Mov | Spd | Skl | Lck |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 72 | 15 | 20 | 2 | 13 | 4 | 13 | 6 | 3 | 3 | 3 | 2 |

| | |
|---|---|
| **Usually** | Dwarf — half the time; any people otherwise |
| **Carries** | [Iron Sword](Items-Knight#weapon_iron_sword) *(opens with)* · [Shared Burden](Items-Sentinel#ability_shared_burden) · [Warden's Oath](Items-Sentinel#armor_wardens_oath) · [Safeguard](Items-Sentinel#ability_safeguard) · [The Held Line](Items-Sentinel#utility_held_line) · [Healing Potion](Items-Alchemist#consumable_healing_potion) |
| **Signature** | [Iron Sword](Items-Knight#weapon_iron_sword) · [Shared Burden](Items-Sentinel#ability_shared_burden) |
| **Drops from** | [Knight](Items-Knight) 50% · [Sentinel](Items-Sentinel) 50% |
| **Stands in** | [The Last Stand](#the-last-stand) · [The Collectors](#the-collectors) · [The Long Invocation](#the-long-invocation) |

## Crusader

`character_adv_crusader` · tier 2 · aggressive posture · [Crusader](Items-Crusader) shelf · walks from [floor 6](The-Rift#floor-6--greed)

| HP | MP | Stam | Regen | Dmg | MDmg | Def | MDef | Mov | Spd | Skl | Lck |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 74 | 5 | 25 | 2 | 18 | 3 | 10 | 6 | 4 | 3 | 5 | 3 |

| | |
|---|---|
| **Usually** | Human — half the time; any people otherwise |
| **Carries** | [Iron Axe](Items-Fighter#weapon_iron_axe) *(opens with)* · [Dawn Chrism](Items-Crusader#utility_dawn_chrism) · [Crusader's Tabard](Items-Crusader#armor_crusaders_tabard) · [Zealous Charge](Items-Crusader#ability_zealous_charge) · [Reckoning](Items-Crusader#ability_reckoning) · [Healing Potion](Items-Alchemist#consumable_healing_potion) |
| **Signature** | [Iron Axe](Items-Fighter#weapon_iron_axe) · [Zealous Charge](Items-Crusader#ability_zealous_charge) |
| **Drops from** | [Crusader](Items-Crusader) 50% · [Fighter](Items-Fighter) 25% · [Priest](Items-Priest) 25% |
| **Stands in** | [Field Dressing](#field-dressing) · [The Last Stand](#the-last-stand) · [The Purge](#the-purge) · [The Shieldwall](#the-shieldwall) |

## Mammonite

`character_adv_mammonite` · tier 2 · defensive posture · [Mammonite](Items-Mammonite) shelf · walks from [floor 7](The-Rift#floor-7--wrath)

| HP | MP | Stam | Regen | Dmg | MDmg | Def | MDef | Mov | Spd | Skl | Lck |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 60 | 8 | 24 | 2 | 14 | 3 | 8 | 6 | 3 | 5 | 7 | 7 |

| | |
|---|---|
| **Usually** | Dwarf — half the time; any people otherwise |
| **Carries** | [Iron Dagger](Items-Rogue#weapon_iron_dagger) *(opens with)* · [Cutpurse's Coat](Items-Mammonite#armor_cutpurse_coat) · [Blood Money](Items-Mammonite#ability_blood_money) · [The Gilded Wound](Items-Mammonite#ability_gilded_wound) · [The Open Account](Items-Mammonite#ability_open_account) · [Grease Palms](Items-Mammonite#ability_grease_palms) |
| **Signature** | [Iron Dagger](Items-Rogue#weapon_iron_dagger) · [The Open Account](Items-Mammonite#ability_open_account) |
| **Race item** | as dwarf: [Hoardkeeper](Items-Mammonite#utility_hoardkeeper) |
| **Drops from** | [Mammonite](Items-Mammonite) 50% · [Rogue](Items-Rogue) 50% |
| **Stands in** | [The Collectors](#the-collectors) |

## Summoner

`character_adv_summoner` · tier 2 · skirmish posture · [Summoner](Items-Summoner) shelf · walks from [floor 7](The-Rift#floor-7--wrath)

| HP | MP | Stam | Regen | Dmg | MDmg | Def | MDef | Mov | Spd | Skl | Lck |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 46 | 80 | 10 | 1 | 5 | 18 | 4 | 12 | 5 | 4 | 6 | 4 |

| | |
|---|---|
| **Usually** | Kobold — half the time; any people otherwise |
| **Carries** | [Staff](Items-Mage#weapon_staff) *(opens with)* · [Summon Fire Elemental](Items-Summoner#ability_summon_fire_elemental) · [Summon Earth Elemental](Items-Summoner#ability_summon_earth_elemental) · [Summon Ice Elemental](Items-Summoner#ability_summon_ice_elemental) · [Mana Wellspring](Items-Summoner#utility_mana_wellspring) · [Silk Robes](Items-Mage#armor_silk_robes) · [Healing Potion](Items-Alchemist#consumable_healing_potion) |
| **Signature** | [Staff](Items-Mage#weapon_staff) · [Summon Fire Elemental](Items-Summoner#ability_summon_fire_elemental) |
| **Drops from** | [Mage](Items-Mage) 50% · [Summoner](Items-Summoner) 50% |
| **Stands in** | [The Sigil Choir](#the-sigil-choir) · [The Summoning](#the-summoning) · [The Bait](#the-bait) |

## Trapper

`character_adv_trapper` · tier 2 · skirmish posture · [Trapper](Items-Trapper) shelf · walks from [floor 7](The-Rift#floor-7--wrath)

| HP | MP | Stam | Regen | Dmg | MDmg | Def | MDef | Mov | Spd | Skl | Lck |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 56 | 15 | 25 | 2 | 15 | 3 | 5 | 5 | 5 | 6 | 8 | 4 |

| | |
|---|---|
| **Usually** | Kobold — half the time; any people otherwise |
| **Carries** | [Iron Bow](Items-Hunter#weapon_iron_bow) *(opens with)* · [Bear Trap](Items-Trapper#ability_bear_trap) · [Caltrop Greaves](Items-Trapper#utility_caltrop_greaves) · [Trap Sense Charm](Items-Trapper#utility_trap_sense) · [Leather Armor](Items-Rogue#armor_leather_armor) · [Healing Potion](Items-Alchemist#consumable_healing_potion) |
| **Signature** | [Iron Bow](Items-Hunter#weapon_iron_bow) · [Bear Trap](Items-Trapper#ability_bear_trap) |
| **Race item** | as kobold: [Many Hands](Items-Trapper#utility_many_hands) |
| **Drops from** | [Hunter](Items-Hunter) 50% · [Trapper](Items-Trapper) 50% |
| **Stands in** | [Snare Line](#snare-line) · [The Killing Ground](#the-killing-ground) · [The Fuse](#the-fuse) |

## Apothecary

`character_adv_apothecary` · tier 2 · support posture · [Apothecary](Items-Apothecary) shelf · walks from [floor 8](The-Rift#floor-8--wrath)

| HP | MP | Stam | Regen | Dmg | MDmg | Def | MDef | Mov | Spd | Skl | Lck |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 52 | 45 | 14 | 1 | 6 | 12 | 6 | 9 | 3 | 5 | 7 | 3 |

| | |
|---|---|
| **Usually** | Naga — half the time; any people otherwise |
| **Carries** | [Apothecary's Lancet](Items-Alchemist#weapon_apothecarys_lancet) *(opens with)* · [Heal](Items-Priest#ability_heal) · [Transfusion](Items-Apothecary#ability_transfusion) · [The Shared Ledger](Items-Apothecary#utility_shared_ledger) · [Healing Potion](Items-Alchemist#consumable_healing_potion) · [Leather Armor](Items-Rogue#armor_leather_armor) |
| **Signature** | [Apothecary's Lancet](Items-Alchemist#weapon_apothecarys_lancet) · [Transfusion](Items-Apothecary#ability_transfusion) |
| **Race item** | as naga: [Shed Skin](Items-Apothecary#utility_shed_skin) |
| **Drops from** | [Apothecary](Items-Apothecary) 50% · [Alchemist](Items-Alchemist) 25% · [Priest](Items-Priest) 25% |
| **Stands in** | [The Bait](#the-bait) |

## Champion

`character_adv_champion` · tier 2 · aggressive posture · [Champion](Items-Champion) shelf · walks from [floor 8](The-Rift#floor-8--wrath)

| HP | MP | Stam | Regen | Dmg | MDmg | Def | MDef | Mov | Spd | Skl | Lck |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 78 | 5 | 25 | 2 | 17 | 3 | 12 | 6 | 4 | 3 | 5 | 3 |

| | |
|---|---|
| **Usually** | Orc — half the time; any people otherwise |
| **Carries** | [Iron Axe](Items-Fighter#weapon_iron_axe) *(opens with)* · [Provoke](Items-Champion#ability_provoke) · [Defiant Stand](Items-Champion#ability_defiant_stand) · [Reprisal](Items-Champion#utility_reprisal) · [Leather Armor](Items-Rogue#armor_leather_armor) · [Healing Potion](Items-Alchemist#consumable_healing_potion) |
| **Signature** | [Iron Axe](Items-Fighter#weapon_iron_axe) · [Provoke](Items-Champion#ability_provoke) |
| **Drops from** | [Champion](Items-Champion) 50% · [Fighter](Items-Fighter) 25% · [Knight](Items-Knight) 25% |
| **Stands in** | [The Bait](#the-bait) · [Open the Line](#open-the-line) · [Bottom of the Cup](#bottom-of-the-cup) |

## Poacher

`character_adv_poacher` · tier 2 · aggressive posture · [Poacher](Items-Poacher) shelf · walks from [floor 8](The-Rift#floor-8--wrath)

| HP | MP | Stam | Regen | Dmg | MDmg | Def | MDef | Mov | Spd | Skl | Lck |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 58 | 8 | 24 | 2 | 16 | 3 | 6 | 5 | 5 | 6 | 7 | 6 |

| | |
|---|---|
| **Usually** | Kobold — half the time; any people otherwise |
| **Carries** | [Poacher's Kris](Items-Poacher#weapon_poachers_kris) *(opens with)* · [Bolas](Items-Poacher#ability_bolas) · [Throatcut](Items-Poacher#ability_throatcut) · [The Thrill of the Hunt](Items-Poacher#utility_thrill_of_the_hunt) · [Leather Armor](Items-Rogue#armor_leather_armor) · [Healing Potion](Items-Alchemist#consumable_healing_potion) |
| **Signature** | [Poacher's Kris](Items-Poacher#weapon_poachers_kris) · [Bolas](Items-Poacher#ability_bolas) |
| **Drops from** | [Poacher](Items-Poacher) 50% · [Hunter](Items-Hunter) 25% · [Rogue](Items-Rogue) 25% |
| **Stands in** | [Hold and Loose](#hold-and-loose) · [Snare Line](#snare-line) · [The Killing Ground](#the-killing-ground) |

## Inquisitor

`character_adv_inquisitor` · tier 2 · aggressive posture · [Inquisitor](Items-Inquisitor) shelf · walks from [floor 9](The-Rift#floor-9--sloth)

| HP | MP | Stam | Regen | Dmg | MDmg | Def | MDef | Mov | Spd | Skl | Lck |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 58 | 8 | 22 | 2 | 15 | 3 | 7 | 6 | 4 | 5 | 8 | 7 |

| | |
|---|---|
| **Usually** | Human — half the time; any people otherwise |
| **Carries** | [Confessor's Needle](Items-Inquisitor#weapon_confessors_needle) *(opens with)* · [Mark of Heresy](Items-Inquisitor#ability_mark_of_heresy) · [The Question](Items-Inquisitor#ability_the_question) · [Leather Armor](Items-Rogue#armor_leather_armor) |
| **Signature** | [Confessor's Needle](Items-Inquisitor#weapon_confessors_needle) · [Mark of Heresy](Items-Inquisitor#ability_mark_of_heresy) |
| **Drops from** | [Inquisitor](Items-Inquisitor) 50% · [Priest](Items-Priest) 25% · [Rogue](Items-Rogue) 25% |
| **Stands in** | [The Contract](#the-contract) · [The Purge](#the-purge) · [Hit and Gone](#hit-and-gone) |

## Plague Knight

`character_adv_plague_knight` · tier 2 · aggressive posture · [Plague Knight](Items-Plague-Knight) shelf · walks from [floor 9](The-Rift#floor-9--sloth)

| HP | MP | Stam | Regen | Dmg | MDmg | Def | MDef | Mov | Spd | Skl | Lck |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 72 | 15 | 20 | 2 | 14 | 4 | 11 | 6 | 3 | 4 | 3 | 2 |

| | |
|---|---|
| **Usually** | Naga — half the time; any people otherwise |
| **Carries** | [Pestilent Flail](Items-Plague-Knight#weapon_pestilent_flail) *(opens with)* · [Contagion](Items-Plague-Knight#utility_contagion) · [Miasmal Plate](Items-Plague-Knight#utility_miasmal_plate) · [Chainmail](Items-Knight#armor_chainmail) |
| **Signature** | [Pestilent Flail](Items-Plague-Knight#weapon_pestilent_flail) · [Contagion](Items-Plague-Knight#utility_contagion) |
| **Race item** | as naga: [Constrict](Items-Plague-Knight#utility_constrict) |
| **Drops from** | [Plague Knight](Items-Plague-Knight) 50% · [Alchemist](Items-Alchemist) 25% · [Knight](Items-Knight) 25% |
| **Stands in** | [Raise the Fallen](#raise-the-fallen) · [The Contagion](#the-contagion) · [Green Hands](#green-hands) |

## Shaman

`character_adv_shaman` · tier 2 · skirmish posture · [Shaman](Items-Shaman) shelf · walks from [floor 9](The-Rift#floor-9--sloth)

| HP | MP | Stam | Regen | Dmg | MDmg | Def | MDef | Mov | Spd | Skl | Lck |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 52 | 15 | 22 | 2 | 14 | 3 | 5 | 6 | 3 | 5 | 8 | 4 |

| | |
|---|---|
| **Usually** | Naga — half the time; any people otherwise |
| **Carries** | [Iron Bow](Items-Hunter#weapon_iron_bow) *(opens with)* · [Call Spirit](Items-Shaman#ability_call_spirit) · [Ghost-Wind](Items-Shaman#utility_ghost_wind) · [Spirit Fetish](Items-Shaman#utility_spirit_fetish) · [Lay the Hex](Items-Shaman#ability_lay_the_hex) · [Silk Robes](Items-Mage#armor_silk_robes) |
| **Signature** | [Iron Bow](Items-Hunter#weapon_iron_bow) · [Call Spirit](Items-Shaman#ability_call_spirit) |
| **Drops from** | [Shaman](Items-Shaman) 50% · [Hunter](Items-Hunter) 25% · [Mage](Items-Mage) 25% |
| **Stands in** | [The Summoning](#the-summoning) · [The Bait](#the-bait) |

## Artificer

`character_adv_artificer` · tier 2 · skirmish posture · [Artificer](Items-Artificer) shelf · walks from [floor 10](The-Rift#floor-10--sloth)

| HP | MP | Stam | Regen | Dmg | MDmg | Def | MDef | Mov | Spd | Skl | Lck |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 46 | 80 | 12 | 1 | 5 | 18 | 6 | 12 | 3 | 3 | 6 | 4 |

| | |
|---|---|
| **Usually** | Dwarf — half the time; any people otherwise |
| **Carries** | [Wand](Items-Mage#weapon_wand) *(opens with)* · [Emplace Sentry](Items-Artificer#ability_emplace_sentry) · [Overcharge](Items-Artificer#ability_overcharge) · [Silk Robes](Items-Mage#armor_silk_robes) |
| **Signature** | [Wand](Items-Mage#weapon_wand) · [Emplace Sentry](Items-Artificer#ability_emplace_sentry) |
| **Drops from** | [Artificer](Items-Artificer) 50% · [Alchemist](Items-Alchemist) 25% · [Mage](Items-Mage) 25% |
| **Stands in** | [Snare Line](#snare-line) · [The Killing Ground](#the-killing-ground) · [The Fuse](#the-fuse) |

## Duelist

`character_adv_duelist` · tier 2 · aggressive posture · [Duelist](Items-Duelist) shelf · walks from [floor 10](The-Rift#floor-10--sloth)

| HP | MP | Stam | Regen | Dmg | MDmg | Def | MDef | Mov | Spd | Skl | Lck |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 58 | 8 | 22 | 2 | 16 | 3 | 6 | 5 | 4 | 5 | 10 | 7 |

| | |
|---|---|
| **Usually** | Elf — half the time; any people otherwise |
| **Carries** | [Main-Gauche](Items-Duelist#weapon_main_gauche) *(opens with)* · [En Garde](Items-Duelist#ability_en_garde) · [Reading the Blade](Items-Duelist#utility_reading_the_blade) · [Duelist's Poise](Items-Duelist#utility_duelists_poise) · [Leather Armor](Items-Rogue#armor_leather_armor) |
| **Signature** | [Main-Gauche](Items-Duelist#weapon_main_gauche) · [En Garde](Items-Duelist#ability_en_garde) |
| **Race item** | as elf: [Perfect Form](Items-Duelist#utility_perfect_form) |
| **Drops from** | [Duelist](Items-Duelist) 50% · [Fighter](Items-Fighter) 25% · [Rogue](Items-Rogue) 25% |
| **Stands in** | [The Purge](#the-purge) · [Open the Line](#open-the-line) |

## Ninja

`character_adv_ninja` · tier 2 · skirmish posture · [Ninja](Items-Ninja) shelf · walks from [floor 11](The-Rift#floor-11--envy)

| HP | MP | Stam | Regen | Dmg | MDmg | Def | MDef | Mov | Spd | Skl | Lck |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 54 | 8 | 22 | 2 | 16 | 3 | 5 | 5 | 4 | 5 | 9 | 7 |

| | |
|---|---|
| **Usually** | Oni — half the time; any people otherwise |
| **Carries** | [Iron Dagger](Items-Rogue#weapon_iron_dagger) *(opens with)* · [Vanishing Strike](Items-Ninja#ability_vanishing_strike) · [Mirror Image](Items-Ninja#ability_mirror_image) · [Leather Armor](Items-Rogue#armor_leather_armor) |
| **Signature** | [Iron Dagger](Items-Rogue#weapon_iron_dagger) · [Vanishing Strike](Items-Ninja#ability_vanishing_strike) |
| **Drops from** | [Ninja](Items-Ninja) 50% · [Mage](Items-Mage) 25% · [Rogue](Items-Rogue) 25% |
| **Stands in** | [Hit and Gone](#hit-and-gone) |

## Paladin

`character_adv_paladin` · tier 2 · support posture · [Paladin](Items-Paladin) shelf · walks from [floor 11](The-Rift#floor-11--envy)

| HP | MP | Stam | Regen | Dmg | MDmg | Def | MDef | Mov | Spd | Skl | Lck |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 72 | 15 | 18 | 2 | 12 | 4 | 12 | 7 | 4 | 3 | 3 | 2 |

| | |
|---|---|
| **Usually** | Human — half the time; any people otherwise |
| **Carries** | [Demon Bane](Items-Knight#weapon_demon_bane) *(opens with)* · [Aegis of the Oath](Items-Paladin#utility_aegis_of_the_oath) · [Lay On Hands](Items-Paladin#ability_lay_on_hands) · [Chainmail](Items-Knight#armor_chainmail) |
| **Signature** | [Demon Bane](Items-Knight#weapon_demon_bane) · [Aegis of the Oath](Items-Paladin#utility_aegis_of_the_oath) |
| **Drops from** | [Paladin](Items-Paladin) 50% · [Knight](Items-Knight) 25% · [Priest](Items-Priest) 25% |
| **Stands in** | [The Purge](#the-purge) · [The Shieldwall](#the-shieldwall) |

## Skirmisher

`character_adv_skirmisher` · tier 2 · skirmish posture · [Skirmisher](Items-Skirmisher) shelf · walks from [floor 11](The-Rift#floor-11--envy)

| HP | MP | Stam | Regen | Dmg | MDmg | Def | MDef | Mov | Spd | Skl | Lck |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 54 | 15 | 24 | 2 | 16 | 3 | 4 | 5 | 5 | 6 | 8 | 4 |

| | |
|---|---|
| **Usually** | Kobold — half the time; any people otherwise |
| **Carries** | [Harrier's Bow](Items-Skirmisher#weapon_harriers_bow) *(opens with)* · [Harrying Strike](Items-Skirmisher#ability_harrying_strike) · [Skirmisher's Momentum](Items-Skirmisher#utility_skirmishers_momentum) |
| **Signature** | [Harrier's Bow](Items-Skirmisher#weapon_harriers_bow) · [Harrying Strike](Items-Skirmisher#ability_harrying_strike) |
| **Drops from** | [Skirmisher](Items-Skirmisher) 50% · [Fighter](Items-Fighter) 25% · [Hunter](Items-Hunter) 25% |
| **Stands in** | [Hit and Gone](#hit-and-gone) |

## Battlemage

`character_adv_battlemage` · tier 2 · aggressive posture · [Battlemage](Items-Battlemage) shelf · walks from [floor 12](The-Rift#floor-12--envy)

| HP | MP | Stam | Regen | Dmg | MDmg | Def | MDef | Mov | Spd | Skl | Lck |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 54 | 80 | 16 | 2 | 12 | 18 | 6 | 11 | 4 | 3 | 7 | 4 |

| | |
|---|---|
| **Usually** | Oni — half the time; any people otherwise |
| **Carries** | [Iron Axe](Items-Fighter#weapon_iron_axe) *(opens with)* · [Spellstrike](Items-Battlemage#utility_spellstrike) · [Arcane Cleave](Items-Battlemage#ability_arcane_cleave) · [Battle Casting](Items-Battlemage#utility_battle_casting) · [Emberwand](Items-Mage#weapon_emberwand) · [Silk Robes](Items-Mage#armor_silk_robes) |
| **Signature** | [Iron Axe](Items-Fighter#weapon_iron_axe) · [Arcane Cleave](Items-Battlemage#ability_arcane_cleave) |
| **Drops from** | [Battlemage](Items-Battlemage) 50% · [Fighter](Items-Fighter) 25% · [Mage](Items-Mage) 25% |
| **Stands in** | [Fire and Steel](#fire-and-steel) · [The Shieldwall](#the-shieldwall) |

## Herbalist

`character_adv_herbalist` · tier 2 · support posture · [Herbalist](Items-Herbalist) shelf · walks from [floor 12](The-Rift#floor-12--envy)

| HP | MP | Stam | Regen | Dmg | MDmg | Def | MDef | Mov | Spd | Skl | Lck |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 52 | 15 | 22 | 2 | 14 | 3 | 4 | 6 | 3 | 5 | 8 | 4 |

| | |
|---|---|
| **Usually** | Naga — half the time; any people otherwise |
| **Carries** | [Iron Bow](Items-Hunter#weapon_iron_bow) *(opens with)* · [Distil](Items-Herbalist#ability_distil) · [Field Brew](Items-Herbalist#ability_field_brew) · [Wildcraft Poultice](Items-Herbalist#consumable_wildcraft_poultice) · [Culler's Kit](Items-Herbalist#utility_cullers_kit) |
| **Signature** | [Iron Bow](Items-Hunter#weapon_iron_bow) · [Distil](Items-Herbalist#ability_distil) |
| **Drops from** | [Herbalist](Items-Herbalist) 50% · [Alchemist](Items-Alchemist) 25% · [Hunter](Items-Hunter) 25% |
| **Stands in** | [The Contagion](#the-contagion) · [Green Hands](#green-hands) |

## Vanguard

`character_adv_vanguard` · tier 2 · aggressive posture · [Vanguard](Items-Vanguard) shelf · walks from [floor 12](The-Rift#floor-12--envy)

| HP | MP | Stam | Regen | Dmg | MDmg | Def | MDef | Mov | Spd | Skl | Lck |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 70 | 15 | 20 | 2 | 15 | 4 | 12 | 6 | 3 | 3 | 3 | 2 |

| | |
|---|---|
| **Usually** | Dwarf — half the time; any people otherwise |
| **Carries** | [Iron Sword](Items-Knight#weapon_iron_sword) *(opens with)* · [Shieldbreak](Items-Vanguard#ability_shieldbreak) · [Pry Open](Items-Vanguard#ability_pry_open) · [Breaker's Wedge](Items-Vanguard#utility_breakers_wedge) · [Chainmail](Items-Knight#armor_chainmail) |
| **Signature** | [Iron Sword](Items-Knight#weapon_iron_sword) · [Shieldbreak](Items-Vanguard#ability_shieldbreak) |
| **Drops from** | [Vanguard](Items-Vanguard) 50% · [Knight](Items-Knight) 25% · [Rogue](Items-Rogue) 25% |
| **Stands in** | [Open the Line](#open-the-line) · [The Shieldwall](#the-shieldwall) · [Bottom of the Cup](#bottom-of-the-cup) |

## Spellbreaker

`character_adv_spellbreaker` · tier 2 · guard posture · [Spellbreaker](Items-Spellbreaker) shelf · walks from [floor 13](The-Rift#floor-13--pride)

| HP | MP | Stam | Regen | Dmg | MDmg | Def | MDef | Mov | Spd | Skl | Lck |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 68 | 15 | 20 | 2 | 14 | 4 | 11 | 8 | 4 | 3 | 5 | 2 |

| | |
|---|---|
| **Usually** | Elf — half the time; any people otherwise |
| **Carries** | [Silencing Blade](Items-Spellbreaker#weapon_silencing_blade) *(opens with)* · [Mana Sunder](Items-Spellbreaker#ability_mana_sunder) · [Null Field](Items-Spellbreaker#ability_null_field) · [Dampening Oath](Items-Spellbreaker#utility_dampening_oath) · [Chainmail](Items-Knight#armor_chainmail) |
| **Signature** | [Silencing Blade](Items-Spellbreaker#weapon_silencing_blade) · [Mana Sunder](Items-Spellbreaker#ability_mana_sunder) |
| **Drops from** | [Spellbreaker](Items-Spellbreaker) 50% · [Knight](Items-Knight) 25% · [Mage](Items-Mage) 25% |
| **Stands in** | [Stripped Bare](#stripped-bare) · [The Shieldwall](#the-shieldwall) · [The Long Invocation](#the-long-invocation) |

## Totemist

`character_adv_totemist` · tier 2 · support posture · [Totemist](Items-Totemist) shelf · walks from [floor 13](The-Rift#floor-13--pride)

| HP | MP | Stam | Regen | Dmg | MDmg | Def | MDef | Mov | Spd | Skl | Lck |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 52 | 15 | 23 | 2 | 15 | 3 | 6 | 6 | 4 | 4 | 8 | 4 |

| | |
|---|---|
| **Usually** | Orc — half the time; any people otherwise |
| **Carries** | [Iron Bow](Items-Hunter#weapon_iron_bow) *(opens with)* · [Carved Stake](Items-Totemist#ability_carved_stake) · [Raise Totem](Items-Totemist#ability_raise_totem) |
| **Signature** | [Iron Bow](Items-Hunter#weapon_iron_bow) · [Raise Totem](Items-Totemist#ability_raise_totem) |
| **Drops from** | [Totemist](Items-Totemist) 50% · [Hunter](Items-Hunter) 25% · [Priest](Items-Priest) 25% |
| **Stands in** | [The Summoning](#the-summoning) · [The Long Invocation](#the-long-invocation) |

## Saboteur

`character_adv_saboteur` · tier 2 · skirmish posture · [Saboteur](Items-Saboteur) shelf · walks from [floor 14](The-Rift#floor-14--pride)

| HP | MP | Stam | Regen | Dmg | MDmg | Def | MDef | Mov | Spd | Skl | Lck |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 54 | 8 | 22 | 2 | 15 | 3 | 5 | 5 | 4 | 6 | 8 | 7 |

| | |
|---|---|
| **Usually** | Goblin — half the time; any people otherwise |
| **Carries** | [Iron Dagger](Items-Rogue#weapon_iron_dagger) *(opens with)* · [Set Charge](Items-Saboteur#ability_set_charge) · [Detonator](Items-Saboteur#ability_detonator) · [Sapper's Line](Items-Saboteur#consumable_sappers_line) · [Leather Armor](Items-Rogue#armor_leather_armor) |
| **Signature** | [Iron Dagger](Items-Rogue#weapon_iron_dagger) · [Set Charge](Items-Saboteur#ability_set_charge) |
| **Race item** | as goblin: [Never Alone](Items-Saboteur#utility_never_alone) |
| **Drops from** | [Saboteur](Items-Saboteur) 50% · [Alchemist](Items-Alchemist) 25% · [Rogue](Items-Rogue) 25% |
| **Stands in** | [Into the Fire](#into-the-fire) · [The Fuse](#the-fuse) |

## Theurge

`character_adv_theurge` · tier 2 · support posture · [Theurge](Items-Theurge) shelf · walks from [floor 15](The-Rift#floor-15--the-hollow-crown)

| HP | MP | Stam | Regen | Dmg | MDmg | Def | MDef | Mov | Spd | Skl | Lck |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 46 | 80 | 10 | 1 | 5 | 18 | 4 | 13 | 4 | 3 | 6 | 4 |

| | |
|---|---|
| **Usually** | Human, Elf — half the time; any people otherwise |
| **Carries** | [Litany Staff](Items-Theurge#weapon_litany_staff) *(opens with)* · [Invocation](Items-Theurge#ability_invocation) · [Second Utterance](Items-Theurge#utility_second_utterance) · [Silk Robes](Items-Mage#armor_silk_robes) |
| **Signature** | [Litany Staff](Items-Theurge#weapon_litany_staff) · [Invocation](Items-Theurge#ability_invocation) |
| **Drops from** | [Theurge](Items-Theurge) 50% · [Mage](Items-Mage) 25% · [Priest](Items-Priest) 25% |
| **Stands in** | [The Sigil Choir](#the-sigil-choir) · [The Shieldwall](#the-shieldwall) · [The Long Invocation](#the-long-invocation) |

## Warbrewer

`character_adv_warbrewer` · tier 2 · aggressive posture · [Warbrewer](Items-Warbrewer) shelf · walks from [floor 15](The-Rift#floor-15--the-hollow-crown)

| HP | MP | Stam | Regen | Dmg | MDmg | Def | MDef | Mov | Spd | Skl | Lck |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 74 | 5 | 25 | 2 | 18 | 3 | 10 | 5 | 3 | 3 | 5 | 3 |

| | |
|---|---|
| **Usually** | Dwarf — half the time; any people otherwise |
| **Carries** | [Iron Axe](Items-Fighter#weapon_iron_axe) *(opens with)* · [Berserker's Brew](Items-Warbrewer#consumable_berserkers_brew) · [Battle Tonic](Items-Warbrewer#consumable_battle_tonic) · [Brawler's Bandolier](Items-Warbrewer#utility_brawlers_bandolier) · [Rend](Items-Fighter#ability_rend) |
| **Signature** | [Iron Axe](Items-Fighter#weapon_iron_axe) · [Berserker's Brew](Items-Warbrewer#consumable_berserkers_brew) |
| **Drops from** | [Warbrewer](Items-Warbrewer) 50% · [Alchemist](Items-Alchemist) 25% · [Fighter](Items-Fighter) 25% |
| **Stands in** | [Open the Line](#open-the-line) · [Bottom of the Cup](#bottom-of-the-cup) |

## Warden

`character_adv_warden` · tier 2 · defensive posture · [Warden](Items-Warden) shelf · walks from [floor 15](The-Rift#floor-15--the-hollow-crown)

| HP | MP | Stam | Regen | Dmg | MDmg | Def | MDef | Mov | Spd | Skl | Lck |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 70 | 15 | 20 | 2 | 14 | 4 | 13 | 6 | 4 | 3 | 3 | 2 |

| | |
|---|---|
| **Usually** | Orc — half the time; any people otherwise |
| **Carries** | [Iron Spear](Items-Knight#weapon_iron_spear) *(opens with)* · [Warding Line](Items-Warden#ability_warding_line) · [Iron Bow](Items-Hunter#weapon_iron_bow) · [Marchstone](Items-Warden#utility_marchstone) · [Chainmail](Items-Knight#armor_chainmail) |
| **Signature** | [Iron Spear](Items-Knight#weapon_iron_spear) · [Warding Line](Items-Warden#ability_warding_line) |
| **Drops from** | [Warden](Items-Warden) 50% · [Hunter](Items-Hunter) 25% · [Knight](Items-Knight) 25% |
| **Stands in** | [The Long Invocation](#the-long-invocation) |

