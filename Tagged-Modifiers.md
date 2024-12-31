Part of improvements suggested on #2013 and #1969

The purpose of this improvement is to add a decision-making logic to the system so that it can automatically add modifiers before rolls.

## How do tags work?
Tags are identifications that allow you to cross-reference the "sources" of the rolls with the existing "modifiers":
* In the _effect modifier_, you add the tags that identify that bonus or penalty. Ex. `+1 to camouflage #hide`
* In the skill, spell, attack, defense or damage (the _source of the roll_), you tell the system which tags it should look for before making the roll. Ex. `hide, scout`

## Where modifiers can be saved?

Usually a third party is the reason for the existence of this modifier, or in other words, the _modifier's origin_. For example, it can be an advantage, a piece of equipment, a spell, etc. This is where you can optionally save the modifier.

You don't need to find the modifier's origin - it's just a way to organize them. In fact, you can add all your modifiers in Character Sheet's Conditional and/or Reactions sections or inside the Effect Modifiers Popout.

With this in mind, the options for saving modifiers are:
* In the trait that originated the modifier, within the Actor Sheet.
* In the `Conditional Modifiers` section of the Actor's Sheet
* In the `Reaction Modifiers` section of the Actor's Sheet
* In the `Effect Modifiers` popup of the system.

## Modifier with tags format
The format is `<modifier> <description> <#tag1> <#tag2>...` 
* You can add as many tags as you want. 
* Tags accept only letters, numbers and underscores. `#foo` is good, `#b@r` is bad. 


## Example using Foundry Items:
Suppose your Cloth armor (the equipment, or the modifier's origin) gives +3 to all camouflage tests. Opening the armor item, and navigating to "Effects" you can add the armor modifiers here:

![image](https://github.com/user-attachments/assets/7953b4eb-bf22-4f0c-b1e4-3de320698118)

In the `Effect Modifiers` popup you will see the modifier created:

![image](https://github.com/user-attachments/assets/9d6b0ff1-d910-42fc-b45d-0998bf7775cb)

Now, going to the "**Camouflage**" skill we add the tags that it should look for before rolling.

![image](https://github.com/user-attachments/assets/80106a79-5381-44a7-9f33-57f6f1ddf5a0)

When requesting a skill roll, the system will search for all modifiers with the tags configured in the skill and add them to the player's Bucket:

![GGATaggedRoll](https://github.com/user-attachments/assets/f5b26364-10c2-4ca1-8940-ee3fcd6bc6f2)

If you have the `Show Roll Confirmation Dialog` setting enabled, you can check your bucket before rolling. Otherwise, the roll will be made with the selected modifiers.

## Example with Actor Components
Suppose you house ruled the "Intuition" trait gives +1 to the "Meditate" skill. On Intuition, you can add the modifier:

![image](https://github.com/user-attachments/assets/7f6e6e08-ec3c-4bef-a663-ac134ba2c7fc)

Then, add the tags the skill "Meditate" will lookup:

![image](https://github.com/user-attachments/assets/d3b386f0-7897-4a0b-ac44-86e927eb3c1d)

## The `Effect Modifiers` popup
Use this window to create custom modifiers and to see the list of Actor modifiers. **Only the modifiers listed here** will be searched for the roll and be added automatically if they have the correct tags.

![image](https://github.com/user-attachments/assets/9d6b0ff1-d910-42fc-b45d-0998bf7775cb)

This window shows the following information:
* The modifier's description.
* The modifier's origin or the source of the roll (calculated by the system).
* The modifier's tag list.

Modifiers with a "**custom**" origin are those created by the user. 
* To create a new custom modifier, use the (+) button.
* To update the list, use the **refresh** button.

### Deleting modifiers
* To delete a custom modifier, simply right-click on it in the popup.
* To delete a saved modifier, on right-click, system will open the Item or the Sheet (for actor components)
* To delete all modifiers, use the delete button. Note that if you click the `refresh` button, all modifiers saved on the player's sheet will be added again.

## Tags for rolls without items
For rolls that do not have an item or actor component to represent, such as attribute tests (ST, Will, etc.), character tests (vision, fright check, etc.), you can define (or delete) the tags that should be searched for these rolls, in the Foundry settings:

![image](https://github.com/user-attachments/assets/78e12732-7873-4c1f-be4c-c4d7904bfb36)

* The same configuration screen applies to configuring or deleting "groups" of rolls. Example: all rolls, all attacks, all spells, etc.
* On this screen, you can also disable automatic calculation in the Bucket, if you wish.

## About Damage Rolls
This works for damage rolls too, and for large modifiers - ex.: 1d+10 - system will convert the modifier to additional dice, as per GURPS optional rule (B377)

![GGATaggedDamage](https://github.com/user-attachments/assets/dd303c79-25ec-4910-8386-afbaaaf307ef)
