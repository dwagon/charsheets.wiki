You first start your character by defining who they are without any class

```
    character = Character(
        name="Apotheosis",
        origin=Criminal(Stat.DEXTERITY, Stat.CONSTITUTION, Stat.INTELLIGENCE),
        species=Elf(Lineages.HIGH_ELF, Skill.PERCEPTION, Stat.INTELLIGENCE),
        language1=Language.ELVISH,
        language2=Language.ORC,
        strength=12,
        dexterity=13,
        constitution=14,
        intelligence=15,
        wisdom=8,
        charisma=10
     )
```

A character has a name, an origin, a species, two languages and a handful of stats.

To get access to all of these you will need to do some importing:
```
    from charsheets.character import Character
    from charsheets.origin import Criminal
    from charsheets.species import Elf
    from charsheets.constant import Language, Stat, Skill
```

## Origins
Origins get to specify the stats that the character is proficient in because they have that origin.

Some origins also provide initial feats which need to be specified here. 

For example if you have the `Sage` origin, you get the Magic Initiate feat, so you need to also specify the requirements of that feat.
```
     Sage(
          Stat.INTELLIGENCE,
          Stat.CONSTITUTION,
          Stat.WISDOM,
          MagicInitiateWizard(Stat.WISDOM, Spell.MESSAGE, Spell.MAGE_HAND, Spell.MAGIC_MISSILE),
      )
```

## Species
Each species also has a number of features, such as lineages (Drow, High Elf, etc.) for Elves, ancestry for Goliaths, etc.