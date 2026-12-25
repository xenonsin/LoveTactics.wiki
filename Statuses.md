<!-- GENERATED from data/ by `. wiki-gen` (tools/wiki_gen.lua). Edit the blueprint, not this page. Statuses: data/status/. -->

# Statuses

Every one of the **322 statuses** a body can wear in a fight — 81 debuffs and 241 others. A duration is measured in **ticks** of the initiative clock, 5 to a typical turn, so a slow body sits through more of one between its turns than a fast one does.

Each entry names every piece that touches it, **read off the blueprints themselves**: *Applied by* puts it on a body, *Removed by* ends it, *Warded by* keeps it off the bearer, and *Plays off it* is a piece that does something more to a body already wearing it. A piece that does it through a trait names the trait beside it. Every item links to its shelf; see [Items](Items) for the catalogue.

## Debuffs

[Acid](Statuses#status_acid) · [Bleed](Statuses#status_bleed) · [Blighted](Statuses#status_blighted) · [Blind](Statuses#status_blind) · [Blood Debt](Statuses#status_blood_debt) · [Blood Feud](Statuses#status_blood_feud) · [Bloodlust](Statuses#status_bloodlust) · [Brood](Statuses#status_brood_sting) · [Burn](Statuses#status_burn) · [Carrion Mark](Statuses#status_carrion_mark) · [Cauterised](Statuses#status_cauterised) · [Charm](Statuses#status_charm) · [Chilled](Statuses#status_chilled) · [Coiled](Statuses#status_coiled) · [Cold-Hearted](Statuses#status_cold_hearted) · [Conjoined](Statuses#status_conjoined) · [Corroding](Statuses#status_corroding) · [Cowering](Statuses#status_cowering) · [Cripple](Statuses#status_cripple) · [Cursed](Statuses#status_cursed) · [Digesting](Statuses#status_digesting) · [Disarmed](Statuses#status_disarmed) · [Doused](Statuses#status_doused) · [Drowsy](Statuses#status_drowsy) · [Duelbound](Statuses#status_duelbound) · [Fire Trail](Statuses#status_fire_trail) · [Forsaken](Statuses#status_forsaken) · [Frozen](Statuses#status_freeze) · [Fury Swipes](Statuses#status_fury_swipes) · [Gallows Seed](Statuses#status_gallows_seed) · [Given Guard](Statuses#status_given_guard) · [Gold Fever](Statuses#status_gold_fever) · [Halted](Statuses#status_halted) · [Harried](Statuses#status_harried) · [In Molten Gold](Statuses#status_in_molten_gold) · [Interred](Statuses#status_interred) · [Knell](Statuses#status_knell) · [Limned](Statuses#status_limned) · [Listless](Statuses#status_listless) · [Longing](Statuses#status_longing) · [Mark](Statuses#status_mark) · [Mired](Statuses#status_mired) · [Mistlit](Statuses#status_mistlit) · [Numbed](Statuses#status_numbed) · [Oiled](Statuses#status_oiled) · [Owed](Statuses#status_owed) · [Petrified](Statuses#status_petrified) · [Poison](Statuses#status_poison) · [Polymorph](Statuses#status_polymorph) · [Quilled](Statuses#status_quilled) · [Reckless](Statuses#status_reckless) · [Rimebitten](Statuses#status_rimebitten) · [Root](Statuses#status_root) · [Sapped](Statuses#status_sapped) · [Sealed Hand](Statuses#status_sealed_hand) · [Seam Open](Statuses#status_seam_open) · [Seeing Red](Statuses#status_seeing_red) · [Sentenced](Statuses#status_sentenced) · [Shattered](Statuses#status_shattered) · [Silenced](Statuses#status_silenced) · [Sleep](Statuses#status_sleep) · [Stone](Statuses#status_stone) · [Struck Ledger](Statuses#status_struck_ledger) · [Stun](Statuses#status_stun) · [Sundered](Statuses#status_sundered) · [Suspended](Statuses#status_suspended) · [Swoon](Statuses#status_swoon) · [Taunt](Statuses#status_taunt) · [The Only Voice](Statuses#status_the_only_voice) · [Torment](Statuses#status_torment) · [Torpid](Statuses#status_torpid) · [Unclosing Wound](Statuses#status_unclosing_wound) · [Unmasked](Statuses#status_unmasked) · [Unravelled](Statuses#status_unravelled) · [Vulnerable: Dark](Statuses#status_vulnerable_dark) · [Vulnerable: Fire](Statuses#status_vulnerable_fire) · [Vulnerable: Holy](Statuses#status_vulnerable_holy) · [Vulnerable: Impact](Statuses#status_vulnerable_impact) · [Vulnerable: Pierce](Statuses#status_vulnerable_pierce) · [Vulnerable: Slash](Statuses#status_vulnerable_slash) · [Wet](Statuses#status_wet)

<a name="status_acid" id="status_acid"></a>

### Acid

`status_acid` · badge **Acd** · debuff — a Cure lifts it · lasts 8 ticks (~1.6 turns)

> Corroded: defense and magic defense are reduced.

| | |
|---|---|
| **Applied by** | [Acid Bomb](Items-Bombardier#consumable_acid_bomb) · [Bile Sac](Items-Bombardier#ability_bile_sac) · [Retch](Items-Creature#ability_retch) · [Vitriol Wand](Items-Alchemist#weapon_vitriol_wand) |
| **Warded by** | [Tempered Gut](Items-Alchemist#utility_tempered_gut) |
| **Plays off it** | [Cutpurse's Tally](Items-Thief#utility_cutpurse_tally) · [Exploit Weakness](Items-Rogue#ability_exploit) |
| **Rules** | −6 defense · −6 magicDefense |

<a name="status_bleed" id="status_bleed"></a>

### Bleed

`status_bleed` · badge **Bld** · debuff — a Cure lifts it · lasts 15 ticks (~3 turns) · magnitude 3

> Bleeding: takes damage for every tile it moves through. Standing still costs nothing.

| | |
|---|---|
| **Applied by** | [Bat Fangs](Items-Creature#weapon_bat_fangs) · [Beak and Claw](Items-Creature#weapon_beak_and_claw) · [Boiling Blood](Items-Mage#ability_boiling_blood) · [Confessor's Needle](Items-Inquisitor#weapon_confessors_needle) · [Countess's Hand](Items-Creature#weapon_countess_hand) · [Cutpurse Knife](Items-Rogue#weapon_cutpurse_knife) · [Envenomed Kris](Items-Alchemist#weapon_envenomed_kris) · [Fangs](Items-Creature#weapon_wolf_fangs) · [Flaying Knife](Items-Thief#weapon_flaying_knife) · [Hungering Fang](Items-Rogue#weapon_hungering_fang) · [Iron Dagger](Items-Rogue#weapon_iron_dagger) · [Iron Maiden](Items-Knight#armor_iron_maiden) · [Kingsblood Dagger](Items-Rogue#weapon_kingsblood_dagger) · [Main-Gauche](Items-Duelist#weapon_main_gauche) · [Nightjar](Items-Rogue#weapon_nightjar) · [Open Veins](Items-Mage#ability_open_veins) · [Poacher's Kris](Items-Poacher#weapon_poachers_kris) · [Quietus](Items-Assassin#weapon_quietus) · [Serrated Whetstone](Items-Rogue#utility_serrated_whetstone) · [Silt Knife](Items-Rogue#weapon_silt_knife) · [Slipknife](Items-Rogue#weapon_slipknife) · [Spiteful Caltrops](Items-Rogue#consumable_spiteful_caltrops) · [Swarm Form](Items-Skirmisher#ability_swarm_form) · [The Mired Kris](Items-Rogue#weapon_mired_kris) · [The Second Bite](Items-Rogue#weapon_the_second_bite) · [The Thin Place](Items-Rogue#weapon_thin_place) · [The Throughline](Items-Rogue#weapon_throughline) · [The White Wolf's Teeth](Items-Creature#weapon_white_wolf_fangs) · [Thrall](Items-Creature#utility_thrall) · Curse: The Hungry Edge |
| **Removed by** | [Boiling Blood](Items-Mage#ability_boiling_blood) |
| **Warded by** | [Bare Bones](Items-Creature#utility_bare_bones) · [Barrow Binding](Items-Creature#utility_barrow_binding) · [Marrowlight](Items-Necromancer#utility_marrowlight) |
| **Plays off it** | [Boiling Blood](Items-Mage#ability_boiling_blood) · [Call the Blood](Items-Creature#ability_call_the_blood) · [Cutpurse's Tally](Items-Thief#utility_cutpurse_tally) · [Kingsblood Dagger](Items-Rogue#weapon_kingsblood_dagger) · [The Thrill of the Hunt](Items-Poacher#utility_thrill_of_the_hunt) *(Thrill of the Hunt)* · [The Waltz](Items-Duelist#ability_the_waltz) |

<a name="status_blighted" id="status_blighted"></a>

### Blighted

`status_blighted` · badge **Blt** · debuff — a Cure lifts it · lasts 15 ticks (~3 turns) · magnitude 5

> Blighted: the ground itself is taking from you.

| | |
|---|---|
| **Applied by** | [Horn of Purity](Items-Exorcist#weapon_horn_of_purity) · [Spiral Horn](Items-Creature#weapon_spiral_horn) · Ground: Blight |
| **Warded by** | [The Turned Year](Items-Creature#utility_the_turned_year) |

<a name="status_blind" id="status_blind"></a>

### Blind

`status_blind` · badge **Bln** · debuff — a Cure lifts it · lasts 8 ticks (~1.6 turns)

> Blinded: greatly reduced Skill, and ability range is reduced (never below adjacent).

| | |
|---|---|
| **Applied by** | [Cheap Shot](Items-Rogue#ability_cheap_shot) · [Corvid's Bow](Items-Hunter#weapon_corvids_bow) · [Flash Bomb](Items-Rogue#consumable_flash_bomb) · [Flashpan](Items-Mage#utility_flashpan) *(Thunderclap)* · [The Arc](Items-Creature#utility_the_arc) *(Thunderclap)* · Ground: Ash · Ground: Burning Halo |
| **Warded by** | [Borrowed Eyes](Items-Elementalist#utility_borrowed_eyes) · [Iron Thread](Items-Inquisitor#utility_iron_thread) · [Sewn Eyes](Items-Creature#utility_sewn_eyes) |
| **Plays off it** | [Cutpurse's Tally](Items-Thief#utility_cutpurse_tally) · [Exploit Weakness](Items-Rogue#ability_exploit) |
| **Rules** | −6 skill |

<a name="status_blood_debt" id="status_blood_debt"></a>

### Blood Debt

`status_blood_debt` · badge **BDbt** · debuff — a Cure lifts it · lasts 10 ticks (~2 turns)

> Blood Debt: +5 damage. When it ends, takes a third of the damage dealt under it.

| | |
|---|---|
| **Applied by** | [Signed in Blood](Items-Warlord#ability_signed_in_blood) · [The Offer](Items-Creature#weapon_the_offer) |
| **Rules** | +5 damage |

<a name="status_blood_feud" id="status_blood_feud"></a>

### Blood Feud

`status_blood_feud` · badge **Feud** · debuff — a Cure lifts it · lasts 25 ticks (~5 turns)

> Marked by the goblins: they deal 2 extra damage to it, and any that can reach it attacks nothing else. A Feud the Hobgoblin names is not moved by blows.

| | |
|---|---|
| **Applied by** | [Name the Enemy](Items-Creature#ability_name_the_enemy) |
| **Removed by** | [Name the Enemy](Items-Creature#ability_name_the_enemy) |
| **Plays off it** | [Name the Enemy](Items-Creature#ability_name_the_enemy) |

<a name="status_bloodlust" id="status_bloodlust"></a>

### Bloodlust

`status_bloodlust` · badge **Lust** · debuff — a Cure lifts it · lasts until lifted

> Bloodlust: more damage and movement. Uses only a weapon, on the nearest body, friend or foe.

| | |
|---|---|
| **Applied by** | [Sire's Signet](Items-Warlord#utility_sires_signet) |

<a name="status_brood_sting" id="status_brood_sting"></a>

### Brood

`status_brood_sting` · badge **Egg** · debuff — a Cure lifts it · lasts 10 ticks (~2 turns) · magnitude 10

> An egg in the wound: when the time runs out, it hatches two scarabs for the one who laid it.

| | |
|---|---|
| **Applied by** | [Brood Sting](Items-Beastmaster#ability_brood_sting) |
| **Plays off it** | [Brood Sting](Items-Beastmaster#ability_brood_sting) |

<a name="status_burn" id="status_burn"></a>

### Burn

`status_burn` · badge **Brn** · debuff — a Cure lifts it · lasts 15 ticks (~3 turns) · magnitude 4

> Scorched: takes fire damage as time passes.

| | |
|---|---|
| **Applied by** | [Arcane Cleave](Items-Battlemage#ability_arcane_cleave) · [Black-Flame Dome](Items-Warlord#ability_black_flame_dome) · [Caldera Plate](Items-Fighter#armor_caldera_plate) · [Cauterise](Items-Crusader#ability_cauterise) · [Chimney-Draw](Items-Creature#weapon_chimney_draw) · [Coalsong](Items-Champion#utility_coalsong) · [Dragon's Breath](Items-Creature#ability_dragons_breath) · [Dragonfire](Items-Mage#ability_dragonfire) · [Ember Talons](Items-Creature#weapon_ember_talons) · [Fire Bolt](Items-Mage#ability_fire_bolt) · [Fire Bomb](Items-Alchemist#consumable_fire_bomb) · [Fire Stone](Items-Alchemist#consumable_fire_stone) · [Fire from the Sky](Items-Mage#ability_fire_from_the_sky) · [Flashover](Items-Creature#weapon_flashover) · [Flue Throat](Items-Creature#utility_flue_throat) *(Backdraught)* · [Goat's Breath](Items-Creature#ability_goats_breath) · [Hellfire Breath](Items-Creature#ability_hellfire_breath) · [Kindling Breath](Items-Creature#ability_kindling_breath) · [Lash of Flame](Items-Creature#weapon_lash_of_flame) · [Living Flame](Items-Creature#utility_living_flame) *(Wanting Costs)* · [Seraph's Wing](Items-Crusader#armor_seraphs_wing) *(The Burning One)* · [Shadow and Flame](Items-Creature#ability_shadow_and_flame) · [Spellstrike](Items-Battlemage#utility_spellstrike) · [Strafe](Items-Creature#ability_strafe) · [The Answered Wish](Items-Sentinel#utility_the_answered_wish) *(Wanting Costs)* · [The King's Lever](Items-Trapper#ability_kings_lever) · [The Wanting](Items-Creature#weapon_the_wanting) · [Wand of the Turning Year](Items-Mage#weapon_turning_year) · [Whip of Flame](Items-Knight#weapon_whip_of_flame) · Ground: Burning Halo · Ground: Fire · Ground: Molten Gold · Status: [Fire Trail](Statuses#status_fire_trail) |
| **Removed by** | [Detonate](Items-Mage#ability_detonate) |
| **Warded by** | [The Hoard](Items-Creature#utility_the_hoard) · [Wand of the Turning Year](Items-Mage#weapon_turning_year) |
| **Plays off it** | [Chimney-Draw](Items-Creature#weapon_chimney_draw) · [Cutpurse's Tally](Items-Thief#utility_cutpurse_tally) · [Detonate](Items-Mage#ability_detonate) · [Exploit Weakness](Items-Rogue#ability_exploit) · [Hearth Hunger](Items-Battlemage#utility_hearth_hunger) · [Lion's Maw](Items-Creature#weapon_lions_maw) *(Hearth Hunger)* · [The Climbing Flame](Items-Bombardier#utility_the_climbing_flame) *(Climbing Flame)* · [Two for One](Items-Creature#utility_two_for_one) |
| **Rules** | stays when the bearer leaves the ground that granted it |

<a name="status_carrion_mark" id="status_carrion_mark"></a>

### Carrion Mark

`status_carrion_mark` · badge **Crn** · debuff — a Cure lifts it · lasts 10 ticks (~2 turns)

> Marked for the kill: when it falls, whoever marked it is Quickened.

| | |
|---|---|
| **Applied by** | [Carrion Mark](Items-Hunter#ability_carrion_mark) |

<a name="status_cauterised" id="status_cauterised"></a>

### Cauterised

`status_cauterised` · badge **Caut** · debuff — a Cure lifts it · lasts 10 ticks (~2 turns)

> Cauterised: no head grows back.

| | |
|---|---|
| **Applied by** | *no blueprint names it* — the combat rules put it on a body themselves, or nothing does yet. |

<a name="status_charm" id="status_charm"></a>

### Charm

`status_charm` · badge **Chm** · debuff — a Cure lifts it · lasts 10 ticks (~2 turns)

> Charmed: fights for the enemy that turned it, until it comes to its senses.

| | |
|---|---|
| **Applied by** | [Cairn Stone](Items-Warlord#utility_cairn_stone) · [Charm](Items-Thief#ability_charm) · [Petal Touch](Items-Creature#weapon_petal_touch) · [Sire's Signet](Items-Warlord#utility_sires_signet) · [The Anointed](Items-Creature#utility_the_anointed) *(The First Yes)* · [The Anointing](Items-Creature#weapon_the_anointing) · [The Blooded](Items-Creature#utility_the_blooded) · [The Court](Items-Creature#utility_the_court) · Ground: Sweetbriar |
| **Removed by** | [Smelling Salts](Items-Alchemist#utility_smelling_salts) |
| **Warded by** | [Beeswax](Items-Priest#utility_beeswax) · [Hollow Helm](Items-Bulwark#armor_hollow_helm) · [Unsteered](Items-Creature#utility_unsteered) · [Untroubled Mind](Items-Priest#utility_untroubled_mind) |
| **Plays off it** | [Borrowed Blood](Items-Creature#utility_borrowed_blood) · [Kept Suitors](Items-Priest#utility_kept_suitors) · [Reliquary of the Kept Trust](Items-Priest#utility_reliquary_kept_trust) *(Unbidden)* · [Reliquary of the Unbidden](Items-Rogue#utility_reliquary_unbidden) *(Her Court)* · [Robes Unbidden](Items-Priest#armor_robes_unbidden) *(Unbidden)* · [Smelling Salts](Items-Alchemist#utility_smelling_salts) · [The Blooded](Items-Creature#utility_the_blooded) · [The Court](Items-Creature#utility_the_court) |
| **Rules** | stays when the bearer leaves the ground that granted it · a boss refuses it |

<a name="status_chilled" id="status_chilled"></a>

### Chilled

`status_chilled` · badge **Chl** · debuff — a Cure lifts it · lasts 20 ticks (~4 turns)

> Chilled: a hammer or axe blow shatters its armour to 0 for 2 turns.

| | |
|---|---|
| **Applied by** | [Rime Draught](Items-Alchemist#consumable_elixir_of_the_giant) · Ground: Rime |
| **Plays off it** | [Reactive Salts](Items-Bombardier#utility_reactive_salts) *(Reactive Blasts)* |
| **Rules** | stays when the bearer leaves the ground that granted it |

<a name="status_coiled" id="status_coiled"></a>

### Coiled

`status_coiled` · badge **Cld** · debuff — a Cure lifts it · lasts until lifted · magnitude 5

> Coiled: end your turn away from the serpent that bound you and it closes.

| | |
|---|---|
| **Applied by** | [Lunging Fang](Items-Creature#weapon_lunging_fang) · [The Slow Circle](Items-Sentinel#utility_the_slow_circle) |
| **Plays off it** | [Constrictor's Due](Items-Warden#utility_constrictors_due) · [Serpent's Length](Items-Creature#utility_serpents_length) *(The Long Coil)* · [The Slow Circle](Items-Sentinel#utility_the_slow_circle) |

<a name="status_cold_hearted" id="status_cold_hearted"></a>

### Cold-Hearted

`status_cold_hearted` · badge **Cold** · debuff — a Cure lifts it · lasts 15 ticks (~3 turns)

> Cold-Hearted: cannot heal, buff or aid an ally. Fire thaws it.

| | |
|---|---|
| **Applied by** | [Frost Fists](Items-Creature#weapon_frost_fists) · [Shard-Bolt](Items-Creature#weapon_shard_bolt) · [Splinter of the Mirror](Items-Spellbreaker#ability_splinter_of_the_mirror) |

<a name="status_conjoined" id="status_conjoined"></a>

### Conjoined

`status_conjoined` · badge **Cnj** · debuff — a Cure lifts it · lasts 20 ticks (~4 turns)

> Conjoined: takes half of every wound the others in the binding suffer.

| | |
|---|---|
| **Applied by** | [Conjunction](Items-Mage#ability_conjunction) · [Splitting Maul](Items-Fighter#weapon_splitting_maul) · [Surgeon's Thread](Items-Apothecary#ability_surgeons_thread) |
| **Rules** | resisted by magic defense |

<a name="status_corroding" id="status_corroding"></a>

### Corroding

`status_corroding` · badge **Cor** · debuff — a Cure lifts it · lasts 15 ticks (~3 turns) · magnitude 4

> Corroding: a piece of the bearer's kit wears each turn.

| | |
|---|---|
| **Applied by** | [Corrosive Touch](Items-Creature#ability_corrosive_touch) |

<a name="status_cowering" id="status_cowering"></a>

### Cowering

`status_cowering` · badge **Cwr** · debuff — a Cure lifts it · lasts 6 ticks (~1.2 turns)

> Frightened: moves fewer spaces.

| | |
|---|---|
| **Applied by** | [Blood Feud](Items-Creature#utility_blood_feud) *(Mob Courage)* · [Howl](Items-Creature#ability_howl_lesser) · [Mother's Howl](Items-Hunter#ability_mothers_howl) · [The First Motion](Items-Fighter#weapon_first_motion) · [The White Wolf's Howl](Items-Creature#ability_howl) · [Whiteout Roar](Items-Creature#utility_whiteout_roar) · [Yeti-Hide Mantle](Items-Hunter#armor_yeti_hide_mantle) *(Whiteout Roar)* |
| **Warded by** | [Hollow Helm](Items-Bulwark#armor_hollow_helm) |
| **Plays off it** | [Howl](Items-Creature#ability_howl_lesser) |
| **Rules** | −2 movement |

<a name="status_cripple" id="status_cripple"></a>

### Cripple

`status_cripple` · badge **Crp** · debuff — a Cure lifts it · lasts 8 ticks (~1.6 turns)

> Crippled: moves fewer spaces each turn.

| | |
|---|---|
| **Applied by** | [Ball Bearings](Items-Rogue#consumable_ball_bearings) · [Hobbling Shot](Items-Hunter#ability_hobbling_shot) · Ground: Black Ice · Ground: Rimeguard |
| **Warded by** | [Unmoved](Items-Creature#utility_unmoved) |
| **Plays off it** | [Cutpurse's Tally](Items-Thief#utility_cutpurse_tally) · [Exploit Weakness](Items-Rogue#ability_exploit) · [The Thrill of the Hunt](Items-Poacher#utility_thrill_of_the_hunt) *(Thrill of the Hunt)* · [Throatcut](Items-Poacher#ability_throatcut) |
| **Rules** | −2 movement |

<a name="status_cursed" id="status_cursed"></a>

### Cursed

`status_cursed` · badge **Crs** · debuff — a Cure lifts it · lasts 10 ticks (~2 turns) · magnitude 3

> Cursed: losing health, and nothing can heal it.

| | |
|---|---|
| **Applied by** | Ground: Curse |
| **Plays off it** | [The Horn](Items-Creature#utility_oni_blood) *(The Witch's Taint)* |
| **Rules** | cannot be healed |

<a name="status_digesting" id="status_digesting"></a>

### Digesting

`status_digesting` · badge **Dig** · debuff — a Cure lifts it · lasts 25 ticks (~5 turns) · magnitude 3

> Takes toxic damage as time passes, and whoever inflicted it recovers that much health.

| | |
|---|---|
| **Applied by** | [Larder Fangs](Items-Creature#weapon_larder_fangs) · [Spider's Supper](Items-Poisoner#consumable_spiders_supper) |
| **Rules** | stays when the bearer leaves the ground that granted it |

<a name="status_disarmed" id="status_disarmed"></a>

### Disarmed

`status_disarmed` · badge **Dis** · debuff — a Cure lifts it · lasts 15 ticks (~3 turns)

> Disarmed: weapons cannot be used (bare fists still can).

| | |
|---|---|
| **Applied by** | [Binding Grace](Items-Monk#ability_binding_grace) · [Disarm](Items-Rogue#ability_disarm) · [Engulf](Items-Creature#ability_engulf) · [Severing Blow](Items-Fighter#ability_severing_blow) · [The Disarming Pike](Items-Knight#weapon_disarming_pike) · Ground: Threshold |
| **Warded by** | [Deadhand Grip](Items-Rogue#utility_deadhand_grip) · [Silk Lining](Items-Priest#armor_silk_lining) |

<a name="status_doused" id="status_doused"></a>

### Doused

`status_doused` · badge **Dsd** · debuff — a Cure lifts it · lasts 10 ticks (~2 turns)

> Put out: no Wildfire, no burning blows, no healing in lava.

| | |
|---|---|
| **Applied by** | [Of the Flows](Items-Creature#utility_of_the_flows) |
| **Plays off it** | [Blaze Fists](Items-Creature#weapon_blaze_fists) |

<a name="status_drowsy" id="status_drowsy"></a>

### Drowsy

`status_drowsy` · badge **Drow** · debuff — a Cure lifts it · lasts 15 ticks (~3 turns) · magnitude 1

> Drowsy: at 3, falls Asleep.

| | |
|---|---|
| **Applied by** | [Snow Kiss](Items-Creature#weapon_snow_kiss) · [Snow-Sleep](Items-Creature#utility_snow_sleep) · [White Silence](Items-Elementalist#utility_white_silence) *(Snow-Sleep)* |
| **Rules** | stacks |

<a name="status_duelbound" id="status_duelbound"></a>

### Duelbound

`status_duelbound` · badge **Duel** · debuff — a Cure lifts it · lasts 15 ticks (~3 turns) · magnitude 3

> Duelbound: cannot move, and the survivor keeps something of the other.

| | |
|---|---|
| **Applied by** | [Duelist's Edge](Items-Knight#weapon_duelists_edge) *(Binding Parry)* · [Single Combat](Items-Sentinel#ability_single_combat) |
| **Plays off it** | [Coup Droit](Items-Duelist#ability_coup_droit) |
| **Rules** | resisted by defense · cannot move on its own turn |

<a name="status_fire_trail" id="status_fire_trail"></a>

### Fire Trail

`status_fire_trail` · badge **Trail** · debuff — a Cure lifts it · lasts 10 ticks (~2 turns) · magnitude 4

> Fire Trail: every tile it is pushed or steps through catches Fire.

| | |
|---|---|
| **Applied by** | [Caldera Heart](Items-Creature#utility_caldera_heart) *(Cinder Trail)* · [Cinder Body](Items-Creature#utility_cinder_body) *(Cinder Trail)* · [Ifrit's Flame](Items-Creature#ability_ifrits_flame) |

<a name="status_forsaken" id="status_forsaken"></a>

### Forsaken

`status_forsaken` · badge **Lost** · debuff — a Cure lifts it · lasts 10 ticks (~2 turns)

> Saw its dragon destroyed: reduce damage. It cannot be driven to Fervor.

| | |
|---|---|
| **Applied by** | *no blueprint names it* — the combat rules put it on a body themselves, or nothing does yet. |
| **Rules** | −3 damage |

<a name="status_freeze" id="status_freeze"></a>

### Frozen

`status_freeze` · badge **Frz** · debuff — a Cure lifts it · lasts 12 ticks (~2.4 turns) · magnitude 5

> Iced over: delayed, and takes extra damage from impact and fire.

| | |
|---|---|
| **Applied by** | [Blizzard](Items-Elementalist#ability_blizzard) · [Frost Body](Items-Creature#utility_frost_body) *(Frostbite)* · [Frostfall Hammer](Items-Fighter#weapon_frostfall_hammer) · [Glacier Heart](Items-Creature#utility_glacier_heart) *(Frostbite)* · [Hoarfrost Antlers](Items-Creature#weapon_hoarfrost_antlers) · [Ice Bolt](Items-Mage#ability_ice_bolt) · [Ice Bomb](Items-Bombardier#consumable_ice_bomb) · [Rime Gut](Items-Creature#utility_rime_gut) *(Death Throes)* · [The Trill](Items-Creature#ability_the_trill) · [Wand of the Turning Year](Items-Mage#weapon_turning_year) |
| **Removed by** | [Shatter Strike](Items-Fighter#ability_shatter_strike) |
| **Warded by** | [Wand of the Turning Year](Items-Mage#weapon_turning_year) |
| **Plays off it** | [Cutpurse's Tally](Items-Thief#utility_cutpurse_tally) · [Executioner's Eye](Items-Hunter#utility_executioners_eye) · [Exploit Weakness](Items-Rogue#ability_exploit) · [Quarryhide](Items-Hunter#armor_quarryhide) *(Executioner's Eye)* · [Shatter Strike](Items-Fighter#ability_shatter_strike) |
| **Rules** | damage taken fire +6 · impact +6 · cannot react · breaks a channel |

<a name="status_fury_swipes" id="status_fury_swipes"></a>

### Fury Swipes

`status_fury_swipes` · badge **Swp** · debuff — a Cure lifts it · magnitude 1

> Worked open: takes 2 more slashing damage for each stack.

| | |
|---|---|
| **Applied by** | [Knapped Claw](Items-Poacher#utility_knapped_claw) *(Fury Swipes)* · [The Same Wound](Items-Creature#utility_the_same_wound) *(Fury Swipes)* |
| **Plays off it** | [Knapped Claw](Items-Poacher#utility_knapped_claw) *(Fury Swipes)* · [The Same Wound](Items-Creature#utility_the_same_wound) *(Fury Swipes)* |
| **Rules** | damage taken slash +2 · resisted by defense |

<a name="status_gallows_seed" id="status_gallows_seed"></a>

### Gallows Seed

`status_gallows_seed` · badge **Sd** · debuff — a Cure lifts it · lasts 30 ticks (~6 turns)

> Every heal it receives goes to whoever planted the seed.

| | |
|---|---|
| **Applied by** | [Gallows Bloom](Items-Creature#weapon_gallows_seed) · [Gallows Seed](Items-Druid#ability_gallows_seed) |
| **Rules** | resisted by magic defense |

<a name="status_given_guard" id="status_given_guard"></a>

### Given Guard

`status_given_guard` · badge **Givn** · debuff — a Cure lifts it · lasts 12 ticks (~2.4 turns) · magnitude -6

> Guard given away: defense is lowered while it holds.

| | |
|---|---|
| **Applied by** | [The Given Guard](Items-Knight#armor_given_guard) · [The Lending Blade](Items-Knight#weapon_lending_blade) · [The Lent Aegis](Items-Sentinel#utility_lent_aegis) |

<a name="status_gold_fever" id="status_gold_fever"></a>

### Gold Fever

`status_gold_fever` · badge **Gold** · debuff — a Cure lifts it · lasts 15 ticks (~3 turns)

> Blinded by greed: driven at whoever took the gold. Increase damage, reduce defense.

| | |
|---|---|
| **Applied by** | Ground: Coin Heap · Ground: Fool's Gold |
| **Rules** | +2 damage · −4 defense |

<a name="status_halted" id="status_halted"></a>

### Halted

`status_halted` · badge **Hlt** · debuff — a Cure lifts it · lasts 5 ticks (~1 turn)

> Halted: cannot use any ability. Movement and reflexes are untouched.

| | |
|---|---|
| **Applied by** | [Anvil of the Ninth](Items-Fighter#weapon_anvil_of_the_ninth) · [Doorstone](Items-Bulwark#utility_doorstone) · [Drift Touch](Items-Creature#weapon_drift_touch) · [Flaying Knife](Items-Thief#weapon_flaying_knife) · [Mailpiercer](Items-Knight#weapon_mailpiercer) · [Silk Shot](Items-Creature#ability_silk_shot) · [Stand Down](Items-Bulwark#ability_stand_down) · [The Bound Mile](Items-Warden#utility_bound_mile) · [The Flaying](Items-Creature#utility_the_flaying) · [The Halting Rank](Items-Bulwark#armor_halting_rank) · [Unmasking Powder](Items-Bombardier#consumable_unmasking_powder) · Ground: Halting Ground · Ground: Stillness · Status: [Heroism](Statuses#status_heroism) |
| **Plays off it** | [Silk Shot](Items-Creature#ability_silk_shot) · [The Bound Mile](Items-Warden#utility_bound_mile) |
| **Rules** | resisted by magic defense · cannot act |

<a name="status_harried" id="status_harried"></a>

### Harried

`status_harried` · badge **Harr** · debuff — a Cure lifts it · lasts 5 ticks (~1 turn)

> Left open: reduce defense until the next blow lands.

| | |
|---|---|
| **Applied by** | [Scurry](Items-Skirmisher#utility_scurry) |
| **Rules** | −3 defense |

<a name="status_in_molten_gold" id="status_in_molten_gold"></a>

### In Molten Gold

`status_in_molten_gold` · badge **Molt** · debuff — a Cure lifts it · lasts until lifted

> Standing in molten gold: ending a turn here leaves it Gilded.

| | |
|---|---|
| **Applied by** | Ground: Molten Gold |
| **Warded by** | [The Hoard](Items-Creature#utility_the_hoard) |

<a name="status_interred" id="status_interred"></a>

### Interred

`status_interred` · badge **Intr** · debuff — a Cure lifts it · lasts 8 ticks (~1.6 turns)

> Interred: every heal lands as a wound instead.

| | |
|---|---|
| **Applied by** | [Early Rites](Items-Necromancer#ability_early_rites) · [Grave-Chill](Items-Creature#ability_grave_chill) |
| **Rules** | resisted by magic defense |

<a name="status_knell" id="status_knell"></a>

### Knell

`status_knell` · badge **Knl** · debuff — a Cure lifts it · lasts 20 ticks (~4 turns)

> Marked for an hour: when the count runs out, this unit dies.

| | |
|---|---|
| **Applied by** | [Knell-Point](Items-Knight#weapon_knell_point) · [The Knell-Shaft](Items-Hunter#weapon_knell_shaft) · [Toll the Knell](Items-Necromancer#ability_knell) |
| **Rules** | stays when the bearer leaves the ground that granted it |

<a name="status_limned" id="status_limned"></a>

### Limned

`status_limned` · badge **Limn** · debuff — a Cure lifts it · lasts 8 ticks (~1.6 turns)

> Limned: lit up, and targetable however well it is hidden.

| | |
|---|---|
| **Applied by** | [Borrowed Eyes](Items-Elementalist#utility_borrowed_eyes) · [Limning Bow](Items-Hunter#weapon_limning_bow) · Ground: Witchlight |
| **Plays off it** | [By Starlight](Items-Creature#utility_by_starlight) |

<a name="status_listless" id="status_listless"></a>

### Listless

`status_listless` · badge **List** · debuff — a Cure lifts it · lasts until lifted · magnitude 1

> Listless: -3 Damage a stack. Dealing damage clears it.

| | |
|---|---|
| **Applied by** | *no blueprint names it* — the combat rules put it on a body themselves, or nothing does yet. |
| **Rules** | −3 damage · stacks |

<a name="status_longing" id="status_longing"></a>

### Longing

`status_longing` · badge **Lng** · debuff — a Cure lifts it · lasts 10 ticks (~2 turns) · magnitude 3

> Longing: every step it takes away from the singer costs it health.

| | |
|---|---|
| **Applied by** | Status: [Singing](Statuses#status_singing) |
| **Warded by** | [Beeswax](Items-Priest#utility_beeswax) |
| **Rules** | stays when the bearer leaves the ground that granted it |

<a name="status_mark" id="status_mark"></a>

### Mark

`status_mark` · badge **Mrk** · debuff — a Cure lifts it · lasts 10 ticks (~2 turns)

> Marked: defense, magic defense and Luck are reduced, inviting a finishing blow.

| | |
|---|---|
| **Applied by** | [Company Bones](Items-Creature#utility_company_bones) *(The Old Company)* · [Executioner's Eye](Items-Hunter#utility_executioners_eye) · [Falconer's Glove](Items-Beastmaster#utility_falconers_glove) *(Falconer's Hawk)* · [Mark Target](Items-Hunter#ability_mark_target) · [Mark of Heresy](Items-Inquisitor#ability_mark_of_heresy) · [Quarry's End](Items-Poacher#utility_quarrys_end) · [Quarryhide](Items-Hunter#armor_quarryhide) *(Executioner's Eye)* · [Scent Marker](Items-Hunter#consumable_scent_marker) · [Steel Thread](Items-Ninja#ability_steel_thread) · [Stillshade](Items-Assassin#ability_stillshade) · [The Written Charge](Items-Inquisitor#utility_written_charge) · Ground: Web |
| **Removed by** | [Called Shot](Items-Hunter#ability_called_shot) · [Stillshade](Items-Assassin#ability_stillshade) |
| **Plays off it** | [Called Shot](Items-Hunter#ability_called_shot) · [Confessor's Needle](Items-Inquisitor#weapon_confessors_needle) · [Cutpurse's Tally](Items-Thief#utility_cutpurse_tally) · [Dragline](Items-Skirmisher#ability_dragline) · [Exploit Weakness](Items-Rogue#ability_exploit) · [Marksman's Lens](Items-Hunter#utility_marksmans_lens) · [Sentence](Items-Inquisitor#ability_sentence) · [Stillshade](Items-Assassin#ability_stillshade) · [The Pyre](Items-Inquisitor#ability_the_pyre) · [The Question](Items-Inquisitor#ability_the_question) · [The Thrill of the Hunt](Items-Poacher#utility_thrill_of_the_hunt) *(Thrill of the Hunt)* · [The Written Charge](Items-Inquisitor#utility_written_charge) |
| **Rules** | −5 defense · −4 luck · −5 magicDefense |

<a name="status_mired" id="status_mired"></a>

### Mired

`status_mired` · badge **Mir** · debuff — a Cure lifts it · lasts 15 ticks (~3 turns)

> Sinking: ability and movement costs are doubled, and gaining it ends the move.

| | |
|---|---|
| **Applied by** | [Spit](Items-Creature#ability_toad_spit) · [The Mired Kris](Items-Rogue#weapon_mired_kris) · Ground: Quicksand |
| **Warded by** | [Eel-Skin Boots](Items-Skirmisher#armor_eel_skin_boots) · [Slipchain Charm](Items-Rogue#utility_slipchain_charm) |
| **Plays off it** | [Constrictor's Due](Items-Warden#utility_constrictors_due) · [Cutpurse's Tally](Items-Thief#utility_cutpurse_tally) · [Exploit Weakness](Items-Rogue#ability_exploit) |
| **Rules** | a walk that gains it stops there |

<a name="status_mistlit" id="status_mistlit"></a>

### Mistlit

`status_mistlit` · badge **Mst** · debuff — a Cure lifts it · lasts 18 ticks (~3.6 turns)

> Lit up: cannot hide, and the next shove throws it one tile further.

| | |
|---|---|
| **Applied by** | [Mistlight](Items-Druid#ability_mistlight) · [Wisp-Light](Items-Creature#weapon_mistlight) |
| **Plays off it** | [Wisp-Light](Items-Creature#weapon_mistlight) |

<a name="status_numbed" id="status_numbed"></a>

### Numbed

`status_numbed` · badge **Numb** · debuff — a Cure lifts it · lasts 15 ticks (~3 turns) · magnitude 1

> Numbed: every stamina or mana cost is 1 higher per stack.

| | |
|---|---|
| **Applied by** | [Heavy Lids](Items-Knight#utility_heavy_lids) *(Numb)* |
| **Rules** | stacks |

<a name="status_oiled" id="status_oiled"></a>

### Oiled

`status_oiled` · badge **Oil** · debuff — a Cure lifts it · lasts 25 ticks (~5 turns)

> Oiled: the next fire that touches it explodes, burning everything within 2 tiles.

| | |
|---|---|
| **Applied by** | [Oil Flask](Items-Alchemist#consumable_oil_flask) · Ground: Oil Slick |
| **Plays off it** | [Reactive Salts](Items-Bombardier#utility_reactive_salts) *(Reactive Blasts)* |
| **Rules** | stays when the bearer leaves the ground that granted it |

<a name="status_owed" id="status_owed"></a>

### Owed

`status_owed` · badge **Owe** · debuff — a Cure lifts it · magnitude 1

> In debt: takes 1 more damage from every hit for each stack.

| | |
|---|---|
| **Applied by** | [Usurer's Scale](Items-Rogue#utility_usurers_scale) |
| **Rules** | damage taken magical +1 · physical +1 · stacks |

<a name="status_petrified" id="status_petrified"></a>

### Petrified

`status_petrified` · badge **Ptr** · debuff — a Cure lifts it · lasts 10 ticks (~2 turns)

> Turned to stone: cannot act or move, and takes half damage.

| | |
|---|---|
| **Applied by** | Status: [Stone](Statuses#status_stone) |
| **Rules** | cannot move on its own turn · cannot be shoved, thrown or dragged · cannot act · cannot react · breaks a channel |

<a name="status_poison" id="status_poison"></a>

### Poison

`status_poison` · badge **Psn** · debuff — a Cure lifts it · lasts 25 ticks (~5 turns) · magnitude 3

> Poisoned: takes toxic damage as time passes.

| | |
|---|---|
| **Applied by** | [Adder Fang](Items-Creature#weapon_adder_fang) · [Apothecary's Lancet](Items-Alchemist#weapon_apothecarys_lancet) · [Blight Spitter](Items-Creature#weapon_blight_spitter) · [Constrict](Items-Plague-Knight#utility_constrict) · [Envenom](Items-Poisoner#consumable_envenom) · [Envenomed Kris](Items-Alchemist#weapon_envenomed_kris) · [Homunculus Fists](Items-Creature#weapon_homunculus_fists) · [Hydra's Blood](Items-Poisoner#utility_hydras_blood) · [Ichor Coat](Items-Alchemist#armor_ichor_coat) *(Spiteful Ichor)* · [Pestilent Flail](Items-Plague-Knight#weapon_pestilent_flail) · [Plaguebearer's Draught](Items-Plague-Knight#consumable_plaguebearers_draught) · [Questionable Stew](Items-Barbarian#consumable_questionable_stew) · [Serpent Hair](Items-Creature#weapon_serpent_hair) · [Serpent Head](Items-Beastmaster#utility_serpent_head) *(Serpent's Strike)* · [Spider Fangs](Items-Creature#weapon_spider_fangs) · [Spiteful Ichor](Items-Poisoner#utility_spiteful_ichor) · [Spore Bolt](Items-Creature#weapon_spore_bolt) · [The Mother Vat](Items-Poisoner#utility_mother_vat) · [The Serpent](Items-Creature#utility_chimera_serpent) *(Serpent's Strike)* · [Tongue Lash](Items-Creature#weapon_tongue_lash) · [Venom Breath](Items-Creature#ability_venom_breath) · [Wyrm's Venom](Items-Poisoner#ability_wyrms_venom) · Ground: Choking Fumes |
| **Removed by** | [Detonate](Items-Mage#ability_detonate) · [The Mother Vat](Items-Poisoner#utility_mother_vat) · [Wildcraft Poultice](Items-Herbalist#consumable_wildcraft_poultice) |
| **Warded by** | [Tempered Gut](Items-Alchemist#utility_tempered_gut) |
| **Plays off it** | [Cutpurse's Tally](Items-Thief#utility_cutpurse_tally) · [Detonate](Items-Mage#ability_detonate) · [Exploit Weakness](Items-Rogue#ability_exploit) · [Rot-Fume Gauntlet](Items-Plague-Knight#utility_rot_fume_gauntlet) *(Rot-Fume)* · [The Mother Vat](Items-Poisoner#utility_mother_vat) |
| **Rules** | stays when the bearer leaves the ground that granted it |

<a name="status_polymorph" id="status_polymorph"></a>

### Polymorph

`status_polymorph` · badge **Pig** · debuff — a Cure lifts it · lasts 12 ticks (~2.4 turns)

> A pig: it can move, and it can do nothing else.

| | |
|---|---|
| **Applied by** | [Polymorph](Items-Mage#ability_polymorph) · [The Swineherd's Wand](Items-Mage#weapon_swineherds_wand) |
| **Rules** | resisted by magic defense · cannot react · breaks a channel |

<a name="status_quilled" id="status_quilled"></a>

### Quilled

`status_quilled` · badge **Qll** · debuff — a Cure lifts it · magnitude 1

> Quills in the body: takes 2 more piercing damage for each stack.

| | |
|---|---|
| **Applied by** | [Barbed Fletching](Items-Hunter#utility_barbed_fletching) · [Bristle](Items-Creature#utility_bristle) · [Quillhide](Items-Hunter#armor_quillhide) · [Tail Volley](Items-Creature#ability_tail_volley) · [The Bristling](Items-Trapper#utility_the_bristling) *(Bristle)* |
| **Rules** | damage taken pierce +2 · stacks |

<a name="status_reckless" id="status_reckless"></a>

### Reckless

`status_reckless` · badge **Rck** · debuff — a Cure lifts it · lasts 20 ticks (~4 turns)

> Increases damage by 12. Decreases defense and magic defense by 10.

| | |
|---|---|
| **Applied by** | [Berserker's Brew](Items-Warbrewer#consumable_berserkers_brew) · [Reckless Stance](Items-Barbarian#ability_reckless_stance) |
| **Rules** | +12 damage · −10 defense · −10 magicDefense |

<a name="status_rimebitten" id="status_rimebitten"></a>

### Rimebitten

`status_rimebitten` · badge **Rime** · debuff — a Cure lifts it · lasts 12 ticks (~2.4 turns) · magnitude 4

> Rimebitten: takes extra cold damage every time anything hits it.

| | |
|---|---|
| **Applied by** | [Rimebite](Items-Mage#ability_rimebite) |
| **Rules** | resisted by magic defense |

<a name="status_root" id="status_root"></a>

### Root

`status_root` · badge **Rt** · debuff — a Cure lifts it · lasts 6 ticks (~1.2 turns)

> Cannot move this turn and cannot be moved, and still burns time as if it had walked.

| | |
|---|---|
| **Applied by** | [Beat the Bounds](Items-Warden#ability_beat_the_bounds) · [Black-Flame Dome](Items-Warlord#ability_black_flame_dome) · [Boar Spear](Items-Knight#weapon_boar_spear) · [Bolas](Items-Poacher#ability_bolas) · [Constrict](Items-Plague-Knight#utility_constrict) · [Crawler Mucus](Items-Poisoner#consumable_crawler_mucus) · [Deadfall](Items-Creature#weapon_deadfall) · [Deadfall Bow](Items-Hunter#weapon_deadfall_bow) · [Entrench](Items-Knight#ability_entrench) · [Hold the Quarry](Items-Hunter#utility_hold_the_quarry) · [Net](Items-Hunter#consumable_net) · [Pinning Shot](Items-Hunter#ability_pinning_shot) · [Quarry's End](Items-Poacher#utility_quarrys_end) · [Silk Shot](Items-Creature#ability_silk_shot) · [Steel Thread](Items-Ninja#ability_steel_thread) · [Strangleknot](Items-Creature#weapon_strangleknot) · [Tangling Roots](Items-Mage#ability_tangling_roots) · [Taproot](Items-Creature#weapon_taproot) · [The Bound Mile](Items-Warden#utility_bound_mile) · [The King Eats First](Items-Creature#utility_the_king_eats_first) · [Tower Shield](Items-Knight#armor_tower_shield) · [Underbite](Items-Creature#weapon_underbite) · [Warchief's Presence](Items-Creature#utility_warchiefs_presence) *(The Strongest Leads)* · [Wolfsong Horn](Items-Hunter#utility_wolfsong_horn) · [Yeti-Hide Mantle](Items-Hunter#armor_yeti_hide_mantle) · Ground: Grasping Hollow · Ground: Web · Status: [High Wind](Statuses#status_high_wind) · Trap: Bear Trap · Trap: Snare Stake · Trap: Snare Trap · Trap: The Floor Gives Way |
| **Warded by** | [Slipchain Charm](Items-Rogue#utility_slipchain_charm) |
| **Plays off it** | [Constrictor's Due](Items-Warden#utility_constrictors_due) · [Cutpurse's Tally](Items-Thief#utility_cutpurse_tally) · [Dragline](Items-Skirmisher#ability_dragline) · [Exploit Weakness](Items-Rogue#ability_exploit) · [Larder Fangs](Items-Creature#weapon_larder_fangs) · [Poacher's Kris](Items-Poacher#weapon_poachers_kris) · [Silk Shot](Items-Creature#ability_silk_shot) · [Spider Fangs](Items-Creature#weapon_spider_fangs) · [The Bound Mile](Items-Warden#utility_bound_mile) · [The Thrill of the Hunt](Items-Poacher#utility_thrill_of_the_hunt) *(Thrill of the Hunt)* · [Throatcut](Items-Poacher#ability_throatcut) · [Warchief's Presence](Items-Creature#utility_warchiefs_presence) *(The Strongest Leads)* |
| **Rules** | cannot move on its own turn · cannot be shoved, thrown or dragged · a walk that gains it stops there |

<a name="status_sapped" id="status_sapped"></a>

### Sapped

`status_sapped` · badge **Sapd** · debuff — a Cure lifts it · lasts 12 ticks (~2.4 turns) · magnitude -4

> Strength taken: Damage is lowered while it holds.

| | |
|---|---|
| **Applied by** | [Sap](Items-Thief#ability_sap) |

<a name="status_sealed_hand" id="status_sealed_hand"></a>

### Sealed Hand

`status_sealed_hand` · badge **SHnd** · debuff — a Cure lifts it · lasts 18 ticks (~3.6 turns) · magnitude 1

> Sealed: the next single-target friendly working aimed at it is refused outright.

| | |
|---|---|
| **Applied by** | [Sealed Hand](Items-Mage#ability_sealed_hand) |

<a name="status_seam_open" id="status_seam_open"></a>

### Seam Open

`status_seam_open` · badge **Seam** · debuff — a Cure lifts it · lasts until lifted

> Seam Open: it just used its second face's kit. The next blow that lands on it tears that kit off for the rest of the fight.

| | |
|---|---|
| **Applied by** | [Two Faces](Items-Creature#utility_two_faces) |

<a name="status_seeing_red" id="status_seeing_red"></a>

### Seeing Red

`status_seeing_red` · badge **Red** · debuff — a Cure lifts it · lasts 10 ticks (~2 turns)

> Lost to rage: uses a random action on a random target, friend or foe.

| | |
|---|---|
| **Applied by** | [Sire's Signet](Items-Warlord#utility_sires_signet) · Ground: Red Mist |

<a name="status_sentenced" id="status_sentenced"></a>

### Sentenced

`status_sentenced` · badge **Sent** · debuff — a Cure lifts it · lasts 15 ticks (~3 turns) · magnitude 8

> Chained to another: ending a turn more than 2 tiles from them hurts you both.

| | |
|---|---|
| **Applied by** | *no blueprint names it* — the combat rules put it on a body themselves, or nothing does yet. |

<a name="status_shattered" id="status_shattered"></a>

### Shattered

`status_shattered` · badge **Shd** · debuff — a Cure lifts it · lasts 10 ticks (~2 turns)

> Shattered: its defense is 0.

| | |
|---|---|
| **Applied by** | *no blueprint names it* — the combat rules put it on a body themselves, or nothing does yet. |

<a name="status_silenced" id="status_silenced"></a>

### Silenced

`status_silenced` · badge **Sil** · debuff — a Cure lifts it · lasts 15 ticks (~3 turns)

> Silenced: mana abilities cannot be cast.

| | |
|---|---|
| **Applied by** | [Mana Sunder](Items-Spellbreaker#ability_mana_sunder) · [Null Field](Items-Spellbreaker#ability_null_field) · [Silence](Items-Exorcist#ability_silence) · [Silencing Blade](Items-Spellbreaker#weapon_silencing_blade) · [Speak for Them](Items-Shaman#ability_speak_for_them) · [The Dry Word](Items-Spellbreaker#utility_dry_word) · [The Long Silence](Items-Hunter#weapon_long_silence) · Ground: Gagging Storm · Status: [Borrowed Horn](Statuses#status_borrowed_horn) |
| **Plays off it** | [The Dry Word](Items-Spellbreaker#utility_dry_word) · Status: [Borrowed Horn](Statuses#status_borrowed_horn) |
| **Rules** | breaks a channel |

<a name="status_sleep" id="status_sleep"></a>

### Sleep

`status_sleep` · badge **Slp** · debuff — a Cure lifts it · lasts 14 ticks (~2.8 turns)

> Asleep: pushed far down the turn order, until something wakes it.

| | |
|---|---|
| **Applied by** | [Baku's Ward](Items-Exorcist#utility_bakus_ward) · [Barrow Touch](Items-Shaman#ability_barrow_touch) · [Barrow-Touch](Items-Creature#ability_wight_touch) · [Drowsing Air](Items-Hunter#ability_drowsing_air) · [Mandragora](Items-Apothecary#consumable_mandragora) · [Sandman's Pouch](Items-Trapper#ability_sandmans_pouch) · [Sleep](Items-Mage#ability_sleep) · [Sleeper's Maul](Items-Fighter#weapon_sleepers_maul) · [Worm's Trill](Items-Shaman#ability_worms_trill) · Status: [Drowsy](Statuses#status_drowsy) · Status: [Honeyed](Statuses#status_honeyed) · Status: [Lull](Statuses#status_lull) |
| **Removed by** | [Restless Mail](Items-Knight#armor_restless_mail) *(Restless)* |
| **Warded by** | [Untroubled Mind](Items-Priest#utility_untroubled_mind) |
| **Plays off it** | [Hag's Weight](Items-Creature#weapon_hags_weight) · [Hag's Weight](Items-Creature#weapon_hags_weight) *(Hag-Ridden)* · [Honey-Cake](Items-Creature#utility_honey_cake) · [Nightshade](Items-Creature#weapon_nightshade) · [Restless Mail](Items-Knight#armor_restless_mail) *(Restless)* |
| **Rules** | resisted by magic defense · cannot react · breaks a channel |

<a name="status_stone" id="status_stone"></a>

### Stone

`status_stone` · badge **Stn** · debuff — a Cure lifts it · lasts until lifted · magnitude 1

> Turning to stone. At 3 Stone, Petrified for 2 turns.

| | |
|---|---|
| **Applied by** | [Gorgon's Gaze](Items-Shaman#ability_gorgons_gaze) |
| **Rules** | stacks |

<a name="status_struck_ledger" id="status_struck_ledger"></a>

### Struck Ledger

`status_struck_ledger` · badge **Ldgr** · debuff — a Cure lifts it · lasts 25 ticks (~5 turns) · magnitude 40

> Priced: lit up, and worth coin to the company when it falls.

| | |
|---|---|
| **Applied by** | [A Price on the Head](Items-Mammonite#ability_price_on_the_head) · [The Struck Ledger](Items-Hunter#weapon_struck_ledger) |
| **Rules** | resisted by defense |

<a name="status_stun" id="status_stun"></a>

### Stun

`status_stun` · badge **St** · debuff — a Cure lifts it · lasts 5 ticks (~1 turn) · magnitude 5

> Shoved down the turn order, delaying the target's next turn.

| | |
|---|---|
| **Applied by** | [Anvil of the Ninth](Items-Fighter#weapon_anvil_of_the_ninth) · [Bellfounder's Hammer](Items-Fighter#weapon_bellfounders_hammer) · [Compline](Items-Creature#weapon_compline) · [From Hiding](Items-Creature#ability_from_hiding) · [Ghoul Claws](Items-Creature#weapon_ghoul_claws) · [Ghoul's Bite](Items-Barbarian#ability_ghouls_bite) · [Ghoul-Nail Paste](Items-Poisoner#consumable_ghoul_nail_paste) · [Gore](Items-Creature#ability_gore) · [Griffin's Wings](Items-Creature#utility_griffin_wings) *(On the Wing)* · [Iron Hammer](Items-Fighter#weapon_iron_hammer) · [Lightning Bomb](Items-Bombardier#consumable_lightning_bomb) · [Mandrake Scream](Items-Creature#utility_mandrake_scream) *(The Shriek)* · [Minor Shock](Items-Mage#ability_minor_shock) · [Peacock's Train](Items-Rogue#utility_peacocks_train) *(The Gaze That Is Admired)* · [Power Strike](Items-Fighter#ability_power_strike) · [Shield Bash](Items-Knight#utility_shield_bash) · [Spoken: Time Is Past](Items-Creature#ability_time_is_past_spoken) · [The Gaze That Is Admired](Items-Creature#utility_the_admired_gaze) · [The Mired Maul](Items-Fighter#weapon_mired_maul) · [The Slow Verdict](Items-Fighter#weapon_slow_verdict) · [The Unspent Blow](Items-Fighter#weapon_unspent_blow) · [Thunder Storm](Items-Elementalist#ability_thunder_storm) · [Time Is Past](Items-Artificer#utility_time_is_past) · [Tinker's Maul](Items-Fighter#weapon_tinkers_maul) · Ground: Falling Roof |
| **Removed by** | [Shatter Strike](Items-Fighter#ability_shatter_strike) |
| **Warded by** | [Rooted Stance](Items-Bulwark#utility_rooted_stance) · [Unhurried Coat](Items-Knight#armor_unhurried_coat) · [Unmoved](Items-Creature#utility_unmoved) |
| **Plays off it** | [Cutpurse's Tally](Items-Thief#utility_cutpurse_tally) · [Executioner's Eye](Items-Hunter#utility_executioners_eye) · [Exploit Weakness](Items-Rogue#ability_exploit) · [Quarryhide](Items-Hunter#armor_quarryhide) *(Executioner's Eye)* · [Shatter Strike](Items-Fighter#ability_shatter_strike) · [Swallow](Items-Creature#ability_swallow) *(Gullet)* · [The First Archon](Items-Creature#utility_the_first_archon) *(Gullet)* · [The Gullet](Items-Barbarian#ability_the_gullet) *(Gullet)* |
| **Rules** | cannot react · breaks a channel |

<a name="status_sundered" id="status_sundered"></a>

### Sundered

`status_sundered` · badge **Sund** · debuff — a Cure lifts it · lasts 12 ticks (~2.4 turns)

> Sundered: every trait, guard and reflex it carries is silent.

| | |
|---|---|
| **Applied by** | [Pry Open](Items-Vanguard#ability_pry_open) · [Shieldbreak](Items-Vanguard#ability_shieldbreak) · [Sunderer's Answer](Items-Knight#weapon_sunderers_answer) *(Sundering Parry)* · [The Wedge](Items-Vanguard#utility_the_wedge) |
| **Plays off it** | [Cutpurse's Tally](Items-Thief#utility_cutpurse_tally) · [Stripped Plate](Items-Vanguard#utility_stripped_plate) · Status: [The Court](Statuses#status_the_court) |
| **Rules** | resisted by magic defense |

<a name="status_suspended" id="status_suspended"></a>

### Suspended

`status_suspended` · badge **Susp** · debuff — a Cure lifts it · lasts 10 ticks (~2 turns)

> Suspended: lifted off the field. Cannot act, be acted on, or answer.

| | |
|---|---|
| **Applied by** | [Hem of the Stayed Hand](Items-Priest#armor_hem_of_the_stayed_hand) *(The Stayed Hand)* · [Suspension Mace](Items-Knight#weapon_suspension_mace) · [The Stayed Hand](Items-Exorcist#utility_stayed_hand) · [The Stormglass Rod](Items-Mage#utility_stormglass_rod) · [Updraft](Items-Mage#ability_updraft) |
| **Rules** | resisted by magic defense · cannot move on its own turn · cannot be targeted · cannot act · cannot react · breaks a channel |

<a name="status_swoon" id="status_swoon"></a>

### Swoon

`status_swoon` · badge **Swn** · debuff — a Cure lifts it · lasts 12 ticks (~2.4 turns)

> Swooning: cannot deal damage. Any hit ends it.

| | |
|---|---|
| **Applied by** | [Pop](Items-Creature#ability_spore_pop) · [Puffball](Items-Bombardier#consumable_puffball) · [Spongeflesh](Items-Creature#utility_spongeflesh) · [Spongeflesh Mantle](Items-Knight#armor_spongeflesh_mantle) *(Spongeflesh)* · [Spore Sac](Items-Creature#utility_spore_sac) *(Spore Burst)* · Ground: Spore Cloud |
| **Rules** | resisted by magic defense |

<a name="status_taunt" id="status_taunt"></a>

### Taunt

`status_taunt` · badge **Tnt** · debuff — a Cure lifts it · lasts 15 ticks (~3 turns)

> Taunted: driven at whoever taunted it, and taking no orders until it wears off.

| | |
|---|---|
| **Applied by** | [Bellowing Edge](Items-Fighter#weapon_bellowing_edge) · [Cairn Stone](Items-Warlord#utility_cairn_stone) · [Call to Order](Items-Creature#weapon_call_to_order) · [Defiant Stand](Items-Champion#ability_defiant_stand) · [Provoke](Items-Champion#ability_provoke) · [Shout](Items-Bulwark#ability_shout) · [Straw Sentry](Items-Sentinel#ability_straw_sentry) · [The Crowd's Due](Items-Champion#armor_crowds_due) · [The Standing Debt](Items-Sentinel#armor_standing_debt) · [The Wanting](Items-Creature#weapon_the_wanting) |
| **Warded by** | [Hollow Helm](Items-Bulwark#armor_hollow_helm) · [Unsteered](Items-Creature#utility_unsteered) |
| **Plays off it** | [Coalsong](Items-Champion#utility_coalsong) |

<a name="status_the_only_voice" id="status_the_only_voice"></a>

### The Only Voice

`status_the_only_voice` · badge **Voi** · debuff — a Cure lifts it · lasts 10 ticks (~2 turns)

> Hears only her: cannot be healed, and no buff or cleanse from its own side reaches it.

| | |
|---|---|
| **Applied by** | Status: [Singing](Statuses#status_singing) |
| **Warded by** | [Beeswax](Items-Priest#utility_beeswax) |
| **Rules** | stays when the bearer leaves the ground that granted it |

<a name="status_torment" id="status_torment"></a>

### Torment

`status_torment` · badge **Trm** · debuff — a Cure lifts it · lasts until lifted · magnitude 1

> Torment: -3 Damage and -1 Movement per stack, until Cured.

| | |
|---|---|
| **Applied by** | [Seek Death](Items-Creature#utility_seek_death) · [Torment](Items-Plague-Knight#ability_torment) |
| **Rules** | −3 damage · −1 movement · stacks |

<a name="status_torpid" id="status_torpid"></a>

### Torpid

`status_torpid` · badge **Torp** · debuff — a Cure lifts it · lasts 10 ticks (~2 turns) · magnitude 3

> Torpid: its next turn comes later, and it moves 1 less.

| | |
|---|---|
| **Applied by** | [Glacier Heart](Items-Creature#utility_glacier_heart) *(Torpid Touch)* · [The Slow Hour](Items-Knight#utility_the_slow_hour) |
| **Warded by** | [Unhurried Coat](Items-Knight#armor_unhurried_coat) · [Unmoved](Items-Creature#utility_unmoved) |
| **Rules** | −1 movement |

<a name="status_unclosing_wound" id="status_unclosing_wound"></a>

### Unclosing Wound

`status_unclosing_wound` · badge **Uncl** · debuff — a Cure lifts it · lasts 10 ticks (~2 turns)

> Unclosing: cannot be healed by any means.

| | |
|---|---|
| **Applied by** | [Cauterise](Items-Crusader#ability_cauterise) · [Scarlord's Club](Items-Creature#weapon_scarlords_club) · [Scarring Club](Items-Fighter#weapon_scarring_club) · [The Unclosing Edge](Items-Knight#weapon_unclosing_edge) *(Unclosing Parry)* · [Thinblood Rime](Items-Poisoner#consumable_thinblood_rime) · [Unclosing Spear](Items-Plague-Knight#weapon_unclosing_spear) · [Writhing Mass](Items-Creature#weapon_writhing_mass) |
| **Rules** | resisted by defense · cannot be healed |

<a name="status_unmasked" id="status_unmasked"></a>

### Unmasked

`status_unmasked` · badge **Unmk** · debuff — a Cure lifts it · lasts until lifted

> Unmasked: knocked out of its face. It cannot put on a face until its turn ends.

| | |
|---|---|
| **Applied by** | *no blueprint names it* — the combat rules put it on a body themselves, or nothing does yet. |

<a name="status_unravelled" id="status_unravelled"></a>

### Unravelled

`status_unravelled` · badge **Unrv** · debuff — a Cure lifts it · lasts 10 ticks (~2 turns)

> Unravelled: takes extra damage from every magical hit.

| | |
|---|---|
| **Applied by** | [The Unravelling Wand](Items-Mage#weapon_unravelling_wand) · Ground: Unravelling |
| **Rules** | damage taken magical +7 |

<a name="status_vulnerable_dark" id="status_vulnerable_dark"></a>

### Vulnerable: Dark

`status_vulnerable_dark` · badge **Vda** · debuff — a Cure lifts it · lasts 12 ticks (~2.4 turns)

> Forsaken: takes extra damage from dark attacks.

| | |
|---|---|
| **Applied by** | [Forsake](Items-Mage#ability_forsake) · Curse: The Open Door |
| **Rules** | damage taken dark +8 |

<a name="status_vulnerable_fire" id="status_vulnerable_fire"></a>

### Vulnerable: Fire

`status_vulnerable_fire` · badge **Vfi** · debuff — a Cure lifts it · lasts 12 ticks (~2.4 turns)

> Oil-slicked: takes extra damage from fire.

| | |
|---|---|
| **Applied by** | *no blueprint names it* — the combat rules put it on a body themselves, or nothing does yet. |
| **Rules** | damage taken fire +10 |

<a name="status_vulnerable_holy" id="status_vulnerable_holy"></a>

### Vulnerable: Holy

`status_vulnerable_holy` · badge **Vho** · debuff — a Cure lifts it · lasts 12 ticks (~2.4 turns)

> Anathema: takes extra damage from holy attacks.

| | |
|---|---|
| **Applied by** | [Anathema](Items-Inquisitor#ability_anathema) |
| **Rules** | damage taken holy +8 |

<a name="status_vulnerable_impact" id="status_vulnerable_impact"></a>

### Vulnerable: Impact

`status_vulnerable_impact` · badge **Vim** · debuff — a Cure lifts it · lasts 12 ticks (~2.4 turns)

> Guard cracked: takes extra damage from impact hits.

| | |
|---|---|
| **Applied by** | [Crack the Guard](Items-Knight#ability_crack_the_guard) |
| **Rules** | damage taken impact +8 |

<a name="status_vulnerable_pierce" id="status_vulnerable_pierce"></a>

### Vulnerable: Pierce

`status_vulnerable_pierce` · badge **Vpi** · debuff — a Cure lifts it · lasts 10 ticks (~2 turns)

> Marked open: takes extra damage from piercing hits.

| | |
|---|---|
| **Applied by** | [Barbed Dart](Items-Hunter#ability_barbed_dart) · [Exposing Pike](Items-Knight#weapon_exposing_pike) · [Stillshade](Items-Assassin#ability_stillshade) · Ground: Coveted Blood · Ground: Muster · Ground: Open Span · Ground: Spoil Heap |
| **Plays off it** | [Cutpurse's Tally](Items-Thief#utility_cutpurse_tally) |
| **Rules** | damage taken pierce +8 |

<a name="status_vulnerable_slash" id="status_vulnerable_slash"></a>

### Vulnerable: Slash

`status_vulnerable_slash` · badge **Vsl** · debuff — a Cure lifts it · lasts 12 ticks (~2.4 turns)

> Laid open: takes extra damage from slashing hits.

| | |
|---|---|
| **Applied by** | [Rend](Items-Fighter#ability_rend) |
| **Rules** | damage taken slash +8 |

<a name="status_wet" id="status_wet"></a>

### Wet

`status_wet` · badge **Wet** · debuff — a Cure lifts it · lasts 15 ticks (~3 turns)

> Soaked: takes extra lightning and ice damage, resists fire, and conducts to nearby water.

| | |
|---|---|
| **Applied by** | [Brackish Lance](Items-Knight#weapon_brackish_lance) · [Brine Bolt](Items-Mage#ability_brine_bolt) · [Marid's Flood](Items-Creature#ability_marids_flood) · [Marid's Tide](Items-Druid#ability_marids_tide) · [Tide Fists](Items-Creature#weapon_tide_fists) · [Tidesbreak](Items-Knight#weapon_tidesbreak) · [Wetstone Mace](Items-Knight#weapon_wetstone_mace) · Ground: Rain · Ground: Shallows · Status: [Swallowed](Statuses#status_swallowed) |
| **Warded by** | [Coils](Items-Creature#utility_naga_coils) · [Siren's Tail](Items-Creature#utility_sirens_tail) |
| **Plays off it** | [Arc Rod](Items-Alchemist#weapon_arc_rod) · [Brackish Lance](Items-Knight#weapon_brackish_lance) · [Cutpurse's Tally](Items-Thief#utility_cutpurse_tally) · [Exploit Weakness](Items-Rogue#ability_exploit) · [Marid's Flood](Items-Creature#ability_marids_flood) · [Marid's Tide](Items-Druid#ability_marids_tide) · [Reactive Salts](Items-Bombardier#utility_reactive_salts) *(Reactive Blasts)* · [Silt Knife](Items-Rogue#weapon_silt_knife) · [The Conductor](Items-Mage#weapon_conductor) |
| **Rules** | damage taken fire −6 · ice +6 · lightning +6 · stays when the bearer leaves the ground that granted it |

## Boons and conditions

[Above Reproach](Statuses#status_above_reproach) · [Aegis](Statuses#status_aegis) · [Aloft](Statuses#status_aloft) · [Already Known](Statuses#status_already_known) · [Ambition](Statuses#status_ambition) · [Answered](Statuses#status_riddle_answered) · [Answers Every Blow](Statuses#status_answers_every_blow) · [Arcane Cultivation](Statuses#status_arcane_cultivation) · [Armored](Statuses#status_affix_armored) · [Ashen Echo](Statuses#status_ashen_echo) · [Ballast Worn](Statuses#status_ballast_worn) · [Banked](Statuses#status_banked) · [Bath Drawn](Statuses#status_bath_drawn) · [Bathed](Statuses#status_bathed) · [Bear Shape](Statuses#status_wild_shape_bear) · [Bestowed](Statuses#status_bestowed) · [Blessing](Statuses#status_blessing) · [Blood Up](Statuses#status_blood_up) · [Blood in the Basin](Statuses#status_basin_blood) · [Bloodsong](Statuses#status_bloodsong) · [Borrowed Horn](Statuses#status_borrowed_horn) · [Borrowed Thirst](Statuses#status_borrowed_thirst) · [Bottled Rage](Statuses#status_bottled_rage) · [Brood](Statuses#status_brood) · [Burst Lung](Statuses#status_burst_lung) · [Bursting](Statuses#status_bursting) · [Cast by You](Statuses#status_cast_by_you) · [Cave-In](Statuses#status_cave_in) · [Challenger](Statuses#status_challenger) · [Channeling](Statuses#status_channeling) · [Composed](Statuses#status_composed) · [Consort](Statuses#status_consort) · [Covered in Gold](Statuses#status_every_hair_covered) · [Cracked Ribs](Statuses#status_cracked_ribs) · [Dead Man's Hand](Statuses#status_dead_mans_hand) · [Deeper](Statuses#status_deeper) · [Defending](Statuses#status_defending) · [Dipped](Statuses#status_dipped) · [Djinn Form](Statuses#status_djinn_form) · [Doppel-Step](Statuses#status_doppel_step) · [Dormant](Statuses#status_dormant) · [Downed](Statuses#status_downed) · [Dragon-Sickness](Statuses#status_dragon_sickness) · [Dragonscale](Statuses#status_dragonscale) · [Dream-Fed](Statuses#status_dream_fed) · [Drift](Statuses#status_drift) · [Drumbeat](Statuses#status_drumbeat) · [Drunk](Statuses#status_drunk) · [Empowered](Statuses#status_empowered) · [Enraged](Statuses#status_enraged) · [Enthroned](Statuses#status_enthroned) · [Every Coin Counted](Statuses#status_every_coin_counted) · [Evil Eye](Statuses#status_evil_eye) · [Faceless](Statuses#status_faceless) · [Familiar Returning](Statuses#status_familiar_returning) · [Favoured](Statuses#status_favoured) · [Fervor](Statuses#status_fervor) · [Full](Statuses#status_full) · [Full Horn Out](Statuses#status_full_horn_out) · [Fury](Statuses#status_fury) · [Gathering](Statuses#status_gathering) · [Giant's Vigour](Statuses#status_giants_vigour) · [Gilded](Statuses#status_gilded) · [Gilt Plate](Statuses#status_gilt_plate) · [Glass-Fed](Statuses#status_glass_fed) · [Glut](Statuses#status_glut) · [Gold Calls to Gold](Statuses#status_gold_calls) · [Gold Plate](Statuses#status_gold_plate) · [Gorged](Statuses#status_gorged) · [Grave Mist](Statuses#status_grave_mist) · [Graven](Statuses#status_graven) · [Grounded](Statuses#status_grounded) · [Hag-Ridden](Statuses#status_hag_ridden) · [Hasted](Statuses#status_hasted) · [Hatching](Statuses#status_scarab_hatch) · [Head Down](Statuses#status_head_down) · [Heads](Statuses#status_hydra_heads) · [Heart Fed](Statuses#status_heart_fed) · [Heartbound](Statuses#status_heartbound) · [Heroism](Statuses#status_heroism) · [Hexing](Statuses#status_affix_hexing) · [High Wind](Statuses#status_high_wind) · [Hoard](Statuses#status_hoard) · [Hollowed](Statuses#status_hollowed) · [Honeyed](Statuses#status_honeyed) · [Horn Call](Statuses#status_horn_call) · [Horn Out](Statuses#status_horn_out) · [Horn Snapped](Statuses#status_horn_snapped) · [Hungering](Statuses#status_hungering) · [Idle](Statuses#status_idle) · [Immune: Acid](Statuses#status_immune_acid) · [Immune: Dark](Statuses#status_immune_dark) · [Immune: Fire](Statuses#status_immune_fire) · [Immune: Holy](Statuses#status_immune_holy) · [Immune: Ice](Statuses#status_immune_ice) · [Immune: Impact](Statuses#status_immune_impact) · [Immune: Lightning](Statuses#status_immune_lightning) · [Immune: Pierce](Statuses#status_immune_pierce) · [Immune: Poison](Statuses#status_immune_poison) · [Immune: Slash](Statuses#status_immune_slash) · [Immune: Water](Statuses#status_immune_water) · [Indifferent](Statuses#status_indifferent) · [Inheritance](Statuses#status_inheritance) · [Inspiration](Statuses#status_inspiration) · [Intercession](Statuses#status_intercession) · [Interest](Statuses#status_interest) · [Invisible](Statuses#status_invisible) · [Kept Wound](Statuses#status_kept_wound) · [Lamp-Bound](Statuses#status_lamp_bound) · [Laurels](Statuses#status_laurels) · [Lent Guard](Statuses#status_lent_guard) · [Lodestone](Statuses#status_lodestone) · [Lull](Statuses#status_lull) · [Magic Denied](Statuses#status_magic_denied) · [Magical Barrier](Statuses#status_magical_barrier) · [Mantled](Statuses#status_mantled) · [Mantling](Statuses#status_mantling) · [Many Faces](Statuses#status_many_faced) · [Next Face](Statuses#status_next_face) · [Not Yet](Statuses#status_not_yet) · [Omen: Envy](Statuses#status_omen_envy) · [Omen: Gluttony](Statuses#status_omen_gluttony) · [Omen: Greed](Statuses#status_omen_greed) · [Omen: Lust](Statuses#status_omen_lust) · [Omen: Pride](Statuses#status_omen_pride) · [Omen: Sloth](Statuses#status_omen_sloth) · [Omen: Wrath](Statuses#status_omen_wrath) · [On Account](Statuses#status_open_account) · [On the Web](Statuses#status_on_the_web) · [On the Wing](Statuses#status_on_the_wing) · [Over the Deeps](Statuses#status_over_the_deeps) · [Overpowered](Statuses#status_overpowered) · [Past Feeling](Statuses#status_past_feeling) · [Patient](Statuses#status_patient) · [Pay Out](Statuses#status_pay_out) · [Physical Barrier](Statuses#status_physical_barrier) · [Poised Tail](Statuses#status_tail_poised) · [Primed](Statuses#status_primed) · [Proven](Statuses#status_proven) · [Quickened](Statuses#status_quickened) · [Rallying](Statuses#status_affix_rallying) · [Rattled](Statuses#status_rattled) · [Raven Shape](Statuses#status_wild_shape_raven) · [Reaper's Stride](Statuses#status_reapers_stride) · [Reborn](Statuses#status_reborn) · [Red Stone](Statuses#status_red_stone) · [Reflect Magic](Statuses#status_reflect_magic) · [Reflect Steel](Statuses#status_reflect_physical) · [Regeneration](Statuses#status_regen) · [Rekindling](Statuses#status_rekindling) · [Renown](Statuses#status_renown) · [Resistant: Acid](Statuses#status_resistant_acid) · [Resistant: Dark](Statuses#status_resistant_dark) · [Resistant: Fire](Statuses#status_resistant_fire) · [Resistant: Holy](Statuses#status_resistant_holy) · [Resistant: Ice](Statuses#status_resistant_ice) · [Resistant: Impact](Statuses#status_resistant_impact) · [Resistant: Lightning](Statuses#status_resistant_lightning) · [Resistant: Pierce](Statuses#status_resistant_pierce) · [Resistant: Poison](Statuses#status_resistant_poison) · [Resistant: Slash](Statuses#status_resistant_slash) · [Resistant: Water](Statuses#status_resistant_water) · [Resistant: Wind](Statuses#status_resistant_wind) · [Retained](Statuses#status_retained) · [Riddle: Alone](Statuses#status_riddle_alone) · [Riddle: Distance](Statuses#status_riddle_distance) · [Riddle: Fire](Statuses#status_riddle_fire) · [Riddle: Stillness](Statuses#status_riddle_stillness) · [Riddle: Together](Statuses#status_riddle_together) · [Riding](Statuses#status_riding) · [Roaring](Statuses#status_roaring) · [Rude Awakening](Statuses#status_rude_awakening) · [Ruptured Font](Statuses#status_ruptured_font) · [Scattered](Statuses#status_scattered) · [Sealed Hour](Statuses#status_sealed_hour) · [Sealed Ward](Statuses#status_sealed_ward) · [Second Utterance](Statuses#status_second_utterance) · [Seething](Statuses#status_seething) · [Shale Plate](Statuses#status_shale_plate) · [Shamed](Statuses#status_shamed) · [Shared Burden](Statuses#status_shared_burden) · [Shattered Leg](Statuses#status_shattered_leg) · [Shielded](Statuses#status_shielded) · [Simmering](Statuses#status_simmering) · [Singing](Statuses#status_singing) · [Single Combat](Statuses#status_single_combat) · [Snowbank](Statuses#status_snowbank) · [Spared](Statuses#status_spared) · [Spectating](Statuses#status_spectating) · [Spent](Statuses#status_spent) · [Split](Statuses#status_split) · [Splitglass](Statuses#status_splitglass) · [Splitting](Statuses#status_affix_splitting) · [Starving](Statuses#status_starving) · [Static](Statuses#status_static) · [Steadfast](Statuses#status_affix_steadfast) · [Steady Breath](Statuses#status_steady_breath) · [Still Hunt](Statuses#status_still_hunt) · [Stillwater](Statuses#status_stillwater) · [Stir](Statuses#status_stir) · [Stolen Face](Statuses#status_stolen_face) · [Stolen Strength](Statuses#status_stolen_strength) · [Stone Plate](Statuses#status_stone_plate) · [Succession](Statuses#status_succession) · [Surfaced](Statuses#status_surfaced) · [Surfeit](Statuses#status_surfeit) · [Swallowed](Statuses#status_swallowed) · [Swift](Statuses#status_affix_swift) · [Sworn](Statuses#status_sworn) · [Taken Up](Statuses#status_taken_up) · [Tarnished](Statuses#status_tarnished) · [The Challenge](Statuses#status_the_challenge) · [The Court](Statuses#status_the_court) · [The Last Hour](Statuses#status_last_hour) · [The Mountain Burns](Statuses#status_the_mountain_burns) · [The Red Thirst](Statuses#status_red_thirst) · [Thirst](Statuses#status_thirst) · [Thorned](Statuses#status_affix_thorned) · [Three Heads](Statuses#status_three_heads) · [Torn Shoulder](Statuses#status_torn_shoulder) · [Troll Blood](Statuses#status_troll_blood) · [Two Heads](Statuses#status_two_heads) · [Unblemished](Statuses#status_unblemished) · [Unbroken](Statuses#status_unbroken) · [Unchained](Statuses#status_unchained) · [Under the Banner](Statuses#status_under_the_banner) · [Underground](Statuses#status_underground) · [Unheld](Statuses#status_unheld) · [Untouchable](Statuses#status_untouchable) · [Vampiric](Statuses#status_affix_vampiric) · [Veins Struck](Statuses#status_veins_struck) · [Vitae](Statuses#status_vitae) · [Volatile](Statuses#status_affix_volatile) · [Warded](Statuses#status_affix_warded) · [Weighed](Statuses#status_weighed) · [Weighing](Statuses#status_weighing) · [Wing Buffet](Statuses#status_wing_buffet) · [Wolf Shape](Statuses#status_wild_shape_wolf) · [Woven](Statuses#status_woven) · [Wrath](Statuses#status_wrath) · [Wyrm Shape](Statuses#status_wild_shape_wyrm)

<a name="status_above_reproach" id="status_above_reproach"></a>

### Above Reproach

`status_above_reproach` · badge **Abv** · not a debuff · lasts until lifted · magnitude 1

> The next hit of any kind is turned aside entirely.

| | |
|---|---|
| **Applied by** | [Above Reproach](Items-Mage#armor_above_reproach) |

<a name="status_aegis" id="status_aegis"></a>

### Aegis

`status_aegis` · badge **Aeg** · not a debuff · lasts 20 ticks (~4 turns)

> Warded: raised Defense, Magic Defense and Luck.

| | |
|---|---|
| **Applied by** | [Aegis](Items-Priest#ability_aegis) · [Lay On Hands](Items-Paladin#ability_lay_on_hands) · [Reliquary of the Kept Trust](Items-Priest#utility_reliquary_kept_trust) · [The Aegis Unbidden](Items-Knight#armor_aegis_unbidden) · [The Held Oath](Items-Paladin#armor_held_oath) · [Virtue's Aegis](Items-Priest#ability_virtues_aegis) · [Vow-Marked Plate](Items-Paladin#armor_vow_marked_plate) *(Vow-Marked)* |
| **Rules** | +5 defense · +4 luck · +5 magicDefense |

<a name="status_aloft" id="status_aloft"></a>

### Aloft

`status_aloft` · badge **Up** · not a debuff · lasts 10 ticks (~2 turns)

> Aloft: out of reach until it comes down. It cannot be targeted, harmed by a blow, moved or answer.

| | |
|---|---|
| **Applied by** | [Skyward](Items-Skirmisher#ability_skyward) · [Strafe](Items-Creature#ability_strafe) · [Take Wing](Items-Creature#ability_take_wing) |
| **Removed by** | [Skyward](Items-Skirmisher#ability_skyward) · [Strafe](Items-Creature#ability_strafe) · [Take Wing](Items-Creature#ability_take_wing) |
| **Plays off it** | [Tailwind](Items-Creature#utility_tailwind) · [Tailwind Charm](Items-Skirmisher#utility_tailwind_charm) *(Tailwind)* |
| **Rules** | cannot move on its own turn · cannot be shoved, thrown or dragged · cannot be targeted · cannot react |

<a name="status_already_known" id="status_already_known"></a>

### Already Known

`status_already_known` · badge **Know** · not a debuff · lasts until lifted · magnitude 0

> Spells seen cast this fight. Aimed at this body, a Known spell is unravelled.

| | |
|---|---|
| **Applied by** | *no blueprint names it* — the combat rules put it on a body themselves, or nothing does yet. |

<a name="status_ambition" id="status_ambition"></a>

### Ambition

`status_ambition` · badge **Amb** · not a debuff · lasts until lifted · magnitude 1

> Ambition: grows by one each turn, and is consumed all at once.

| | |
|---|---|
| **Applied by** | [Babel Maul](Items-Barbarian#weapon_babel_maul) *(Ambition)* · [Babel Maul](Items-Barbarian#weapon_babel_maul) · [The Unfinished Tower](Items-Creature#utility_the_unfinished_tower) *(Ambition)* |
| **Rules** | stacks |

<a name="status_riddle_answered" id="status_riddle_answered"></a>

### Answered

`status_riddle_answered` · badge **Ans** · not a debuff · lasts until lifted

> Answered: the riddle was met, and it can be hurt until its next turn ends.

| | |
|---|---|
| **Applied by** | *no blueprint names it* — the combat rules put it on a body themselves, or nothing does yet. |

<a name="status_answers_every_blow" id="status_answers_every_blow"></a>

### Answers Every Blow

`status_answers_every_blow` · badge **Ansr** · not a debuff · lasts until lifted

> Answers Every Blow: bite back at every melee blow taken for half your damage.

| | |
|---|---|
| **Plays off it** | [Mask of Champions](Items-Duelist#utility_mask_of_champions) |
| **Applied by** | *no blueprint names it* — the combat rules put it on a body themselves, or nothing does yet. |

<a name="status_arcane_cultivation" id="status_arcane_cultivation"></a>

### Arcane Cultivation

`status_arcane_cultivation` · badge **Arc** · not a debuff · lasts 45 ticks (~9 turns)

> Borrowed talent: raised Magic Damage.

| | |
|---|---|
| **Applied by** | [Elixir of the Adept](Items-Alchemist#consumable_elixir_of_the_adept) · [The Folded Word](Items-Battlemage#utility_folded_word) |
| **Rules** | +10 magicDamage |

<a name="status_affix_armored" id="status_affix_armored"></a>

### Armored

`status_affix_armored` · badge **Armd** · not a debuff · lasts until lifted

> Opens behind a barrier that stops the first two physical blows.

| | |
|---|---|
| **Applied by** | *no blueprint names it* — the combat rules put it on a body themselves, or nothing does yet. |

<a name="status_ashen_echo" id="status_ashen_echo"></a>

### Ashen Echo

`status_ashen_echo` · badge **Echo** · not a debuff · lasts until lifted

> Ashen Echo: its weapon strikes carry the element it was last struck with. A plain blow clears it.

| | |
|---|---|
| **Applied by** | [Ashen Echo](Items-Creature#weapon_ashen_echo) |
| **Removed by** | [Ashen Echo](Items-Creature#weapon_ashen_echo) |

<a name="status_ballast_worn" id="status_ballast_worn"></a>

### Ballast Worn

`status_ballast_worn` · badge **Worn** · not a debuff · lasts until lifted · magnitude 1

> Golden Ballast is wearing thin: reduce defense for the rest of the fight.

| | |
|---|---|
| **Applied by** | [Golden Ballast](Items-Bulwark#utility_golden_ballast) |
| **Rules** | −2 defense · stacks |

<a name="status_banked" id="status_banked"></a>

### Banked

`status_banked` · badge **Bank** · not a debuff · lasts until lifted · magnitude 1

> Banked: turns saved up. They are all spent at once.

| | |
|---|---|
| **Removed by** | [Ground Sloth Claws](Items-Creature#weapon_ground_sloth_claws) · [Megatherium Sweep](Items-Creature#weapon_megatherium_sweep) · [Unarmed](Items-Creature#weapon_unarmed) |
| **Applied by** | *no blueprint names it* — the combat rules put it on a body themselves, or nothing does yet. |
| **Rules** | stacks |

<a name="status_bath_drawn" id="status_bath_drawn"></a>

### Bath Drawn

`status_bath_drawn` · badge **Bath** · not a debuff · lasts until lifted

> The basin is full. At the start of her next turn she bathes, unless the basin is broken first.

| | |
|---|---|
| **Applied by** | *no blueprint names it* — the combat rules put it on a body themselves, or nothing does yet. |

<a name="status_bathed" id="status_bathed"></a>

### Bathed

`status_bathed` · badge **Bthd** · not a debuff · lasts until lifted · magnitude 1

> Bathed in blood: +2 Speed and +20% Damage for each bath, to two, for the rest of the fight.

| | |
|---|---|
| **Applied by** | *no blueprint names it* — the combat rules put it on a body themselves, or nothing does yet. |
| **Rules** | stacks |

<a name="status_wild_shape_bear" id="status_wild_shape_bear"></a>

### Bear Shape

`status_wild_shape_bear` · badge **Bear** · not a debuff · lasts 20 ticks (~4 turns)

> Wearing a bear's body: armored, heavy-handed, and holding your mana to stay that way.

| | |
|---|---|
| **Applied by** | [Wild Shape: Bear](Items-Druid#ability_wild_shape_bear) |

<a name="status_bestowed" id="status_bestowed"></a>

### Bestowed

`status_bestowed` · badge **Gift** · not a debuff · lasts until lifted

> Given the General's power: +2 to every stat, and the horn cannot be snapped while the General stands.

| | |
|---|---|
| **Applied by** | [Bestow](Items-Creature#ability_bestow) |
| **Plays off it** | [Bestow](Items-Creature#ability_bestow) · [Oni Horn](Items-Barbarian#utility_oni_horn) *(The Horn)* · [The Horn](Items-Creature#utility_oni_blood) |
| **Rules** | +2 damage · +2 defense · +2 luck · +2 magicDamage · +2 magicDefense · +2 movement · +2 skill · +2 speed |

<a name="status_blessing" id="status_blessing"></a>

### Blessing

`status_blessing` · badge **Bls** · not a debuff · lasts 20 ticks (~4 turns)

> Blessed: raised Damage, Magic Damage and Skill.

| | |
|---|---|
| **Applied by** | [Blessing](Items-Priest#ability_blessing) · [Herald's Trumpet](Items-Theurge#utility_heralds_trumpet) *(The Hymn)* · [The Hymn](Items-Creature#utility_the_hymn) · [The Kept Vigil](Items-Theurge#utility_kept_vigil) · Ground: Incense · Ground: Sacred Ground |
| **Rules** | +5 damage · +5 magicDamage · +4 skill |

<a name="status_blood_up" id="status_blood_up"></a>

### Blood Up

`status_blood_up` · badge **Up** · not a debuff · lasts until lifted · magnitude 1

> Blood Up: more damage for each turn in a row it has landed a hit. It must strike every turn.

| | |
|---|---|
| **Applied by** | [Blood Up](Items-Creature#utility_blood_up) |
| **Removed by** | [Blood Up](Items-Creature#utility_blood_up) |
| **Plays off it** | [Blood Up](Items-Creature#utility_blood_up) |
| **Rules** | +3 damage · stacks |

<a name="status_basin_blood" id="status_basin_blood"></a>

### Blood in the Basin

`status_basin_blood` · badge **Basn** · not a debuff · lasts until lifted · magnitude 1

> Every point of Bleed damage anywhere fills it. When it is full, the Countess bathes on her next turn.

| | |
|---|---|
| **Applied by** | *no blueprint names it* — the combat rules put it on a body themselves, or nothing does yet. |
| **Rules** | stacks |

<a name="status_bloodsong" id="status_bloodsong"></a>

### Bloodsong

`status_bloodsong` · badge **Bsng** · not a debuff · lasts 6 ticks (~1.2 turns)

> Bloodsong: drinks back a share of the damage it deals.

| | |
|---|---|
| **Applied by** | Ground: Bloodsong |

<a name="status_borrowed_horn" id="status_borrowed_horn"></a>

### Borrowed Horn

`status_borrowed_horn` · badge **Borrow** · not a debuff · lasts until lifted

> Draws her mana from her sister each turn. Without her sister, Silenced.

| | |
|---|---|
| **Applied by** | [The Hornless Sister](Items-Creature#utility_the_hornless_sister) |

<a name="status_borrowed_thirst" id="status_borrowed_thirst"></a>

### Borrowed Thirst

`status_borrowed_thirst` · badge **Thr** · not a debuff · lasts 15 ticks (~3 turns)

> Borrowed Thirst: draw blood from a living body before it ends, or be in Bloodlust for a turn.

| | |
|---|---|
| **Applied by** | Status: [Vitae](Statuses#status_vitae) |

<a name="status_bottled_rage" id="status_bottled_rage"></a>

### Bottled Rage

`status_bottled_rage` · badge **Btl** · not a debuff · lasts until lifted · magnitude 1

> Hits taken and held in, to 5. The Bottled Rage ability consumes them all at once.

| | |
|---|---|
| **Applied by** | [Bottled Rage](Items-Barbarian#ability_bottled_rage) |
| **Removed by** | [Bottled Rage](Items-Barbarian#ability_bottled_rage) |
| **Rules** | stacks |

<a name="status_brood" id="status_brood"></a>

### Brood

`status_brood` · badge **Brood** · not a debuff · lasts until lifted · magnitude 1

> Brooded by the kobolds beside it. At three, it hatches.

| | |
|---|---|
| **Applied by** | [The Clutch](Items-Creature#utility_the_clutch) *(Clutch)* |
| **Rules** | stacks |

<a name="status_burst_lung" id="status_burst_lung"></a>

### Burst Lung

`status_burst_lung` · badge **Lung** · not a debuff · lasts until lifted

> Burst Lung: recovers stamina slowly, and cannot fill the pool.

| | |
|---|---|
| **Applied by** | Injury: Burst Lung |
| **Rules** | −1 staminaRegen |

<a name="status_bursting" id="status_bursting"></a>

### Bursting

`status_bursting` · badge **Brst** · not a debuff · lasts until lifted

> Bursting: chi is full. The next action is a Burst at the nearest foe.

| | |
|---|---|
| **Applied by** | *no blueprint names it* — the combat rules put it on a body themselves, or nothing does yet. |

<a name="status_cast_by_you" id="status_cast_by_you"></a>

### Cast by You

`status_cast_by_you` · badge **Shd** · not a debuff · lasts until lifted

> Cast by You: Unseen beside a wall or ridge, and Limned on open ground.

| | |
|---|---|
| **Applied by** | [Cast by You](Items-Creature#utility_cast_by_you) |

<a name="status_cave_in" id="status_cave_in"></a>

### Cave-In

`status_cave_in` · badge **Cave** · not a debuff

> Delved too deep: the ground beside it has turned to lava.

| | |
|---|---|
| **Applied by** | [Delve](Items-Saboteur#ability_delve) |

<a name="status_challenger" id="status_challenger"></a>

### Challenger

`status_challenger` · badge **Chlr** · not a debuff · lasts until lifted

> Named by the Pit-Fighter: only your blows land on it in full.

| | |
|---|---|
| **Applied by** | [The Blood Ring](Items-Creature#utility_the_blood_ring) |
| **Plays off it** | [The Blood Ring](Items-Creature#utility_the_blood_ring) |

<a name="status_channeling" id="status_channeling"></a>

### Channeling

`status_channeling` · badge **Ch** · not a debuff

> Winding up a powerful spell; disrupted by hard control or forced movement.

| | |
|---|---|
| **Plays off it** | [Omen](Items-Theurge#utility_omen) |
| **Applied by** | *no blueprint names it* — the combat rules put it on a body themselves, or nothing does yet. |

<a name="status_composed" id="status_composed"></a>

### Composed

`status_composed` · badge **Cmpd** · not a debuff · lasts until lifted

> Composed: increases damage by 2 until wounded.

| | |
|---|---|
| **Applied by** | [Highborn Circlet](Items-Knight#utility_highborn_circlet) |
| **Rules** | +2 damage |

<a name="status_consort" id="status_consort"></a>

### Consort

`status_consort` · badge **Cns** · not a debuff · lasts until lifted

> Consort: fights at half again its damage, and throws itself in front of blows meant for the Queen.

| | |
|---|---|
| **Applied by** | [The Court](Items-Creature#utility_the_court) · Status: [Charm](Statuses#status_charm) |

<a name="status_every_hair_covered" id="status_every_hair_covered"></a>

### Covered in Gold

`status_every_hair_covered` · badge **Gold** · not a debuff · lasts until lifted · magnitude 1

> Plated in looted gold: increase defense.

| | |
|---|---|
| **Applied by** | Ground: Coin Heap |
| **Rules** | +2 defense · stacks |

<a name="status_cracked_ribs" id="status_cracked_ribs"></a>

### Cracked Ribs

`status_cracked_ribs` · badge **Ribs** · not a debuff · lasts until lifted

> Cracked Ribs: takes more from every blow.

| | |
|---|---|
| **Applied by** | Injury: Cracked Ribs |
| **Rules** | −3 defense |

<a name="status_dead_mans_hand" id="status_dead_mans_hand"></a>

### Dead Man's Hand

`status_dead_mans_hand` · badge **DMH** · not a debuff · lasts until lifted · magnitude 1

> Should be dead. Stands at 0 health and acts on until its turns run out, then falls. Cannot be healed, and foes do not aim at it.

| | |
|---|---|
| **Applied by** | *no blueprint names it* — the combat rules put it on a body themselves, or nothing does yet. |
| **Rules** | cannot be targeted · cannot be healed |

<a name="status_deeper" id="status_deeper"></a>

### Deeper

`status_deeper` · badge **Dpr** · not a debuff · lasts until lifted · magnitude 1

> Each Delve this fight: increase damage.

| | |
|---|---|
| **Applied by** | [Delve](Items-Saboteur#ability_delve) |
| **Rules** | +1 damage · stacks |

<a name="status_defending" id="status_defending"></a>

### Defending

`status_defending` · badge **Def** · not a debuff · magnitude 8

> Braced: raised physical defense until this unit's next turn.

| | |
|---|---|
| **Applied by** | [Brace](Items-Knight#ability_brace) · [Oathkeeper's Litany](Items-Paladin#ability_oathkeepers_litany) · [Provoke](Items-Champion#ability_provoke) · [Relief Horn](Items-Knight#utility_relief_horn) · [Safeguard](Items-Sentinel#ability_safeguard) · [The Court Kept Waiting](Items-Summoner#utility_court_kept_waiting) · [The Crowd's Due](Items-Champion#armor_crowds_due) · [The Second Leash](Items-Beastmaster#utility_second_leash) · [The Standing Debt](Items-Sentinel#armor_standing_debt) · [The Warden's Tongue](Items-Knight#weapon_wardens_tongue) *(Warden's Parry)* · [Unkept Watch](Items-Creature#utility_unkept_watch) · [Watchpost Draught](Items-Knight#consumable_watchpost_draught) |
| **Removed by** | [Tinker's Maul](Items-Fighter#weapon_tinkers_maul) |
| **Plays off it** | [Brace](Items-Knight#ability_brace) · [Shield Bash](Items-Knight#utility_shield_bash) |

<a name="status_dipped" id="status_dipped"></a>

### Dipped

`status_dipped` · badge **Dip** · not a debuff · lasts 25 ticks (~5 turns)

> The next strike on a foe below half health is a certain critical.

| | |
|---|---|
| **Applied by** | [The Dipped Cap](Items-Assassin#utility_dipped_cap) |

<a name="status_djinn_form" id="status_djinn_form"></a>

### Djinn Form

`status_djinn_form` · badge **Djinn** · not a debuff · lasts 15 ticks (~3 turns)

> Djinn Form: increases magic damage by 4, and blinks away when a foe comes next to it.

| | |
|---|---|
| **Applied by** | [The Last Lamp](Items-Summoner#utility_the_last_lamp) |
| **Rules** | +4 magicDamage |

<a name="status_doppel_step" id="status_doppel_step"></a>

### Doppel-Step

`status_doppel_step` · badge **Dopl** · not a debuff

> Wearing an exact copy of another body until the end of your next turn.

| | |
|---|---|
| **Applied by** | [Doppel-Step](Items-Ninja#ability_doppel_step) |

<a name="status_dormant" id="status_dormant"></a>

### Dormant

`status_dormant` · badge **Dorm** · not a debuff · lasts until lifted

> Dormant: asleep, and takes no turns. A blow wakes it, and it wakes worse.

| | |
|---|---|
| **Applied by** | [Banked Turns](Items-Creature#utility_banked_turns) · [Deep Bank](Items-Creature#utility_deep_bank) *(Banked Turns)* |
| **Rules** | cannot move on its own turn · cannot act · cannot react · breaks a channel |

<a name="status_downed" id="status_downed"></a>

### Downed

`status_downed` · badge **KO** · not a debuff · lasts 15 ticks (~3 turns)

> Fallen but not gone: revive before the count runs out, or the body goes cold for this battle.

| | |
|---|---|
| **Removed by** | [Man-eater](Items-Creature#utility_man_eater) |
| **Applied by** | *no blueprint names it* — the combat rules put it on a body themselves, or nothing does yet. |
| **Rules** | stays when the bearer leaves the ground that granted it |

<a name="status_dragon_sickness" id="status_dragon_sickness"></a>

### Dragon-Sickness

`status_dragon_sickness` · badge **Sick** · not a debuff · lasts until lifted · magnitude 1

> Each heap of gold pocketed: increase damage, reduce defense. At 3, a dwarf becomes a Gilt Wyrm.

| | |
|---|---|
| **Applied by** | [Stout](Items-Creature#utility_stout) *(Inheritance)* · Ground: Coin Heap |
| **Rules** | +2 damage · −1 defense · stacks |

<a name="status_dragonscale" id="status_dragonscale"></a>

### Dragonscale

`status_dragonscale` · badge **Scale** · not a debuff · lasts 10 ticks (~2 turns)

> Blessed with a dragon's scale: increase defense.

| | |
|---|---|
| **Applied by** | [Scale Blessing](Items-Creature#ability_scale_blessing) |
| **Rules** | +3 defense |

<a name="status_dream_fed" id="status_dream_fed"></a>

### Dream-Fed

`status_dream_fed` · badge **Fed** · not a debuff · lasts until lifted · magnitude 1

> Dream-Fed: more damage for each sleeper it fed on this turn.

| | |
|---|---|
| **Applied by** | *no blueprint names it* — the combat rules put it on a body themselves, or nothing does yet. |
| **Rules** | +2 damage · stacks |

<a name="status_drift" id="status_drift"></a>

### Drift

`status_drift` · badge **Drft** · not a debuff · lasts until lifted · magnitude 0

> Drift: more Damage and Defense for every turn it has not moved.

| | |
|---|---|
| **Applied by** | [Glacier Heart](Items-Creature#utility_glacier_heart) *(Drift)* · [Snowdrift Body](Items-Creature#utility_snowdrift_body) *(Drift)* |
| **Plays off it** | [Glacier Heart](Items-Creature#utility_glacier_heart) *(Drift)* · [Snowdrift Body](Items-Creature#utility_snowdrift_body) *(Drift)* |
| **Rules** | +2 damage · +2 defense |

<a name="status_drumbeat" id="status_drumbeat"></a>

### Drumbeat

`status_drumbeat` · badge **Drum** · not a debuff · lasts until lifted

> The drum sounds at the end of its next turn: every orc steps toward its nearest foe.

| | |
|---|---|
| **Applied by** | [The March](Items-Creature#utility_the_march) |
| **Removed by** | [The March](Items-Creature#utility_the_march) |
| **Plays off it** | [The March](Items-Creature#utility_the_march) |

<a name="status_drunk" id="status_drunk"></a>

### Drunk

`status_drunk` · badge **Drk** · not a debuff · lasts 24 ticks (~4.8 turns)

> Reckless: +3 Damage, but -3 defense, -3 magic defense and -3 Skill.

| | |
|---|---|
| **Applied by** | [Wine](Items-Priest#consumable_wine) |
| **Rules** | +3 damage · −3 defense · −3 magicDefense · −3 skill |

<a name="status_empowered" id="status_empowered"></a>

### Empowered

`status_empowered` · badge **Emp** · not a debuff · lasts 10 ticks (~2 turns) · magnitude 6

> Coiled: the next blow you land carries stored force (+attack, spent on the hit).

| | |
|---|---|
| **Applied by** | [Flashpoint](Items-Fighter#utility_flashpoint) · [Goad](Items-Beastmaster#ability_goad) · [Last Call](Items-Warbrewer#utility_last_call) · [Questionable Stew](Items-Barbarian#consumable_questionable_stew) · [Restless Mail](Items-Knight#armor_restless_mail) *(Restless)* · [Snowslide](Items-Knight#utility_snowslide) · [Sphinx's Riddle](Items-Inquisitor#utility_sphinxs_riddle) · [The Court Kept Waiting](Items-Summoner#utility_court_kept_waiting) · [The Folded Word](Items-Battlemage#utility_folded_word) · [The Red Account](Items-Barbarian#utility_red_account) · [The Second Leash](Items-Beastmaster#utility_second_leash) · [The Standing Order](Items-Artificer#utility_standing_order) |

<a name="status_enraged" id="status_enraged"></a>

### Enraged

`status_enraged` · badge **Enr** · not a debuff · lasts until lifted · magnitude 0

> Worse the nearer it is to death: every wound sharpens its next blow.

| | |
|---|---|
| **Applied by** | [Ascendant Sigil](Items-Creature#utility_demon_sigil) *(Demon Ascendant)* · [Cold Forge](Items-Creature#utility_cold_forge) *(Demon Ascendant)* · [Egg Sac](Items-Creature#ability_egg_sac) *(Demon Ascendant)* · [Gralloch Hook](Items-Creature#utility_gralloch_hook) *(Demon Ascendant)* · [Marginal Note](Items-Creature#utility_marginal_note) *(Demon Ascendant)* · [Offered Nothing](Items-Creature#utility_offered_nothing) *(Demon Ascendant)* · [The Gallery](Items-Creature#utility_the_gallery) *(Demon Ascendant)* · [The Gatekeeper's Measure](Items-Creature#utility_gatekeepers_measure) *(Demon Ascendant)* · [The Hoard](Items-Creature#utility_the_hoard) *(Demon Ascendant)* · [The Iron in Him](Items-Creature#utility_the_iron_in_him) *(Demon Ascendant)* · [The Long Dark](Items-Creature#utility_long_dark) *(Demon Ascendant)* · [The Reckoning](Items-Creature#utility_the_reckoning) *(Demon Ascendant)* · [The Year Behind Her](Items-Creature#utility_the_year_behind_her) *(Bereaved)* · [Unkept Watch](Items-Creature#utility_unkept_watch) *(Demon Ascendant)* · [What Was Sleeping](Items-Creature#utility_what_was_sleeping) *(Demon Ascendant)* · [What the Wood Owes It](Items-Creature#utility_what_the_wood_owes_it) *(Demon Ascendant)* |

<a name="status_enthroned" id="status_enthroned"></a>

### Enthroned

`status_enthroned` · badge **Thr** · not a debuff · lasts until lifted

> Seated on its throne: cannot move or be moved.

| | |
|---|---|
| **Applied by** | *no blueprint names it* — the combat rules put it on a body themselves, or nothing does yet. |
| **Rules** | cannot move on its own turn · cannot be shoved, thrown or dragged |

<a name="status_every_coin_counted" id="status_every_coin_counted"></a>

### Every Coin Counted

`status_every_coin_counted` · badge **Coin** · not a debuff · lasts until lifted · magnitude 1

> Each heap taken from her hoard: increase damage.

| | |
|---|---|
| **Applied by** | [The Hoard](Items-Creature#utility_the_hoard) · Ground: Coin Heap |
| **Rules** | +2 damage · stacks |

<a name="status_evil_eye" id="status_evil_eye"></a>

### Evil Eye

`status_evil_eye` · badge **Eye** · not a debuff · lasts until lifted

> Evil Eye: at the start of its turn it sours one blessing of the Fairest it can see into Rattled, or Rattles it if it holds none.

| | |
|---|---|
| **Applied by** | [The Evil Eye](Items-Creature#utility_the_evil_eye) *(The Eye Falls on Good Fortune)* |

<a name="status_faceless" id="status_faceless"></a>

### Faceless

`status_faceless` · badge **Face** · not a debuff · lasts until lifted

> Faceless: at the start of each turn it wears the face that best answers the nearest foe.

| | |
|---|---|
| **Applied by** | *no blueprint names it* — the combat rules put it on a body themselves, or nothing does yet. |

<a name="status_familiar_returning" id="status_familiar_returning"></a>

### Familiar Returning

`status_familiar_returning` · badge **Bat** · not a debuff

> Your familiar comes back beside you at the start of your next turn.

| | |
|---|---|
| **Applied by** | [Familiar's Whistle](Items-Summoner#ability_familiars_whistle) |

<a name="status_favoured" id="status_favoured"></a>

### Favoured

`status_favoured` · badge **Fav** · not a debuff · lasts until lifted

> The Kinslayer hunts this body. The count is heals and blessings taken this fight.

| | |
|---|---|
| **Applied by** | *no blueprint names it* — the combat rules put it on a body themselves, or nothing does yet. |

<a name="status_fervor" id="status_fervor"></a>

### Fervor

`status_fervor` · badge **Ferv** · not a debuff · lasts 10 ticks (~2 turns)

> Saw its dragon struck: increase damage.

| | |
|---|---|
| **Applied by** | *no blueprint names it* — the combat rules put it on a body themselves, or nothing does yet. |
| **Rules** | +2 damage |

<a name="status_full" id="status_full"></a>

### Full

`status_full` · badge **Ful** · not a debuff · lasts until lifted · magnitude 1

> Each meal: increase damage and defense, reduce movement and speed.

| | |
|---|---|
| **Applied by** | [Bottomless Gut](Items-Barbarian#utility_bottomless_gut) · [Distended Girth](Items-Bulwark#armor_distended_girth) · [Distended Hide](Items-Creature#utility_distended_hide) *(Three Meals)* · [Retch](Items-Creature#ability_retch) · [Second Helping](Items-Necromancer#ability_second_helping) · [Settle](Items-Creature#ability_settle) · [Swallow](Items-Creature#ability_swallow) · [The Gullet](Items-Barbarian#ability_the_gullet) · Status: [Swallowed](Statuses#status_swallowed) |
| **Rules** | +3 damage · +3 defense · −1 movement · −1 speed · stacks |

<a name="status_full_horn_out" id="status_full_horn_out"></a>

### Full Horn Out

`status_full_horn_out` · badge **Horn!** · not a debuff · lasts until lifted

> Horn all the way out: increases damage by 5 and speed by 1, and heals 20% of health each turn.

| | |
|---|---|
| **Applied by** | [Oni Horn](Items-Barbarian#utility_oni_horn) *(The Horn)* · [The Horn](Items-Creature#utility_oni_blood) · [The Horned Sister](Items-Creature#utility_the_horned_sister) · [The Sweep](Items-Creature#ability_the_sweep) |
| **Plays off it** | [Call to Vengeance](Items-Creature#ability_call_to_vengeance) · [Oni Horn](Items-Barbarian#utility_oni_horn) *(The Horn)* · [Red Mark](Items-Assassin#utility_red_mark) · [The Horn](Items-Creature#utility_oni_blood) · [The Hornless Sister](Items-Creature#utility_the_hornless_sister) |
| **Rules** | +5 damage · +1 speed |

<a name="status_fury" id="status_fury"></a>

### Fury

`status_fury` · badge **Fry** · not a debuff · lasts 20 ticks (~4 turns)

> Cannot die; at the end, heals for half the damage dealt while raging.

| | |
|---|---|
| **Applied by** | [Fury](Items-Barbarian#ability_fury) · [The Red Account](Items-Barbarian#utility_red_account) |
| **Rules** | cannot die while it holds |

<a name="status_gathering" id="status_gathering"></a>

### Gathering

`status_gathering` · badge **Gath** · not a debuff · lasts until lifted · magnitude 1

> Stands with other bats. When 4 stand together at the end of a turn, they fuse into the Thousand-Winged.

| | |
|---|---|
| **Applied by** | *no blueprint names it* — the combat rules put it on a body themselves, or nothing does yet. |
| **Rules** | stacks |

<a name="status_giants_vigour" id="status_giants_vigour"></a>

### Giant's Vigour

`status_giants_vigour` · badge **Gnt** · not a debuff · lasts 45 ticks (~9 turns)

> Borrowed strength: raised Damage.

| | |
|---|---|
| **Applied by** | [The Standing Order](Items-Artificer#utility_standing_order) |
| **Rules** | +10 damage |

<a name="status_gilded" id="status_gilded"></a>

### Gilded

`status_gilded` · badge **Gild** · not a debuff · lasts 20 ticks (~4 turns)

> Plated in gold: increase defense, reduce movement and speed. Dwarves go for it first, and it pays gold if it falls on the enemy's side.

| | |
|---|---|
| **Applied by** | [Gild](Items-Mammonite#ability_gild) · [Gilded Flesh](Items-Creature#utility_gilded_flesh) *(The Gilded Guard)* · [Gilder's Leaf](Items-Mammonite#ability_gilders_leaf) · [Gilding Brand](Items-Creature#ability_gilding_brand) · [The Gilded Crown](Items-Bulwark#utility_the_gilded_crown) · Status: [In Molten Gold](Statuses#status_in_molten_gold) |
| **Warded by** | [The Hoard](Items-Creature#utility_the_hoard) |
| **Plays off it** | [Molten Assay](Items-Creature#ability_molten_assay) |
| **Rules** | +3 defense · −1 movement · −2 speed |

<a name="status_gilt_plate" id="status_gilt_plate"></a>

### Gilt Plate

`status_gilt_plate` · badge **Gilt** · not a debuff · lasts until lifted · magnitude 1

> Gilt plates: increase defense per plate. An impact blow knocks one off; step on it to put it back.

| | |
|---|---|
| **Applied by** | [Gilt Plating](Items-Mammonite#utility_gilt_plating) · Ground: Coin Heap |
| **Rules** | +2 defense · stacks |

<a name="status_glass_fed" id="status_glass_fed"></a>

### Glass-Fed

`status_glass_fed` · badge **Fed** · not a debuff · lasts until lifted · magnitude 1

> Glass-Fed: +2 damage for each blessing it has stripped, up to 6.

| | |
|---|---|
| **Applied by** | [Vitreous Bite](Items-Creature#weapon_vitreous_bite) |
| **Rules** | +2 damage · stacks |

<a name="status_glut" id="status_glut"></a>

### Glut

`status_glut` · badge **Glut** · not a debuff · lasts until lifted · magnitude 1

> Each worshipper devoured: increase damage and defense. A critical hit strips it all.

| | |
|---|---|
| **Applied by** | [The Godling's Hunger](Items-Creature#utility_godlings_hunger) *(The Tithe)* · [The Godling's Hunger](Items-Creature#utility_godlings_hunger) *(The Bare Patch)* |
| **Rules** | +2 damage · +2 defense · stacks |

<a name="status_gold_calls" id="status_gold_calls"></a>

### Gold Calls to Gold

`status_gold_calls` · badge **Calls** · not a debuff · lasts until lifted

> At the start of its turn, every coin heap within 4 slides one tile toward it.

| | |
|---|---|
| **Applied by** | [Living Gold](Items-Creature#utility_living_gold) *(Gold Calls to Gold)* |

<a name="status_gold_plate" id="status_gold_plate"></a>

### Gold Plate

`status_gold_plate` · badge **Gold** · not a debuff · lasts until lifted · magnitude 1

> Plated in solid gold: increase defense per plate. A plate knocked off lands as a coin heap.

| | |
|---|---|
| **Applied by** | [Gilded Flesh](Items-Creature#utility_gilded_flesh) · [Gilded Flesh](Items-Creature#utility_gilded_flesh) *(The Gold Comes Back)* · [Living Gold](Items-Creature#utility_living_gold) |
| **Rules** | +2 defense · stacks |

<a name="status_gorged" id="status_gorged"></a>

### Gorged

`status_gorged` · badge **Grg** · not a debuff · lasts 10 ticks (~2 turns)

> Has just eaten: increase damage by 6.

| | |
|---|---|
| **Applied by** | [Coalesce](Items-Creature#ability_coalesce) · [Devour](Items-Creature#ability_devour) · [Griffin's Temper](Items-Creature#utility_griffin_temper) *(Mated for Life)* · [It Eats What You Cut Off](Items-Creature#utility_eats_what_is_cut) · [The Breath](Items-Creature#ability_the_breath) |
| **Rules** | +6 damage |

<a name="status_grave_mist" id="status_grave_mist"></a>

### Grave Mist

`status_grave_mist` · badge **Mist** · not a debuff

> Mist: cannot be targeted or hurt. Re-forms at 30% health at the start of its next turn.

| | |
|---|---|
| **Applied by** | *no blueprint names it* — the combat rules put it on a body themselves, or nothing does yet. |
| **Rules** | cannot be targeted |

<a name="status_graven" id="status_graven"></a>

### Graven

`status_graven` · badge **Grv** · not a debuff · lasts 8 ticks (~1.6 turns)

> Inside your own circle: ability and movement costs are reduced.

| | |
|---|---|
| **Applied by** | Ground: Graven Circle |

<a name="status_grounded" id="status_grounded"></a>

### Grounded

`status_grounded` · badge **Gnd** · not a debuff · lasts 10 ticks (~2 turns)

> Knocked out of the air: takes full damage until it flies again.

| | |
|---|---|
| **Applied by** | [Griffin's Wings](Items-Creature#utility_griffin_wings) *(On the Wing)* · [Pull](Items-Bulwark#ability_pull) |

<a name="status_hag_ridden" id="status_hag_ridden"></a>

### Hag-Ridden

`status_hag_ridden` · badge **Hag** · not a debuff · lasts until lifted

> The Mare sits on it: blows do not wake it, and it takes the Mare's damage each turn.

| | |
|---|---|
| **Applied by** | [Hag's Weight](Items-Creature#weapon_hags_weight) · [Hag's Weight](Items-Creature#weapon_hags_weight) *(Hag-Ridden)* |
| **Plays off it** | [Hag's Weight](Items-Creature#weapon_hags_weight) |

<a name="status_hasted" id="status_hasted"></a>

### Hasted

`status_hasted` · badge **Hst** · not a debuff · lasts 20 ticks (~4 turns)

> Quickened: ability and movement costs are halved.

| | |
|---|---|
| **Applied by** | [Ascendant Sigil](Items-Creature#utility_demon_sigil) · [Borrowed Time](Items-Rogue#weapon_borrowed_time) · [Brawler's Bandolier](Items-Warbrewer#utility_brawlers_bandolier) · [Demon's Roar](Items-Creature#ability_demon_roar) · [Duelist's Spur](Items-Duelist#utility_duelists_spur) · [Grease Palms](Items-Mammonite#ability_grease_palms) · [Haste](Items-Mage#ability_haste) · [Hunting Horn](Items-Beastmaster#utility_hunting_horn) · [Omen](Items-Theurge#utility_omen) · [Opportunist's Harness](Items-Rogue#armor_opportunists_harness) *(Opportunist)* · [Overcharge](Items-Artificer#ability_overcharge) · [Spoken: Time Is](Items-Creature#ability_time_is_spoken) · [Springwater](Items-Creature#weapon_springwater) · [The Gatekeeper's Measure](Items-Creature#utility_gatekeepers_measure) |

<a name="status_scarab_hatch" id="status_scarab_hatch"></a>

### Hatching

`status_scarab_hatch` · badge **Hatch** · not a debuff · lasts 10 ticks (~2 turns)

> Hatches into two Gilded Scarabs when the time runs out.

| | |
|---|---|
| **Applied by** | [Lay in the Hoard](Items-Creature#ability_lay_in_the_hoard) |

<a name="status_head_down" id="status_head_down"></a>

### Head Down

`status_head_down` · badge **Hd** · not a debuff · lasts until lifted

> Head Down: +1 movement. It runs straight at the nearest body, and its charge drives back a tile per tile run.

| | |
|---|---|
| **Applied by** | *no blueprint names it* — the combat rules put it on a body themselves, or nothing does yet. |
| **Rules** | +1 movement |

<a name="status_hydra_heads" id="status_hydra_heads"></a>

### Heads

`status_hydra_heads` · badge **Head** · not a debuff · lasts until lifted · magnitude 3

> Heads: bites once per head each turn.

| | |
|---|---|
| **Applied by** | *no blueprint names it* — the combat rules put it on a body themselves, or nothing does yet. |
| **Rules** | stacks |

<a name="status_heart_fed" id="status_heart_fed"></a>

### Heart Fed

`status_heart_fed` · badge **Fed** · not a debuff · lasts 5 ticks (~1 turn)

> Heart of Gold has healed you this turn.

| | |
|---|---|
| **Applied by** | *no blueprint names it* — the combat rules put it on a body themselves, or nothing does yet. |

<a name="status_heartbound" id="status_heartbound"></a>

### Heartbound

`status_heartbound` · badge **Hrt** · not a debuff · lasts until lifted

> Cannot be killed while its tree stands: a killing blow leaves it at 1, beside the tree.

| | |
|---|---|
| **Applied by** | [Heartwood](Items-Druid#utility_heartwood) · [Heartwood Bond](Items-Creature#utility_heartwood_bond) *(Heartwood)* |
| **Rules** | cannot die while it holds |

<a name="status_heroism" id="status_heroism"></a>

### Heroism

`status_heroism` · badge **Hro** · not a debuff · lasts 45 ticks (~9 turns)

> Borrowed nerve: raised defenses, and cannot be Halted.

| | |
|---|---|
| **Applied by** | [Elixir of Heroism](Items-Alchemist#consumable_elixir_of_heroism) · [Honed Edge](Items-Vanguard#utility_honed_edge) · Ground: Muster |
| **Rules** | +8 defense · +8 magicDefense |

<a name="status_affix_hexing" id="status_affix_hexing"></a>

### Hexing

`status_affix_hexing` · badge **Hex** · not a debuff · lasts until lifted

> Its blows leave the target Cursed for a turn: losing health, and no healing.

| | |
|---|---|
| **Applied by** | *no blueprint names it* — the combat rules put it on a body themselves, or nothing does yet. |

<a name="status_high_wind" id="status_high_wind"></a>

### High Wind

`status_high_wind` · badge **High** · not a debuff · lasts 15 ticks (~3 turns)

> Riding high: +30 Avoid, +1 range, and immune to Root.

| | |
|---|---|
| **Applied by** | [High Wind](Items-Creature#ability_high_wind) |
| **Removed by** | [Stoop](Items-Creature#ability_stoop) |
| **Plays off it** | [Stoop](Items-Creature#ability_stoop) |
| **Rules** | +30 avoid · +1 range |

<a name="status_hoard" id="status_hoard"></a>

### Hoard

`status_hoard` · badge **Hrd** · not a debuff · lasts until lifted · magnitude 1

> Gold rolled into the nest. At 20, the Queen rolls the whole hoard down a lane.

| | |
|---|---|
| **Applied by** | [Roll the Hoard](Items-Creature#ability_roll_the_hoard) · [The Nest](Items-Creature#utility_the_nest) |
| **Removed by** | [Roll the Hoard](Items-Creature#ability_roll_the_hoard) |
| **Rules** | stacks |

<a name="status_hollowed" id="status_hollowed"></a>

### Hollowed

`status_hollowed` · badge **Holw** · not a debuff · lasts 10 ticks (~2 turns)

> Increases defense by 40. Magical blows deal 10 more.

| | |
|---|---|
| **Applied by** | [The Hollow Arc](Items-Fighter#weapon_hollow_arc) · [The Pale Vesture](Items-Mage#utility_pale_vesture) |
| **Rules** | +40 defense · damage taken magical +10 |

<a name="status_honeyed" id="status_honeyed"></a>

### Honeyed

`status_honeyed` · badge **Hny** · not a debuff · lasts until lifted · magnitude 8

> Healed on arrival. Falls asleep at the end of its turn if it is still here.

| | |
|---|---|
| **Applied by** | Ground: Honeyed Ground |

<a name="status_horn_call" id="status_horn_call"></a>

### Horn Call

`status_horn_call` · badge **Horn** · not a debuff · lasts 6 ticks (~1.2 turns)

> The horn has sounded: increase movement.

| | |
|---|---|
| **Applied by** | [Sound the Horn](Items-Creature#ability_sound_the_horn) |
| **Rules** | +1 movement |

<a name="status_horn_out" id="status_horn_out"></a>

### Horn Out

`status_horn_out` · badge **Horn** · not a debuff · lasts until lifted

> Horn out: increases damage by 3 and speed by 1, and heals 10% of health each turn.

| | |
|---|---|
| **Applied by** | [Call to Vengeance](Items-Creature#ability_call_to_vengeance) · [Oni Horn](Items-Barbarian#utility_oni_horn) *(The Horn)* · [Red Mark](Items-Assassin#utility_red_mark) · [The Horn](Items-Creature#utility_oni_blood) · [The Horned Sister](Items-Creature#utility_the_horned_sister) · [The Hornless Sister](Items-Creature#utility_the_hornless_sister) |
| **Plays off it** | [Call to Vengeance](Items-Creature#ability_call_to_vengeance) · [Oni Horn](Items-Barbarian#utility_oni_horn) *(The Horn)* · [Red Mark](Items-Assassin#utility_red_mark) · [The Horn](Items-Creature#utility_oni_blood) · [The Hornless Sister](Items-Creature#utility_the_hornless_sister) |
| **Rules** | +3 damage · +1 speed |

<a name="status_horn_snapped" id="status_horn_snapped"></a>

### Horn Snapped

`status_horn_snapped` · badge **Snap** · not a debuff · lasts until lifted

> Horn snapped: takes 2 more damage from slash, impact and pierce, magic defense is reduced by 4, and mana abilities cannot be cast.

| | |
|---|---|
| **Applied by** | [Oni Horn](Items-Barbarian#utility_oni_horn) *(The Horn)* · [The Horn](Items-Creature#utility_oni_blood) |
| **Plays off it** | [Call to Vengeance](Items-Creature#ability_call_to_vengeance) · [Oni Horn](Items-Barbarian#utility_oni_horn) *(The Horn)* · [Red Mark](Items-Assassin#utility_red_mark) · [The Horn](Items-Creature#utility_oni_blood) · [The Horned Sister](Items-Creature#utility_the_horned_sister) · [The Hornless Sister](Items-Creature#utility_the_hornless_sister) · Status: [Borrowed Horn](Statuses#status_borrowed_horn) |
| **Rules** | −4 magicDefense · damage taken impact +2 · pierce +2 · slash +2 |

<a name="status_hungering" id="status_hungering"></a>

### Hungering

`status_hungering` · badge **Hng** · not a debuff · lasts until lifted · magnitude 1

> Hungering: increase damage by 3 for each turn you drew no blood. The next hit consumes it.

| | |
|---|---|
| **Applied by** | [Hungering Fang](Items-Rogue#weapon_hungering_fang) |
| **Removed by** | [Hungering Fang](Items-Rogue#weapon_hungering_fang) |
| **Rules** | +3 damage · stacks |

<a name="status_idle" id="status_idle"></a>

### Idle

`status_idle` · badge **Idle** · not a debuff · lasts until lifted

> Idle: the next thing it uses costs nothing.

| | |
|---|---|
| **Applied by** | [Echoing Shell](Items-Spellbreaker#utility_echoing_shell) · [Idle Hands](Items-Knight#utility_idle_hands) |
| **Removed by** | [Echoing Shell](Items-Spellbreaker#utility_echoing_shell) · [Idle Hands](Items-Knight#utility_idle_hands) |

<a name="status_immune_acid" id="status_immune_acid"></a>

### Immune: Acid

`status_immune_acid` · badge **Iac** · not a debuff · lasts 6 ticks (~1.2 turns)

> Acid-sealed: acid damage is voided entirely.

| | |
|---|---|
| **Applied by** | [Immunity: Acid](Items-Rogue#ability_seal_acid) |

<a name="status_immune_dark" id="status_immune_dark"></a>

### Immune: Dark

`status_immune_dark` · badge **Ida** · not a debuff · lasts 6 ticks (~1.2 turns)

> Dark-sealed: dark damage is voided entirely.

| | |
|---|---|
| **Applied by** | [Immunity: Dark](Items-Rogue#ability_seal_dark) |

<a name="status_immune_fire" id="status_immune_fire"></a>

### Immune: Fire

`status_immune_fire` · badge **Ifi** · not a debuff · lasts 6 ticks (~1.2 turns)

> Fireproof: fire damage is voided entirely.

| | |
|---|---|
| **Applied by** | [Immunity: Fire](Items-Fighter#ability_seal_fire) |

<a name="status_immune_holy" id="status_immune_holy"></a>

### Immune: Holy

`status_immune_holy` · badge **Iho** · not a debuff · lasts 6 ticks (~1.2 turns)

> Holy-sealed: holy damage is voided entirely.

| | |
|---|---|
| **Applied by** | [Immunity: Holy](Items-Priest#ability_seal_holy) |

<a name="status_immune_ice" id="status_immune_ice"></a>

### Immune: Ice

`status_immune_ice` · badge **Iic** · not a debuff · lasts 6 ticks (~1.2 turns)

> Ice-sealed: ice damage is voided entirely.

| | |
|---|---|
| **Applied by** | [Immunity: Ice](Items-Knight#ability_seal_ice) |

<a name="status_immune_impact" id="status_immune_impact"></a>

### Immune: Impact

`status_immune_impact` · badge **Iim** · not a debuff · lasts 6 ticks (~1.2 turns)

> Impact-sealed: impact damage is voided entirely.

| | |
|---|---|
| **Applied by** | [Immunity: Impact](Items-Fighter#ability_seal_impact) · [The Unbroken Surface](Items-Alchemist#utility_unbroken_surface) |

<a name="status_immune_lightning" id="status_immune_lightning"></a>

### Immune: Lightning

`status_immune_lightning` · badge **Ili** · not a debuff · lasts 6 ticks (~1.2 turns)

> Lightning-sealed: lightning damage is voided entirely.

| | |
|---|---|
| **Applied by** | [Immunity: Lightning](Items-Mage#ability_seal_lightning) |

<a name="status_immune_pierce" id="status_immune_pierce"></a>

### Immune: Pierce

`status_immune_pierce` · badge **Ipi** · not a debuff · lasts 6 ticks (~1.2 turns)

> Pierce-sealed: pierce damage is voided entirely.

| | |
|---|---|
| **Applied by** | [Immunity: Pierce](Items-Hunter#ability_seal_pierce) · [The Unbroken Surface](Items-Alchemist#utility_unbroken_surface) |

<a name="status_immune_poison" id="status_immune_poison"></a>

### Immune: Poison

`status_immune_poison` · badge **Ipo** · not a debuff · lasts 6 ticks (~1.2 turns)

> Poison-sealed: poison damage is voided entirely.

| | |
|---|---|
| **Applied by** | [Immunity: Poison](Items-Alchemist#ability_seal_poison) |

<a name="status_immune_slash" id="status_immune_slash"></a>

### Immune: Slash

`status_immune_slash` · badge **Isl** · not a debuff · lasts 6 ticks (~1.2 turns)

> Slash-sealed: slash damage is voided entirely.

| | |
|---|---|
| **Applied by** | [Immunity: Slash](Items-Knight#ability_seal_slash) · [The Unbroken Surface](Items-Alchemist#utility_unbroken_surface) |

<a name="status_immune_water" id="status_immune_water"></a>

### Immune: Water

`status_immune_water` · badge **Iwa** · not a debuff · lasts 6 ticks (~1.2 turns)

> Water-sealed: water damage is voided entirely.

| | |
|---|---|
| **Applied by** | [Immunity: Water](Items-Hunter#ability_seal_water) |

<a name="status_indifferent" id="status_indifferent"></a>

### Indifferent

`status_indifferent` · badge **Indf** · not a debuff · lasts until lifted

> Indifferent: never dodges. Regrows a fifth of its health each turn unless burned since its last.

| | |
|---|---|
| **Applied by** | [Indifferent](Items-Creature#utility_troll_blood) |
| **Rules** | −100 avoid |

<a name="status_inheritance" id="status_inheritance"></a>

### Inheritance

`status_inheritance` · badge **Heir** · not a debuff · lasts until lifted · magnitude 1

> Each Share taken up from a fallen kinsman: increase damage and defense, reduce movement (never below 1).

| | |
|---|---|
| **Applied by** | [Stout](Items-Creature#utility_stout) *(Inheritance)* |
| **Plays off it** | [Stout](Items-Creature#utility_stout) *(Inheritance)* |
| **Rules** | +2 damage · +2 defense · −1 movement · stacks |

<a name="status_inspiration" id="status_inspiration"></a>

### Inspiration

`status_inspiration` · badge **Insp** · not a debuff · lasts 8 ticks (~1.6 turns)

> Inspired: raised Damage and Defense while the banner stands near.

| | |
|---|---|
| **Applied by** | [Banneret's Steel](Items-Knight#consumable_bannerets_steel) · [Hunting Horn](Items-Beastmaster#utility_hunting_horn) · [War Drums](Items-Warlord#consumable_war_drums) · Ground: Rally |
| **Rules** | +4 damage · +3 defense |

<a name="status_intercession" id="status_intercession"></a>

### Intercession

`status_intercession` · badge **Int** · not a debuff · lasts until lifted

> Named by an intercessor: their blows heal you.

| | |
|---|---|
| **Applied by** | [Intercessor's Staff](Items-Priest#weapon_intercessors_staff) *(Intercession)* |

<a name="status_interest" id="status_interest"></a>

### Interest

`status_interest` · badge **Int** · not a debuff · lasts until lifted · magnitude 0

> Compounding: more Damage each turn, and a fuller purse when it falls.

| | |
|---|---|
| **Applied by** | [Amorphous Body](Items-Creature#utility_amorphous_body) *(Interest)* · [Apex Facet](Items-Creature#utility_apex_facet) *(Comes Apart)* · [Caldera Heart](Items-Creature#utility_caldera_heart) *(Comes Apart)* · [Compound Purse](Items-Rogue#utility_compound_purse) *(Interest)* · [Glacier Heart](Items-Creature#utility_glacier_heart) *(Comes Apart)* · [Ledger Coin](Items-Rogue#utility_ledger_coin) *(Interest)* · [Moss Crown](Items-Creature#utility_moss_crown) *(Comes Apart)* · [Sovereign Mass](Items-Creature#utility_sovereign_mass) *(Comes Apart)* · [Sovereign Mass](Items-Creature#utility_sovereign_mass) *(Interest)* |
| **Plays off it** | [Amorphous Body](Items-Creature#utility_amorphous_body) *(Interest)* · [Apex Facet](Items-Creature#utility_apex_facet) *(Comes Apart)* · [Caldera Heart](Items-Creature#utility_caldera_heart) *(Comes Apart)* · [Compound Purse](Items-Rogue#utility_compound_purse) *(Interest)* · [Glacier Heart](Items-Creature#utility_glacier_heart) *(Comes Apart)* · [Ledger Coin](Items-Rogue#utility_ledger_coin) *(Interest)* · [Moss Crown](Items-Creature#utility_moss_crown) *(Comes Apart)* · [Sovereign Mass](Items-Creature#utility_sovereign_mass) *(Comes Apart)* · [Sovereign Mass](Items-Creature#utility_sovereign_mass) *(Interest)* |

<a name="status_invisible" id="status_invisible"></a>

### Invisible

`status_invisible` · badge **Inv** · not a debuff

> Unseen: enemies cannot target this unit until its next turn.

| | |
|---|---|
| **Applied by** | [Ambusher's Hood](Items-Poacher#utility_ambushers_hood) · [Castoff Coat](Items-Poacher#armor_castoff_coat) *(Castoff)* · [Decoy](Items-Ninja#utility_decoy) · [Guttering Lamp](Items-Rogue#utility_vanishing_act) *(Vanishing Act)* · [Mirror Image](Items-Ninja#ability_mirror_image) · [Nightjar](Items-Rogue#weapon_nightjar) · [Stillshade](Items-Assassin#ability_stillshade) · [The Dipped Cap](Items-Assassin#utility_dipped_cap) · [The Greyveil Cloak](Items-Assassin#utility_greyveil_cloak) · [The Held Breath](Items-Hunter#weapon_held_breath) · [The Unlit Hood](Items-Rogue#armor_unlit_hood) *(Vanishing Act)* · [Vanishing Strike](Items-Ninja#ability_vanishing_strike) · Status: [Mark](Statuses#status_mark) |
| **Removed by** | [Pounce](Items-Creature#weapon_pounce) · [Stillshade](Items-Assassin#ability_stillshade) |
| **Plays off it** | [Borrowed Eyes](Items-Elementalist#utility_borrowed_eyes) · [Guttering Lamp](Items-Rogue#utility_vanishing_act) *(Vanishing Act)* · [Pounce](Items-Creature#weapon_pounce) · [Stillshade](Items-Assassin#ability_stillshade) · [The Longfang's Hunt](Items-Creature#utility_the_longfangs_hunt) · [The Unbroken Stalk](Items-Assassin#utility_the_unbroken_stalk) · [The Unlit Hood](Items-Rogue#armor_unlit_hood) *(Vanishing Act)* |
| **Rules** | cannot be targeted |

<a name="status_kept_wound" id="status_kept_wound"></a>

### Kept Wound

`status_kept_wound` · badge **Kept** · not a debuff · lasts 15 ticks (~3 turns) · magnitude 2

> Kept: absorbs physical blows, then bursts for everything it swallowed.

| | |
|---|---|
| **Applied by** | [Shield of the Kept Wound](Items-Knight#armor_kept_wound_shield) · [The Kept Wound](Items-Priest#ability_kept_wound) |

<a name="status_lamp_bound" id="status_lamp_bound"></a>

### Lamp-Bound

`status_lamp_bound` · badge **Lamp** · not a debuff · lasts until lifted

> Cannot be killed while the Lamp stands: any blow leaves it at 1 health.

| | |
|---|---|
| **Applied by** | *no blueprint names it* — the combat rules put it on a body themselves, or nothing does yet. |
| **Rules** | cannot die while it holds |

<a name="status_laurels" id="status_laurels"></a>

### Laurels

`status_laurels` · badge **Lrls** · not a debuff · lasts until lifted · magnitude 1

> Laurels: increases damage by 1 for each kill your side has made, up to 5.

| | |
|---|---|
| **Applied by** | [Laurel of Renown](Items-Warlord#utility_laurel_of_renown) |
| **Rules** | +1 damage · stacks |

<a name="status_lent_guard" id="status_lent_guard"></a>

### Lent Guard

`status_lent_guard` · badge **Lent** · not a debuff · lasts 12 ticks (~2.4 turns) · magnitude 6

> Wearing somebody else's guard: defense is raised while it holds.

| | |
|---|---|
| **Applied by** | [The Lending Blade](Items-Knight#weapon_lending_blade) · [The Lent Aegis](Items-Sentinel#utility_lent_aegis) · [The Open Ward](Items-Apothecary#utility_open_ward) |
| **Plays off it** | [The Given Guard](Items-Knight#armor_given_guard) |

<a name="status_lodestone" id="status_lodestone"></a>

### Lodestone

`status_lodestone` · badge **Lode** · not a debuff · lasts until lifted

> At the start of your turn, every foe within 3 is dragged one tile toward you.

| | |
|---|---|
| **Applied by** | [Lodestone](Items-Bulwark#utility_lodestone) |

<a name="status_lull" id="status_lull"></a>

### Lull

`status_lull` · badge **Lull** · not a debuff · lasts until lifted

> At the start of your next turn, every foe that did not move falls Asleep.

| | |
|---|---|
| **Applied by** | [Lull](Items-Warden#ability_lull) |

<a name="status_magic_denied" id="status_magic_denied"></a>

### Magic Denied

`status_magic_denied` · badge **NoMag** · not a debuff · lasts until lifted

> Cut off from magic: no spell, enchanted weapon, or arcane relic will work.

| | |
|---|---|
| **Applied by** | [Binding Grace](Items-Monk#ability_binding_grace) · [Skeptic's Harness](Items-Spellbreaker#armor_skeptics_harness) *(Magic Denial)* · [The Gag-Crook](Items-Priest#weapon_gag_crook) |

<a name="status_magical_barrier" id="status_magical_barrier"></a>

### Magical Barrier

`status_magical_barrier` · badge **MBar** · not a debuff · lasts 20 ticks (~4 turns) · magnitude 1

> Warded: the next magical attack is negated.

| | |
|---|---|
| **Applied by** | [Gleaner's Mantle](Items-Mage#armor_gleaners_mantle) · [Magical Barrier](Items-Priest#ability_magical_barrier) · [The Greyveil Cloak](Items-Assassin#utility_greyveil_cloak) · [Ward of the Court](Items-Creature#utility_ward_of_the_court) · [Warding Staff](Items-Mage#weapon_warding_staff) |
| **Removed by** | [Tinker's Maul](Items-Fighter#weapon_tinkers_maul) |

<a name="status_mantled" id="status_mantled"></a>

### Mantled

`status_mantled` · badge **Mtd** · not a debuff · lasts until lifted · magnitude 3

> A hawk is feeding on it: cannot move or be moved, and bleeds each turn until the hawk is struck.

| | |
|---|---|
| **Applied by** | [Raking Talons](Items-Creature#weapon_raking_talons) · [Raking Talons](Items-Creature#weapon_raking_talons) *(Mantling)* |
| **Rules** | cannot move on its own turn · cannot be shoved, thrown or dragged · a walk that gains it stops there |

<a name="status_mantling" id="status_mantling"></a>

### Mantling

`status_mantling` · badge **Mnt** · not a debuff · lasts until lifted

> Hunched over its prey: it cannot move and cannot dodge.

| | |
|---|---|
| **Applied by** | [Raking Talons](Items-Creature#weapon_raking_talons) *(Mantling)* · Status: [Mantled](Statuses#status_mantled) |
| **Rules** | −100 avoid · cannot move on its own turn |

<a name="status_many_faced" id="status_many_faced"></a>

### Many Faces

`status_many_faced` · badge **Many** · not a debuff · lasts until lifted

> Many Faces: wears each general in turn, one share of its health apiece, then splits into the company.

| | |
|---|---|
| **Applied by** | *no blueprint names it* — the combat rules put it on a body themselves, or nothing does yet. |

<a name="status_next_face" id="status_next_face"></a>

### Next Face

`status_next_face` · badge **Next** · not a debuff · lasts until lifted

> Next Face: the champion's face it will wear at the start of its next turn.

| | |
|---|---|
| **Applied by** | *no blueprint names it* — the combat rules put it on a body themselves, or nothing does yet. |

<a name="status_not_yet" id="status_not_yet"></a>

### Not Yet

`status_not_yet` · badge **NotY** · not a debuff · lasts 10 ticks (~2 turns)

> Cannot be killed: any blow leaves it standing at 1 health instead.

| | |
|---|---|
| **Applied by** | [Not Yet](Items-Priest#ability_not_yet) |
| **Rules** | cannot die while it holds |

<a name="status_omen_envy" id="status_omen_envy"></a>

### Omen: Envy

`status_omen_envy` · badge **Envy** · not a debuff · lasts until lifted

> Next turn it names the Fairest and copies the last ability it used. Spread your blessings out.

| | |
|---|---|
| **Applied by** | *no blueprint names it* — the combat rules put it on a body themselves, or nothing does yet. |

<a name="status_omen_gluttony" id="status_omen_gluttony"></a>

### Omen: Gluttony

`status_omen_gluttony` · badge **Glut** · not a debuff · lasts until lifted

> Next turn it Swallows the nearest body. Deal a tenth of its health to free it.

| | |
|---|---|
| **Applied by** | *no blueprint names it* — the combat rules put it on a body themselves, or nothing does yet. |

<a name="status_omen_greed" id="status_omen_greed"></a>

### Omen: Greed

`status_omen_greed` · badge **Grd** · not a debuff · lasts until lifted

> Next turn it Gilds the two nearest bodies, slowing them. An impact blow breaks its gilding.

| | |
|---|---|
| **Applied by** | *no blueprint names it* — the combat rules put it on a body themselves, or nothing does yet. |

<a name="status_omen_lust" id="status_omen_lust"></a>

### Omen: Lust

`status_omen_lust` · badge **Lust** · not a debuff · lasts until lifted

> Next turn it Charms your hardest hitter for a turn. Cure it, or keep it away from the others.

| | |
|---|---|
| **Applied by** | *no blueprint names it* — the combat rules put it on a body themselves, or nothing does yet. |

<a name="status_omen_pride" id="status_omen_pride"></a>

### Omen: Pride

`status_omen_pride` · badge **Prd** · not a debuff · lasts until lifted

> Next turn the last body to cast a spell is Magic Denied for 3 turns. Vary who casts.

| | |
|---|---|
| **Applied by** | *no blueprint names it* — the combat rules put it on a body themselves, or nothing does yet. |

<a name="status_omen_sloth" id="status_omen_sloth"></a>

### Omen: Sloth

`status_omen_sloth` · badge **Slth** · not a debuff · lasts until lifted

> Next turn every body that has not moved since this omen grows Drowsy. Keep moving.

| | |
|---|---|
| **Applied by** | *no blueprint names it* — the combat rules put it on a body themselves, or nothing does yet. |

<a name="status_omen_wrath" id="status_omen_wrath"></a>

### Omen: Wrath

`status_omen_wrath` · badge **Wrth** · not a debuff · lasts until lifted

> Next turn it is Enraged: every wound sharpens its next blow. Burst it in one turn rather than chip.

| | |
|---|---|
| **Applied by** | *no blueprint names it* — the combat rules put it on a body themselves, or nothing does yet. |

<a name="status_open_account" id="status_open_account"></a>

### On Account

`status_open_account` · badge **Acct** · not a debuff · lasts until lifted · magnitude 10

> Billed, not borne: wounds are settled out of the purse at 5 gold a point.

| | |
|---|---|
| **Applied by** | [The Open Account](Items-Mammonite#ability_open_account) |
| **Removed by** | [The Open Account](Items-Mammonite#ability_open_account) |
| **Plays off it** | [The Open Account](Items-Mammonite#ability_open_account) |

<a name="status_on_the_web" id="status_on_the_web"></a>

### On the Web

`status_on_the_web` · badge **Web** · not a debuff · lasts 10 ticks (~2 turns)

> On its own web: +1 movement, every step and action takes less time, and it is quicker to dodge.

| | |
|---|---|
| **Applied by** | Ground: Web |
| **Rules** | +1 movement · +2 speed |

<a name="status_on_the_wing" id="status_on_the_wing"></a>

### On the Wing

`status_on_the_wing` · badge **Wng** · not a debuff · lasts until lifted · magnitude 3

> Flying: takes half damage. Each blow strips a stack, and the last brings it down.

| | |
|---|---|
| **Applied by** | [Griffin's Wings](Items-Creature#utility_griffin_wings) *(On the Wing)* · Status: [Grounded](Statuses#status_grounded) |
| **Removed by** | [Pull](Items-Bulwark#ability_pull) |
| **Plays off it** | [Griffin's Wings](Items-Creature#utility_griffin_wings) *(On the Wing)* · [Pull](Items-Bulwark#ability_pull) |
| **Rules** | stacks |

<a name="status_over_the_deeps" id="status_over_the_deeps"></a>

### Over the Deeps

`status_over_the_deeps` · badge **Sky** · not a debuff · lasts until lifted

> Takes to the air between blows and strafes the cavern in lines of fire.

| | |
|---|---|
| **Applied by** | [The Hoard](Items-Creature#utility_the_hoard) |
| **Removed by** | [The Hoard](Items-Creature#utility_the_hoard) |
| **Plays off it** | [Strafe](Items-Creature#ability_strafe) |

<a name="status_overpowered" id="status_overpowered"></a>

### Overpowered

`status_overpowered` · badge **Ovp** · not a debuff · lasts 5 ticks (~1 turn)

> Ability and movement costs are halved.

| | |
|---|---|
| **Applied by** | [Overpower](Items-Creature#ability_overpower) |

<a name="status_past_feeling" id="status_past_feeling"></a>

### Past Feeling

`status_past_feeling` · badge **Past** · not a debuff · lasts until lifted · magnitude 8

> Past Feeling: a blow of this much damage or less does nothing.

| | |
|---|---|
| **Applied by** | *no blueprint names it* — the combat rules put it on a body themselves, or nothing does yet. |

<a name="status_patient" id="status_patient"></a>

### Patient

`status_patient` · badge **Pat** · not a debuff · lasts until lifted · magnitude 0

> Patient: more Damage after a turn it did not move.

| | |
|---|---|
| **Applied by** | [Patient Blade](Items-Knight#utility_patient_blade) |
| **Rules** | +3 damage |

<a name="status_pay_out" id="status_pay_out"></a>

### Pay Out

`status_pay_out` · badge **Pay** · not a debuff · lasts until lifted

> At the start of his turn, a heap of gold lands within 2 of one of his crew.

| | |
|---|---|
| **Applied by** | [Pay Out](Items-Creature#utility_pay_out) |

<a name="status_physical_barrier" id="status_physical_barrier"></a>

### Physical Barrier

`status_physical_barrier` · badge **PBar** · not a debuff · lasts 20 ticks (~4 turns) · magnitude 1

> Warded: the next physical attack is negated.

| | |
|---|---|
| **Applied by** | [Barkskin](Items-Creature#weapon_barkskin) · [Last Stand Plate](Items-Fighter#armor_last_stand_plate) *(Last Stand)* · [Physical Barrier](Items-Priest#ability_physical_barrier) · [Veteran's Resolve](Items-Warlord#utility_veterans_resolve) *(Last Stand)* · [Warding Icon](Items-Paladin#utility_warding_icon) · Ground: Shared Bulwark |
| **Removed by** | [Tinker's Maul](Items-Fighter#weapon_tinkers_maul) |
| **Plays off it** | [Barkskin](Items-Creature#weapon_barkskin) |

<a name="status_tail_poised" id="status_tail_poised"></a>

### Poised Tail

`status_tail_poised` · badge **Tail** · not a debuff

> The first foe to strike this body in melee is bitten and poisoned.

| | |
|---|---|
| **Applied by** | [Coil](Items-Creature#ability_coil) |
| **Removed by** | [Serpent Head](Items-Beastmaster#utility_serpent_head) *(Serpent's Strike)* · [The Serpent](Items-Creature#utility_chimera_serpent) *(Serpent's Strike)* |
| **Plays off it** | [Coil](Items-Creature#ability_coil) · [Serpent Head](Items-Beastmaster#utility_serpent_head) *(Serpent's Strike)* · [The Serpent](Items-Creature#utility_chimera_serpent) *(Serpent's Strike)* |

<a name="status_primed" id="status_primed"></a>

### Primed

`status_primed` · badge **Prim** · not a debuff · lasts until lifted

> Bursts into fire when it dies, harming everything beside it.

| | |
|---|---|
| **Applied by** | [Pent Up](Items-Creature#utility_pent_up) |

<a name="status_proven" id="status_proven"></a>

### Proven

`status_proven` · badge **Prvn** · not a debuff · lasts until lifted · magnitude 1

> Proven by a kill: increase damage and defense for the rest of the fight.

| | |
|---|---|
| **Applied by** | [Blood Offering](Items-Shaman#ability_blood_offering) · [Old Scars](Items-Creature#utility_old_scars) · [Old Scars](Items-Creature#utility_old_scars) *(Passed Scars)* · [Orc Scars](Items-Fighter#utility_orc_scars) *(Proven)* · [Proven](Items-Creature#utility_proven) · [Trophy Banner](Items-Warlord#utility_trophy_banner) · [Warchief's Presence](Items-Creature#utility_warchiefs_presence) *(The Strongest Leads)* |
| **Rules** | +2 damage · +2 defense · stacks |

<a name="status_quickened" id="status_quickened"></a>

### Quickened

`status_quickened` · badge **Qk** · not a debuff · lasts 15 ticks (~3 turns) · magnitude 2

> Quickened: its next action costs 2 less time.

| | |
|---|---|
| **Applied by** | [Overflowing Cup](Items-Monk#utility_overflowing_cup) |

<a name="status_affix_rallying" id="status_affix_rallying"></a>

### Rallying

`status_affix_rallying` · badge **Rlly** · not a debuff · lasts until lifted

> Allies that start a turn beside it are Empowered: +3 damage on their next blow.

| | |
|---|---|
| **Applied by** | *no blueprint names it* — the combat rules put it on a body themselves, or nothing does yet. |

<a name="status_rattled" id="status_rattled"></a>

### Rattled

`status_rattled` · badge **Rttl** · not a debuff · lasts until lifted

> Rattled: aims worse, and acts later.

| | |
|---|---|
| **Applied by** | [Golden Mane](Items-Knight#armor_golden_mane) · [Peacock's Train](Items-Rogue#utility_peacocks_train) · [Polished Shield](Items-Sentinel#armor_polished_shield) · [Shade's Touch](Items-Creature#weapon_shade_touch) · [The Lion's Share](Items-Creature#utility_the_lions_share) · Injury: Rattled |
| **Rules** | −3 skill · −1 speed |

<a name="status_wild_shape_raven" id="status_wild_shape_raven"></a>

### Raven Shape

`status_wild_shape_raven` · badge **Ravn** · not a debuff · lasts 30 ticks (~6 turns)

> Wearing a raven's body: fast, fragile, and still shooting.

| | |
|---|---|
| **Applied by** | [Wild Shape: Raven](Items-Druid#ability_wild_shape_raven) |

<a name="status_reapers_stride" id="status_reapers_stride"></a>

### Reaper's Stride

`status_reapers_stride` · badge **Str** · not a debuff · lasts 15 ticks (~3 turns)

> Reaper's Stride: +2 movement until the end of its next turn.

| | |
|---|---|
| **Applied by** | [Reaper's Ledger](Items-Hunter#utility_reapers_ledger) |
| **Rules** | +2 movement |

<a name="status_reborn" id="status_reborn"></a>

### Reborn

`status_reborn` · badge **Rbn** · not a debuff · lasts until lifted · magnitude 1

> Reborn: increases damage by 3 for each time it has died.

| | |
|---|---|
| **Applied by** | *no blueprint names it* — the combat rules put it on a body themselves, or nothing does yet. |
| **Rules** | +3 damage · stacks |

<a name="status_red_stone" id="status_red_stone"></a>

### Red Stone

`status_red_stone` · badge **RStn** · not a debuff · lasts until lifted · magnitude 1

> Red Stone: a killing blow consumes one instead.

| | |
|---|---|
| **Applied by** | [Red Stone Heart](Items-Creature#utility_red_stone_heart) *(Red Stone)* · [Stone Heart](Items-Apothecary#utility_stone_heart) |
| **Rules** | stacks |

<a name="status_reflect_magic" id="status_reflect_magic"></a>

### Reflect Magic

`status_reflect_magic` · badge **RefM** · not a debuff · lasts 15 ticks (~3 turns)

> Mirrored: single-target spells rebound onto the caster.

| | |
|---|---|
| **Applied by** | [Mirrored](Items-Creature#utility_mirrored) · [Reflect Magic](Items-Mage#ability_reflect_magic) · [The Reflecting Wand](Items-Mage#weapon_reflecting_wand) |

<a name="status_reflect_physical" id="status_reflect_physical"></a>

### Reflect Steel

`status_reflect_physical` · badge **RefS** · not a debuff · lasts 10 ticks (~2 turns)

> Mirrored: single-target physical blows rebound onto the attacker.

| | |
|---|---|
| **Applied by** | [Mirrored](Items-Creature#utility_mirrored) · [Reflect Steel](Items-Priest#ability_reflect_steel) · [Reflecting Shield](Items-Knight#armor_reflecting_shield) |

<a name="status_regen" id="status_regen"></a>

### Regeneration

`status_regen` · badge **Rgn** · not a debuff · lasts 15 ticks (~3 turns) · magnitude 8

> Blessed: recovers health as time passes.

| | |
|---|---|
| **Applied by** | [Bitterroot Draught](Items-Herbalist#consumable_bitterroot_draught) · [Hunting Horn](Items-Beastmaster#utility_hunting_horn) · [Pilgrim's Sandals](Items-Theurge#utility_pilgrims_sandals) · [Reliquary of the Kept Trust](Items-Priest#utility_reliquary_kept_trust) · [Renewal](Items-Priest#ability_renewal) · [Scouring Mercy](Items-Exorcist#ability_scouring_mercy) · [The Long Watch](Items-Herbalist#utility_long_watch) · Ground: New Growth · Ground: Renewing Ground · Ground: Sanctuary |

<a name="status_rekindling" id="status_rekindling"></a>

### Rekindling

`status_rekindling` · badge **Kndl** · not a debuff · lasts 15 ticks (~3 turns)

> Rises again as the Phoenix, at full health, when the time runs out.

| | |
|---|---|
| **Applied by** | *no blueprint names it* — the combat rules put it on a body themselves, or nothing does yet. |

<a name="status_renown" id="status_renown"></a>

### Renown

`status_renown` · badge **Rnwn** · not a debuff · lasts until lifted · magnitude 1

> Renown: increases damage by 2 and speed by 1 for each kill told to your credit.

| | |
|---|---|
| **Applied by** | [Renown](Items-Creature#utility_renown) |
| **Rules** | +2 damage · +1 speed · stacks |

<a name="status_resistant_acid" id="status_resistant_acid"></a>

### Resistant: Acid

`status_resistant_acid` · badge **Rac** · not a debuff · lasts 15 ticks (~3 turns)

> Acid-warded: takes less damage from acid.

| | |
|---|---|
| **Applied by** | [Resistant: Acid](Items-Rogue#ability_ward_acid) |
| **Rules** | damage taken acid −4 |

<a name="status_resistant_dark" id="status_resistant_dark"></a>

### Resistant: Dark

`status_resistant_dark` · badge **Rda** · not a debuff · lasts 15 ticks (~3 turns)

> Dark-warded: takes less damage from dark.

| | |
|---|---|
| **Applied by** | [Resistant: Dark](Items-Rogue#ability_ward_dark) |
| **Rules** | damage taken dark −4 |

<a name="status_resistant_fire" id="status_resistant_fire"></a>

### Resistant: Fire

`status_resistant_fire` · badge **Rfi** · not a debuff · lasts 15 ticks (~3 turns)

> Fire-warded: takes less damage from fire.

| | |
|---|---|
| **Applied by** | [Resistant: Fire](Items-Fighter#ability_ward_fire) |
| **Rules** | damage taken fire −4 |

<a name="status_resistant_holy" id="status_resistant_holy"></a>

### Resistant: Holy

`status_resistant_holy` · badge **Rho** · not a debuff · lasts 15 ticks (~3 turns)

> Holy-warded: takes less damage from holy.

| | |
|---|---|
| **Applied by** | [Resistant: Holy](Items-Priest#ability_ward_holy) |
| **Rules** | damage taken holy −4 |

<a name="status_resistant_ice" id="status_resistant_ice"></a>

### Resistant: Ice

`status_resistant_ice` · badge **Ric** · not a debuff · lasts 15 ticks (~3 turns)

> Ice-warded: takes less damage from ice.

| | |
|---|---|
| **Applied by** | [Resistant: Ice](Items-Knight#ability_ward_ice) |
| **Rules** | damage taken ice −4 |

<a name="status_resistant_impact" id="status_resistant_impact"></a>

### Resistant: Impact

`status_resistant_impact` · badge **Rim** · not a debuff · lasts 15 ticks (~3 turns)

> Impact-warded: takes less damage from impact.

| | |
|---|---|
| **Applied by** | [Resistant: Impact](Items-Fighter#ability_ward_impact) |
| **Rules** | damage taken impact −4 |

<a name="status_resistant_lightning" id="status_resistant_lightning"></a>

### Resistant: Lightning

`status_resistant_lightning` · badge **Rli** · not a debuff · lasts 15 ticks (~3 turns)

> Lightning-warded: takes less damage from lightning.

| | |
|---|---|
| **Applied by** | [Resistant: Lightning](Items-Mage#ability_ward_lightning) |
| **Rules** | damage taken lightning −4 |

<a name="status_resistant_pierce" id="status_resistant_pierce"></a>

### Resistant: Pierce

`status_resistant_pierce` · badge **Rpi** · not a debuff · lasts 15 ticks (~3 turns)

> Pierce-warded: takes less damage from pierce.

| | |
|---|---|
| **Applied by** | [Resistant: Pierce](Items-Hunter#ability_ward_pierce) |
| **Rules** | damage taken pierce −4 |

<a name="status_resistant_poison" id="status_resistant_poison"></a>

### Resistant: Poison

`status_resistant_poison` · badge **Rpo** · not a debuff · lasts 15 ticks (~3 turns)

> Poison-warded: takes less damage from poison.

| | |
|---|---|
| **Applied by** | [Resistant: Poison](Items-Alchemist#ability_ward_poison) |
| **Rules** | damage taken poison −4 |

<a name="status_resistant_slash" id="status_resistant_slash"></a>

### Resistant: Slash

`status_resistant_slash` · badge **Rsl** · not a debuff · lasts 15 ticks (~3 turns)

> Slash-warded: takes less damage from slash.

| | |
|---|---|
| **Applied by** | [Resistant: Slash](Items-Knight#ability_ward_slash) |
| **Rules** | damage taken slash −4 |

<a name="status_resistant_water" id="status_resistant_water"></a>

### Resistant: Water

`status_resistant_water` · badge **Rwa** · not a debuff · lasts 15 ticks (~3 turns)

> Water-warded: takes less damage from water.

| | |
|---|---|
| **Applied by** | [Resistant: Water](Items-Hunter#ability_ward_water) |
| **Rules** | damage taken water −4 |

<a name="status_resistant_wind" id="status_resistant_wind"></a>

### Resistant: Wind

`status_resistant_wind` · badge **Rwi** · not a debuff · lasts 15 ticks (~3 turns)

> Wind-warded: takes less damage from wind.

| | |
|---|---|
| **Applied by** | *no blueprint names it* — the combat rules put it on a body themselves, or nothing does yet. |
| **Rules** | damage taken wind −4 |

<a name="status_retained" id="status_retained"></a>

### Retained

`status_retained` · badge **Ret** · not a debuff · lasts until lifted

> Retained: a Retainer beside it takes the blows meant for it.

| | |
|---|---|
| **Applied by** | *no blueprint names it* — the combat rules put it on a body themselves, or nothing does yet. |

<a name="status_riddle_alone" id="status_riddle_alone"></a>

### Riddle: Alone

`status_riddle_alone` · badge **?One** · not a debuff · lasts until lifted

> Riddle: exactly one of you attacks before its next turn.

| | |
|---|---|
| **Applied by** | *no blueprint names it* — the combat rules put it on a body themselves, or nothing does yet. |

<a name="status_riddle_distance" id="status_riddle_distance"></a>

### Riddle: Distance

`status_riddle_distance` · badge **?Far** · not a debuff · lasts until lifted

> Riddle: one of you strikes from 3 or more tiles away before its next turn.

| | |
|---|---|
| **Applied by** | *no blueprint names it* — the combat rules put it on a body themselves, or nothing does yet. |

<a name="status_riddle_fire" id="status_riddle_fire"></a>

### Riddle: Fire

`status_riddle_fire` · badge **?Fir** · not a debuff · lasts until lifted

> Riddle: one of you strikes with fire before its next turn.

| | |
|---|---|
| **Applied by** | *no blueprint names it* — the combat rules put it on a body themselves, or nothing does yet. |

<a name="status_riddle_stillness" id="status_riddle_stillness"></a>

### Riddle: Stillness

`status_riddle_stillness` · badge **?Sti** · not a debuff · lasts until lifted

> Riddle: none of you moves before its next turn.

| | |
|---|---|
| **Applied by** | *no blueprint names it* — the combat rules put it on a body themselves, or nothing does yet. |

<a name="status_riddle_together" id="status_riddle_together"></a>

### Riddle: Together

`status_riddle_together` · badge **?Two** · not a debuff · lasts until lifted

> Riddle: two of you strike the same foe before its next turn.

| | |
|---|---|
| **Applied by** | *no blueprint names it* — the combat rules put it on a body themselves, or nothing does yet. |

<a name="status_riding" id="status_riding"></a>

### Riding

`status_riding` · badge **Ride** · not a debuff · lasts until lifted

> Sitting on a sleeper: cannot move. Strike it to throw it off.

| | |
|---|---|
| **Applied by** | [Hag's Weight](Items-Creature#weapon_hags_weight) *(Hag-Ridden)* · Status: [Hag-Ridden](Statuses#status_hag_ridden) |
| **Rules** | cannot move on its own turn |

<a name="status_roaring" id="status_roaring"></a>

### Roaring

`status_roaring` · badge **Ror** · not a debuff · lasts until lifted

> Drawing breath to call the horde. Break its concentration.

| | |
|---|---|
| **Applied by** | [Ascendant Sigil](Items-Creature#utility_demon_sigil) |
| **Removed by** | [Ascendant Sigil](Items-Creature#utility_demon_sigil) |

<a name="status_rude_awakening" id="status_rude_awakening"></a>

### Rude Awakening

`status_rude_awakening` · badge **Rude** · not a debuff

> Rudely awoken: increases damage by 4 and speed by 2 until the end of its next turn.

| | |
|---|---|
| **Applied by** | Status: [Dormant](Statuses#status_dormant) |
| **Rules** | +4 damage · +2 speed |

<a name="status_ruptured_font" id="status_ruptured_font"></a>

### Ruptured Font

`status_ruptured_font` · badge **Font** · not a debuff · lasts until lifted

> Ruptured Font: casts for less, and cannot fill the pool.

| | |
|---|---|
| **Applied by** | Injury: Ruptured Font |
| **Rules** | −3 magicDamage |

<a name="status_scattered" id="status_scattered"></a>

### Scattered

`status_scattered` · badge **Scat** · not a debuff · lasts 5 ticks (~1 turn)

> Blown apart: cannot fuse with the other bats until this lapses.

| | |
|---|---|
| **Applied by** | [The Swarm](Items-Creature#utility_the_swarm) |

<a name="status_sealed_hour" id="status_sealed_hour"></a>

### Sealed Hour

`status_sealed_hour` · badge **Hour** · not a debuff · lasts 12 ticks (~2.4 turns)

> Sealed: damage and healing are held, then land as one net total when it ends.

| | |
|---|---|
| **Applied by** | [Seal the Hour](Items-Priest#ability_sealed_hour) · [The Sealed Hour](Items-Fighter#weapon_sealed_hour) |

<a name="status_sealed_ward" id="status_sealed_ward"></a>

### Sealed Ward

`status_sealed_ward` · badge **Seal** · not a debuff · lasts 40 ticks (~8 turns) · magnitude 1

> Sealed: the next single-target spell aimed at it is refused outright.

| | |
|---|---|
| **Applied by** | [The Sealed Coat](Items-Mage#armor_sealed_coat) *(Sealed Reliquary)* · [The Sealed Reliquary](Items-Priest#utility_sealed_reliquary) *(Sealed Reliquary)* · [Wand of the Sealed Ward](Items-Mage#weapon_sealed_ward_wand) |

<a name="status_second_utterance" id="status_second_utterance"></a>

### Second Utterance

`status_second_utterance` · badge **2nd** · not a debuff · lasts 12 ticks (~2.4 turns)

> Your next channeled spell resolves at once, with no wind-up.

| | |
|---|---|
| **Applied by** | [Second Utterance](Items-Mage#ability_second_utterance) · [Wand of the Second Utterance](Items-Mage#weapon_second_utterance_wand) |

<a name="status_seething" id="status_seething"></a>

### Seething

`status_seething` · badge **Seeth** · not a debuff · lasts until lifted · magnitude 2

> Seething: more Damage with every hit taken, until it boils over.

| | |
|---|---|
| **Applied by** | *no blueprint names it* — the combat rules put it on a body themselves, or nothing does yet. |

<a name="status_shale_plate" id="status_shale_plate"></a>

### Shale Plate

`status_shale_plate` · badge **Shale** · not a debuff · lasts until lifted · magnitude 1

> Plates of shale: increase defense per plate. An impact blow sheds one as rubble behind you.

| | |
|---|---|
| **Applied by** | [Shale Plating](Items-Bulwark#utility_shale_plating) |
| **Rules** | +1 defense · stacks |

<a name="status_shamed" id="status_shamed"></a>

### Shamed

`status_shamed` · badge **Shmd** · not a debuff

> Shamed: cannot act or move this turn.

| | |
|---|---|
| **Applied by** | Status: [Listless](Statuses#status_listless) |
| **Rules** | cannot move on its own turn · cannot act |

<a name="status_shared_burden" id="status_shared_burden"></a>

### Shared Burden

`status_shared_burden` · badge **Bnd** · not a debuff · lasts 30 ticks (~6 turns)

> Bonded: half of every wound taken is borne by the one who swore it.

| | |
|---|---|
| **Applied by** | [Shared Burden](Items-Sentinel#ability_shared_burden) |
| **Plays off it** | [The Martyr's Shield](Items-Knight#armor_martyrs_shield) |

<a name="status_shattered_leg" id="status_shattered_leg"></a>

### Shattered Leg

`status_shattered_leg` · badge **Leg** · not a debuff · lasts until lifted

> Shattered Leg: moves fewer spaces each turn.

| | |
|---|---|
| **Applied by** | Injury: Shattered Leg |
| **Rules** | −2 movement |

<a name="status_shielded" id="status_shielded"></a>

### Shielded

`status_shielded` · badge **Shd** · not a debuff · lasts until lifted

> Shielded: takes half damage while a Skeleton Knight of its company stands.

| | |
|---|---|
| **Applied by** | [Company Bones](Items-Creature#utility_company_bones) *(The Old Company)* |

<a name="status_simmering" id="status_simmering"></a>

### Simmering

`status_simmering` · badge **Simr** · not a debuff · lasts until lifted · magnitude 1

> Simmering: more Damage for every hit taken this fight.

| | |
|---|---|
| **Applied by** | [Seething Core](Items-Fighter#utility_seething_core) |
| **Plays off it** | [Seething Core](Items-Fighter#utility_seething_core) |

<a name="status_singing" id="status_singing"></a>

### Singing

`status_singing` · badge **Sng** · not a debuff · lasts 30 ticks (~6 turns)

> Singing: everyone who hears her is filled with Longing each turn. Breaks when she is hit.

| | |
|---|---|
| **Applied by** | [Siren Song](Items-Creature#ability_siren_song) |

<a name="status_single_combat" id="status_single_combat"></a>

### Single Combat

`status_single_combat` · badge **Sngl** · not a debuff · lasts until lifted

> Take half damage from every foe except the one you last struck.

| | |
|---|---|
| **Applied by** | [Pit-Fighter's Belt](Items-Champion#utility_pit_fighters_belt) |
| **Plays off it** | [Pit-Fighter's Belt](Items-Champion#utility_pit_fighters_belt) |

<a name="status_snowbank" id="status_snowbank"></a>

### Snowbank

`status_snowbank` · badge **Snow** · not a debuff · lasts until lifted · magnitude 0

> Snowbank: more Defense for every turn it has not moved.

| | |
|---|---|
| **Applied by** | [Snowbank](Items-Knight#utility_snowbank) |
| **Plays off it** | [Snowbank](Items-Knight#utility_snowbank) · [Snowslide](Items-Knight#utility_snowslide) |
| **Rules** | +2 defense |

<a name="status_spared" id="status_spared"></a>

### Spared

`status_spared` · badge **Lgt** · not a debuff

> Spared: the lighter heart on the scale. No Weigher strikes it.

| | |
|---|---|
| **Applied by** | *no blueprint names it* — the combat rules put it on a body themselves, or nothing does yet. |

<a name="status_spectating" id="status_spectating"></a>

### Spectating

`status_spectating` · badge **Crwd** · not a debuff · lasts until lifted

> Watching the ring. Steps in when a body falls. Ending a turn beside it gets you shoved back in.

| | |
|---|---|
| **Applied by** | [The Blood Ring](Items-Creature#utility_the_blood_ring) |
| **Removed by** | [The Blood Ring](Items-Creature#utility_the_blood_ring) |
| **Plays off it** | [Shouldering](Items-Creature#utility_shouldering) · [The Blood Ring](Items-Creature#utility_the_blood_ring) |

<a name="status_spent" id="status_spent"></a>

### Spent

`status_spent` · badge **Spnt** · not a debuff · lasts 5 ticks (~1 turn) · magnitude 5

> Spent: the next turn comes later.

| | |
|---|---|
| **Applied by** | [Bestow](Items-Creature#ability_bestow) · [Blood Up](Items-Creature#utility_blood_up) |
| **Rules** | cannot react |

<a name="status_split" id="status_split"></a>

### Split

`status_split` · badge **Split** · not a debuff · lasts until lifted

> Split: shares one health pool with its other bodies. When the pool empties, every one of them falls.

| | |
|---|---|
| **Applied by** | [Splitting Image](Items-Ninja#ability_splitting_image) |

<a name="status_splitglass" id="status_splitglass"></a>

### Splitglass

`status_splitglass` · badge **Splt** · not a debuff · lasts 12 ticks (~2.4 turns) · magnitude 2

> Splitglass: the next few hits of any kind are turned aside entirely.

| | |
|---|---|
| **Applied by** | [Splitglass](Items-Rogue#ability_splitglass) · [Splitglass Saber](Items-Knight#weapon_splitglass_saber) *(Splitglass Parry)* |
| **Removed by** | [Tinker's Maul](Items-Fighter#weapon_tinkers_maul) |

<a name="status_affix_splitting" id="status_affix_splitting"></a>

### Splitting

`status_affix_splitting` · badge **Splg** · not a debuff · lasts until lifted

> At half health, a copy of it with half its health steps out beside it, once.

| | |
|---|---|
| **Applied by** | *no blueprint names it* — the combat rules put it on a body themselves, or nothing does yet. |

<a name="status_starving" id="status_starving"></a>

### Starving

`status_starving` · badge **Stv** · not a debuff · magnitude 1

> Found nothing to eat: its next action takes less time for each stack.

| | |
|---|---|
| **Applied by** | [Coil](Items-Creature#ability_coil) |
| **Removed by** | [Serpent Head](Items-Beastmaster#utility_serpent_head) *(Serpent's Strike)* · [The Serpent](Items-Creature#utility_chimera_serpent) *(Serpent's Strike)* |
| **Rules** | stacks |

<a name="status_static" id="status_static"></a>

### Static

`status_static` · badge **Stc** · not a debuff · lasts until lifted · magnitude 1

> Stored charge: the next lightning cast deals +3 damage per charge.

| | |
|---|---|
| **Removed by** | [Static Coil](Items-Battlemage#utility_static_coil) *(Static)* · [The Arc](Items-Creature#utility_the_arc) *(Static)* |
| **Applied by** | *no blueprint names it* — the combat rules put it on a body themselves, or nothing does yet. |
| **Rules** | stacks |

<a name="status_affix_steadfast" id="status_affix_steadfast"></a>

### Steadfast

`status_affix_steadfast` · badge **Stdf** · not a debuff · lasts until lifted

> Cannot be moved by a shove, a pull or a throw.

| | |
|---|---|
| **Applied by** | *no blueprint names it* — the combat rules put it on a body themselves, or nothing does yet. |

<a name="status_steady_breath" id="status_steady_breath"></a>

### Steady Breath

`status_steady_breath` · badge **Brth** · not a debuff · lasts 12 ticks (~2.4 turns)

> Your next wind-up lands 2 ticks sooner.

| | |
|---|---|
| **Applied by** | [Steady Breath](Items-Fighter#ability_steady_breath) |

<a name="status_still_hunt" id="status_still_hunt"></a>

### Still Hunt

`status_still_hunt` · badge **Still** · not a debuff · lasts until lifted · magnitude 0

> Each stack adds a quarter of Damage to the next blow. Any step clears the stacks.

| | |
|---|---|
| **Applied by** | [The Still Hunt](Items-Hunter#utility_the_still_hunt) · [Waits at the Hub](Items-Creature#utility_the_still_hunt_beast) *(The Still Hunt)* |
| **Plays off it** | [Strand-walk](Items-Creature#ability_strand_walk) · [The Still Hunt](Items-Hunter#utility_the_still_hunt) · [Waits at the Hub](Items-Creature#utility_the_still_hunt_beast) *(The Still Hunt)* |

<a name="status_stillwater" id="status_stillwater"></a>

### Stillwater

`status_stillwater` · badge **Stil** · not a debuff · lasts until lifted · magnitude 0

> Stillwater: more Defense after a turn it did not move.

| | |
|---|---|
| **Applied by** | [Stillwater](Items-Knight#utility_stillwater) |
| **Rules** | +3 defense |

<a name="status_stir" id="status_stir"></a>

### Stir

`status_stir` · badge **Stir** · not a debuff · lasts until lifted · magnitude 1

> Stir: every attack or ability her foes use adds one. At 10, she wakes.

| | |
|---|---|
| **Applied by** | *no blueprint names it* — the combat rules put it on a body themselves, or nothing does yet. |
| **Rules** | stacks |

<a name="status_stolen_face" id="status_stolen_face"></a>

### Stolen Face

`status_stolen_face` · badge **SFce** · not a debuff · lasts 10 ticks (~2 turns)

> Stolen Face: wearing another body's face, its stats and kit. Health stays its own.

| | |
|---|---|
| **Applied by** | [Borrowed Face](Items-Ninja#ability_borrowed_face) · [Hall of Faces](Items-Assassin#utility_hall_of_faces) |

<a name="status_stolen_strength" id="status_stolen_strength"></a>

### Stolen Strength

`status_stolen_strength` · badge **Stln** · not a debuff · lasts 12 ticks (~2.4 turns) · magnitude 4

> Wearing somebody else's strength: Damage is raised while it holds.

| | |
|---|---|
| **Applied by** | [Sap](Items-Thief#ability_sap) |

<a name="status_stone_plate" id="status_stone_plate"></a>

### Stone Plate

`status_stone_plate` · badge **Plate** · not a debuff · lasts until lifted · magnitude 1

> Slabs of rock: increase defense per plate. An impact blow knocks one off as rubble.

| | |
|---|---|
| **Applied by** | [Living Rock](Items-Creature#utility_living_rock) |
| **Rules** | +2 defense · stacks |

<a name="status_succession" id="status_succession"></a>

### Succession

`status_succession` · badge **Succ** · not a debuff · lasts until lifted

> If you fall this fight, your boons pass to the ally with the most health, who heals.

| | |
|---|---|
| **Applied by** | [The Strongest Leads](Items-Warlord#ability_the_strongest_leads) · [The Strongest Leads](Items-Warlord#ability_the_strongest_leads) *(Succession)* |
| **Plays off it** | [The Strongest Leads](Items-Warlord#ability_the_strongest_leads) *(Succession)* |

<a name="status_surfaced" id="status_surfaced"></a>

### Surfaced

`status_surfaced` · badge **Up** · not a debuff · lasts 10 ticks (~2 turns)

> Surfaced: the next blow lands as a critical.

| | |
|---|---|
| **Applied by** | [Delve](Items-Saboteur#ability_delve) · [Through the Rock](Items-Skirmisher#ability_through_the_rock) |

<a name="status_surfeit" id="status_surfeit"></a>

### Surfeit

`status_surfeit` · badge **Surf** · not a debuff · lasts until lifted · magnitude 0

> Shielded: the next blow is paid out of this first. Any hit breaks it.

| | |
|---|---|
| **Applied by** | *no blueprint names it* — the combat rules put it on a body themselves, or nothing does yet. |

<a name="status_swallowed" id="status_swallowed"></a>

### Swallowed

`status_swallowed` · badge **Swl** · not a debuff · lasts 15 ticks (~3 turns) · magnitude 6

> Swallowed: inside a gullet, digested as time passes. Cannot act, be acted on, or answer.

| | |
|---|---|
| **Applied by** | [Swallow](Items-Creature#ability_swallow) · [Swallow](Items-Creature#ability_swallow) *(Gullet)* · [The First Archon](Items-Creature#utility_the_first_archon) *(Gullet)* · [The Gullet](Items-Barbarian#ability_the_gullet) *(Gullet)* · [The Gullet](Items-Barbarian#ability_the_gullet) |
| **Rules** | cannot move on its own turn · cannot be shoved, thrown or dragged · cannot be targeted · cannot act · cannot react · breaks a channel |

<a name="status_affix_swift" id="status_affix_swift"></a>

### Swift

`status_affix_swift` · badge **Swft** · not a debuff · lasts until lifted

> Has +2 Move, and opens the fight Hasted.

| | |
|---|---|
| **Applied by** | *no blueprint names it* — the combat rules put it on a body themselves, or nothing does yet. |

<a name="status_sworn" id="status_sworn"></a>

### Sworn

`status_sworn` · badge **Swn** · not a debuff · lasts until lifted · magnitude 6

> Sworn to another. End your turn apart from them and it bites.

| | |
|---|---|
| **Applied by** | [The Forsworn Pike](Items-Knight#weapon_forsworn_pike) *(The Unrelieved)* · [The Sworn Lance](Items-Knight#weapon_sworn_lance) · [Unkept Watch](Items-Creature#utility_unkept_watch) *(Torpor)* |

<a name="status_taken_up" id="status_taken_up"></a>

### Taken Up

`status_taken_up` · badge **Heir** · not a debuff · lasts until lifted · magnitude 1

> Taken up a fallen ally's fight: increase damage for the rest of the fight.

| | |
|---|---|
| **Applied by** | [Heir's Torc](Items-Fighter#utility_heirs_torc) |
| **Rules** | +3 damage · stacks |

<a name="status_tarnished" id="status_tarnished"></a>

### Tarnished

`status_tarnished` · badge **Rust** · not a debuff · lasts until lifted · magnitude 1

> Rust on a weapon: each stack lowers that weapon's damage by 2, up to 3 stacks.

| | |
|---|---|
| **Applied by** | [Rust Hide](Items-Creature#utility_rust_hide) · [Rustcoat](Items-Knight#armor_rustcoat) *(Rust Hide)* |
| **Plays off it** | [Rust Hide](Items-Creature#utility_rust_hide) · [Rustcoat](Items-Knight#armor_rustcoat) *(Rust Hide)* |

<a name="status_the_challenge" id="status_the_challenge"></a>

### The Challenge

`status_the_challenge` · badge **Chlg** · not a debuff · lasts until lifted

> Takes half damage from everyone but its challenger.

| | |
|---|---|
| **Applied by** | [Mask of Champions](Items-Duelist#utility_mask_of_champions) · [The Blood Ring](Items-Creature#utility_the_blood_ring) |
| **Plays off it** | [The Blood Ring](Items-Creature#utility_the_blood_ring) |

<a name="status_the_court" id="status_the_court"></a>

### The Court

`status_the_court` · badge **Crt** · not a debuff · lasts until lifted

> At the start of her turn she takes newcomers, and trades places with one of her own when a foe stands beside her.

| | |
|---|---|
| **Applied by** | [The Court](Items-Creature#utility_the_court) |

<a name="status_last_hour" id="status_last_hour"></a>

### The Last Hour

`status_last_hour` · badge **Hour** · not a debuff · lasts until lifted · magnitude 6

> Drops by 1 each of its turns. On the turn it opens at 0, every body still standing takes damage equal to its max health.

| | |
|---|---|
| **Applied by** | *no blueprint names it* — the combat rules put it on a body themselves, or nothing does yet. |

<a name="status_the_mountain_burns" id="status_the_mountain_burns"></a>

### The Mountain Burns

`status_the_mountain_burns` · badge **Lava** · not a debuff · lasts until lifted

> Increase damage. At the start of its turn, the lava spreads a tile.

| | |
|---|---|
| **Applied by** | [The Hoard](Items-Creature#utility_the_hoard) |

<a name="status_red_thirst" id="status_red_thirst"></a>

### The Red Thirst

`status_red_thirst` · badge **Thst** · not a debuff · lasts 12 ticks (~2.4 turns)

> Thirsting: drinks back most of the damage it deals.

| | |
|---|---|
| **Applied by** | [Gralloch Hook](Items-Creature#utility_gralloch_hook) · [The Red Thirst](Items-Barbarian#utility_red_thirst) |

<a name="status_thirst" id="status_thirst"></a>

### Thirst

`status_thirst` · badge **Thr** · not a debuff · lasts until lifted · magnitude 1

> Thirst: one more for each turn it drew no blood. At 3 it is in Bloodlust.

| | |
|---|---|
| **Applied by** | *no blueprint names it* — the combat rules put it on a body themselves, or nothing does yet. |
| **Rules** | stacks |

<a name="status_affix_thorned" id="status_affix_thorned"></a>

### Thorned

`status_affix_thorned` · badge **Thrn** · not a debuff · lasts until lifted

> Melee attackers take 40% of the damage they deal back.

| | |
|---|---|
| **Applied by** | *no blueprint names it* — the combat rules put it on a body themselves, or nothing does yet. |

<a name="status_three_heads" id="status_three_heads"></a>

### Three Heads

`status_three_heads` · badge **3Hd** · not a debuff · lasts 5 ticks (~1 turn)

> Three Heads: your next melee blow this turn strikes up to three different adjacent foes.

| | |
|---|---|
| **Applied by** | [Three Heads](Items-Vanguard#ability_three_heads) |

<a name="status_torn_shoulder" id="status_torn_shoulder"></a>

### Torn Shoulder

`status_torn_shoulder` · badge **Shld** · not a debuff · lasts until lifted

> Torn Shoulder: strikes for less.

| | |
|---|---|
| **Applied by** | Injury: Torn Shoulder |
| **Rules** | −3 damage |

<a name="status_troll_blood" id="status_troll_blood"></a>

### Troll Blood

`status_troll_blood` · badge **TBld** · not a debuff · lasts until lifted

> Troll Blood: regrows a fifth of its health each turn, unless fire or acid reached it since its last.

| | |
|---|---|
| **Applied by** | [Troll Blood](Items-Apothecary#consumable_troll_blood) |

<a name="status_two_heads" id="status_two_heads"></a>

### Two Heads

`status_two_heads` · badge **2Hd** · not a debuff · lasts until lifted · magnitude 1

> Two Heads: the next weapon attack strikes one more time for each stack.

| | |
|---|---|
| **Applied by** | *no blueprint names it* — the combat rules put it on a body themselves, or nothing does yet. |
| **Rules** | stacks |

<a name="status_unblemished" id="status_unblemished"></a>

### Unblemished

`status_unblemished` · badge **Flaw** · not a debuff · lasts until lifted

> Unblemished: increases damage and magic damage by 4, luck by 8 and reach by 1, until wounded.

| | |
|---|---|
| **Applied by** | [Unblemished](Items-Creature#utility_elf_blood) · [Will Not Admit the Wound](Items-Creature#utility_will_not_admit) |
| **Rules** | +4 damage · +8 luck · +4 magicDamage · +1 range |

<a name="status_unbroken" id="status_unbroken"></a>

### Unbroken

`status_unbroken` · badge **Unbr** · not a debuff · lasts until lifted · magnitude 1

> Unbroken: more damage for each turn in a row you have landed a hit.

| | |
|---|---|
| **Applied by** | *no blueprint names it* — the combat rules put it on a body themselves, or nothing does yet. |
| **Rules** | +2 damage · stacks |

<a name="status_unchained" id="status_unchained"></a>

### Unchained

`status_unchained` · badge **Unch** · not a debuff · lasts until lifted

> Unchained: increase damage. It attacks the nearest body, whichever side it is on.

| | |
|---|---|
| **Applied by** | [The Chain](Items-Creature#utility_the_chain) |
| **Plays off it** | [The Chain](Items-Creature#utility_the_chain) |

<a name="status_under_the_banner" id="status_under_the_banner"></a>

### Under the Banner

`status_under_the_banner` · badge **Bnr** · not a debuff · lasts 8 ticks (~1.6 turns)

> Under the Mountain's banner: increase damage while it stands near.

| | |
|---|---|
| **Applied by** | Ground: Banner of the Mountain |
| **Rules** | +2 damage |

<a name="status_underground" id="status_underground"></a>

### Underground

`status_underground` · badge **Down** · not a debuff · lasts 10 ticks (~2 turns)

> Delving: under the floor until it surfaces. It cannot be targeted, harmed by a blow, moved or answer.

| | |
|---|---|
| **Applied by** | [Delve](Items-Saboteur#ability_delve) · [Eel Surge](Items-Creature#weapon_eel_surge) |
| **Removed by** | [Delve](Items-Saboteur#ability_delve) · [Eel Surge](Items-Creature#weapon_eel_surge) |
| **Rules** | cannot move on its own turn · cannot be shoved, thrown or dragged · cannot be targeted · cannot react |

<a name="status_unheld" id="status_unheld"></a>

### Unheld

`status_unheld` · badge **Uhl** · not a debuff · lasts until lifted

> Cannot be moved: no shove, drag, throw or charge shifts it.

| | |
|---|---|
| **Applied by** | [Golden Ballast](Items-Bulwark#utility_golden_ballast) *(Nothing to Hold)* · [Moving Air](Items-Creature#utility_moving_air) *(Nothing to Hold)* · [Stout](Items-Creature#utility_stout) *(Nothing to Hold)* · [The Anchorhold](Items-Creature#utility_the_anchorhold) *(Nothing to Hold)* · [The Unheld](Items-Bulwark#utility_the_unheld) *(Nothing to Hold)* |
| **Rules** | cannot be shoved, thrown or dragged |

<a name="status_untouchable" id="status_untouchable"></a>

### Untouchable

`status_untouchable` · badge **Untc** · not a debuff · lasts until lifted

> Untouchable: evade every attack that rolls to hit, until wounded.

| | |
|---|---|
| **Applied by** | [Mask of Champions](Items-Duelist#utility_mask_of_champions) |

<a name="status_affix_vampiric" id="status_affix_vampiric"></a>

### Vampiric

`status_affix_vampiric` · badge **Vamp** · not a debuff · lasts until lifted

> Heals for a third of the damage its blows deal.

| | |
|---|---|
| **Applied by** | *no blueprint names it* — the combat rules put it on a body themselves, or nothing does yet. |

<a name="status_veins_struck" id="status_veins_struck"></a>

### Veins Struck

`status_veins_struck` · badge **Vein** · not a debuff · lasts until lifted · magnitude 1

> Veinfinder has been used this many times this fight (twice at most).

| | |
|---|---|
| **Applied by** | [Veinfinder](Items-Mammonite#ability_veinfinder) |
| **Rules** | stacks |

<a name="status_vitae" id="status_vitae"></a>

### Vitae

`status_vitae` · badge **Vit** · not a debuff · lasts 15 ticks (~3 turns)

> Vitae: increase damage by 3. When it ends, you carry the Thirst.

| | |
|---|---|
| **Applied by** | [Vitae](Items-Alchemist#consumable_vitae) |
| **Rules** | +3 damage |

<a name="status_affix_volatile" id="status_affix_volatile"></a>

### Volatile

`status_affix_volatile` · badge **Volt** · not a debuff · lasts until lifted

> Bursts when it falls, burning everything beside it.

| | |
|---|---|
| **Applied by** | *no blueprint names it* — the combat rules put it on a body themselves, or nothing does yet. |

<a name="status_affix_warded" id="status_affix_warded"></a>

### Warded

`status_affix_warded` · badge **Ward** · not a debuff · lasts until lifted

> Shrugs off the first harmful status that lands on it.

| | |
|---|---|
| **Applied by** | *no blueprint names it* — the combat rules put it on a body themselves, or nothing does yet. |

<a name="status_weighed" id="status_weighed"></a>

### Weighed

`status_weighed` · badge **Hvy** · not a debuff

> Weighed: the heart that sank on the scale. Every Weigher strikes it.

| | |
|---|---|
| **Applied by** | *no blueprint names it* — the combat rules put it on a body themselves, or nothing does yet. |

<a name="status_weighing" id="status_weighing"></a>

### Weighing

`status_weighing` · badge **Wgh** · not a debuff · lasts until lifted

> Weighing: at the start of its turn it weighs the two foes nearest it against each other.

| | |
|---|---|
| **Applied by** | [The Weighing](Items-Creature#utility_the_weighing) |

<a name="status_wing_buffet" id="status_wing_buffet"></a>

### Wing Buffet

`status_wing_buffet` · badge **Wing** · not a debuff · lasts until lifted · magnitude 2

> At the start of its turn, every foe beside it is knocked back.

| | |
|---|---|
| **Applied by** | [The Hoard](Items-Creature#utility_the_hoard) · [Wingbeat Mantle](Items-Skirmisher#utility_wingbeat_mantle) *(Wingbeat)* |

<a name="status_wild_shape_wolf" id="status_wild_shape_wolf"></a>

### Wolf Shape

`status_wild_shape_wolf` · badge **Wolf** · not a debuff · lasts 30 ticks (~6 turns)

> Wearing a wolf's body: fast, sharp-toothed, and holding your mana to stay that way.

| | |
|---|---|
| **Applied by** | [Wild Shape: Wolf](Items-Druid#ability_wild_shape_wolf) |

<a name="status_woven" id="status_woven"></a>

### Woven

`status_woven` · badge **Wvn** · not a debuff · lasts until lifted · magnitude 0

> Woven: at 3 threads of one ability, it is cast back at whoever cast it.

| | |
|---|---|
| **Applied by** | *no blueprint names it* — the combat rules put it on a body themselves, or nothing does yet. |

<a name="status_wrath" id="status_wrath"></a>

### Wrath

`status_wrath` · badge **Wth** · not a debuff · lasts until lifted · magnitude 0

> Awake, and worse for it: every blow it takes sharpens the next one it lands.

| | |
|---|---|
| **Applied by** | [Cold Forge](Items-Creature#utility_cold_forge) *(Kindling)* · [Mail of the Unappeased](Items-Creature#armor_mail_of_the_unappeased) *(Rising Wrath)* |
| **Plays off it** | [The Anvil's Face](Items-Fighter#utility_anvils_face) *(Anvil's Face)* |

<a name="status_wild_shape_wyrm" id="status_wild_shape_wyrm"></a>

### Wyrm Shape

`status_wild_shape_wyrm` · badge **Wyrm** · not a debuff · lasts 45 ticks (~9 turns)

> Wearing a wyrm's body: it moves through the ground rather than across it.

| | |
|---|---|
| **Applied by** | [The Borrowed Pelt](Items-Druid#utility_borrowed_pelt) |

