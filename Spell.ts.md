`spell.ts` contains the spell class, as well as associated Enums.
# `Spell` class
## member attributes
<pre>
level: number<br>
name: string<br>
schools: SpellSchool[]<br>
description: string<br>
lists: SpellList[]<br>
castingtime: string<br>
components: SpellComponent[]<br>
componentdesc: string         //Component Description e.g. "A Fine Silver Wire", used with M or M.c Components<br>
concentration: Concentration<br>
range: string<br>
duration: string</pre>
# Enums
Enums are listed below, followed by their possible states:
* `SpellSchool`: `Abjuration, Arcanomancy, Astromancy, Conjuration, Chronurgy, Divination, 
    Enchantment, Evocation, Haemocraft, Illusion, Mythcraft,
    Necromancy, Technomancy, Transmutation`
* `SpellList`: `Artificer, Bloodbound, Cleric, Paladin, Psycaster, SpellSword, Wizard`
* `SpellComponent`: `F, Feq, V, S, S2, M, Mc`
* `Concentration`: `None, Half, Full`